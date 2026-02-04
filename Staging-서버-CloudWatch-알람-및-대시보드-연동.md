# 개요
##  배경 (Background)

- **성능 검증의 필요성:** CI/CD 파이프라인 내에서 서비스 수준 지표(SLI) 및 서비스 수준 목표(SLO)를 사전에 검증하기 위한 스테이징 환경 도입이 필요함.
- **부하 테스트 수행:** 운영 환경과 유사한 조건에서 부하 테스트를 진행하여 신규 배포 건의 성능 한계점과 안정성을 사전에 파악하고자 함.
    
##  문제점 (Current Issues)

- **모니터링 공백:** 테스트 중 리소스 메트릭을 실시간으로 확인하기 어렵고, 임계치 초과 시 즉각적인 피드백(알람)을 받지 못해 배포 판단의 근거가 부족함.
- **운영 효율성 저하:** 테스트 때마다 스테이징 서버를 수동으로 구축하고 회수하는 방식은 반복적인 공수가 크며, 인적 오류(Human Error)가 발생할 가능성이 높음.
    

##  해결 방안 (Proposed Solution)
- **IaC(Terraform) 기반 자동화:** Terraform을 사용하여 스테이징 인프라의 생성과 삭제를 코드로 관리(Infrastructure as Code), 리소스 관리의 일관성과 신속성 확보. 
- **CloudWatch 통합 관제:**
    - **Dashboard:** 주요 리소스(CPU, Memory, Network, EBS)를 한눈에 파악할 수 있는 시각화 환경 구축.
    - **Alarm:** 부하 테스트 중 핵심 지표(Critical Metrics)가 임계치를 넘을 경우 자동 알림을 발송하여 배포여부를 즉각 판별함

# 환경 구축

## 지표 선정 

| **지표**                 | **배포 제한 트리거 (Threshold)**      | **배포 여부 판단 근거 (Rationale)**                                                                                           |
| ---------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| **CPU Utilization**    | `> 80%` (5분 주기, 2회 연속)         | **연산 효율성 검증:** 이전 버전 대비 CPU 점유율이 급증했다면, 비효율적인 알고리즘이나 로직 최적화 실패로 판단. 운영 환경의 확장성(Scalability) 확보를 위해 개선 필요.             |
| **Memory Utilization** | `> 80%` (5분 주기, 2회 연속)         | **자원 누수 및 안정성:** 테스트 종료 후 자원 미회수 시 **Memory Leak** 확정. 동일 부하에서 80%를 넘기면 운영 환경의 **OOM(Out of Memory)** 위험이 높으므로 배포 차단. |
| **Network In/Out**     | `> 100MB` (Byte 합계 기준)         | **데이터 전송 최적화:** 예상치 못한 트래픽 증가는 과도한 API 응답 객체 크기나 무분별한 외부 호출을 의미함. 불필요한 대역폭 낭비와 레이턴시 저하 여부 확인.                         |
| **EBS IOPS**           | `> 720,000` (5분 누적 Sum)        | **I/O 병목 및 쿼리 효율:** gp3 기본 성능(3,000 IOPS)의 80% 초과 시, DB 인덱스 미설정이나 과도한 파일 시스템 접근 의심. 인프라 비용 상승 및 성능 저하의 원인.            |
| **EBS Throughput**     | `> 31,457,280,000` (5분 누적 Sum) | **데이터 처리 대역폭:** 초당 100MiB 수준의 쓰기 발생 시 로그 레벨 설정 오류(ex: Debug)나 대용량 파일 처리 로직의 병목으로 판단하여 최적화 권고.                         |
| **Disk Used**          | `> 80%`                        | **스토리지 관리 능력:** 테스트 중 디스크 사용량이 급증하면 로그 로테이션(Log Rotation) 설정 미비나 임시 파일 관리 부실로 간주. 서버 가용성 유지를 위해 필수 점검.                |

## Terraform 코드

```terraform
data "aws_instances" "staging" {  
  filter {  
    name   = "tag:Environment" # 태그 키이름  
    values = [var.environment]  
  }  
  
  filter {  
    name   = "instance-state-name"  
    values = ["running"]  
  }  
}  
  

# CPU Utilization 알람  
resource "aws_cloudwatch_metric_alarm" "cpu_high" {  
  count = length(data.aws_instances.staging.ids)  
  
  alarm_name          = "cpu-high-${data.aws_instances.staging.ids[count.index]}"  
  comparison_operator = "GreaterThanThreshold"  
  evaluation_periods  = 2  
  metric_name         = "CPUUtilization"  
  namespace           = "AWS/EC2"  
  period              = 300  
  statistic           = "Average"  
  threshold           = 80  
  alarm_description   = "CPU utilization exceeds 80%"  
  
  dimensions = {  
    InstanceId = data.aws_instances.staging.ids[count.index]  
  }  
  
  # SNS 알림  
  # alarm_actions = [aws_sns_topic.alerts.arn]  
}  
  

# Memory 알람 (CloudWatch Agent 필요)  
resource "aws_cloudwatch_metric_alarm" "memory_high" {  
  count = length(data.aws_instances.staging.ids)  
  
  alarm_name          = "memory-high-${data.aws_instances.staging.ids[count.index]}"  
  comparison_operator = "GreaterThanThreshold"  
  evaluation_periods  = 2  
  metric_name         = "mem_used_percent"  
  namespace           = "CWAgent"  
  period              = 300  
  statistic           = "Average"  
  threshold           = 80  
  alarm_description   = "Memory utilization exceeds 80%"  
  
  dimensions = {  
    InstanceId = data.aws_instances.staging.ids[count.index]  
  }  
}  

# Network In 알람 (bytes)
resource "aws_cloudwatch_metric_alarm" "network_in_high" {  
  count = length(data.aws_instances.staging.ids)  
  
  alarm_name          = "network-in-high-${data.aws_instances.staging.ids[count.index]}"  
  comparison_operator = "GreaterThanThreshold"  
  evaluation_periods  = 2  
  metric_name         = "NetworkIn"  
  namespace           = "AWS/EC2"  
  period              = 300  
  statistic           = "Average"  
  threshold           = 100000000  # 100MB  
  alarm_description   = "Network In exceeds 100MB"  
  
  dimensions = {  
    InstanceId = data.aws_instances.staging.ids[count.index]  
  }  
}  
  

# Network Out 알람 (bytes)
resource "aws_cloudwatch_metric_alarm" "network_out_high" {  
  count = length(data.aws_instances.staging.ids)  
  
  alarm_name          = "network-out-high-${data.aws_instances.staging.ids[count.index]}"  
  comparison_operator = "GreaterThanThreshold"  
  evaluation_periods  = 2  
  metric_name         = "NetworkOut"  
  namespace           = "AWS/EC2"  
  period              = 300  
  statistic           = "Average"  
  threshold           = 100000000  # 100MB  
  alarm_description   = "Network Out exceeds 100MB"  
  
  dimensions = {  
    InstanceId = data.aws_instances.staging.ids[count.index]  
  }  
}  
  

# EBS Read Throughput 알람 (bytes/sec)
resource "aws_cloudwatch_metric_alarm" "ebs_read_throughput_high" {  
  count = length(data.aws_instances.staging.ids)  
  
  alarm_name          = "ebs-read-high-${data.aws_instances.staging.ids[count.index]}"  
  comparison_operator = "GreaterThanThreshold"  
  evaluation_periods  = 2  
  metric_name         = "EBSReadBytes"  
  namespace           = "AWS/EC2"  
  period              = 300  
  statistic           = "Average"  
  threshold           = 50000000  # 50MB/period  
  alarm_description   = "EBS Read throughput exceeds threshold"  
  
  dimensions = {  
    InstanceId = data.aws_instances.staging.ids[count.index]  
  }  
}  
  
 
# EBS Write Throughput 알람 (bytes/sec)
resource "aws_cloudwatch_metric_alarm" "ebs_write_throughput_high" {  
  count = length(data.aws_instances.staging.ids)  
  
  alarm_name          = "ebs-write-high-${data.aws_instances.staging.ids[count.index]}"  
  comparison_operator = "GreaterThanThreshold"  
  evaluation_periods  = 2  
  metric_name         = "EBSWriteBytes"  
  namespace           = "AWS/EC2"  
  period              = 300  
  statistic           = "Average"  
  threshold           = 50000000  # 50MB/period  
  alarm_description   = "EBS Write throughput exceeds threshold"  
  
  dimensions = {  
    InstanceId = data.aws_instances.staging.ids[count.index]  
  }  
}  
  
 
# Disk Used (CloudWatch Agent 필요)  
resource "aws_cloudwatch_metric_alarm" "disk_used_high" {  
  count = length(data.aws_instances.staging.ids)  
  
  alarm_name          = "disk-used-high-${data.aws_instances.staging.ids[count.index]}"  
  comparison_operator = "GreaterThanThreshold"  
  evaluation_periods  = 2  
  metric_name         = "disk_used_percent"  
  namespace           = "CWAgent"  
  period              = 300  
  statistic           = "Average"  
  threshold           = 80  
  alarm_description   = "Disk usage exceeds 80%"  
  
  dimensions = {  
    InstanceId = data.aws_instances.staging.ids[count.index]  
    path       = "/"  
    fstype     = "xfs"  # 또는 ext4  }  
}  
  

# CloudWatch 대시보드  
resource "aws_cloudwatch_dashboard" "staging" {  
  dashboard_name = "staging-instances"  
  
  dashboard_body = jsonencode({  
    widgets = [  
      # CPU Utilization  
      {  
        type   = "metric"  
        x      = 0  
        y      = 0  
        width  = 12  
        height = 6  
        properties = {  
          title   = "CPU Utilization (%)"  
          region  = var.region  
          metrics = [  
            for id in data.aws_instances.staging.ids :  
            ["AWS/EC2", "CPUUtilization", "InstanceId", id]  
          ]  
          period = 300  
          stat   = "Average"  
          yAxis = {  
            left = { min = 0, max = 100 }  
          }  
        }  
      },  
      # Memory Utilization (CWAgent)  
      {  
        type   = "metric"  
        x      = 12  
        y      = 0  
        width  = 12  
        height = 6  
        properties = {  
          title   = "Memory Utilization (%)"  
          region  = var.region  
          metrics = [  
            for id in data.aws_instances.staging.ids :  
            ["CWAgent", "mem_used_percent", "InstanceId", id]  
          ]  
          period = 300  
          stat   = "Average"  
          yAxis = {  
            left = { min = 0, max = 100 }  
          }  
        }  
      },  
      # Network In  
      {  
        type   = "metric"  
        x      = 0  
        y      = 6  
        width  = 12  
        height = 6  
        properties = {  
          title   = "Network In (Bytes)"  
          region  = var.region  
          metrics = [  
            for id in data.aws_instances.staging.ids :  
            ["AWS/EC2", "NetworkIn", "InstanceId", id]  
          ]  
          period = 300  
          stat   = "Average"  
        }  
      },  
      # Network Out  
      {  
        type   = "metric"  
        x      = 12  
        y      = 6  
        width  = 12  
        height = 6  
        properties = {  
          title   = "Network Out (Bytes)"  
          region  = var.region  
          metrics = [  
            for id in data.aws_instances.staging.ids :  
            ["AWS/EC2", "NetworkOut", "InstanceId", id]  
          ]  
          period = 300  
          stat   = "Average"  
        }  
      },  
      # EBS Read Throughput  
      {  
        type   = "metric"  
        x      = 0  
        y      = 12  
        width  = 12  
        height = 6  
        properties = {  
          title   = "EBS Read Throughput (Bytes)"  
          region  = var.region  
          metrics = [  
            for id in data.aws_instances.staging.ids :  
            ["AWS/EC2", "EBSReadBytes", "InstanceId", id]  
          ]  
          period = 300  
          stat   = "Average"  
        }  
      },  
      # EBS Write Throughput  
      {  
        type   = "metric"  
        x      = 12  
        y      = 12  
        width  = 12  
        height = 6  
        properties = {  
          title   = "EBS Write Throughput (Bytes)"  
          region  = var.region  
          metrics = [  
            for id in data.aws_instances.staging.ids :  
            ["AWS/EC2", "EBSWriteBytes", "InstanceId", id]  
          ]  
          period = 300  
          stat   = "Average"  
        }  
      },  
      # Disk Used (CWAgent)  
      {  
        type   = "metric"  
        x      = 0  
        y      = 18  
        width  = 12  
        height = 6  
        properties = {  
          title   = "Disk Used (%)"  
          region  = var.region  
          metrics = [  
            for id in data.aws_instances.staging.ids :  
            ["CWAgent", "disk_used_percent", "InstanceId", id, "path", "/", "fstype", "xfs"]  
          ]  
          period = 300  
          stat   = "Average"  
          yAxis = {  
            left = { min = 0, max = 100 }  
          }  
        }  
      },  
      # EBS IOPS (Read + Write Operations)  
      {  
        type   = "metric"  
        x      = 12  
        y      = 18  
        width  = 12  
        height = 6  
        properties = {  
          title   = "EBS IOPS (Read/Write Ops)"  
          region  = var.region  
          metrics = concat(  
            [  
              for id in data.aws_instances.staging.ids :  
              ["AWS/EC2", "EBSReadOps", "InstanceId", id]  
            ],  
            [  
              for id in data.aws_instances.staging.ids :  
              ["AWS/EC2", "EBSWriteOps", "InstanceId", id]  
            ]  
          )  
          period = 300  
          stat   = "Average"  
        }  
      }  
    ]  
  })  
}
```

- 스테이징 서버들이 부하 테스트나 운영 중 성능 한계에 도달하면 즉시 알람을 울리고, 그 상세 수치를 그래프로 실시간 모니터링할 수 있게 해주는 자동화 코드
- `terraform plan`, `terraform apply`를 하면 `Environment`태그가 `staging`인 인스턴스에 대한 메트릭을 수집하는 terraform 코드
#### 1. CloudWatch 경보
- staging이라는 태그를 가진 인스턴스 목록을 자동으로 가져와서, 각 인스턴스마다 7가지 주요 지표에 대한 알람을 생성
	- 컴퓨팅 자원: CPU와 메모리 사용량이 80%를 넘으면 경고를 보냄
	- 네트워크: 데이터 유입/유출이 과도할 때(100MB 기준) 감지함

#### 2. 통합 대시보드 생성
- 수많은 인스턴스의 상태를 일일이 확인할 필요 없이,  모든 지표를 볼 수 있는 대시보드를 생성
	- 자동 업데이트: 인스턴스가 추가되거나 삭제되어도 Terraform이 목록을 갱신하여 대시보드에 반영함
	- 다각도 분석: CPU, 메모리, 네트워크 트래픽, EBS 성능(IOPS 및 처리량), 디스크 잔량 등을 그래프 형태로 시각화합니다.


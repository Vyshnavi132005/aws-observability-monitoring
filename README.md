# 🚀 AWS Cloud Observability & Monitoring with Alert Management

![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws)
![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-E95420?logo=ubuntu)
![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus-E6522C?logo=prometheus)
![Grafana](https://img.shields.io/badge/Visualization-Grafana-F46800?logo=grafana)
![CloudWatch](https://img.shields.io/badge/AWS_Monitoring-CloudWatch-orange?logo=amazonaws)
![PagerDuty](https://img.shields.io/badge/Alerting-PagerDuty-06AC38?logo=pagerduty)

## 📌 Project Overview

This project demonstrates an AWS-based cloud observability and monitoring environment using Amazon EC2, Prometheus, Grafana, Node Exporter, Amazon CloudWatch, and PagerDuty.

I created an Ubuntu-based EC2 monitoring environment and installed Prometheus, Grafana, and Node Exporter on the instance to collect, monitor, and visualize infrastructure performance metrics.

Prometheus collects system metrics exposed by Node Exporter, Grafana provides monitoring dashboards, Amazon CloudWatch provides AWS resource metrics, and PagerDuty supports alert notifications and incident management.

## 🎯 Project Objectives

- Build an AWS EC2-based monitoring environment.
- Install and configure Prometheus, Grafana, and Node Exporter.
- Monitor CPU, memory, disk, and network utilization.
- Create Grafana dashboards for infrastructure monitoring.
- Integrate Amazon CloudWatch metrics with Grafana.
- Configure alert rules and PagerDuty notifications.
- Understand cloud observability and incident management.

## 🏗️ Infrastructure Architecture

The monitoring services run on an Ubuntu EC2 instance. Node Exporter exposes system metrics, Prometheus scrapes and stores those metrics, and Grafana visualizes them through dashboards. CloudWatch metrics are also connected to Grafana, and configured alert notifications are sent to PagerDuty.

![AWS Cloud Observability and Monitoring Architecture](aws-observability-monitoring/screenshots/aws-observability-architecture.png)

### Infrastructure Components

| Component | Purpose |
|---|---|
| Amazon EC2 | Hosts the Ubuntu monitoring environment |
| Ubuntu Linux | Operating system |
| Security Groups | Controls network access |
| Node Exporter | Exposes system-level metrics |
| Prometheus | Scrapes and stores metrics |
| Grafana | Visualizes metrics through dashboards and supports alert rules |
| Amazon CloudWatch | Provides AWS infrastructure metrics |
| PagerDuty | Alert notifications and incident management |

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Cloud Platform | AWS |
| Compute | Amazon EC2 |
| Operating System | Ubuntu Linux |
| Metrics Collection | Node Exporter |
| Monitoring | Prometheus |
| Visualization and Alerting | Grafana |
| AWS Monitoring | Amazon CloudWatch |
| Alert Management | PagerDuty |
| Configuration | YAML |
| Administration | Linux Commands |

## ⚙️ Project Implementation

### Step 1: AWS EC2 Infrastructure Setup

1. Logged in to the AWS Management Console.
2. Opened the Amazon EC2 service.
3. Launched an Ubuntu EC2 instance.
4. Selected the required instance type and key pair.
5. Configured the VPC and subnet.
6. Configured security groups for SSH and monitoring access.
7. Connected to the Ubuntu instance using SSH.

**Connect to EC2:**

```bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

**Update Ubuntu packages:**

```bash
sudo apt update
sudo apt upgrade -y
```

**Install required utilities:**

```bash
sudo apt install wget curl unzip vim -y
```

### Step 2: Node Exporter Installation

Node Exporter exposes system-level metrics from the Ubuntu EC2 instance.

**Install Node Exporter:**

```bash
sudo apt update
sudo apt install prometheus-node-exporter -y
```

**Start and enable the service:**

```bash
sudo systemctl start prometheus-node-exporter
sudo systemctl enable prometheus-node-exporter
```

**Check service status:**

```bash
sudo systemctl status prometheus-node-exporter
```

**Verify the metrics endpoint:**

```bash
curl http://localhost:9100/metrics
```

**Metrics collected include:**

- CPU utilization
- Memory usage
- Disk utilization
- Network traffic
- System information

### Step 3: Prometheus Installation and Configuration

Prometheus collects and stores metrics exposed by Node Exporter.

**Install Prometheus:**

```bash
sudo apt update
sudo apt install prometheus -y
```

**Start and enable Prometheus:**

```bash
sudo systemctl start prometheus
sudo systemctl enable prometheus
```

**Check the service:**

```bash
sudo systemctl status prometheus
```

**Open the configuration file:**

```bash
sudo nano /etc/prometheus/prometheus.yml
```

**Configure the scrape targets:**

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node-exporter"
    static_configs:
      - targets: ["localhost:9100"]
```

Save the configuration and restart Prometheus:

```bash
sudo systemctl restart prometheus
```

**Access Prometheus:**

```text
http://<EC2-PUBLIC-IP>:9090
```

Navigate to **Status → Targets** and verify that the configured monitoring targets are showing **UP**.

### Step 4: Grafana Installation and Configuration

Grafana is used to visualize the metrics collected by Prometheus.

**Install required packages:**

```bash
sudo apt-get install -y apt-transport-https software-properties-common wget
sudo mkdir -p /etc/apt/keyrings
```

**Add the Grafana repository key:**

```bash
wget -q -O - https://apt.grafana.com/gpg.key | \
gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
```

**Add the Grafana repository:**

```bash
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | \
sudo tee /etc/apt/sources.list.d/grafana.list
```

**Install Grafana:**

```bash
sudo apt-get update
sudo apt-get install grafana -y
```

**Start and enable Grafana:**

```bash
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

**Check service status:**

```bash
sudo systemctl status grafana-server
```

**Access Grafana:**

```text
http://<EC2-PUBLIC-IP>:3000
```

### Step 5: Grafana Data Source and Dashboard Configuration

1. Logged in to the Grafana interface.
2. Navigated to **Connections → Data Sources**.
3. Added Prometheus as a data source.
4. Configured the Prometheus server URL:

```text
http://localhost:9090
```

5. Saved and tested the data source connection.
6. Created dashboards and monitoring panels.
7. Visualized CPU, memory, disk, and network metrics.

**Example PromQL Queries**

**CPU Utilization**

```promql
100 - (avg by(instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
) * 100)
```

**Memory Utilization**

```promql
100 * (1 -
  node_memory_MemAvailable_bytes /
  node_memory_MemTotal_bytes
)
```

**Disk Utilization**

```promql
100 * (
  1 -
  node_filesystem_avail_bytes{mountpoint="/"} /
  node_filesystem_size_bytes{mountpoint="/"}
)
```

**Network Received Traffic**

```promql
rate(node_network_receive_bytes_total[5m])
```

**Result:** Created Grafana dashboards to visualize system performance and monitor infrastructure metrics.

### Step 6: Amazon CloudWatch Integration

Amazon CloudWatch is used to monitor AWS resource metrics.

**Implementation:**

1. Opened Amazon CloudWatch in the AWS Management Console.
2. Explored EC2 monitoring metrics.
3. Reviewed CPU utilization and other available metrics.
4. Added Amazon CloudWatch as a Grafana data source.
5. Configured AWS authentication and the required IAM permissions.
6. Selected the AWS Region and relevant metrics.
7. Created dashboard panels to visualize CloudWatch metrics.

**Example CloudWatch Metric**

| Setting | Value |
|---|---|
| Namespace | `AWS/EC2` |
| Metric | `CPUUtilization` |
| Statistic | Average |
| Dimension | `InstanceId` |

**Result:** Integrated AWS infrastructure metrics into Grafana dashboards.

### Step 7: Alert Rules Configuration

Alert rules help identify infrastructure conditions that require attention.

**Example CPU Alert Expression:**

```promql
100 - (avg by(instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
) * 100) > 80
```

**Implementation:**

1. Opened Grafana Alerting.
2. Created an alert rule.
3. Configured the Prometheus query.
4. Defined the alert condition.
5. Configured evaluation settings.
6. Set up the notification contact point.
7. Saved and tested the alert rule.

### Step 8: PagerDuty Integration

PagerDuty is used for alert notifications and incident management.

**Implementation:**

1. Logged in to PagerDuty.
2. Created or selected a PagerDuty service.
3. Configured the required integration.
4. Connected the alert notification workflow to PagerDuty.
5. Configured notification routing.
6. Triggered a test alert.
7. Verified the notification and incident in PagerDuty.

**Result:** Enabled alert notifications and incident tracking through PagerDuty.

### Step 9: Monitoring Validation

Validated the monitoring environment.

| Component | Validation |
|---|---|
| EC2 | Instance running |
| Node Exporter | Service active |
| Node Exporter Endpoint | Metrics accessible |
| Prometheus | Service active |
| Prometheus Targets | UP |
| Grafana | Web interface accessible |
| Prometheus Data Source | Connection successful |
| CloudWatch | AWS metrics available |
| Grafana Dashboards | Metrics visualized |
| Alert Rules | Configured |
| PagerDuty | Test notification received |

## 🔌 Important Service Ports

| Service | Port | Purpose |
|---|---:|---|
| SSH | 22 | Remote server access |
| Grafana | 3000 | Dashboard access |
| Prometheus | 9090 | Metrics monitoring |
| Node Exporter | 9100 | System metrics endpoint |

## 🔐 Security Considerations

- Allow SSH access only from trusted IP addresses.
- Restrict Grafana and Prometheus access to authorized users.
- Avoid exposing the Node Exporter endpoint publicly.
- Use appropriate IAM permissions for CloudWatch integration.
- Follow the principle of least privilege.

## 📸 Project Screenshots

The following screenshots demonstrate the project implementation.

### 1. AWS EC2 Infrastructure

![Ubuntu EC2 Instances](aws-observability-monitoring/screenshots/ubuntu-instances.png)

### 2. Node Exporter Metrics

![Node Exporter Metrics](aws-observability-monitoring/screenshots/node-exporter.png)

### 3. Prometheus Metrics Collection

![Prometheus Metrics Collection](aws-observability-monitoring/screenshots/through-prometheus.png)

### 4. Prometheus Dashboard

![Prometheus Dashboard](aws-observability-monitoring/screenshots/prometheus-dashboard.png)

### 5. Grafana Monitoring Dashboard

![Grafana Dashboard](aws-observability-monitoring/screenshots/grafana-dashboard.png)

### 6. Additional Grafana Dashboard

![Additional Grafana Dashboard](aws-observability-monitoring/screenshots/our-dasboard.png)

### 7. AWS CloudWatch Dashboard

![CloudWatch Dashboard](aws-observability-monitoring/screenshots/cloudwatch-dashboard.png)

### 8. PagerDuty Incident Management

![PagerDuty Incident](aws-observability-monitoring/screenshots/pager-duty.png)

## 📚 Key Learning Outcomes

- AWS EC2 provisioning and Ubuntu server administration.
- Installing and managing Linux monitoring services.
- Collecting infrastructure metrics using Node Exporter.
- Configuring Prometheus scrape targets.
- Creating Grafana dashboards using PromQL.
- Integrating Amazon CloudWatch with Grafana.
- Configuring monitoring alert rules.
- Integrating PagerDuty for incident notifications.
- Understanding cloud observability and incident management.

## 🏁 Conclusion

This project provided hands-on experience in building an AWS-based cloud observability and monitoring environment.

I worked with EC2 infrastructure, Linux administration, Prometheus metrics collection, Grafana dashboard visualization, CloudWatch integration, and PagerDuty alert management.

It helped me understand how cloud infrastructure can be monitored, how performance issues can be identified, and how alert notifications support incident management.

---

**Author:** Vyshnavi Srikakulam

**Project Focus:** AWS Cloud | DevOps | Monitoring | Observability

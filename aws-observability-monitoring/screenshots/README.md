# 🚀 AWS Cloud Observability & Monitoring with Alert Management

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws)
![Ubuntu](https://img.shields.io/badge/OS-Ubuntu-E95420?logo=ubuntu)
![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus-E6522C?logo=prometheus)
![Grafana](https://img.shields.io/badge/Dashboard-Grafana-F46800?logo=grafana)
![CloudWatch](https://img.shields.io/badge/AWS-CloudWatch-orange?logo=amazonaws)
![PagerDuty](https://img.shields.io/badge/Alerting-PagerDuty-06AC38)

## 📌 Project Overview

This project demonstrates an AWS Cloud Observability and Monitoring environment built using Amazon EC2, Prometheus, Grafana, Node Exporter, Amazon CloudWatch, and PagerDuty.

A Ubuntu-based EC2 instance is used to host the monitoring tools. Node Exporter exposes system-level metrics, Prometheus collects and stores these metrics, and Grafana provides dashboards for monitoring infrastructure performance.

Amazon CloudWatch is integrated to monitor AWS resource metrics, while PagerDuty supports alert notifications and incident management.

## 🎯 Project Objectives

- Set up an AWS EC2-based monitoring environment.
- Install and configure Prometheus, Grafana, and Node Exporter.
- Collect CPU, memory, disk, and network metrics.
- Visualize infrastructure performance through Grafana dashboards.
- Integrate Amazon CloudWatch metrics.
- Configure alert rules and PagerDuty notifications.
- Understand cloud monitoring, observability, and incident management.

## 🏗️ Infrastructure Architecture

The monitoring tools are installed on a single Ubuntu EC2 instance. They communicate locally through their respective service ports.

```text
                     AWS CLOUD
                         |
                  Amazon EC2
                  Ubuntu Linux
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
    Node Exporter    Prometheus      Grafana
       :9100           :9090          :3000
          |              |              |
          |--------------+--------------|
                         |
                Metrics Collection
                         |
                Monitoring Dashboards
                         |
                    Alert Rules
                         |
                         v
                    PagerDuty
               Incident Notifications


            Amazon CloudWatch
                    |
              AWS Metrics
                    |
                  Grafana
```

### Infrastructure Components

| Component | Configuration / Purpose |
|---|---|
| AWS EC2 | Ubuntu-based monitoring server |
| Security Groups | Controls access to monitoring ports |
| Node Exporter | Exposes system metrics on port 9100 |
| Prometheus | Collects metrics on port 9090 |
| Grafana | Dashboard access on port 3000 |
| CloudWatch | AWS infrastructure monitoring |
| PagerDuty | Alert notifications and incident management |

## 🛠️ Technology Stack

- **Cloud:** AWS
- **Compute:** Amazon EC2
- **Operating System:** Ubuntu Linux
- **Monitoring:** Prometheus
- **Metrics Exporter:** Node Exporter
- **Visualization:** Grafana
- **AWS Monitoring:** Amazon CloudWatch
- **Alert Management:** PagerDuty
- **Configuration:** YAML, Linux commands

## ☁️ Project Implementation – Step by Step

### Step 1: Create AWS EC2 Infrastructure

1. Logged in to the AWS Management Console.
2. Opened the EC2 service.
3. Launched an Ubuntu EC2 instance.
4. Selected the required instance type and key pair.
5. Configured the VPC and subnet.
6. Configured security group rules for SSH and monitoring access.
7. Connected to the EC2 instance using SSH.

Connect to the instance:

```bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

Update Ubuntu packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install required utilities:

```bash
sudo apt install wget curl unzip vim -y
```

### Step 2: Install Node Exporter

Node Exporter collects system-level metrics from the Ubuntu EC2 instance.

Install Node Exporter:

```bash
sudo apt update
sudo apt install prometheus-node-exporter -y
```

Start and enable the service:

```bash
sudo systemctl start prometheus-node-exporter
sudo systemctl enable prometheus-node-exporter
```

Check the service:

```bash
sudo systemctl status prometheus-node-exporter
```

Verify the metrics endpoint:

```bash
curl http://localhost:9100/metrics
```

**Metrics collected:**
- CPU utilization
- Memory usage
- Disk utilization
- Network traffic
- System information

### Step 3: Install and Configure Prometheus

Prometheus collects and stores metrics exposed by Node Exporter.

Install Prometheus:

```bash
sudo apt update
sudo apt install prometheus -y
```

Start and enable the service:

```bash
sudo systemctl start prometheus
sudo systemctl enable prometheus
```

Check Prometheus status:

```bash
sudo systemctl status prometheus
```

Open the configuration file:

```bash
sudo nano /etc/prometheus/prometheus.yml
```

Configure the scrape targets:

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

Access Prometheus:

```text
http://<EC2-PUBLIC-IP>:9090
```

Navigate to **Status → Targets** and verify that the configured targets are UP.

### Step 4: Install and Configure Grafana

Grafana is used to visualize metrics collected by Prometheus.

Install the required packages:

```bash
sudo apt-get install -y apt-transport-https software-properties-common wget
sudo mkdir -p /etc/apt/keyrings
```

Add the Grafana repository key:

```bash
wget -q -O - https://apt.grafana.com/gpg.key | \
gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
```

Add the repository:

```bash
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | \
sudo tee /etc/apt/sources.list.d/grafana.list
```

Install Grafana:

```bash
sudo apt-get update
sudo apt-get install grafana -y
```

Start and enable Grafana:

```bash
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

Check Grafana status:

```bash
sudo systemctl status grafana-server
```

Access Grafana:

```text
http://<EC2-PUBLIC-IP>:3000
```

### Step 5: Configure Grafana Data Sources and Dashboards

1. Logged in to the Grafana web interface.
2. Navigated to Connections → Data Sources.
3. Added Prometheus as a data source.
4. Configured the Prometheus URL:

```text
http://localhost:9090
```

5. Saved and tested the data source connection.
6. Created dashboards and monitoring panels.
7. Visualized CPU, memory, disk, and network metrics.

**Example PromQL queries**

CPU utilization:

```promql
100 - (avg by(instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
) * 100)
```

Memory utilization:

```promql
100 * (1 -
  node_memory_MemAvailable_bytes /
  node_memory_MemTotal_bytes
)
```

Disk utilization:

```promql
100 * (
  1 -
  node_filesystem_avail_bytes{mountpoint="/"} /
  node_filesystem_size_bytes{mountpoint="/"}
)
```

Network received traffic:

```promql
rate(node_network_receive_bytes_total[5m])
```

**Result:** Created Grafana dashboards to visualize system performance and monitor infrastructure metrics.

### Step 6: Integrate Amazon CloudWatch

Amazon CloudWatch is used to monitor AWS infrastructure metrics.

Implementation:

1. Opened Amazon CloudWatch in the AWS Management Console.
2. Explored EC2 monitoring metrics.
3. Reviewed CPU utilization and other available metrics.
4. Configured Amazon CloudWatch as a Grafana data source.
5. Configured AWS authentication using the appropriate IAM permissions.
6. Selected the AWS region and relevant EC2 metrics.
7. Created dashboard panels to visualize CloudWatch metrics.

Example metric:

```text
Namespace: AWS/EC2
Metric: CPUUtilization
Statistic: Average
Dimension: InstanceId
```

**Result:** Integrated AWS infrastructure metrics into Grafana dashboards.

### Step 7: Configure Alert Rules

Alert rules help identify infrastructure conditions that require attention.

Example CPU alert expression:

```promql
100 - (avg by(instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
) * 100) > 80
```

Implementation:

1. Opened Grafana Alerting.
2. Created an alert rule.
3. Configured the Prometheus query.
4. Defined the alert condition.
5. Configured evaluation settings.
6. Set up the notification contact point.
7. Saved and tested the alert rule.

### Step 8: Integrate PagerDuty

PagerDuty is used for alert notifications and incident management.

Implementation:

1. Logged in to PagerDuty.
2. Created or selected a PagerDuty service.
3. Configured the required integration.
4. Connected the alert notification workflow to PagerDuty.
5. Configured notification routing.
6. Triggered a test alert.
7. Verified the notification and incident in PagerDuty.

**Result:** Enabled monitoring alert notifications and incident tracking through PagerDuty.

### Step 9: Validate the Monitoring Environment

Validated the complete monitoring setup:

| Validation | Expected Result |
|---|---|
| EC2 instance | Running |
| Node Exporter | Active |
| Node Exporter endpoint | Metrics accessible |
| Prometheus | Active |
| Prometheus targets | UP |
| Grafana | Accessible |
| Prometheus data source | Connected |
| CloudWatch data source | Connected |
| Grafana dashboards | Metrics displayed |
| Alert rules | Configured |
| PagerDuty | Test notification received |

## 🔌 Important Service Ports

| Service | Port | Access |
|---|---:|---|
| SSH | 22 | EC2 remote connection |
| Grafana | 3000 | Dashboard |
| Prometheus | 9090 | Metrics and targets |
| Node Exporter | 9100 | System metrics |

**Security Note:** Restrict inbound access to trusted IP addresses and use appropriate IAM permissions. Do not expose monitoring services to the entire internet unnecessarily.

## 📸 Project Screenshots

All project screenshots are available in the [`screenshots`](./screenshots/) directory.

| Screenshot | Description |
|---|---|
| `ubuntu-instances.png` | AWS Ubuntu EC2 instance |
| `node-exporter.png` | Node Exporter metrics |
| `through-prometheus.png` | Prometheus metrics collection |
| `prometheus-dashboard.png` | Prometheus monitoring interface |
| `grafana-dashboard.png` | Grafana monitoring dashboard |
| `our-dasboard.png` | Additional Grafana dashboard |
| `cloudwatch-dashboard.png` | CloudWatch monitoring dashboard |
| `pager-duty.png` | PagerDuty incident notification |

## 📚 Key Learning Outcomes

- AWS EC2 provisioning and Ubuntu server administration.
- Installing and managing Linux monitoring services.
- Collecting system metrics using Node Exporter.
- Configuring Prometheus scrape targets.
- Creating Grafana dashboards using PromQL.
- Integrating AWS CloudWatch with Grafana.
- Configuring monitoring alert rules.
- Integrating PagerDuty for incident notifications.
- Understanding cloud observability and monitoring workflows.

## 🏁 Conclusion

This project provided hands-on experience in building an AWS-based cloud observability and monitoring environment. I worked with EC2 infrastructure, Linux services, Prometheus metrics collection, Grafana dashboards, CloudWatch integration, and PagerDuty alert management.

It helped me understand how cloud infrastructure can be monitored, how performance issues can be identified, and how alert notifications support incident management.

---

**Author:** Vyshnavi Srikakulam  
**Project Focus:** AWS Cloud | DevOps | Monitoring | Observability

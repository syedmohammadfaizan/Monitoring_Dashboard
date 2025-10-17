# Server Monitoring Dashboard

**AWS Services Used:** EC2, CloudWatch, SNS  
**Project Type:** Cloud Monitoring / DevOps  
**Use Case:** Monitor EC2 CPU usage and send alerts via SNS.

---

## 🚀 Project Overview

This project implements a **Server Monitoring Dashboard** on AWS to track CPU usage of EC2 instances and send real-time notifications when thresholds are exceeded.  
It is designed for production environments to ensure high availability and performance.

---

## 🛠️ Features

- **CPU Monitoring:** Tracks CPU usage of EC2 instances in real-time using CloudWatch.
- **Automated Alerts:** Sends instant notifications through SNS when CPU usage crosses the defined threshold (e.g., 70%).
- **Easy Setup:** Quick deployment on any EC2 instance.
- **Scalable:** Can monitor multiple instances simultaneously.

---

## ⚙️ How It Works

1. **Launch EC2 Instance:** Deploy an EC2 instance with Amazon Linux 2.
2. **Install CloudWatch Agent:** Collect CPU metrics from the instance.
3. **Create CloudWatch Alarm:** Set thresholds for CPU utilization.
4. **Setup SNS Topic:** Receive email notifications for alarms.
5. **Link Alarm to SNS:** Automatically trigger alerts when thresholds are crossed.
6. **Test:** Generate CPU load using stress tool to verify notifications.

---

## 📌 Benefits

- Proactive monitoring of server performance.
- Quick response to potential downtime or high CPU usage.
- Hands-on experience with AWS monitoring and notification services.
- Industry-relevant cloud DevOps project.

---

## 📝 Example Commands

```bash
# SSH into your EC2 instance
ssh -i "key.pem" ec2-user@<EC2-Public-IP>

# Install CloudWatch Agent
sudo yum install amazon-cloudwatch-agent -y

# Start CloudWatch Agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
-a fetch-config -m ec2 -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json -s

# Generate CPU load for testing
sudo yum install -y stress
stress --cpu 2 --timeout 120


---

## 📝 Linkedin

**```bash
Linkedin Link: https://www.linkedin.com/posts/md-faizan-bb9998234_aws-cloudcomputing-cloudwatch-activity-7384969306238971906-WQ-8?utm_source=share&utm_medium=member_desktop&rcm=ACoAADqFwb0B3mY-3tfXzS8MUobP_65azcolSNo ```**

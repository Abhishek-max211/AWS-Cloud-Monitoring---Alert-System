# ☁️ AWS Cloud Monitoring & Alert System with SNS Email Notifications

<p align="center">   <img src="https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws&logoColor=white" />   <img src="https://img.shields.io/badge/EC2-Compute-orange?logo=amazonec2&logoColor=white" />   <img src="https://img.shields.io/badge/CloudWatch-Monitoring-purple?logo=amazonaws&logoColor=white" />   <img src="https://img.shields.io/badge/SNS-Notifications-red?logo=amazonaws&logoColor=white" />   <img src="https://img.shields.io/badge/IAM-Security-yellow?logo=amazonaws&logoColor=white" />   <img src="https://img.shields.io/badge/Linux-Ubuntu-E95420?logo=ubuntu&logoColor=white" />   <img src="https://img.shields.io/badge/DevOps-Project-blue?logo=devops&logoColor=white" /> </p>

<p align="center">   <strong>🚀 Real-Time Infrastructure Monitoring | 📊 Cloud Observability | 🔔 Automated Email Alerts</strong> </p>

A hands-on AWS Cloud project that monitors EC2 instance performance using Amazon CloudWatch and sends automated email notifications through Amazon SNS when configured alarm conditions are triggered.

## 🚀 Project Overview

This project demonstrates how to implement a cloud-based monitoring and alerting solution for an Amazon EC2 instance.

Amazon CloudWatch collects system and performance metrics, CloudWatch Alarms monitors configured thresholds, and Amazon SNS delivers email notifications when an alarm changes state.

The objective is to understand real-world cloud monitoring, infrastructure observability, and automated alerting using AWS services.

## 🏗️ Architecture

![AWS Cloud Monitoring Architecture](screenshots/aws-monitoring-architecture.png)

### Architecture Workflow

1. **Amazon EC2:** Hosts the Ubuntu-based server.
2. **CloudWatch Agent:** Collects additional system-level metrics such as memory and disk utilization (where configured).
3. **Amazon CloudWatch:** Collects metrics and provides monitoring dashboards.
4. **CloudWatch Alarms:** Evaluates configured metric thresholds.
5. **Amazon SNS:** Sends notifications when an alarm enters a configured state.
6. **Email Notification:** Delivers alerts to the subscribed email address.

## 🛠️ AWS Services & Technologies

| Service / Technology | Purpose |
|---|---|
| Amazon EC2 | Virtual server hosting |
| Amazon CloudWatch | Infrastructure monitoring |
| CloudWatch Agent | System-level metrics collection |
| CloudWatch Alarms | Threshold-based alerting |
| Amazon SNS | Email notifications |
| AWS IAM | Secure permissions and access |
| Ubuntu Linux | Server operating system |

## 📊 Monitoring Metrics

The project uses CloudWatch metrics configured for the EC2 instance.

Examples of monitored metrics include:

- CPU Utilization
- Network In
- Network Out
- Network Packets In
- Network Packets Out
- Memory Utilization (CloudWatch Agent, if configured)
- Disk Utilization (CloudWatch Agent, if configured)

*Note: Actual metrics depend on the CloudWatch configuration deployed in the project.*

## 🚨 Alerting & Notification

CloudWatch Alarms monitor selected metrics against configured thresholds.

When an alarm enters the configured ALARM state, Amazon SNS sends an email notification to the subscribed email address.

### Notification Workflow

1. CloudWatch evaluates the selected metric.
2. A configured threshold condition is met.
3. The alarm changes state.
4. SNS receives the alarm notification.
5. An email alert is delivered to the subscriber.

## 📸 Project Implementation & Proofs

### 1. EC2 Instance

![EC2 Instance](screenshots/ec2-instance.png)

*Proof of the running EC2 monitoring server.*

### 2. CloudWatch Dashboard

![CloudWatch Dashboard](screenshots/cloudwatch-dashboard.png)

*Dashboard displaying configured EC2 monitoring metrics.*

### 3. CloudWatch Metrics

![CloudWatch Metrics](screenshots/cloudwatch-metrics.png)

*Selected metrics used for infrastructure monitoring.*

### 4. CloudWatch Alarms

![CloudWatch Alarms](screenshots/cloudwatch-alarms.png)

*Configured CloudWatch alarms and their states.*

### 5. SNS Topic Configuration

![SNS Topic](screenshots/sns-topic.png)

*Amazon SNS topic configured for alert delivery.*

### 6. SNS Email Subscription

![SNS Subscription](screenshots/sns-subscription.png)

*Email subscription confirmation and subscription status. Sensitive email information is hidden.*

### 7. Email Alert Notification

![SNS Email Alert](screenshots/sns-email-alert.png)

*Proof of an email notification received from the monitoring system.*

## 🔐 Security Best Practices

- Used IAM roles for EC2 service permissions instead of embedding AWS access keys.
- Followed the principle of least privilege wherever applicable.
- Avoided storing credentials and sensitive information in the repository.
- Redacted account IDs and personal information from screenshots.

## 💰 Cost Management

This project was developed with AWS cost awareness in mind.

- Monitor EC2 running hours.
- Review CloudWatch custom metric and alarm pricing.
- Monitor CloudWatch Logs ingestion and storage.
- Check SNS usage and applicable charges.
- Stop or terminate unused EC2 resources.
- Delete unnecessary CloudWatch alarms and SNS resources after testing.

**Note:** AWS Free Tier eligibility and service pricing vary. Always check current AWS pricing before deploying resources.

## 🎯 Key Learning Outcomes

Through this project, I gained practical experience with:

- Deploying and managing EC2 instances.
- Monitoring infrastructure using Amazon CloudWatch.
- Understanding system-level metrics and CloudWatch Agent.
- Creating CloudWatch dashboards and alarms.
- Configuring Amazon SNS email notifications.
- Understanding IAM roles and secure AWS permissions.
- Building a basic cloud monitoring and alerting workflow.

## 🔮 Future Improvements

- Add automated recovery actions for selected alarms.
- Integrate AWS Lambda for automated responses.
- Monitor multiple EC2 instances.
- Create more advanced monitoring dashboards.
- Integrate centralized logging and observability.

## 👨‍💻 Author

**Abhishek Pundir**

Aspiring Cloud & DevOps Engineer

GitHub: [Your GitHub Profile](https://github.com/Abhishek-max211)

---

⭐ If you find this project useful, consider giving this repository a star!

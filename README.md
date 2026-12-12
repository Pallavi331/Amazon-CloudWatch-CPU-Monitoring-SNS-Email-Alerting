# Amazon-CloudWatch-CPU-Monitoring-SNS-Email-Alerting# AWS EC2 CPU Monitoring & SNS Email Alerting

## 📌 Project Overview

This project demonstrates how to monitor CPU utilization of an Amazon EC2 instance using AWS CloudWatch and configure automated email notifications using Amazon SNS.

A CloudWatch alarm monitors CPU usage and triggers an SNS notification when CPU utilization reaches the configured threshold.

## 🏗️ Architecture

EC2 Instance → CloudWatch Metrics → CloudWatch Alarm → Amazon SNS → Email Notification

## 🛠️ AWS Services Used

- Amazon EC2 – Virtual server hosting
- Amazon CloudWatch – CPU monitoring and metrics
- CloudWatch Alarms – Threshold-based alerting
- Amazon SNS – Email notification service

## ⚙️ Implementation

1. Launched an EC2 instance.
2. Monitored CPU utilization using CloudWatch.
3. Created a CloudWatch alarm with a CPU threshold.
4. Configured an SNS topic for notifications.
5. Subscribed an email address to the SNS topic.
6. Generated CPU stress on the EC2 instance.
7. Observed CPU utilization reach 100%.
8. Verified the SNS email alert.

## 📸 Project Screenshots

### 1. EC2 Instance Running
![EC2 Instance](01-ec2-instance.png)

### 2. CloudWatch CPU Utilization
![CPU Utilization](02-cpu-utilization.png)

### 3. CPU Stress Test
![CPU Stress Test](03-stress-test.png)

### 4. SNS Email Notification
![SNS Email Alert](04-sns-email-alert.png)

## 🎯 Learning Outcomes

- EC2 performance monitoring
- CloudWatch metrics and alarms
- SNS topic and email subscription configuration
- CPU stress testing
- Automated cloud monitoring and alerting

## 💡 Key Takeaway

This project demonstrates how AWS monitoring and notification services can help administrators identify high resource utilization and receive alerts before performance issues become critical.

## 👩‍💻 Author

Harshitha

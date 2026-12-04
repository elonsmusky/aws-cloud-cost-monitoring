# AWS Cloud Cost Monitoring System

## Project Overview
Designed and implemented an AWS cloud cost monitoring system to help small businesses track cloud spending, monitor billing metrics, and identify potential budget overruns.

## AWS Services Used
- AWS Budgets
- AWS Cost Explorer
- Amazon CloudWatch
- Amazon SNS

## Project Objectives
- Monitor AWS cloud spending
- Configure monthly budget thresholds
- Configure billing alarms
- Enable email notifications
- Visualize cloud costs through a centralized dashboard

## Architecture
![Architecture Diagram](architecture-diagram.png)

## Budget Configuration
- Monthly budget: $10
- Early warning threshold: $5 (50%)
- Critical warning threshold: $8 (80%)
- Budget threshold: $10 (100%)

## Implementation Screenshots

### AWS Cost Explorer
![Cost Explorer](screenshots/aws-cost-explorer.png)

### AWS Budget Configuration
![Budget Configuration](screenshots/aws-budget-configuration.png)

### AWS Budget Alerts
![Budget Alerts](screenshots/aws-budget-alerts.png)

### CloudWatch Billing Alarm
![Billing Alarm](screenshots/cloudwatch-billing-alarm.png)

### CloudWatch Dashboard
![Dashboard](screenshots/cloudwatch-dashboard.png)

### SNS Email Notification Test
![SNS Notification](screenshots/sns-email-notification.png)

## Cost Analysis
November 2026 service costs totaled $7.86. AWS WAF accounted for $6.89, approximately 87.7% of the reported costs, making it the primary candidate for cost optimization.

## Project Results
- Configured a $10 monthly budget
- Established three budget alert thresholds
- Configured a CloudWatch billing alarm
- Built a centralized monitoring dashboard
- Successfully tested SNS email delivery
- Identified the largest contributor to AWS service costs

## Skills Demonstrated
- Cloud Cost Optimization
- AWS Billing and Cost Management
- Cloud Monitoring
- Budget Management
- Alert Configuration
- FinOps
- AWS Architecture

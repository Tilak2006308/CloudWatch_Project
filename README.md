# ☁️ Amazon CloudWatch CPU Monitoring & SNS Email Alerting

## 📌 Project Overview

This project demonstrates how to monitor CPU utilization of an Amazon EC2 instance using **Amazon CloudWatch** and automatically receive email notifications through **Amazon SNS (Simple Notification Service)** when CPU usage exceeds a predefined threshold.

An Amazon Linux 2023 EC2 instance is launched, and a CloudWatch alarm is configured to monitor CPU utilization. Using the `stress-ng` utility, high CPU usage is simulated to trigger the alarm and test the automated email notification system.

This hands-on AWS project provides practical experience with cloud monitoring, alerting, resource management, and AWS services.

## 🎯 Objectives

- Launch and configure an Amazon EC2 instance.
- Create an SNS topic for email notifications.
- Configure an email subscription to SNS.
- Create a CloudWatch alarm to monitor CPU utilization.
- Simulate high CPU usage using `stress-ng`.
- Verify automated email alerts.
- Understand AWS monitoring and alerting mechanisms.
- Clean up AWS resources to avoid unnecessary charges.

## 🛠️ AWS Services & Technologies Used

| Service / Technology | Purpose |
|---|---|
| Amazon EC2 | Hosts the Linux server |
| Amazon CloudWatch | Monitors CPU utilization |
| Amazon SNS | Sends email notifications |
| Amazon Linux 2023 | Operating system |
| stress-ng | Generates CPU load |
| AWS Management Console | Configures AWS resources |
| SSH / EC2 Instance Connect | Connects to EC2 |

## 🏗️ Architecture Diagram

The project follows this workflow:

```text
       User
        |
        v
   AWS Management Console
        |
        v
   Amazon EC2 Instance
   (Amazon Linux 2023)
        |
        v
   CPU Utilization Monitoring
        |
        v
    Amazon CloudWatch
        |
        v
    CloudWatch Alarm
    (CPU >= 70%)
        |
        v
   Amazon SNS Topic
   (CloudWatch-CPU-Alerts)
        |
        v
    Email Notification
        |
        v
    User's Email Inbox
```

## ⚙️ Project Implementation

### Step 1: Launch an EC2 Instance

1. Open the AWS Management Console.
2. Navigate to **EC2 → Instances → Launch Instances**.
3. Configure the following settings:

| Configuration | Value |
|---|---|
| Instance Name | CloudWatch-Lab-Server |
| AMI | Amazon Linux 2023 |
| Instance Type | t3.micro |
| Key Pair | Existing or newly created |
| Security Group | Allow SSH traffic |

4. Launch the instance.
5. Wait until the instance state becomes **Running** and status checks pass.

### Step 2: Create an SNS Topic

1. Open Amazon SNS from the AWS Management Console.
2. Navigate to **Topics → Create Topic**.
3. Select the topic type as `Standard`.
4. Enter the topic name:

   `CloudWatch-CPU-Alerts`

5. Create the topic.
6. Select **Create Subscription**.
7. Configure:

   - Protocol: Email
   - Endpoint: Your email address

8. Open your inbox and confirm the AWS SNS subscription.
9. Verify that the subscription status is `Confirmed`.

### Step 3: Configure CloudWatch CPU Alarm

1. Open Amazon CloudWatch.
2. Navigate to **Alarms → All Alarms → Create Alarm**.
3. Select the EC2 metric:

   `EC2 → Per-Instance Metrics → CPUUtilization`

4. Select your EC2 instance.

Configure the alarm:

| Parameter | Configuration |
|---|---|
| Metric | CPUUtilization |
| Statistic | Average |
| Period | 1 Minute |
| Threshold Type | Static |
| Condition | Greater than or equal to |
| Threshold | 70% |
| Alarm Name | High-CPU-Alarm-Lab |

5. Under Configure Actions, select the existing SNS topic:

   `CloudWatch-CPU-Alerts`

6. Set the alarm state trigger to `In alarm`.
7. Create the alarm.
8. Wait until the alarm reaches the `OK` state.

### Step 4: Generate CPU Load Using stress-ng

Connect to the EC2 instance using SSH or EC2 Instance Connect.

Install the stress-ng utility:

```bash
sudo dnf install -y stress-ng
```

Check the current CPU utilization:

```bash
top
```

Generate CPU load across all available CPU cores for 180 seconds:

```bash
stress-ng --cpu $(nproc) --timeout 180s &
```

Monitor CPU utilization:

```bash
top
```

The CPU utilization should increase significantly, potentially approaching 100%.

### Step 5: Verify CloudWatch Alarm and Email Notification

1. Open CloudWatch.
2. Navigate to **Alarms → All Alarms**.
3. Refresh the alarm dashboard.
4. Observe the `High-CPU-Alarm-Lab` status.

**Expected Results:**

- CPU utilization exceeds the configured 70% threshold.
- CloudWatch alarm changes to `In alarm`.
- Amazon SNS sends an email notification.
- The email subject starts with `ALARM: "High-CPU-Alarm-Lab"`.
- After the 180-second CPU stress test finishes, CPU utilization decreases.
- The CloudWatch alarm eventually returns to `OK`.

## 📊 Expected Project Results

| Test | Expected Result |
|---|---|
| EC2 Instance Launch | Running |
| SNS Subscription | Confirmed |
| CloudWatch Alarm | OK |
| CPU Stress Test | High CPU utilization |
| Alarm Trigger | In alarm |
| Email Notification | Successfully received |
| CPU Stress Test Completion | CPU returns to baseline |
| Alarm Recovery | OK |

## 🧹 Step 6: AWS Resource Cleanup

To avoid unnecessary AWS charges, delete the resources created during this project.

1. **EC2:** Terminate `CloudWatch-Lab-Server`.
2. **CloudWatch:** Delete `High-CPU-Alarm-Lab`.
3. **SNS:** Delete `CloudWatch-CPU-Alerts`.

Verify that all lab resources have been removed.

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Launching and managing Amazon EC2 instances.
- Monitoring AWS infrastructure using CloudWatch.
- Creating metric-based CloudWatch alarms.
- Configuring SNS email subscriptions.
- Automating alert notifications.
- Simulating CPU load in Linux environments.
- Understanding cloud monitoring and alerting workflows.
- Managing and cleaning up AWS resources.

## 🚀 Future Enhancements

- Monitor additional EC2 metrics such as memory and disk utilization.
- Create alerts for multiple EC2 instances.
- Integrate AWS Lambda for automated responses.
- Build a centralized monitoring dashboard.
- Configure additional notification channels.

## 👨‍💻 Author

**DHULI TILAK**

B.Tech Student | Cloud Computing | AWS | Linux | DevOps

---

⭐ If you find this project useful, consider giving this repository a star!

**Technologies:** AWS | Amazon EC2 | Amazon CloudWatch | Amazon SNS | Amazon Linux 2023 | Linux | stress-ng

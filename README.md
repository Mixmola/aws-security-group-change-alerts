# AWS Security Group Change Alerts

## Project Overview

I built an automated alerting system that sends an email notification whenever someone adds an inbound rule to an AWS security group.

This project is the detection part of my earlier VPC Security Group Audit, where I identified and corrected overly permissive security group rules. Here, I focused on monitoring security group changes so that new inbound rules do not go unnoticed.

## How It Works

The alert follows this event-driven workflow:

```text
Security group change
(AuthorizeSecurityGroupIngress)
        |
        v
CloudTrail management event
        |
        v
Amazon EventBridge rule
(Default event bus)
        |
        v
Amazon SNS topic
        |
        v
Email notification
```

## Environment

- Personal AWS account using the new AWS experience.
- Single AWS region.
- Test security group: `alert-test`.
- Default VPC.
- No EC2 instances were launched.

## AWS Services and Tools Used

- Amazon VPC – Security groups
- AWS CloudTrail – API activity recording
- Amazon EventBridge – Event detection and routing
- Amazon SNS – Email notifications
- JSON – Event pattern configuration

## What I Built

### 1. Baseline Check

Before creating the alert, I checked the SNS Topics and EventBridge Rules lists. Both were empty, confirming that there were no existing resources for this alerting setup.

![No existing alerts](screenshots/01-no-existing-alerts.png)

![No existing alerts](screenshots/01-no-existing-alerts-2.png)

### 2. SNS Topic and Email Subscription

I created a Standard SNS topic named `sg-change-alerts` and subscribed my email address.

I confirmed the subscription through the confirmation email. I left topic encryption disabled to avoid introducing customer-managed KMS key costs into this lab.

**SNS Topic**

![SNS topic](screenshots/02-sns-topic.png)

**Email Subscription Confirmed**

![Subscription confirmed](screenshots/03-subscription-confirmed.png)

![Subscription confirmed](screenshots/03-subscription-confirmed-2.png)

### 3. EventBridge Rule Configuration

I created an EventBridge rule on the default event bus to detect EC2 API calls recorded through CloudTrail.

The rule specifically matches the `AuthorizeSecurityGroupIngress` API operation, which is used when an inbound security group rule is added.

The event pattern:

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventSource": ["ec2.amazonaws.com"],
    "eventName": ["AuthorizeSecurityGroupIngress"]
  }
}
```

I saved the event pattern in [`event-pattern.json`](event-pattern.json).

**Event Pattern**

![Event pattern](screenshots/04-event-pattern.png)

**SNS Topic Configured as the Rule Target**

![Rule target](screenshots/05-rule-target.png)

I used the recommended execution role to allow EventBridge to publish notifications to the SNS topic.

### 4. CloudTrail Trail Configuration

My first test did not produce an email notification. After reviewing the setup requirements, I discovered that I had not created a CloudTrail trail.

I created a trail named `sg-alert-trail` and configured it to record management events, selecting write events only.

For this project, I did not enable data events, CloudTrail Insights, or a customer-managed KMS key.

![CloudTrail trail](screenshots/06-cloudtrail-trail.png)

![CloudTrail trail](screenshots/06-cloudtrail-trail-2.png)

### 5. Testing the Alert

After configuring CloudTrail, I created a temporary security group named `alert-test` and added an inbound rule.

The test successfully triggered the alert, and I received an email notification through the SNS subscription.

**Inbound Rule Added**

![Test rule added](screenshots/07-test-rule-added.png)

**Email Alert Received**

![Alert email](screenshots/08-alert-email.png)

**Result:** The alert successfully detected the inbound security group rule addition and delivered an email notification. The notification contained the raw event JSON rather than a simplified human-readable message.

## Troubleshooting and Lessons Learned

- **No email on the first attempt:** The initial test did not trigger an email because I had not created a CloudTrail trail. After creating the trail and repeating the test, the notification was received.
- **EventBridge sample event testing:** The console's sample event did not contain the `AuthorizeSecurityGroupIngress` event name. Therefore, it did not match my configured event pattern. This did not mean the pattern itself was incorrect.
- **Advanced event pattern builder:** The console initially opened the visual builder. I switched to the Advanced builder to enter the JSON event pattern directly.
- **EventBridge permissions:** I used the recommended execution role to allow EventBridge to publish messages to the SNS topic.
- **Raw JSON notification:** The email contained the event data in raw JSON format. Although useful for investigation, it could be improved with an EventBridge input transformer.

## Limitations

This project demonstrates basic security group change detection, but it has some limitations:

- It only detects `AuthorizeSecurityGroupIngress` events.
- It does not currently monitor outbound rule changes or rule revocations.
- Email notifications contain raw JSON, which is less convenient to read.
- The alert detects a rule addition but does not evaluate whether the rule introduces a security risk.
- It does not automatically remove or correct risky rules.

## What I Learned

This project helped me understand how AWS services can work together to detect and report security-related activity. CloudTrail records the API activity, EventBridge checks for events that match a defined pattern, and SNS delivers the notification by email. I also learned why CloudTrail configuration matters when building event-driven monitoring. In a real environment, I would expand the monitoring to include outbound rule changes, rule removals, and potentially dangerous inbound access such as unrestricted SSH or database ports.

## What I Would Improve

There are several ways I could extend this project:

1. **Expand event coverage:** Monitor `ModifySecurityGroupRules`, `AuthorizeSecurityGroupEgress`, and `RevokeSecurityGroupIngress`.
2. **Detect risky rules:** Identify potentially dangerous rules, such as unrestricted access (`0.0.0.0/0`) to SSH, RDP, or database ports.
3. **Improve email notifications:** Use an EventBridge input transformer to make alerts easier to understand.
4. **Add automated response:** Introduce AWS Lambda for controlled remediation, beginning with a dry-run approach.
5. **Infrastructure as Code:** Rebuild the configuration using Terraform so the monitoring setup can be reproduced consistently.
6. **Extend monitoring:** Build similar alerts for important IAM security changes.

## Cleanup

After completing the test, I removed the resources created for this project:

- CloudTrail trail and its associated S3 log bucket.
- EventBridge rule and its execution role.
- SNS topic and email subscription.
- Temporary `alert-test` security group.

This kept the AWS environment clean after the lab.

## Security and Privacy

Screenshots were reviewed to avoid exposing account names, account IDs, email addresses, IP addresses, and resource ARNs.

## my earlier VPC Security Group Audit link 

[View Project](https://github.com/Mixmola/aws-vpc-security-group-audit)

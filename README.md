# AWS Auto Healing + Monitoring Lab

Lab Overview

This lab demonstrates how to build a self-healing, highly available multi-tier web application on AWS using Auto Scaling Groups, Application Load Balancers, and CloudWatch monitoring—all within AWS Free Tier limits.

Architecture

```
Internet
    |
    v
[Application Load Balancer]
    |
    v
[Auto Scaling Group]
    |
    +-- [EC2 Instance 1] (t2.micro)
    +-- [EC2 Instance 2] (t2.micro) - optional
    |
    v
[CloudWatch Alarms] + [EventBridge Rules]
```

Key Components:
- **VPC**: Custom VPC with public and private subnets across multiple AZs
- **ALB**: Application Load Balancer for traffic distribution
- **ASG**: Auto Scaling Group (Min: 1, Max: 2)
- **EC2**: t2.micro instances running Apache web server
- **CloudWatch**: CPU monitoring and custom alarms
- **EventBridge**: Instance state change notifications
- **SNS**: Email notifications for alerts

Cost Estimate

**Free Tier Eligible:**
- EC2: 750 hours/month (t2.micro)
- ALB: 750 hours/month + 15 GB data processing
- CloudWatch: 10 alarms free
- EventBridge: 5M events/month free

**Expected Monthly Cost:** $0.00 - $2.00
Prerequisites

- Active AWS Account with Free Tier eligibility
- AWS Console access
- Basic understanding of VPC, EC2, and Load Balancers
- SSH client (PuTTY for Windows)
- Region: us-east-1 (recommended)

Quick Start

Step 1: Create VPC (Optional - Use Default VPC)

```bash
# If using default VPC, skip to Step 2
# Otherwise, create a custom VPC with:
- VPC CIDR: 10.0.0.0/16
- Public Subnets: 10.0.1.0/24, 10.0.2.0/24
- Private Subnets: 10.0.11.0/24, 10.0.12.0/24
- Internet Gateway attached
```

Step 2: Create Security Groups

**ALB Security Group (sg-alb-autoheal):**
```
Inbound:
- HTTP (80) from 0.0.0.0/0
- HTTPS (443) from 0.0.0.0/0 [optional]
```

**EC2 Security Group (sg-ec2-autoheal):**
```
Inbound:
- HTTP (80) from sg-alb-autoheal
- SSH (22) from My IP
```

Step 3: Create Launch Template

**User Data Script:**
```bash
#!/bin/bash
sudo yum update -y
sudo yum install -y httpd stress
sudo systemctl start httpd
sudo systemctl enable httpd

echo "<html><head><title>Auto-Healing Web Server</title>" > /var/www/html/index.html
echo "<style>body{font-family: Arial; text-align: center; padding: 50px;" >> /var/www/html/index.html
echo "background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white;}</style>" >> /var/www/html/index.html
echo "</head><body>" >> /var/www/html/index.html
echo "<h1  Auto-Healing EC2 Instance</h1>" >> /var/www/html/index.html
echo "<h2>Hostname: $(hostname)</h2>" >> /var/www/html/index.html
echo "<h3>Instance ID: $(curl -s http://169.254.169.254/latest/meta-data/instance-id)</h3>" >> /var/www/html/index.html
echo "<h3>AZ: $(curl -s http://169.254.169.254/latest/meta-data/placement/availability-zone)</h3>" >> /var/www/html/index.html
echo "<p>Managed by Auto Scaling Group</p>" >> /var/www/html/index.html
echo "</body></html>" >> /var/www/html/index.html
```

Step 4: Create Target Group

```
Name: tg-autoheal-web
Protocol: HTTP
Port: 80
Health Check Path: /
Healthy Threshold: 2
Unhealthy Threshold: 2
```

Step 5: Create Application Load Balancer

```
Name: alb-autoheal
Scheme: Internet-facing
Listener: HTTP:80 → tg-autoheal-web
Subnets: 2+ public subnets
Security Group: sg-alb-autoheal
```

Step 6: Create Auto Scaling Group

```
Name: asg-autoheal-web
Launch Template: lt-autoheal-web
Min: 1, Max: 2, Desired: 1
Subnets: Private subnets (or public if using default VPC)
Load Balancer: tg-autoheal-web
Health Checks: EC2 + ELB
Grace Period: 300 seconds
```

Step 7: Configure CloudWatch Alarms

**High CPU Alarm:**
```
Name: High-CPU-AutoHeal
Metric: CPUUtilization
Threshold: > 70%
Datapoints: 2 out of 2 (10 minutes)
Action: SNS notification
```

Step 8: Configure EventBridge Rule

```
Name: EC2-Instance-State-Change-AutoHeal
Event Pattern:
  - Service: EC2
  - Event Type: Instance State-change Notification
  - States: terminated, stopped, stopping, shutting down
Target: SNS Topic (autoheal-cpu-alerts)
```

Testing Auto-Healing

Test 1: CPU Stress Test

```bash
# SSH into EC2 instance
ssh -i autoheal-keypair.pem ec2-user@<public-ip>

# Generate CPU load
sudo stress --cpu 1 --timeout 300

# Watch CloudWatch alarm trigger
# Verify ASG behavior in console
```

Test 2: Manual Instance Termination

```bash
# In AWS Console:
EC2 > Instances > Select instance > Instance State > Terminate

 Verify:
- EventBridge triggers
- SNS notification received
- ASG launches replacement
- New instance registers with ALB
- ALB URL shows new instance
```

 Test 3: Health Check Failure

```bash
# SSH into instance
sudo systemctl stop httpd

Watch:
- Target Group marks unhealthy
- ASG terminates and replaces the instance
```

Monitoring Dashboard

Key Metrics to Track:

**EC2 Metrics:**
- CPUUtilization
- StatusCheckFailed
- NetworkIn/NetworkOut

**ALB Metrics:**
- RequestCount
- TargetResponseTime
- HealthyHostCount
- UnHealthyHostCount
- HTTPCode_Target_2XX_Count

**ASG Metrics:**
- GroupDesiredCapacity
- GroupInServiceInstances

Troubleshooting

Issue: Instance Unhealthy in Target Group

**Solution:**
1. Check security groups (HTTP 80 allowed from ALB SG)
2. Verify httpd is running: `sudo systemctl status httpd`
3. Check user data logs: `sudo cat /var/log/cloud-init-output.log.`
4. Test locally: `curl http://localhost`

Issue: ALB Returns 503

**Solution:**
1. Verify instances are running in ASG
2. Check the target group has healthy targets
3. Wait for health check grace period (5 min)

Issue: ASG Not Launching Replacement

**Solution:**
1. Check ASG min/max/desired capacity
2. Review the ASG Activity tab for errors
3. Verify EC2 service limits are not exceeded
4. Check IAM permissions for ASG

Cleanup Instructions

**IMPORTANT:** Delete resources in this order to avoid charges:

1. Delete Auto Scaling Group
2. Delete Application Load Balancer
3. Delete Target Group  
4. Delete Launch Template
5. Delete CloudWatch Alarms
6. Delete EventBridge Rules
7. Delete SNS Topics
8. Delete Security Groups
9. Delete VPC Resources (if custom VPC created)
10. Verify termination in Billing Dashboard

Learning Outcomes

After completing this lab, you will understand:

-  Multi-AZ VPC architecture
-  Auto Scaling Group configuration
-  Application Load Balancer setup
-  CloudWatch monitoring and alarms
-  EventBridge event-driven automation
-  Self-healing infrastructure patterns
-  High availability best practices
-  AWS Free Tier cost optimization

 Next Steps

Enhancements:
1. Add RDS database tier
2. Implement HTTPS with AWS Certificate Manager
3. Add CloudFront CDN
4. Implement CI/CD with CodePipeline
5. Add a bastion host for secure access
6. Convert to Infrastructure as Code (CloudFormation/Terraform)
7. Implement multi-region deployment
8. Containerize with ECS/EKS

Resources

- [AWS Auto Scaling Documentation](https://docs.aws.amazon.com/autoscaling/ec2/)
- [Application Load Balancer Guide](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/)
- [CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/)
- [AWS Free Tier Details](https://aws.amazon.com/free/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

Lab Information

- Difficulty: Intermediate
- Estimated Time: 2-3 hours
- Cost:$0-$2 (within Free Tier)
- Version: 1.0
- **Last Updated:** January 2026

 Certification Alignment

- AWS Solutions Architect - Associate
- AWS SysOps Administrator - Associate  
- AWS DevOps Engineer - Professional

---

Happy Learning! 

For questions or issues, refer to the detailed PDF documentation.



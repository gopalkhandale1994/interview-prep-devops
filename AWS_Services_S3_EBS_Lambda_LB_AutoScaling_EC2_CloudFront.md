# AWS Services: S3, EBS, Lambda, LB, Auto Scaling, EC2 Types, CloudFront

---

## 1️⃣ AWS S3 (Simple Storage Service)

### Q: What is S3?

**A:** S3 = Object storage service (not file system)
```
S3 Characteristics:
├── Stores objects (files) up to 5TB each
├── Unlimited storage capacity
├── Highly available (99.99% uptime)
├── Highly durable (99.999999999% - 11 nines)
├── Accessible via HTTP/HTTPS
├── No servers to manage (serverless)
└── Pay per GB stored
```

**Not suitable for:**
- ❌ Frequently changing data (use EBS/EFS instead)
- ❌ Real-time queries (use databases instead)
- ❌ File system operations (use EFS instead)

---

### Q: What are S3 storage classes?

**A:**
```
1. Standard (Default)
   - Frequently accessed data
   - Cost: High (retrieval cheap)
   - Availability: 99.99%
   - Use: Active website content, API responses

2. Intelligent-Tiering
   - Data access patterns unknown
   - Auto-moves between tiers (Standard → Infrequent)
   - Cost: Medium (auto-optimization)
   - Use: Unpredictable access patterns

3. Standard-IA (Infrequent Access)
   - Infrequently accessed but immediate retrieval
   - Cost: Low storage, high retrieval
   - Min storage duration: 30 days
   - Use: Backups, disaster recovery

4. Glacier (Archive)
   - Long-term archive (retention: 7+ years)
   - Retrieval time: Minutes to hours
   - Cost: Very low storage, expensive retrieval
   - Use: Compliance archives, historical data

5. Deep Archive
   - Cheapest option
   - Retrieval time: 12+ hours
   - Cost: Lowest storage (expensive retrieval)
   - Use: Rare access (compliance, legal holds)
```

**Lifecycle Rule Example:**
```json
{
  "Rules": [
    {
      "Id": "Archive old files",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        },
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        },
        {
          "Days": 365,
          "StorageClass": "DEEP_ARCHIVE"
        }
      ],
      "Expiration": {
        "Days": 2555  // Delete after 7 years
      }
    }
  ]
}
```

---

### Q: How do you secure S3 buckets?

**A:**
```terraform
resource "aws_s3_bucket" "secure_bucket" {
  bucket = "my-secure-app-bucket"
}

# 1. Block public access
resource "aws_s3_bucket_public_access_block" "bucket" {
  bucket = aws_s3_bucket.secure_bucket.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

# 2. Enable versioning (backup/rollback)
resource "aws_s3_bucket_versioning" "bucket" {
  bucket = aws_s3_bucket.secure_bucket.id

  versioning_configuration {
    status = "Enabled"
  }
}

# 3. Enable encryption
resource "aws_s3_bucket_server_side_encryption_configuration" "bucket" {
  bucket = aws_s3_bucket.secure_bucket.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.s3.arn
    }
    bucket_key_enabled = true
  }
}

# 4. Enable logging
resource "aws_s3_bucket_logging" "bucket" {
  bucket = aws_s3_bucket.secure_bucket.id

  target_bucket = aws_s3_bucket.logs.id
  target_prefix = "logs/"
}

# 5. Restrict bucket access (IAM policy)
resource "aws_s3_bucket_policy" "bucket_policy" {
  bucket = aws_s3_bucket.secure_bucket.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Principal = {
          AWS = aws_iam_role.app_server.arn
        }
        Action = [
          "s3:GetObject",
          "s3:PutObject"
        ]
        Resource = "${aws_s3_bucket.secure_bucket.arn}/*"
      },
      # Deny unencrypted uploads
      {
        Effect   = "Deny"
        Principal = "*"
        Action   = "s3:PutObject"
        Resource = "${aws_s3_bucket.secure_bucket.arn}/*"
        Condition = {
          StringNotEquals = {
            "s3:x-amz-server-side-encryption" = "aws:kms"
          }
        }
      }
    ]
  })
}

# 6. Enable MFA Delete (extra protection)
# Requires: bucket owner + MFA code to delete objects
```

---

### Q: S3 vs EBS vs EFS - When to use?

**A:**
```
┌─────────────────────────────────────────────────────────────┐
│                        S3 vs EBS vs EFS                     │
├─────────────────────────────────────────────────────────────┤
│ FEATURE          │ S3        │ EBS       │ EFS              │
├─────────────────│───────────│───────────│──────────────────┤
│ Type            │ Object    │ Block     │ File System      │
│ Access          │ HTTP/API  │ EC2 only  │ Multiple EC2     │
│ Durability      │ 99.999%   │ 99.99%    │ 99.99%           │
│ Speed           │ Slower    │ Fast      │ Medium           │
│ Cost (per GB)   │ $0.023    │ $0.10     │ $0.30            │
│ Use Case        │ Backups   │ Database  │ Shared files     │
│                 │ Archives  │ OS        │ NFS mount        │
│ Scalability     │ Unlimited │ Limited   │ Scales auto      │
│ Sharing         │ Public    │ Single    │ Multiple EC2s    │
├─────────────────┼───────────┼───────────┼──────────────────┤
│ WHEN TO USE:                                               │
│                                                              │
│ S3:  • Website static content                              │
│      • Backups, archives                                   │
│      • Data lakes, log files                               │
│      • Cost-effective storage                              │
│                                                              │
│ EBS: • Database volumes                                    │
│      • Operating system volumes                            │
│      • High IOPS requirements                              │
│      • Single EC2 attachment                               │
│                                                              │
│ EFS: • Shared storage (multiple EC2s)                      │
│      • NFS mount needed                                    │
│      • Auto-scaling applications                           │
│      • Content management systems                          │
└────────────────────────────────────────────────────────────┘
```

---

## 2️⃣ AWS EBS (Elastic Block Store)

### Q: EBS vs EC2 - What's the difference?

**A:**
```
EC2 = Virtual machine (compute)
EBS = Storage volume attached to EC2

Think: EC2 = car, EBS = fuel tank
       EC2 is useless without EBS to store OS/data
```

---

### Q: What are EBS volume types?

**A:**
```
1. gp3 (General Purpose - RECOMMENDED)
   IOPS: 3,000 - 16,000
   Throughput: 125 - 1,000 MB/s
   Cost: Low
   Use: Web servers, small databases, dev/test
   
   Example: 100GB GP3 = $5/month

2. gp2 (Legacy general purpose)
   IOPS: 100 - 16,000 (burst-able)
   Throughput: 125 MB/s (soft limit)
   Cost: Similar to gp3
   Use: Older instances, legacy apps
   
   Difference: gp3 better value, consistent performance

3. io1/io2 (Provisioned IOPS)
   IOPS: 64 - 64,000
   Throughput: 500 - 4,000 MB/s
   Cost: Expensive ($0.125/IOPS + $1.25/volume)
   Use: Databases (MySQL, PostgreSQL)
        NoSQL (MongoDB, DynamoDB)
        High-transaction applications
   
   Example: io2 with 10,000 IOPS = $1,250/month

4. st1 (Throughput optimized)
   IOPS: 500 (soft limit)
   Throughput: 500 MB/s
   Cost: Medium
   Use: Big data analytics, Hadoop
        ETL workloads
        Sequential access patterns

5. sc1 (Cold storage)
   IOPS: 250
   Throughput: 250 MB/s
   Cost: Low
   Use: Infrequently accessed data
        Sequential workloads
        Backup storage
```

**Choose based on:**
```
Need fast random access? → io1/io2 (IOPS matters)
Need sequential reads?   → st1 (throughput matters)
General purpose?         → gp3 (best value)
Archival?               → sc1 (cheapest)
```

---

### Q: How do you increase EBS volume size without downtime?

**A:**
```bash
# Step 1: Increase volume size (no downtime)
aws ec2 modify-volume \
  --volume-id vol-1234567890abcdef0 \
  --size 200  # Increase from 100GB to 200GB

# Step 2: Monitor modification
aws ec2 describe-volumes-modifications \
  --volume-ids vol-1234567890abcdef0

# Step 3: SSH into EC2 and extend filesystem
sudo lsblk  # Check current size

sudo growpart /dev/xvda 1  # For Linux
sudo resize2fs /dev/xvda1   # Extend filesystem

# Step 4: Verify new size
df -h  # Should show 200GB now
```

**Why two steps?**
```
Step 1: Increases EBS volume (online, no reboot needed)
Step 2: Extends Linux filesystem to use new space
```

---

## 3️⃣ AWS Lambda (Serverless Compute)

### Q: What is Lambda?

**A:**
```
Lambda = Pay-per-invocation compute (no servers)
├── 128MB - 10GB memory
├── 15 minute max execution
├── Scales automatically
├── $0.0000002 per request + compute duration
└── Best for: Event-driven, short-lived tasks
```

---

### Q: Lambda vs EC2 - When to use Lambda?

**A:**
```
LAMBDA:
✓ Short tasks (< 15 minutes)
✓ Event-driven (S3 upload, API call)
✓ Unpredictable traffic
✓ Pay only for execution (cheap)
✗ Not suitable for long-running apps

Example: 
  Upload file to S3 → Lambda triggers
  Lambda resizes image → Done in 2 sec
  Cost: $0.0002 per execution

EC2:
✓ Long-running apps (> 15 min)
✓ Always-on services
✓ Predictable traffic
✓ Need OS/software control
✗ More expensive (hourly billing)

Example:
  Web server runs 24/7
  Always processing requests
  Cost: $0.02-$1.00/hour
```

---

### Q: Write a Lambda function for image resizing (S3 trigger)

**A:**
```python
import json
import boto3
import os
from PIL import Image
from io import BytesIO

s3_client = boto3.client('s3')

def lambda_handler(event, context):
    """
    Triggered when image uploaded to S3
    Resizes image to 200x200px
    """
    
    try:
        # Extract S3 bucket and key from event
        bucket = event['Records'][0]['s3']['bucket']['name']
        key = event['Records'][0]['s3']['object']['key']
        
        print(f"Processing image: {bucket}/{key}")
        
        # Download image from S3
        response = s3_client.get_object(Bucket=bucket, Key=key)
        image_data = response['Body'].read()
        
        # Resize image
        image = Image.open(BytesIO(image_data))
        image.thumbnail((200, 200))
        
        # Save to BytesIO
        output = BytesIO()
        image.save(output, format='JPEG')
        output.seek(0)
        
        # Upload resized image to S3
        resized_key = f"resized/{key}"
        s3_client.put_object(
            Bucket=bucket,
            Key=resized_key,
            Body=output.getvalue(),
            ContentType='image/jpeg'
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps({
                'message': 'Image resized successfully',
                'resized_key': resized_key
            })
        }
        
    except Exception as e:
        print(f"Error: {str(e)}")
        return {
            'statusCode': 500,
            'body': json.dumps({'error': str(e)})
        }
```

**Terraform to deploy:**
```terraform
resource "aws_lambda_function" "image_resizer" {
  filename      = "lambda_function.zip"
  function_name = "image-resizer"
  role          = aws_iam_role.lambda_role.arn
  handler       = "index.lambda_handler"
  runtime       = "python3.11"
  timeout       = 60
  memory_size   = 512  # 512MB RAM

  environment {
    variables = {
      BUCKET_NAME = aws_s3_bucket.images.id
    }
  }
}

# S3 trigger
resource "aws_s3_bucket_notification" "image_upload" {
  bucket = aws_s3_bucket.images.id

  lambda_function {
    lambda_function_arn = aws_lambda_function.image_resizer.arn
    events              = ["s3:ObjectCreated:*"]
  }
}

# Lambda IAM permissions
resource "aws_iam_role" "lambda_role" {
  name = "image-resizer-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        Service = "lambda.amazonaws.com"
      }
      Action = "sts:AssumeRole"
    }]
  })
}

# Allow Lambda to read/write S3
resource "aws_iam_role_policy" "lambda_s3" {
  name   = "lambda-s3-policy"
  role   = aws_iam_role.lambda_role.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = [
        "s3:GetObject",
        "s3:PutObject"
      ]
      Resource = "${aws_s3_bucket.images.arn}/*"
    }]
  })
}
```

---

## 4️⃣ AWS Load Balancers

### Q: What are the 3 types of AWS load balancers?

**A:**
```
1. ALB (Application Load Balancer) - MOST COMMON
   Layer: 7 (Application - HTTP/HTTPS)
   Routing: Path-based, host-based, header-based
   Best for: Web apps, microservices
   
   Example routing rules:
   /api/* → API servers
   /images/* → Image servers
   api.myapp.com → API servers
   www.myapp.com → Web servers

2. NLB (Network Load Balancer) - Ultra-high performance
   Layer: 4 (Transport - TCP/UDP)
   Performance: Millions of requests/sec, ultra-low latency
   Best for: Gaming, real-time, extreme scale
   Latency: < 1ms

3. CLB (Classic Load Balancer) - LEGACY
   Layer: 4 & 7 (both)
   Outdated: AWS recommends ALB/NLB instead
   Use: Only for legacy apps
```

---

### Q: ALB vs NLB - Which to use?

**A:**
```
CHOOSE ALB IF:
✓ Web application (REST API, web server)
✓ Need path-based routing (/api, /images)
✓ Need host-based routing (api.com, www.com)
✓ Need header-based routing (User-Agent, etc.)
✓ Normal traffic (< 100k requests/sec)
✓ Cost-conscious

CHOOSE NLB IF:
✓ Extreme performance needed (gaming, real-time)
✓ Millions of requests per second
✓ Ultra-low latency critical (< 1ms)
✓ UDP protocol needed
✓ Non-HTTP protocols (TCP, TLS)
```

---

### Q: ALB setup for microservices

**A:**
```terraform
# Create ALB
resource "aws_lb" "app" {
  name               = "app-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = var.public_subnets

  enable_deletion_protection = true
}

# HTTPS listener
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.app.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS-1-2-2017-01"
  certificate_arn   = aws_acm_certificate.main.arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.web.arn
  }
}

# HTTP → HTTPS redirect
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.app.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type = "redirect"

    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}

# Web server target group
resource "aws_lb_target_group" "web" {
  name     = "web-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = var.vpc_id

  health_check {
    healthy_threshold   = 2
    unhealthy_threshold = 2
    timeout             = 5
    interval            = 30
    path                = "/health"
    matcher             = "200"
  }
}

# API target group
resource "aws_lb_target_group" "api" {
  name     = "api-tg"
  port     = 8080
  protocol = "HTTP"
  vpc_id   = var.vpc_id
}

# Path-based routing: /api/* → API servers
resource "aws_lb_listener_rule" "api_routing" {
  listener_arn = aws_lb_listener.https.arn
  priority     = 1

  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.api.arn
  }

  condition {
    path_pattern {
      values = ["/api/*"]
    }
  }
}

# Host-based routing: api.myapp.com → API servers
resource "aws_lb_listener_rule" "api_host" {
  listener_arn = aws_lb_listener.https.arn
  priority     = 2

  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.api.arn
  }

  condition {
    host_header {
      values = ["api.myapp.com"]
    }
  }
}
```

---

## 5️⃣ AWS Auto Scaling

### Q: How does Auto Scaling work?

**A:**
```
Auto Scaling = Auto add/remove EC2 instances based on load

Timeline:
12:00 PM: 2 EC2 instances
         Traffic: low
         
12:30 PM: Traffic increases
         CPU: 75%
         Auto Scaling: Add 1 more → 3 instances
         
1:00 PM: Traffic spikes
         CPU: 85%
         Auto Scaling: Add 2 more → 5 instances
         
2:00 PM: Traffic back to normal
         CPU: 30%
         Auto Scaling: Remove 3 → 2 instances
         
Result: Always have right capacity + cost savings
```

---

### Q: Auto Scaling setup

**A:**
```terraform
# 1. Launch Template (what to launch)
resource "aws_launch_template" "app" {
  name_prefix   = "app-"
  image_id      = data.aws_ami.ubuntu.id
  instance_type = "t3.medium"

  user_data = base64encode(<<-EOF
    #!/bin/bash
    apt-get update
    apt-get install -y nginx
    systemctl start nginx
  EOF
  )

  tag_specifications {
    resource_type = "instance"
    tags = {
      Name = "app-server"
    }
  }
}

# 2. Auto Scaling Group
resource "aws_autoscaling_group" "app" {
  name                = "app-asg"
  vpc_zone_identifier = var.private_subnets
  target_group_arns   = [aws_lb_target_group.app.arn]

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }

  # Capacity
  min_size         = 2
  max_size         = 10
  desired_capacity = 3

  # Scaling policies
  health_check_type          = "ELB"
  health_check_grace_period  = 300

  tag {
    key                 = "Name"
    value               = "app-server"
    propagate_at_launch = true
  }
}

# 3. Scale UP policy (when CPU high)
resource "aws_autoscaling_policy" "scale_up" {
  name                   = "scale-up"
  scaling_adjustment      = 2
  adjustment_type         = "ChangeInCapacity"
  cooldown                = 300
  autoscaling_group_name  = aws_autoscaling_group.app.name
}

# Trigger: CPU > 70%
resource "aws_cloudwatch_metric_alarm" "cpu_high" {
  alarm_name          = "app-cpu-high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 70
  alarm_actions       = [aws_autoscaling_policy.scale_up.arn]

  dimensions = {
    AutoScalingGroupName = aws_autoscaling_group.app.name
  }
}

# 4. Scale DOWN policy (when CPU low)
resource "aws_autoscaling_policy" "scale_down" {
  name                   = "scale-down"
  scaling_adjustment      = -1
  adjustment_type         = "ChangeInCapacity"
  cooldown                = 300
  autoscaling_group_name  = aws_autoscaling_group.app.name
}

# Trigger: CPU < 30%
resource "aws_cloudwatch_metric_alarm" "cpu_low" {
  alarm_name          = "app-cpu-low"
  comparison_operator = "LessThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 30
  alarm_actions       = [aws_autoscaling_policy.scale_down.arn]

  dimensions = {
    AutoScalingGroupName = aws_autoscaling_group.app.name
  }
}
```

**How Auto Scaling works:**
```
1. CloudWatch monitors metrics (CPU, memory, requests)
2. If metric crosses threshold → trigger alarm
3. Alarm calls Auto Scaling policy
4. Policy: "Add/remove N instances"
5. Auto Scaling Group launches/terminates instances
6. New instances added to load balancer
7. Traffic automatically routed to new instances
```

---

## 6️⃣ EC2 Instance Types

### Q: What are EC2 instance types? When to use?

**A:**
```
EC2 Instance Families:

1. T-SERIES (General Purpose, Burstable) - MOST COMMON
   t3.micro, t3.small, t3.medium, t3.large
   
   ✓ Web servers
   ✓ Small databases
   ✓ Development/testing
   ✓ Low-moderate traffic
   ✓ Cost: Cheapest ($0.006-$0.05/hour)
   ✗ Not for: sustained high CPU
   
   How: CPU credits system
        Good CPU behavior = earn credits
        Bad CPU behavior = use credits
        No credits = throttled

2. M-SERIES (General Purpose, Balanced)
   m5.large, m5.xlarge, m5.2xlarge
   
   ✓ Production web apps
   ✓ Medium databases
   ✓ Balanced CPU/memory
   ✗ Overkill for small apps
   
   Cost: $0.096 - $0.77/hour

3. C-SERIES (Compute Optimized)
   c5.large, c5.xlarge, c5.2xlarge
   
   ✓ High CPU workloads
   ✓ Batch processing
   ✓ Machine learning
   ✓ Video encoding
   
   Cost: $0.085 - $0.67/hour

4. R-SERIES (Memory Optimized)
   r5.large, r5.xlarge, r5.2xlarge
   
   ✓ In-memory databases (Redis, Memcached)
   ✓ SAP, Oracle
   ✓ Large datasets in RAM
   
   Cost: $0.126 - $1.01/hour

5. I-SERIES (Storage Optimized)
   i3.large, i3.xlarge, i3.2xlarge
   
   ✓ NoSQL databases (MongoDB, DynamoDB)
   ✓ Data warehouses
   ✓ Search engines (Elasticsearch)
   
   Cost: $0.156 - $1.25/hour
```

---

### Q: t3.micro vs t3.small vs t3.medium - Choose?

**A:**
```
WORKLOAD              → CHOOSE
─────────────────────────────────────────
Blog (100 views/day) → t3.micro ($3/month)
Small web app         → t3.small ($7/month)
Startup MVP          → t3.medium ($12/month)
Production app       → t3.large ($20/month) or m5.large
High traffic         → m5.large+ or c5
Database             → r5 (memory optimized)
```

**Real example:**
```
My startup uses: 2x t3.small with Auto Scaling
Normal load: 1 t3.small
Peak hours: 2 t3.small
Cost: ~$12/month (normal) + auto scaling as needed
```

---

## 7️⃣ CloudFront (Content Delivery Network)

### Q: What is CloudFront?

**A:**
```
CloudFront = Global CDN (Content Delivery Network)
└── Cache content at edge locations worldwide
    ├── 600+ edge locations globally
    ├── 40+ regional caches
    └── Serve from nearest edge to user

Benefits:
✓ Faster content delivery (geographically closer)
✓ Lower latency (< 50ms for most users)
✓ Reduced origin load (cache hits)
✓ DDoS protection (AWS Shield included)
✓ HTTPS/SSL included
└── Cost: $0.085/GB for first 10TB/month
```

---

### Q: CloudFront setup

**A:**
```terraform
# 1. Create distribution
resource "aws_cloudfront_distribution" "app" {
  enabled             = true
  is_ipv6_enabled     = true
  default_root_object = "index.html"

  # Origin (where content comes from)
  origin {
    domain_name = aws_lb.app.dns_name
    origin_id   = "alb"

    custom_origin_config {
      http_port              = 80
      https_port             = 443
      origin_protocol_policy = "https-only"
      origin_ssl_protocols   = ["TLSv1.2"]
    }
  }

  # Cache behavior (what to cache and for how long)
  default_cache_behavior {
    allowed_methods  = ["GET", "HEAD"]
    cached_methods   = ["GET", "HEAD"]
    target_origin_id = "alb"

    forwarded_values {
      query_string = true

      cookies {
        forward = "all"
      }

      headers = [
        "Host",
        "User-Agent",
        "Accept-Encoding"
      ]
    }

    # Cache time: 1 hour
    min_ttl     = 0
    default_ttl = 3600
    max_ttl     = 86400

    viewer_protocol_policy = "redirect-to-https"
    compress               = true
  }

  # Cache images longer (static content)
  cache_behavior {
    path_pattern     = "/images/*"
    allowed_methods  = ["GET", "HEAD"]
    cached_methods   = ["GET", "HEAD"]
    target_origin_id = "alb"

    forwarded_values {
      query_string = false
      cookies {
        forward = "none"
      }
    }

    # Cache images for 24 hours
    min_ttl     = 0
    default_ttl = 86400
    max_ttl     = 31536000

    viewer_protocol_policy = "redirect-to-https"
    compress               = true
  }

  # API: Don't cache (real-time)
  cache_behavior {
    path_pattern     = "/api/*"
    allowed_methods  = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
    cached_methods   = ["GET", "HEAD"]
    target_origin_id = "alb"

    forwarded_values {
      query_string = true
      cookies {
        forward = "all"
      }
      headers = ["*"]
    }

    min_ttl             = 0
    default_ttl         = 0
    max_ttl             = 0
    viewer_protocol_policy = "https-only"
  }

  # Restrictions (geographic)
  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  # HTTPS/SSL
  viewer_certificate {
    cloudfront_default_certificate = true
    # Or use custom certificate:
    # acm_certificate_arn      = aws_acm_certificate.main.arn
    # ssl_support_method       = "sni-only"
    # minimum_protocol_version = "TLSv1.2_2021"
  }
}

# 2. Output CloudFront domain
output "cloudfront_domain_name" {
  value = aws_cloudfront_distribution.app.domain_name
  # Output: d123456abcd.cloudfront.net
}
```

---

### Q: CloudFront cache invalidation (when content updates)

**A:**
```bash
# When you update content on origin, 
# CloudFront still serves old cached version until TTL expires

# Option 1: Wait for cache to expire (hours/days)
# Option 2: Invalidate cache immediately

# Invalidate specific paths
aws cloudfront create-invalidation \
  --distribution-id E123ABC456 \
  --paths "/index.html" "/api/*"

# Invalidate everything
aws cloudfront create-invalidation \
  --distribution-id E123ABC456 \
  --paths "/*"

# In Terraform (auto-invalidate on deployment)
resource "aws_cloudfront_distribution" "app" {
  # ... config ...
}

resource "null_resource" "cloudfront_invalidation" {
  triggers = {
    distribution_id = aws_cloudfront_distribution.app.id
  }

  provisioner "local-exec" {
    command = "aws cloudfront create-invalidation --distribution-id ${aws_cloudfront_distribution.app.id} --paths '/*'"
  }
}
```

---

### Q: CloudFront vs S3 direct access

**A:**
```
SCENARIO 1: Direct S3 access (BAD)
┌──────────────┐
│ User (NYC)   │
└──────────────┘
       │
       │ HTTP request (traveling across world)
       ↓
    [AWS S3 bucket in us-east-1]
       
Latency: 200ms+ (bad UX)
Cost: You pay for origin egress ($0.02/GB)
Scalability: S3 can get overwhelmed

SCENARIO 2: CloudFront (GOOD)
┌──────────────┐
│ User (NYC)   │
└──────────────┘
       │
       │ HTTP request
       ↓
    [CloudFront Edge in NYC] ✓ FAST (< 50ms)
       │
       │ Cache hit? Serve immediately
       │ Cache miss? Fetch from S3
       ↓
    [AWS S3 bucket]

Latency: < 50ms (great UX)
Cost: Cheaper (CloudFront cheaper than S3 egress)
Scalability: CloudFront handles spikes
```

---

## 8️⃣ QUICK REFERENCE: AWS SERVICES

### Cost Comparison

```
Service          Monthly Cost Example    Use Case
─────────────────────────────────────────────────────
t3.small EC2      $7                     Small web app
m5.large EC2      $45                    Production app
t3.medium + ALB   $25                    Startup MVP
EBS (50GB gp3)    $2.50                  Storage
S3 (100GB)        $2.30                  Backups
CloudFront        $2/month (CDN)         Content delivery
Lambda            $0.20/million calls    Event-driven
RDS (db.t3.small) $30                    Database
```

---

### Decision Tree: Which AWS Service?

```
Need to store files?
├─ Static web content (HTML, CSS, JS) → S3 + CloudFront
├─ Database files → EBS
├─ Shared files (multiple EC2s) → EFS
└─ Archives (rarely accessed) → S3 Glacier

Need compute?
├─ Always-on service → EC2
├─ Short task (< 15 min) → Lambda
├─ Heavy processing → EC2 (C-series)
└─ High memory need → EC2 (R-series)

Need caching/CDN?
├─ Global users → CloudFront
├─ Application cache → ElastiCache
└─ Database cache → RDS read replicas

Need load balancing?
├─ Web app → ALB
├─ Gaming/real-time → NLB
└─ Legacy app → CLB

Need auto scaling?
└─ Traffic varies → Auto Scaling + ALB
```

---

## 🎯 INTERVIEW TIPS

**Q: "You have 10,000 requests/sec. Design the architecture."**

**A:**
```
┌─────────────────┐
│  Users          │
└────────┬────────┘
         │
         ↓
  ┌──────────────────┐
  │ CloudFront (CDN) │ ← Cache static content
  └────────┬─────────┘
           │
           ↓
    ┌─────────────┐
    │ ALB         │ ← Distribute traffic
    └──────┬──────┘
           │
    ┌──────┴──────┬──────────┐
    ↓             ↓          ↓
┌────────┐    ┌────────┐  ┌────────┐
│EC2-1   │    │EC2-2   │  │EC2-N   │ ← Auto Scaling Group
└────┬───┘    └────┬───┘  └────┬───┘
     │             │            │
     └─────────────┴────────────┘
               │
               ↓
          ┌─────────────┐
          │ RDS Aurora  │ ← Read replicas + Auto Scaling storage
          │ (read reps) │
          └─────────────┘
               │
               ↓
          ┌─────────────┐
          │ ElastiCache │ ← Cache frequently accessed data
          │ (Redis)     │
          └─────────────┘

Cost per 10k req/sec:
- CloudFront: $20/month
- ALB: $15/month
- 10x EC2 t3.medium: $120/month
- RDS: $100-200/month
- ElastiCache: $50/month
TOTAL: ~$300-400/month for 10k req/sec
```

**Q: "S3 bucket receiving 1TB/month uploads. How to optimize?"**

**A:**
```
1. Enable S3 Transfer Acceleration (faster uploads)
   aws s3 sync . s3://my-bucket --region us-east-1

2. Use multipart upload for large files
   Max file: 5TB, recommended: split > 100MB files

3. Enable versioning (backup)
   aws s3api put-bucket-versioning --bucket my-bucket --versioning-configuration Status=Enabled

4. Create lifecycle rule: older data → Glacier
   30 days → Standard-IA
   90 days → Glacier
   1 year → Deep Archive

5. Monitor costs
   S3 Standard: $0.023/GB = $23/month for 1TB
   + potential egress costs
```

**Q: "Need to serve 5 million static images globally. Design?"**

**A:**
```
1. Store in S3 (object storage)
2. Put CloudFront in front (CDN)
3. Set cache TTL to 1 year (images rarely change)
4. Use versioning in URL: image-v1.jpg, image-v2.jpg
5. Set cache invalidation on deployment

Cost:
- S3 storage (5M images): ~$5,000/month
- CloudFront egress: ~$2,000/month (if 10GB daily egress)
- Cache saves: 90% of traffic from CloudFront = huge savings
```

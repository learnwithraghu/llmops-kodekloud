---
title: LLMOps on AWS - Project-Based Syllabus
layout: default
---

# LLMOps on AWS - Project-Based Syllabus

## 🎯 Problem Statement

**Your Mission**: You are an LLMOps Engineer tasked with deploying and operating a **Customer Support Chatbot** for a growing e-commerce company.

### The Business Context
- The company receives **10,000+ customer inquiries daily** via chat
- Current support team is overwhelmed and response times are slow
- Leadership wants to deploy an AI chatbot to handle common queries (order tracking, returns, product questions)
- The chatbot must be **production-ready, scalable, cost-effective, and continuously improving**

### Your Role as LLMOps Engineer
You are **NOT building the chatbot logic** (that's already developed by the ML team). Your focus is on:

✅ **Deployment & Infrastructure**: Get the chatbot running reliably on AWS  
✅ **API Management**: Expose the chatbot via secure, scalable APIs  
✅ **CI/CD Pipelines**: Automate testing, deployment, and rollbacks  
✅ **Data Pipelines**: Continuously collect and process conversation data for model improvements  
✅ **Training & Fine-tuning**: Orchestrate retraining workflows when new data is available  
✅ **Monitoring & Observability**: Track performance, quality, and costs in real-time  
✅ **Cost Optimization**: Keep AWS bills under control while maintaining quality  

### Success Criteria
By the end of this course, you will have:
- A **production-grade chatbot API** deployed on AWS with 99.9% uptime
- **Automated CI/CD pipelines** that deploy updates without downtime
- **Data pipelines** that collect, clean, and version conversation data
- **Monitoring dashboards** tracking latency, quality, and costs
- **Automated retraining workflows** that improve the bot over time
- **Cost tracking** showing spend per conversation and per user

---

## 📚 Course Structure

This course follows the **complete lifecycle of LLMOps** through 7 progressive sections. Each section builds on the previous one, taking you from initial deployment to a fully automated, production-hardened system.

**The Progressive Journey** (Start Simple, Improve Step by Step):
1. **Foundation** → Start simple: Run code on EC2 or Lambda, expose via API Gateway
2. **Prompt Management** → Version and manage chatbot prompts in S3
3. **Data Pipeline** → Collect and process conversation data with Glue & Step Functions
4. **Improve & Scale** → Containerize with Docker, move to ECS, add auto-scaling
5. **Observability** → Add X-Ray tracing, advanced CloudWatch monitoring
6. **Advanced Features** → Add RAG using S3 vector buckets and SageMaker
7. **Automation** → Complete CI/CD with GitHub Actions

### 🛠️ AWS Services We'll Use

This course follows a **progressive journey** - we start simple and improve step by step. Here are the core AWS services you'll master:

| AWS Service | Category | Primary Use Case | Section(s) |
|------------|----------|------------------|------------|
| **Amazon Bedrock** | AI/ML | Foundation model inference (Claude, Llama, Titan) | 1, 4, 6 |
| **Amazon EC2** | Compute | Initial simple deployment (starting point) | 1 |
| **AWS Lambda** | Compute | Serverless deployment option (alternative start) | 1 |
| **Amazon ECS (Fargate)** | Compute | Production container-based deployment | 4, 7 |
| **Amazon ECR** | Container Registry | Docker image storage and versioning | 4, 7 |
| **Amazon API Gateway** | API Management | Expose chatbot via REST API | 1, 4 |
| **Amazon S3** | Storage | Prompts, logs, datasets, vector embeddings | 1, 2, 3, 6, 7 |
| **Amazon S3 (Vector Buckets)** | Storage | Vector embeddings for RAG | 6 |
| **Amazon CloudWatch** | Observability | Logs, metrics, dashboards, alarms | 1, 4, 5, 7 |
| **AWS Secrets Manager** | Security | API keys, credentials, sensitive configs | 1, 4 |
| **AWS Systems Manager Parameter Store** | Configuration | Environment-specific configs, prompt versions | 2, 4 |
| **AWS Glue** | Data Processing | ETL jobs for conversation data transformation | 3 |
| **AWS Step Functions** | Orchestration | Data pipeline workflows, training orchestration | 3, 7 |
| **Amazon Athena** | Analytics | Querying conversation logs for quality checks | 3, 5 |
| **AWS X-Ray** | Observability | Distributed tracing and performance analysis | 5 |
| **Amazon SageMaker** | AI/ML | Model fine-tuning and training | 3, 7 |
| **GitHub Actions** | CI/CD | Automated testing, building, and deployment | 2, 7 |

**The Progressive Journey**:
- 🚀 **Start Simple**: Deploy on EC2 or Lambda, expose via API Gateway
- 📈 **Improve Step by Step**: Add monitoring, containerization, CI/CD
- 🎯 **Production Ready**: Full observability, automation, and best practices

---

## Section 1: Foundation - Start Simple, Get It Working

### 🎯 Learning Objectives
- Get the chatbot running on AWS (start simple!)
- Enable Amazon Bedrock for LLM access
- Expose the chatbot via API Gateway
- Understand basic AWS services for LLMOps
- Set up initial monitoring with CloudWatch

### 📚 Concepts Covered

#### LLMOps vs Traditional MLOps
- **Key Differences**:
  - No model training infrastructure needed (using foundation models)
  - Token-based pricing instead of compute-based
  - Prompt versioning vs. model versioning
  - API-first architecture (Bedrock endpoints)
  - Focus on inference optimization, not training optimization

#### Starting Simple - The Journey Begins
- **Why Start Simple?**: Get it working first, then improve
- **Two Paths to Start**:
  - **Option A: EC2** - Traditional server, full control, easy to debug
  - **Option B: Lambda** - Serverless, pay-per-use, auto-scaling
- **Both paths lead to the same goal**: Working chatbot exposed via API Gateway

#### Core AWS Services (Section 1)
  - **Amazon Bedrock**: Managed foundation models (Claude, Llama, Titan)
- **Amazon EC2 or AWS Lambda**: Where your code runs
- **Amazon API Gateway**: Expose your chatbot as a REST API
- **Amazon S3**: Store prompts and logs
- **Amazon CloudWatch**: Basic logging and monitoring
- **AWS Secrets Manager**: Store Bedrock API credentials securely

### 🛠️ Project Demo 1: "Get It Working - Simple Deployment"

**Goal**: Get the chatbot running and accessible via API Gateway. We'll improve it later!

**What You're Given**: 
- A simple chatbot application (Python script using boto3)
- Basic prompt templates for customer support
- Code from the AI engineer (ready to run)

**Your LLMOps Tasks - Step by Step**:

#### Step 1: Enable Amazon Bedrock
- Request model access (Claude 3 Haiku for cost-effectiveness)
- Understand service quotas and limits
- Configure Bedrock in specific region (us-east-1 for availability)
- Test API access with AWS CLI:
  ```bash
  aws bedrock-runtime invoke-model \
    --model-id anthropic.claude-3-haiku-20240307-v1:0 \
    --body '{"prompt": "Hello!"}' \
    output.json
  ```

#### Step 2: Choose Your Starting Point

**Option A: Deploy on EC2 (Recommended for Learning)**
- Launch EC2 instance (t3.micro or t3.small)
- Install Python 3.9+, boto3, Flask/FastAPI
- Upload chatbot code to EC2
- Create IAM role for EC2 to access Bedrock
- Run chatbot application:
  ```bash
  python chatbot.py
  ```
- Test locally on EC2: `curl http://localhost:5000/chat`

**Option B: Deploy on Lambda (Serverless Option)**
- Package chatbot code as Lambda function
- Create IAM execution role with Bedrock permissions
- Configure Lambda:
  - Runtime: Python 3.9+
  - Timeout: 30 seconds (for LLM responses)
  - Memory: 512 MB minimum
- Test Lambda function in AWS Console

#### Step 3: Expose via API Gateway
- Create REST API in API Gateway
- Create `/chat` endpoint (POST method)
- **If using EC2**:
  - Create HTTP integration pointing to EC2 public IP
  - Or use Application Load Balancer (ALB) in front of EC2
- **If using Lambda**:
  - Create Lambda integration
  - Connect API Gateway to Lambda function
- Enable CORS for web clients
- Deploy API to a stage (e.g., `dev`)
- Test API endpoint:
  ```bash
  curl -X POST https://your-api-id.execute-api.us-east-1.amazonaws.com/dev/chat \
    -H "Content-Type: application/json" \
    -d '{"message": "Hello, chatbot!"}'
  ```

#### Step 4: Store Secrets Securely
- Store Bedrock credentials in AWS Secrets Manager
- Update chatbot code to retrieve secrets:
  ```python
  import boto3
  secrets_client = boto3.client('secretsmanager')
  secret = secrets_client.get_secret_value(SecretId='bedrock-credentials')
  ```
- Grant EC2/Lambda permission to read secrets

#### Step 5: Store Prompts in S3
- Create S3 bucket: `chatbot-prompts-dev`
- Upload prompt templates as JSON files
- Update chatbot code to load prompts from S3:
  ```python
  s3_client = boto3.client('s3')
  prompt = s3_client.get_object(Bucket='chatbot-prompts-dev', Key='main-prompt.json')
  ```

#### Step 6: Basic Logging with CloudWatch
- **If using EC2**:
  - Install CloudWatch agent
  - Configure log groups for application logs
- **If using Lambda**:
  - CloudWatch Logs automatically enabled
  - View logs in CloudWatch Logs console
- Add structured logging to chatbot:
  ```python
  import logging
  logging.basicConfig(level=logging.INFO)
  logger.info(f"Received request: {message}")
  ```

#### Step 7: Basic Monitoring Dashboard
- Create CloudWatch dashboard
- Add metrics:
  - API Gateway: Request count, latency, errors
  - EC2: CPU utilization, network traffic (if using EC2)
  - Lambda: Invocations, errors, duration (if using Lambda)
- Set up basic alarm for high error rate

**Deliverable**: 
- ✅ Working chatbot running on EC2 or Lambda
- ✅ Accessible via API Gateway endpoint
- ✅ Prompts stored in S3
- ✅ Secrets in Secrets Manager
- ✅ Basic CloudWatch logging and monitoring
- ✅ Can make API calls and get responses!

**Key LLMOps Artifacts**:
- Chatbot code running on AWS
- API Gateway endpoint URL
- S3 bucket with prompts
- CloudWatch dashboard
- Simple architecture diagram

**Success Metrics**:
- Chatbot responds to API requests successfully
- API Gateway returns 200 status codes
- Logs visible in CloudWatch
- Can test with curl or Postman

**What's Next?**: In Section 2, we'll improve this by adding prompt versioning, better monitoring, and more!

---

## Section 2: Prompt Management & Versioning

### 🎯 Learning Objectives
- Implement prompt versioning and deployment strategies
- Set up A/B testing infrastructure for prompts
- Build automated prompt deployment pipelines
- Track prompt performance metrics
- Manage prompt configurations across environments

### 📚 Concepts Covered

#### Prompts as Code
- **Why Treat Prompts Like Code**:
  - Prompts directly impact chatbot behavior and quality
  - Need version control, testing, and rollback capabilities
  - Multiple stakeholders (product, support, engineering) need to collaborate
  - Changes must be auditable and traceable

#### Prompt Versioning Strategies
- **Semantic Versioning for Prompts**:
  - Major version: Complete prompt restructure
  - Minor version: New instructions or examples added
  - Patch version: Typo fixes or minor wording changes
- **Git-based Workflow**:
  - Store prompts in version control (Git)
  - Use branches for prompt experiments
  - Pull requests for prompt reviews
  - Tags for production releases

#### Prompt Deployment Patterns
- **Environment Promotion**:
  - Dev → Staging → Production
  - Automated testing at each stage
  - Approval gates before production
- **A/B Testing**:
  - Split traffic between prompt versions
  - Measure quality and performance differences
  - Statistical significance testing
- **Canary Deployments**:
  - Deploy new prompts to 5% of traffic
  - Monitor for regressions
  - Gradually increase to 100%

#### Prompt Storage & Configuration Management
- **Storage Options**:
  - **S3**: JSON/YAML files for prompt templates
  - **DynamoDB**: Metadata and version tracking
  - **AWS Systems Manager Parameter Store**: Environment-specific configs
  - **AWS Secrets Manager**: Sensitive prompt components
- **Configuration Schema**:
  ```json
  {
    "version": "2.1.0",
    "prompt_id": "customer-support-main",
    "system_prompt": "...",
    "temperature": 0.7,
    "max_tokens": 500,
    "metadata": {
      "created_by": "ops-team",
      "approved_by": "product-lead",
      "deployment_date": "2024-01-15"
    }
  }
  ```

### 🛠️ Project Demo 2: "Prompt Deployment Pipeline"

**Goal**: Build a complete prompt management system with versioning, A/B testing, and automated deployment

**Building on Demo 1**: The chatbot is now running, but prompts are hardcoded. You need to externalize and manage them properly.

**Your LLMOps Tasks**:

#### 1. Set Up Prompt Repository
- Create Git repository structure:
  ```
  prompts/
  ├── templates/
  │   ├── customer-support-main.yaml
  │   ├── order-tracking.yaml
  │   └── returns-refunds.yaml
  ├── configs/
  │   ├── dev.yaml
  │   ├── staging.yaml
  │   └── prod.yaml
  ├── tests/
  │   └── prompt_tests.yaml
  └── schema.json
  ```
- Define prompt schema with validation rules
- Create initial prompt templates for different scenarios
- Set up branch protection rules (require reviews for main branch)

#### 2. Build Prompt Storage Infrastructure
- Extend Terraform to create:
  - S3 bucket for prompt templates (`chatbot-prompts-{env}`)
  - DynamoDB table for prompt metadata and versions
  - Parameter Store entries for active prompt versions
- Implement versioning in S3 (enable versioning on bucket)
- Create DynamoDB schema:
  ```
  Primary Key: prompt_id
  Sort Key: version
  Attributes: status, deployed_at, metrics, rollback_version
  ```

#### 3. Implement Prompt Loader Service
- Update ECS containerized chatbot application to:
  - Load prompts from S3 (not hardcoded)
  - Cache prompts in memory with TTL
  - Support version pinning via environment variables
  - Fall back to previous version on load failure
- Add prompt validation before loading
- Implement graceful degradation if S3 is unavailable
- Update Docker image and redeploy to ECS

#### 4. Create Prompt Deployment Script
- Build automation script (`deploy-prompt.sh`) that:
  - Validates prompt syntax and schema
  - Uploads new version to S3
  - Updates DynamoDB metadata
  - Updates Parameter Store with new version
  - Optionally triggers ECS service update (force new deployment)
- Add dry-run mode for testing
- Implement rollback command
- Integrate with GitHub Actions for automated deployments

#### 5. Set Up A/B Testing Infrastructure
- Modify ECS chatbot application to support traffic splitting:
  - Read A/B test config from DynamoDB
  - Route X% of traffic to version A, Y% to version B
  - Log which version was used for each request
- Create DynamoDB table for A/B test configurations:
  ```
  test_id: "prompt-v2.0-vs-v2.1"
  version_a: "2.0.0"
  version_b: "2.1.0"
  traffic_split: {"a": 50, "b": 50}
  start_date: "2024-01-15"
  status: "active"
  ```
- Build admin API endpoint to start/stop A/B tests

#### 6. Implement Prompt Performance Tracking
- Log prompt performance metrics to CloudWatch:
  - Response time by prompt version
  - User satisfaction (thumbs up/down) by version
  - Token usage by version
  - Error rate by version
- Create CloudWatch dashboard comparing A vs B
- Set up automated alerts for prompt regressions

#### 7. Build Prompt CI/CD Pipeline with GitHub Actions
- Create GitHub Actions workflow (`.github/workflows/prompt-deploy.yml`):
  ```yaml
  name: Prompt Deployment Pipeline
  
  on:
    pull_request:
      paths:
        - 'prompts/**'
    push:
      branches: [main]
      paths:
        - 'prompts/**'
  
  jobs:
    validate:
      - Run prompt validation tests
      - Check schema compliance
      - Run linting
  
    deploy-dev:
      needs: validate
      if: github.event_name == 'push'
      - Upload prompts to S3 (dev)
      - Update DynamoDB metadata
      - Update Parameter Store
  
    deploy-staging:
      needs: deploy-dev
      if: github.ref == 'refs/heads/main'
      environment: staging
      - Manual approval gate
      - Upload prompts to S3 (staging)
      - Run integration tests
  
    deploy-prod-canary:
      needs: deploy-staging
      environment: production
      - Manual approval gate
      - Deploy to 5% of traffic (canary)
      - Monitor metrics for 1 hour
      - Auto-promote to 100% if healthy
  ```
- Implement automated rollback if error rate spikes
- Add Slack/email notifications for deployment status
- Use GitHub Actions secrets for AWS credentials (OIDC recommended)

**Deliverable**: 
- ✅ Git repository with versioned prompts
- ✅ S3 + DynamoDB prompt storage
- ✅ Automated deployment pipeline
- ✅ A/B testing capability
- ✅ Performance tracking dashboard
- ✅ Rollback mechanism

**Key LLMOps Artifacts**:
- `prompts/` Git repository
- `deploy-prompt.sh` automation script
- Terraform modules for prompt infrastructure
- CloudWatch dashboard for prompt metrics
- CI/CD pipeline configuration

**Success Metrics**:
- Prompt deployments take < 5 minutes
- Zero downtime during prompt updates
- Ability to rollback in < 2 minutes
- A/B tests running with statistical significance tracking

---

## Section 3: Data Pipeline & Fine-Tuning Preparation

### 🎯 Learning Objectives
- Build data pipelines for LLM training data
- Understand data quality requirements for LLMs
- Prepare datasets for fine-tuning
- Implement data versioning and lineage

### 📚 Concepts Covered

#### LLM Data Requirements
- **Data Quality Metrics**:
  - Diversity and representativeness
  - Formatting consistency
  - Bias detection and mitigation
  - PII (Personally Identifiable Information) removal

#### Data Pipeline Architecture
- **ETL for LLM Data**:
  - Extraction from various sources (logs, databases, APIs)
  - Transformation (cleaning, formatting, augmentation)
  - Loading into training-ready formats (JSONL, Parquet)

#### AWS Services for Data Pipelines
- **AWS Glue**: ETL jobs for data transformation
- **Amazon S3**: Data lake storage
- **AWS Step Functions**: Orchestrating data workflows
- **Amazon Athena**: Querying data for quality checks
- **AWS Data Pipeline**: Scheduling and monitoring

#### Fine-Tuning vs. RAG (Retrieval-Augmented Generation)
- When to fine-tune vs. when to use RAG
- Cost-benefit analysis
- Use case decision matrix

### 🛠️ Project Demo 3: "Customer Support Data Pipeline"

**Goal**: Build an automated pipeline that processes customer support tickets into fine-tuning datasets

**Building on Demo 2**: Use conversation logs from the chatbot to create training data

**Steps**:
1. **Data Collection Setup**
   - Log all chatbot conversations to S3
   - Structure logs in JSONL format
   - Implement PII detection and masking (AWS Comprehend)

2. **Build ETL Pipeline with AWS Glue**
   - Create Glue crawler to catalog conversation data
   - Write Glue ETL job to:
     - Clean and normalize conversations
     - Filter low-quality interactions
     - Format for fine-tuning (instruction-response pairs)
     - Remove PII and sensitive data

3. **Data Quality Checks**
   - Implement validation rules (min/max length, format checks)
   - Create Athena queries for data profiling
   - Set up CloudWatch alarms for data quality issues

4. **Dataset Versioning**
   - Implement semantic versioning for datasets
   - Store metadata in DynamoDB (version, creation date, stats)
   - Create dataset snapshots in S3

5. **Orchestration with Step Functions**
   - Create state machine for end-to-end pipeline
   - Add error handling and retries
   - Implement SNS notifications for pipeline status

**Deliverable**: Automated data pipeline that produces versioned, clean datasets ready for fine-tuning

**New Components**:
- `glue_etl_job.py`: Data transformation logic
- `data_quality_validator.py`: Quality checks
- `step_functions_definition.json`: Workflow orchestration
- `dataset_versioner.py`: Version management

---

## Section 4: Improve - Containerize & Scale

### 🎯 Learning Objectives
- **Upgrade from simple to production**: Containerize your chatbot
- Move from EC2/Lambda to ECS Fargate (Docker-based)
- Implement auto-scaling and load balancing
- Set up blue-green deployment strategies
- Configure API security and rate limiting
- Optimize for cost and performance

### 📚 Concepts Covered

#### The Journey: Simple → Production
- **Where We Started (Section 1)**:
  - Simple deployment on EC2 or Lambda
  - Basic API Gateway integration
  - Manual deployments
  
- **Where We're Going (Section 4)**:
  - Containerized deployment on ECS Fargate
  - Automated scaling
  - Zero-downtime deployments
  - Production-ready architecture

#### Why Containerize? (The Improvement)
- **Consistency**: Same environment in dev, staging, prod
- **Portability**: Run anywhere (local, AWS, other clouds)
- **Version Control**: Docker images are versioned artifacts
- **Easier Scaling**: ECS handles scaling automatically
- **Better DevOps**: Industry standard for modern deployments

#### Container-Based Architecture (ECS Fargate)
- **Architecture Pattern**:
  - API Gateway → ECS Fargate (containerized chatbot) → Bedrock
  - ECS manages containers, no EC2 to manage
  - Auto-scaling based on CPU/memory/custom metrics
  - Health checks and automatic restarts

#### Scaling Strategies for LLM APIs
- **Auto-Scaling Considerations**:
  - LLM latency is variable (depends on response length)
  - Token-based quotas (Bedrock has requests/minute limits)
  - Memory requirements for context windows
  - Cost implications of scaling

- **Load Balancing**:
  - API Gateway throttling and quotas
  - Application Load Balancer (ALB) for ECS service
  - ECS service auto-scaling based on CPU/memory/custom metrics
  - Request queuing with SQS for overflow

#### Zero-Downtime Deployment
- **Blue-Green Deployments**:
  - Two identical environments (blue = current, green = new)
  - Switch traffic instantly via DNS/load balancer
  - Easy rollback by switching back

- **Canary Deployments**:
  - Deploy to small percentage of traffic (5-10%)
  - Monitor metrics for regressions
  - Gradually increase if metrics are healthy
  - Automated rollback on errors

#### API Security & Rate Limiting
- **Authentication Methods**:
  - API Keys (simple, for internal services)
  - AWS Cognito (user authentication)
  - IAM roles (service-to-service)
  - OAuth 2.0 (third-party integrations)

- **Rate Limiting**:
  - Prevent abuse and control costs
  - Per-user quotas
  - Burst limits vs. sustained limits
  - Graceful degradation when limits hit

#### Performance Optimization
- **Caching Strategies**:
  - Semantic caching (similar questions → same answer)
  - Response caching with TTL
  - ElastiCache (Redis) for distributed caching

- **Streaming Responses**:
  - Server-Sent Events (SSE) for token streaming
  - Improves perceived latency
  - Better user experience for long responses

### 🛠️ Project Demo 4: "Upgrade to Production - Containerize & Scale"

**Goal**: Upgrade your simple deployment to a production-ready, containerized system with auto-scaling

**Building on Section 1**: You have a working chatbot on EC2 or Lambda. Now let's improve it!

**Your LLMOps Tasks - Step by Step Improvement**:

#### Step 1: Containerize Your Application
- **Create Dockerfile**:
  ```dockerfile
  FROM python:3.9-slim
  WORKDIR /app
  COPY requirements.txt .
  RUN pip install -r requirements.txt
  COPY chatbot.py .
  EXPOSE 5000
  CMD ["python", "chatbot.py"]
  ```
- Test locally: `docker build -t chatbot:local . && docker run -p 5000:5000 chatbot:local`
- Verify it works the same as before

#### Step 2: Set Up Amazon ECR (Container Registry)
- Create ECR repository: `chatbot-repo`
- Authenticate Docker to ECR:
  ```bash
  aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com
  ```
- Tag and push image:
  ```bash
  docker tag chatbot:local <account-id>.dkr.ecr.us-east-1.amazonaws.com/chatbot-repo:latest
  docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/chatbot-repo:latest
  ```

#### Step 3: Deploy to ECS Fargate
- Create ECS cluster: `chatbot-cluster`
- Create task definition:
  - Image: Your ECR image
  - CPU: 0.5 vCPU, Memory: 1 GB
  - IAM role: Bedrock access
  - Environment variables: S3 bucket names, model ID
  - Logging: CloudWatch Logs
- Create ECS service:
  - Desired count: 2 (for high availability)
  - Auto-scaling: Min 2, Max 10 tasks
  - Health checks enabled

#### Step 4: Connect API Gateway to ECS
- Update API Gateway integration to point to ECS service
- Use VPC Link to connect API Gateway to ECS (private networking)
- Or use Application Load Balancer (ALB) in front of ECS
- Test: Same API endpoint, now powered by ECS!

#### Step 5: Configure Auto-Scaling
- Configure ECS Service Auto-Scaling:
  - Target tracking: CPU utilization (70%)
  - Min tasks: 1 (dev), 2 (prod)
  - Max tasks: 5 (dev), 20 (prod)
- Configure API Gateway throttling:
  - Rate limit: 100 requests/second (start conservative)
  - Burst limit: 200 requests
- Test scaling: Send load and watch tasks scale up!

#### Step 6: Enhanced Monitoring
- Create CloudWatch dashboard:
  - ECS task count
  - CPU and memory utilization
  - API Gateway request count and latency
  - Error rates
- Set up basic alarms:
  - Error rate > 5%
  - CPU > 80% for 5 minutes

**Deliverable**: 
- ✅ Chatbot containerized and running on ECS Fargate
- ✅ Auto-scaling configured
- ✅ API Gateway connected to ECS
- ✅ Enhanced monitoring dashboard
- ✅ **Improvement complete**: From simple to production-ready!

**Key LLMOps Artifacts**:
- `Dockerfile` for containerized chatbot
- ECR repository with versioned images
- ECS task definition and service
- CloudWatch dashboard
- Architecture diagram showing the improvement

**Success Metrics**:
- Chatbot responds via API Gateway (same as before, but better!)
- ECS tasks auto-scale based on load
- Zero downtime when updating containers
- Can deploy new versions by updating ECS service

**What's Next?**: In Section 5, we'll add X-Ray tracing and advanced monitoring!

---

## Section 5: Monitoring, Logging & Observability

### 🎯 Learning Objectives
- Implement comprehensive monitoring for LLM applications
- Set up logging and tracing
- Create alerting and incident response workflows
- Understand LLM-specific metrics

### 📚 Concepts Covered

#### LLM-Specific Metrics
- **Performance Metrics**:
  - Latency (time to first token, total response time)
  - Throughput (requests per second)
  - Token usage (input/output tokens)
  
- **Quality Metrics**:
  - Response relevance (using LLM-as-judge)
  - Hallucination detection
  - Toxicity and bias monitoring
  - User satisfaction (thumbs up/down)

- **Cost Metrics**:
  - Cost per request
  - Daily/monthly spend tracking
  - Cost by user/endpoint

#### AWS Observability Stack
- **CloudWatch**: Metrics, logs, and dashboards
- **X-Ray**: Distributed tracing
- **CloudWatch Insights**: Log analysis and querying
- **CloudWatch Alarms**: Automated alerting
- **SNS/EventBridge**: Notification routing

#### Logging Best Practices
- Structured logging (JSON format)
- Log levels and filtering
- PII redaction in logs
- Log retention policies

### 🛠️ Project Demo 5: "Comprehensive Monitoring Dashboard"

**Goal**: Build a complete observability solution for the customer support API

**Building on Demo 4**: Add monitoring to the production API

**Steps**:
1. **Implement Structured Logging**
   - Add JSON logging to ECS containerized application
   - Log request/response metadata
   - Include trace IDs for correlation
   - Redact PII from logs
   - Configure CloudWatch Logs driver for ECS tasks

2. **Set Up CloudWatch Dashboards**
   - Create custom metrics for:
     - Request count and error rate
     - Token usage and cost
     - Response latency (p50, p95, p99)
     - Cache hit rate
   - Build visual dashboard with widgets

3. **Enable X-Ray Tracing**
   - Instrument ECS containerized application with X-Ray SDK
   - Trace Bedrock API calls
   - Trace ALB → ECS → Bedrock request flow
   - Visualize service map
   - Identify bottlenecks

4. **Implement LLM Quality Monitoring**
   - Create "LLM-as-judge" evaluation
   - Log user feedback (thumbs up/down)
   - Detect hallucinations using fact-checking
   - Monitor for toxic content (AWS Comprehend)

5. **Set Up Alerting**
   - Create CloudWatch alarms for:
     - High error rate (>5%)
     - Latency spikes (p95 > 3s)
     - Cost anomalies (>20% daily increase)
     - Low quality scores (<70%)
   - Route alerts to SNS → Slack/Email

6. **Build Cost Attribution System**
   - Tag all resources with cost centers
   - Create cost dashboard by endpoint/user
   - Implement budget alerts

**Deliverable**: Full observability stack with dashboards, tracing, quality monitoring, and automated alerting

**New Components**:
- `structured_logger.py`: JSON logging utility
- `quality_evaluator.py`: LLM-as-judge implementation
- `cloudwatch_dashboard.json`: Dashboard configuration
- `alarm_definitions.yaml`: Alert configurations

---

## Section 6: Advanced Patterns - RAG & Agents

### 🎯 Learning Objectives
- Implement Retrieval-Augmented Generation (RAG)
- Build vector databases for semantic search
- Create LLM agents with tool use
- Understand memory and context management

### 📚 Concepts Covered

#### Retrieval-Augmented Generation (RAG)
- **RAG Architecture**:
  - Document ingestion and chunking
  - Embedding generation
  - Vector storage and indexing
  - Semantic search and retrieval
  - Context injection into prompts

#### Vector Storage on AWS
- **S3 Vector Buckets**: Store vector embeddings as files in S3
  - Simple, cost-effective storage
  - Version-controlled with S3 versioning
  - Easy to backup and restore
  - Works well for RAG use cases
- **Embedding Models**: Bedrock Titan Embeddings, SageMaker
- **Search Strategy**: Load vectors from S3, perform similarity search in memory or use Athena

#### LLM Agents & Tool Use
- **Agent Patterns**:
  - ReAct (Reasoning + Acting)
  - Function calling
  - Tool selection and execution
  - Multi-step reasoning

#### Memory Management
- **Short-term Memory**: Conversation history
- **Long-term Memory**: Vector store for past interactions
- **Semantic Memory**: Knowledge graphs

### 🛠️ Project Demo 6: "RAG-Powered Knowledge Base"

**Goal**: Enhance the customer support bot with RAG to answer questions from a knowledge base

**Building on Demo 5**: Add RAG capabilities to the monitored API

**Steps**:
1. **Set Up S3 Vector Bucket**
   - Create S3 bucket: `chatbot-vectors-dev`
   - Enable versioning for vector versioning
   - Organize vectors by document/chunk: `vectors/{doc_id}/{chunk_id}.json`
   - Store metadata alongside vectors

2. **Build Document Ingestion Pipeline**
   - Create S3 bucket for knowledge base documents: `chatbot-knowledge-base-dev`
   - Implement document chunking strategy (500-1000 tokens)
   - Generate embeddings using Bedrock Titan Embeddings
   - Store vectors in S3 as JSON files:
     ```json
     {
       "chunk_id": "doc1_chunk1",
       "text": "...",
       "embedding": [0.1, 0.2, ...],
       "metadata": {"doc_id": "doc1", "chunk_index": 0}
     }
     ```

3. **Implement Semantic Search**
   - Convert user queries to embeddings using Bedrock
   - Load relevant vectors from S3 (by document type or metadata)
   - Perform cosine similarity search in memory
   - Retrieve top-k relevant chunks (k=3-5)
   - Implement re-ranking for better relevance

4. **Integrate RAG into Chatbot**
   - Modify prompt to include retrieved context
   - Implement context window management
   - Add citation tracking (which documents were used)
   - Handle cases with no relevant documents

5. **Build Simple Agent with Tool Use**
   - Define tools (search knowledge base, check order status, create ticket)
   - Implement tool selection logic
   - Execute tools and feed results back to LLM
   - Add multi-step reasoning capability

6. **Add Memory System**
   - Store conversation summaries in DynamoDB
   - Implement semantic memory for user preferences
   - Retrieve relevant past conversations

**Deliverable**: RAG-enabled chatbot with agent capabilities, tool use, and memory

**New Components**:
- `document_processor.py`: Chunking and embedding
- `vector_search.py`: S3 vector bucket integration
- `rag_pipeline.py`: End-to-end RAG orchestration
- `agent_executor.py`: Agent reasoning and tool execution
- `memory_manager.py`: Conversation and semantic memory

---

## Section 7: CI/CD Automation & Production Operations

### 🎯 Learning Objectives
- Build end-to-end CI/CD pipelines for LLM applications
- Implement automated testing and quality gates
- Set up continuous training and model update workflows
- Establish operational excellence practices
- Create runbooks and incident response procedures

### 📚 Concepts Covered

#### CI/CD for LLMOps
- **Key Differences from Traditional Software CI/CD**:
  - Testing LLM outputs (non-deterministic)
  - Prompt changes trigger deployments
  - Data pipeline integration
  - Model version coordination
  - Cost-aware testing (limit API calls)

#### Automated Testing for LLM Applications
- **Test Pyramid for LLMOps**:
  - **Unit Tests**: Infrastructure code, utility functions
  - **Integration Tests**: API endpoints, data pipelines
  - **LLM Evaluation Tests**: Golden dataset, regression tests
  - **End-to-End Tests**: Full user workflows

- **LLM-Specific Testing**:
  - **Golden Dataset Testing**: Known inputs → expected outputs
  - **LLM-as-Judge**: Use another LLM to evaluate responses
  - **Regression Testing**: Ensure new prompts don't degrade quality
  - **Performance Testing**: Latency, throughput under load

#### Continuous Training & Model Updates
- **Training Pipeline Triggers**:
  - Scheduled (weekly/monthly retraining)
  - Data-driven (when X new conversations collected)
  - Performance-driven (when quality drops below threshold)
  - Manual (on-demand by ops team)

- **Model Update Workflow**:
  ```
  New Data → Data Pipeline → Dataset Versioning → 
  Model Training/Fine-tuning → Evaluation → 
  Staging Deployment → A/B Test → Production Rollout
  ```

#### Deployment Strategies
- **Multi-Environment Pipeline**:
  - Dev: Rapid iteration, no quality gates
  - Staging: Full testing, mirrors production
  - Production: Canary → gradual rollout

- **Rollback Strategies**:
  - Instant rollback (switch to previous version)
  - Automated rollback on quality degradation
  - Manual rollback via runbook

#### Operational Excellence
- **Runbooks**: Step-by-step procedures for common operations
- **Incident Response**: On-call procedures, escalation paths
- **Post-Mortems**: Learn from failures, improve systems
- **Capacity Planning**: Forecast traffic, plan for scaling

### 🛠️ Project Demo 7: "Fully Automated LLMOps Platform"

**Goal**: Complete the platform with end-to-end CI/CD, automated testing, continuous training, and operational excellence

**Building on Demos 1-6**: You have all the pieces. Now automate everything and make it production-ready.

**Your LLMOps Tasks**:

#### 1. Build Complete CI/CD Pipeline with GitHub Actions

**Pipeline Architecture**:
```
GitHub Push → GitHub Actions (Test) → Build Docker Image → 
Deploy to ECS (Staging) → Manual Approval → Deploy to ECS (Prod Canary) → Auto-Promote
```

**Implementation Steps**:
- Create GitHub Actions workflow (`.github/workflows/deploy.yml`):
  - **Trigger**: On push to main branch or PR
  - **Test**: Run unit tests, integration tests, linting
  - **Build**: Build Docker image and push to ECR
  - **Deploy-Dev**: Auto-deploy to ECS dev environment
  - **Test-Dev**: Run integration tests against dev
  - **Deploy-Staging**: Auto-deploy to ECS staging
  - **Test-Staging**: Run full test suite + LLM evaluation
  - **Approval**: Manual approval gate (GitHub Environments)
  - **Deploy-Prod-Canary**: Deploy to 5% of prod traffic (blue-green)
  - **Monitor**: Wait 1 hour, check CloudWatch metrics
  - **Deploy-Prod-Full**: Promote to 100% if healthy
  - **Rollback**: Automated rollback if error rate > 2%

- Implement automated rollback:
  - Monitor CloudWatch metrics during canary
  - If error rate > 2%, auto-rollback to previous ECS service
  - Send Slack alert to on-call engineer
  - Use GitHub Actions to switch ALB target groups

- **DevOps Best Practices**:
  - Use GitHub Actions OIDC for AWS authentication (no long-lived credentials)
  - Implement proper secrets management
  - Use matrix builds for multi-environment testing
  - Cache Docker layers for faster builds
  - Parallel job execution for efficiency

#### 2. Implement Comprehensive Test Suite

**A. Infrastructure Tests (Terraform)**:
- Validate Terraform syntax
- Run `terraform plan` in CI
- Check for security issues (tfsec)
- Ensure all resources are tagged

**B. Unit Tests**:
- Test application handler functions (FastAPI/Flask routes)
- Test prompt loader logic
- Test caching logic
- Test data pipeline transformations
- Test Docker container health checks

**C. Integration Tests**:
- Test API endpoints (mock Bedrock responses)
- Test S3 → ECS → DynamoDB flows
- Test authentication and authorization
- Test rate limiting
- Test ECS task deployment and health

**D. LLM Evaluation Tests**:
- Create golden dataset (100 test cases):
  ```json
  {
    "input": "Where is my order #12345?",
    "expected_intent": "order_tracking",
    "expected_entities": ["order_id: 12345"],
    "quality_threshold": 0.8
  }
  ```
- Run chatbot against golden dataset
- Use LLM-as-judge to score responses (0-1)
- Fail pipeline if average score < 0.85

**E. Performance Tests**:
- Load test with 1000 concurrent requests
- Measure p95 latency (must be < 3s)
- Check for memory leaks in containers
- Verify ECS auto-scaling works
- Test Docker container resource limits

**F. Cost Tests**:
- Estimate cost per 1000 requests
- Fail if cost increases > 20% from baseline
- Check for expensive prompts (token count)

#### 3. Set Up Continuous Training Pipeline

**Automated Retraining Workflow**:
- **Trigger**: EventBridge schedule (weekly) or manual
- **Step 1**: Run data pipeline (Section 3)
  - Collect last week's conversations
  - Clean and filter (remove low-quality)
  - Deduplicate and format
- **Step 2**: Dataset versioning
  - Create new dataset version
  - Store in S3 with metadata
  - Update DynamoDB catalog
- **Step 3**: Model evaluation (if fine-tuning)
  - Run evaluation on new dataset
  - Compare to baseline metrics
  - Decide if retraining is needed
- **Step 4**: Fine-tuning (if applicable)
  - Submit SageMaker fine-tuning job
  - Monitor training progress
  - Evaluate fine-tuned model
- **Step 5**: Deployment
  - Deploy new model to staging
  - Run full test suite
  - A/B test against current production
  - Promote if quality improves

**Implementation**:
- Create Step Functions state machine
- Implement each step as ECS tasks or containerized jobs
- Use GitHub Actions to trigger Step Functions workflows
- Add error handling and retries
- Send notifications at each stage (SNS → Slack/Email)
- Store all artifacts (datasets, models, metrics) in S3

#### 4. Build Monitoring & Alerting System

**Comprehensive Monitoring**:
- **Application Metrics**:
  - Request rate, error rate, latency
  - Cache hit rate
  - Token usage and cost
  - User satisfaction scores

- **Infrastructure Metrics**:
  - ECS task count, CPU, memory utilization
  - ECS service health and deployment status
  - API Gateway throttling events
  - ALB target group health
  - DynamoDB read/write capacity
  - ElastiCache CPU and memory

- **Business Metrics**:
  - Conversations handled by bot vs. human
  - Cost savings (bot vs. human support)
  - Customer satisfaction (CSAT)
  - Resolution rate (% of queries resolved)

**Alerting Strategy**:
- **Critical Alerts** (page on-call):
  - API down (error rate > 50%)
  - P95 latency > 10 seconds
  - Cost spike (>3x normal)
  
- **Warning Alerts** (Slack notification):
  - Error rate > 5%
  - Quality score < 0.8
  - Cache hit rate < 30%
  - Cost increase > 20%

- **Info Alerts** (email):
  - Deployment completed
  - Weekly metrics report
  - Dataset ready for training

#### 5. Create Operational Runbooks

**Runbook Examples**:

**A. Deploying a New Prompt Version**:
```markdown
1. Create new prompt in prompts/ repo
2. Open PR, get review from product team
3. Merge to main (auto-deploys to dev)
4. Test in dev environment
5. Run: ./deploy-prompt.sh --env staging --version 2.1.0
6. Monitor staging metrics for 1 hour
7. Run: ./deploy-prompt.sh --env prod --version 2.1.0 --canary
8. Monitor canary for 2 hours
9. If healthy, promote to 100%
```

**B. Rollback Procedure**:
```markdown
1. Identify issue (alert, user report, metrics)
2. Check CloudWatch logs for errors
3. Determine last known good version
4. Run: ./rollback.sh --env prod --to-version 2.0.0
5. Verify rollback successful (check metrics)
6. Notify team in Slack
7. Schedule post-mortem
```

**C. Handling Cost Spike**:
```markdown
1. Check CloudWatch cost dashboard
2. Identify source (user, endpoint, prompt)
3. If abuse: Revoke API key, block user
4. If bug: Enable rate limiting, deploy fix
5. If expected: Request quota increase
6. Document in incident log
```

**D. Incident Response**:
```markdown
1. Acknowledge alert (PagerDuty/Slack)
2. Assess severity (P0-P3)
3. Check status page, recent deployments
4. Follow relevant runbook
5. Communicate to stakeholders
6. Resolve and verify
7. Write post-mortem within 48 hours
```

#### 6. Implement Observability Best Practices

- **Distributed Tracing**:
  - Enable X-Ray on all ECS tasks
  - Trace full request path (API Gateway → ALB → ECS → Bedrock)
  - Identify bottlenecks and failures

- **Structured Logging**:
  - All logs in JSON format
  - Include trace ID, user ID, request ID
  - Redact PII automatically
  - Use CloudWatch Insights for querying

- **Dashboards**:
  - Executive dashboard (high-level metrics)
  - Operations dashboard (detailed metrics)
  - Cost dashboard (spend by service/user)
  - Quality dashboard (LLM performance)

#### 7. Set Up Governance & Compliance

- **Audit Logging**:
  - Log all API requests (who, what, when)
  - Log all deployments and configuration changes
  - Store logs immutably (S3 with versioning)
  - Retain for compliance period (7 years)

- **Data Governance**:
  - Track data lineage (source → pipeline → model)
  - Version all datasets
  - Document data retention policies
  - Implement data deletion on request (GDPR)

- **Model Governance**:
  - Maintain model cards (purpose, limitations, biases)
  - Track model versions and deployments
  - Document evaluation results
  - Review model performance quarterly

**Deliverable**: 
- ✅ Fully automated CI/CD pipeline
- ✅ Comprehensive test suite (unit, integration, LLM eval)
- ✅ Continuous training pipeline
- ✅ Complete monitoring and alerting
- ✅ Operational runbooks
- ✅ Incident response procedures
- ✅ Governance and compliance framework

**Key LLMOps Artifacts**:
- `.github/workflows/deploy.yml`: GitHub Actions CI/CD pipeline
- `.github/workflows/test.yml`: Automated testing workflow
- `Dockerfile`: Containerized application definition
- `docker-compose.yml`: Local development setup
- `tests/`: Complete test suite
- `runbooks/`: Operational procedures
- `terraform/`: Full infrastructure as code
- `docs/`: Architecture and API documentation

**Success Metrics**:
- Deployments: 10+ per week with zero downtime
- Test coverage: >80% for infrastructure code
- Mean time to recovery (MTTR): <15 minutes
- Deployment success rate: >95%
- Automated rollback: <2 minutes
- On-call incidents: <2 per week

---

## 📊 Course Summary & Architecture Overview

### Final Architecture Components

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Interface                          │
│                    (Web/Mobile/API Clients)                     │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                         API Gateway                             │
│              (REST API, Rate Limiting, Security)                 │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ECS Fargate (Docker)                          │
│         (API Handler, Agent Executor, RAG Pipeline)             │
│              Containerized Chatbot Application                  │
└───┬─────────────────┬────────────────────┬───────────────────┬──┘
    │                 │                    │                   │
    ▼                 ▼                    ▼                   ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│Amazon Bedrock│  │   S3 Buckets │  │   S3 Vector  │  │   Secrets    │
│   (LLM)      │  │ (Prompts,    │  │   Buckets    │  │   Manager    │
│              │  │  Logs, Data) │  │  (RAG)       │  │              │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘
                                                              │
┌─────────────────────────────────────────────────────────────────┐
│                         Data Pipeline                           │
│    S3 → Glue ETL → Athena → Step Functions → Dataset Store     │
└─────────────────────────────────────────────────────────────────┘
                                                              │
┌─────────────────────────────────────────────────────────────────┐
│                    Observability Layer                          │
│  CloudWatch + X-Ray + CloudWatch Insights + SNS Alerts          │
└─────────────────────────────────────────────────────────────────┘
                                                              │
┌─────────────────────────────────────────────────────────────────┐
│                      CI/CD Pipeline                             │
│   GitHub Actions → Build Docker → ECR → ECS Deploy → Monitor   │
└─────────────────────────────────────────────────────────────────┘
```

### Key Takeaways

By the end of this course, you will have built:

1. ✅ **Foundation**: Basic LLM application with cost tracking
2. ✅ **Prompt Management**: Versioned, templated prompt system
3. ✅ **Data Pipeline**: Automated ETL for training data
4. ✅ **Production API**: Scalable, cached, blue-green deployable endpoint
5. ✅ **Observability**: Comprehensive monitoring and alerting
6. ✅ **RAG System**: Knowledge base with semantic search and agents
7. ✅ **Production Platform**: CI/CD, security, testing, and continuous improvement

### Skills Acquired

- **AWS Services Mastery**: Bedrock, ECS Fargate, ECR, API Gateway, S3 (including vector buckets), CloudWatch, Secrets Manager, Systems Manager Parameter Store, Glue, Step Functions, Athena, X-Ray, SageMaker
- **DevOps for LLMOps**: Docker containerization, GitHub Actions CI/CD, Infrastructure as Code (Terraform)
- **LLMOps Practices**: Prompt engineering, versioning, evaluation, monitoring
- **Production Engineering**: Container orchestration, auto-scaling, caching, security, observability
- **Advanced Patterns**: RAG, agents, tool use, memory systems
- **Deployment Strategies**: Blue-green deployments, canary releases, zero-downtime updates

### Next Steps & Advanced Topics

- **Fine-tuning**: Customize models on SageMaker
- **Multi-modal**: Integrate vision and audio models
- **Advanced Agents**: Complex reasoning with LangGraph
- **Cost Optimization**: Reserved capacity, model distillation
- **Guardrails**: Implement AWS Bedrock Guardrails
- **Federation**: Multi-region deployments

---

## 📚 Recommended Resources

### AWS Documentation
- [Amazon Bedrock Developer Guide](https://docs.aws.amazon.com/bedrock/)
- [SageMaker LLM Documentation](https://docs.aws.amazon.com/sagemaker/)
- [AWS Well-Architected Framework - ML Lens](https://docs.aws.amazon.com/wellarchitected/latest/machine-learning-lens/)

### Tools & Frameworks
- **LangChain**: Framework for LLM applications
- **LlamaIndex**: Data framework for RAG
- **Weights & Biases**: Experiment tracking
- **Ragas**: RAG evaluation framework

### Community & Learning
- AWS ML Blog
- Hugging Face Community
- LLMOps Community Discord
- AWS re:Invent Sessions on AI/ML

---

**Course Duration**: 7 weeks (1 section per week)  
**Time Commitment**: 8-10 hours per week  
**Prerequisites**: Python, basic AWS knowledge, understanding of APIs  
**Level**: Intermediate to Advanced

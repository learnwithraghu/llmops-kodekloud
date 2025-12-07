# LLMOps on AWS - Final Architecture Diagram

```mermaid
graph TB
    subgraph Internet[" "]
        Users[Users<br/>Web/Mobile/API Clients]
    end
    
    subgraph APILayer["API Management"]
        APIGateway[Amazon API Gateway<br/>REST API<br/>Rate Limiting<br/>Security]
    end
    
    subgraph Compute["Compute Layer"]
        ECS[Amazon ECS Fargate<br/>Containerized Chatbot<br/>API Handler<br/>Agent Executor<br/>RAG Pipeline]
        Bedrock[Amazon Bedrock<br/>LLM Inference<br/>Claude, Llama, Titan]
        SageMaker[Amazon SageMaker<br/>Fine-tuning<br/>Model Training]
    end
    
    subgraph Storage["Storage & Database"]
        S3Prompts[Amazon S3<br/>Prompts<br/>Logs<br/>Datasets]
        S3Vectors[Amazon S3<br/>Vector Buckets<br/>RAG Embeddings]
        DynamoDB[Amazon DynamoDB<br/>Prompt Metadata<br/>A/B Tests<br/>Conversation History]
    end
    
    subgraph Config["Configuration & Secrets"]
        SecretsMgr[AWS Secrets Manager<br/>API Keys<br/>Credentials]
        ParameterStore[AWS Systems Manager<br/>Parameter Store<br/>Environment Configs<br/>Prompt Versions]
    end
    
    subgraph DataPipeline["Data Pipeline"]
        Glue[AWS Glue<br/>ETL Jobs<br/>Data Transformation]
        Athena[Amazon Athena<br/>Query Logs & Data<br/>Data Profiling]
        StepFunctions[AWS Step Functions<br/>Workflow Orchestration<br/>Pipeline Automation]
    end
    
    subgraph Observability["Observability"]
        CloudWatch[Amazon CloudWatch<br/>Metrics<br/>Logs<br/>Dashboards]
        XRay[AWS X-Ray<br/>Distributed Tracing<br/>Service Map]
        SNS[Amazon SNS<br/>Alerts<br/>Notifications]
    end
    
    subgraph CICD["CI/CD Pipeline"]
        GitHub[GitHub<br/>Source Code<br/>Prompts Repository]
        GitHubActions[GitHub Actions<br/>CI/CD Pipeline<br/>Automated Testing<br/>Deployment]
        ECR[Amazon ECR<br/>Docker Image Registry<br/>Container Images]
    end
    
    %% User Flow
    Users -->|HTTPS| APIGateway
    APIGateway -->|VPC Link/ALB| ECS
    
    %% ECS Connections
    ECS -->|Invoke Model| Bedrock
    ECS -->|Load Prompts| S3Prompts
    ECS -->|Retrieve Vectors| S3Vectors
    ECS -->|Get Secrets| SecretsMgr
    ECS -->|Read/Write| DynamoDB
    ECS -->|Get Config| ParameterStore
    ECS -->|Log Conversations| S3Prompts
    
    %% Data Pipeline Flow
    S3Prompts -->|Raw Logs| Glue
    Glue -->|Processed Data| S3Prompts
    Glue -->|Query| Athena
    Athena -->|Query Results| StepFunctions
    StepFunctions -->|Orchestrate| SageMaker
    StepFunctions -->|Store Datasets| S3Prompts
    SageMaker -->|Fine-tuned Models| Bedrock
    
    %% Observability Flow
    ECS -.->|Metrics & Logs| CloudWatch
    APIGateway -.->|Metrics| CloudWatch
    Bedrock -.->|Metrics| CloudWatch
    ECS -.->|Traces| XRay
    APIGateway -.->|Traces| XRay
    CloudWatch -->|Alarms| SNS
    XRay -->|Service Map| CloudWatch
    
    %% CI/CD Flow
    GitHub -->|Push Code| GitHubActions
    GitHubActions -->|Build & Push| ECR
    ECR -->|Deploy Image| ECS
    GitHubActions -->|Deploy Prompts| S3Prompts
    GitHubActions -->|Update Config| ParameterStore
    GitHubActions -->|Trigger Pipeline| StepFunctions
    
    %% Styling - AWS Architecture Colors
    classDef internet fill:#D5E8D4,stroke:#82B366,stroke-width:2px
    classDef api fill:#FFF2CC,stroke:#D6B656,stroke-width:2px
    classDef compute fill:#D5E8D4,stroke:#82B366,stroke-width:2px
    classDef storage fill:#F8CECC,stroke:#B85450,stroke-width:2px
    classDef config fill:#E1D5E7,stroke:#9673A6,stroke-width:2px
    classDef data fill:#DAE8FC,stroke:#6C8EBF,stroke-width:2px
    classDef observability fill:#FFE6CC,stroke:#D79B00,stroke-width:2px
    classDef cicd fill:#F5F5F5,stroke:#666666,stroke-width:2px
    
    class Users internet
    class APIGateway api
    class ECS,Bedrock,SageMaker compute
    class S3Prompts,S3Vectors,DynamoDB storage
    class SecretsMgr,ParameterStore config
    class Glue,Athena,StepFunctions data
    class CloudWatch,XRay,SNS observability
    class GitHub,GitHubActions,ECR cicd
```

## Architecture Components

### 🎯 Core Application Flow
1. **Users** interact with the chatbot through **API Gateway**
2. **API Gateway** routes requests to **ECS Fargate** containers
3. **ECS** application handles requests using:
   - **Bedrock** for LLM inference
   - **S3** for prompts and vector embeddings (RAG)
   - **DynamoDB** for metadata and conversation history
   - **Secrets Manager** for secure credentials

### 📊 Data Pipeline
- **Conversation logs** stored in **S3**
- **AWS Glue** processes and transforms data
- **Athena** queries processed data for quality checks
- **Step Functions** orchestrates the complete pipeline
- **SageMaker** handles fine-tuning when needed

### 📈 Observability
- **CloudWatch** collects metrics, logs, and dashboards
- **X-Ray** provides distributed tracing
- **SNS** sends alerts for critical issues

### 🚀 CI/CD Pipeline
- **GitHub** hosts source code and prompts
- **GitHub Actions** automates testing and deployment
- **ECR** stores Docker images
- Automated deployments to **ECS** with zero downtime

## Key Features

✅ **Scalable**: Auto-scaling ECS tasks based on load  
✅ **Secure**: Secrets Manager, IAM roles, API Gateway security  
✅ **Observable**: Comprehensive monitoring with CloudWatch and X-Ray  
✅ **Automated**: Full CI/CD pipeline with GitHub Actions  
✅ **RAG-Enabled**: Vector search for knowledge base queries  
✅ **Production-Ready**: Blue-green deployments, canary releases, rollback capabilities

# Vector Database Configuration Guide

## Overview

This guide documents everything you need to change if you want to:
1. **Replace** the existing S3 Vectors database with a different vector store
2. **Add** an additional vector database alongside the existing one
3. **Understand** all the touchpoints where vector database configuration matters

---

## Table of Contents

1. [Current Vector Database Setup](#current-vector-database-setup)
2. [All Components That Reference Vector Storage](#all-components-that-reference-vector-storage)
3. [Supported Vector Database Options](#supported-vector-database-options)
4. [Change Checklist by Vector Store Type](#change-checklist-by-vector-store-type)
   - [Amazon OpenSearch Serverless](#option-1-amazon-opensearch-serverless)
   - [Amazon Aurora PostgreSQL (pgvector)](#option-2-amazon-aurora-postgresql-pgvector)
   - [Pinecone](#option-3-pinecone)
   - [Redis Enterprise Cloud](#option-4-redis-enterprise-cloud)
   - [MongoDB Atlas](#option-5-mongodb-atlas)
5. [Step-by-Step Migration Guide](#step-by-step-migration-guide)
6. [Adding a Second Vector Database](#adding-a-second-vector-database)

---

## Current Vector Database Setup

The workshop uses **Amazon S3 Vectors** as the vector store for the Bedrock Knowledge Base. This is a relatively new AWS service that provides serverless vector storage directly integrated with S3.

### Current Configuration

```
┌─────────────────────────────────────────────────────────────┐
│                  Bedrock Knowledge Base                      │
│  Name: {account}-{region}-kb                                │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Embedding Model                                       │  │
│  │  amazon.titan-embed-text-v2:0                         │  │
│  │  Dimensions: 1024                                      │  │
│  │  Data Type: FLOAT32                                    │  │
│  └───────────────────────────────────────────────────────┘  │
│                           │                                  │
│                           ▼                                  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Storage: S3_VECTORS                                   │  │
│  │                                                        │  │
│  │  Vector Bucket: {account}-{region}-kb-vector-bucket   │  │
│  │  Vector Index:  {account}-{region}-kb-vector-index    │  │
│  │                                                        │  │
│  │  Index Config:                                         │  │
│  │    - dimension: 1024                                   │  │
│  │    - distanceMetric: cosine                           │  │
│  │    - dataType: float32                                │  │
│  └───────────────────────────────────────────────────────┘  │
│                           │                                  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │  Data Source: S3 Bucket                                │  │
│  │  {account}-{region}-kb-data-bucket                    │  │
│  │  (Contains technical documentation .txt files)        │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## All Components That Reference Vector Storage

### 1. CloudFormation Template: `prerequisite/infrastructure.yaml`

#### A. BedrockServiceRole IAM Permissions (Lines 861-874)

```yaml
# CURRENT: S3 Vectors permissions
- Effect: Allow
  Action:
    - s3vectors:ListIndexes
    - s3vectors:ListVectorBuckets
    - s3vectors:ListVectors
    - s3vectors:GetVectorBucket
    - s3vectors:GetVectors
    - s3vectors:GetIndex
    - s3vectors:PutVectorBucketPolicy
    - s3vectors:PutVectors
    - s3vectors:CreateVectorBucket
    - s3vectors:CreateIndex
    - s3vectors:QueryVectors
    - s3vectors:GetVectorBucketPolicy
  Resource: '*'
```

**Change Required**: Replace with permissions for your chosen vector store.

#### B. KnowledgeBaseSetupRole IAM Permissions (Lines 1346-1349)

```yaml
# CURRENT: S3 Vectors creation permissions
- Effect: Allow
  Action:
    - s3vectors:CreateVectorBucket
    - s3vectors:CreateIndex
    - s3vectors:GetVectorBucket
    - s3vectors:GetIndex
  Resource: '*'
```

**Change Required**: Replace with permissions to create your chosen vector store resources.

#### C. KnowledgeBaseSetupFunction Lambda Code (Lines 1166-1260)

This is the main section that creates the vector infrastructure:

```python
# CURRENT: Lines 1166-1206 - S3 Vectors creation
s3vectors = boto3.client('s3vectors')

vector_bucket_name = f"{account_id}-{region}-kb-vector-bucket"
index_name = f"{account_id}-{region}-kb-vector-index"

# Create vector bucket
s3vectors.create_vector_bucket(
    vectorBucketName=vector_bucket_name,
    encryptionConfiguration={'sseType': 'AES256'}
)

# Create vector index
s3vectors.create_index(
    vectorBucketName=vector_bucket_name,
    indexName=index_name,
    dimension=1024,
    distanceMetric='cosine',
    dataType='float32'
)

index_arn = f"arn:aws:s3vectors:{region}:{account_id}:bucket/{vector_bucket_name}/index/{index_name}"
```

**Change Required**: Replace with code to create your chosen vector store.

#### D. Knowledge Base Storage Configuration (Lines 1224-1229)

```python
# CURRENT: S3_VECTORS storage configuration
storageConfiguration={
    'type': 'S3_VECTORS',
    's3VectorsConfiguration': {
        'indexArn': index_arn
    }
}
```

**Change Required**: Replace with configuration for your chosen vector store.

### 2. CloudFormation Outputs (Lines 1395-1398)

```yaml
VectorBucketName:
  Description: 'S3 Vector Bucket Name'
  Value: !GetAtt KnowledgeBaseSetup.VectorBucketName
```

**Change Required**: Update output names and descriptions for your vector store.

### 3. Lab Helper Files

The lab files that use the Knowledge Base don't directly reference the vector store - they use the Knowledge Base abstraction. However, they depend on:

**`lab_helpers/lab1_strands_agent.py` (Lines 175-189)**:
```python
# Gets KB ID from SSM Parameter Store
kb_id = get_ssm_parameter(f"/{account_id}-{region}/kb/knowledge-base-id")

# Uses strands retrieve tool (vector store agnostic)
result = retrieve.retrieve({
    "knowledgeBaseId": kb_id,
    "retrievalQuery": {"text": issue_description}
})
```

**No changes needed here** - this code is vector store agnostic.

### 4. SSM Parameters Created

| Parameter | Current Value | Change Required |
|-----------|---------------|-----------------|
| `/{account}-{region}/kb/knowledge-base-id` | KB ID | No change (same parameter, different KB) |
| `/{account}-{region}/kb/data-source-id` | Data Source ID | No change (same parameter, different DS) |

---

## Supported Vector Database Options

Amazon Bedrock Knowledge Base supports these vector stores:

| Vector Store | Type | Managed | Setup Complexity |
|--------------|------|---------|------------------|
| **Amazon S3 Vectors** | AWS Native | Fully managed | Low (current) |
| **Amazon OpenSearch Serverless** | AWS Native | Serverless | Medium |
| **Amazon Aurora PostgreSQL** | AWS Native | Provisioned | Medium |
| **Pinecone** | Third-party | Fully managed | Medium |
| **Redis Enterprise Cloud** | Third-party | Fully managed | Medium |
| **MongoDB Atlas** | Third-party | Fully managed | Medium |

---

## Change Checklist by Vector Store Type

### Option 1: Amazon OpenSearch Serverless

#### Infrastructure Changes Required

**File: `prerequisite/infrastructure.yaml`**

| Location | What to Change |
|----------|----------------|
| Lines 861-874 | Replace `s3vectors:*` with `aoss:*` permissions |
| Lines 1346-1349 | Replace s3vectors permissions with aoss permissions |
| Lines 1166-1206 | Replace vector bucket/index creation with OpenSearch collection creation |
| Lines 1224-1229 | Change storage type to `OPENSEARCH_SERVERLESS` |

#### A. Update BedrockServiceRole Permissions

```yaml
# REPLACE s3vectors permissions with:
- Effect: Allow
  Action:
    - aoss:APIAccessAll
  Resource:
    - !Sub 'arn:aws:aoss:${AWS::Region}:${AWS::AccountId}:collection/*'
```

#### B. Add OpenSearch Serverless Resources

```yaml
# ADD: Security Policy for encryption
OpenSearchEncryptionPolicy:
  Type: AWS::OpenSearchServerless::SecurityPolicy
  Properties:
    Name: kb-encryption-policy
    Type: encryption
    Policy: !Sub |
      {
        "Rules": [
          {
            "ResourceType": "collection",
            "Resource": ["collection/kb-collection-*"]
          }
        ],
        "AWSOwnedKey": true
      }

# ADD: Security Policy for network access
OpenSearchNetworkPolicy:
  Type: AWS::OpenSearchServerless::SecurityPolicy
  Properties:
    Name: kb-network-policy
    Type: network
    Policy: !Sub |
      [
        {
          "Rules": [
            {
              "ResourceType": "collection",
              "Resource": ["collection/kb-collection-*"]
            },
            {
              "ResourceType": "dashboard",
              "Resource": ["collection/kb-collection-*"]
            }
          ],
          "AllowFromPublic": true
        }
      ]

# ADD: Data Access Policy
OpenSearchDataAccessPolicy:
  Type: AWS::OpenSearchServerless::AccessPolicy
  Properties:
    Name: kb-data-access-policy
    Type: data
    Policy: !Sub |
      [
        {
          "Rules": [
            {
              "ResourceType": "collection",
              "Resource": ["collection/kb-collection-*"],
              "Permission": ["aoss:*"]
            },
            {
              "ResourceType": "index",
              "Resource": ["index/kb-collection-*/*"],
              "Permission": ["aoss:*"]
            }
          ],
          "Principal": ["${BedrockServiceRole.Arn}"]
        }
      ]

# ADD: OpenSearch Collection
OpenSearchCollection:
  Type: AWS::OpenSearchServerless::Collection
  DependsOn:
    - OpenSearchEncryptionPolicy
    - OpenSearchNetworkPolicy
  Properties:
    Name: !Sub 'kb-collection-${AWS::AccountId}'
    Type: VECTORSEARCH
```

#### C. Update KnowledgeBaseSetupFunction Lambda

```python
# REPLACE vector bucket/index creation with:

# Create OpenSearch Serverless index
import requests
from requests_aws4auth import AWS4Auth

# Get credentials
credentials = boto3.Session().get_credentials()
awsauth = AWS4Auth(
    credentials.access_key,
    credentials.secret_key,
    region,
    'aoss',
    session_token=credentials.token
)

# OpenSearch collection endpoint (from CloudFormation)
collection_endpoint = os.environ['OPENSEARCH_ENDPOINT']

# Create index with vector field
index_name = "kb-index"
index_body = {
    "settings": {
        "index.knn": True
    },
    "mappings": {
        "properties": {
            "vector_field": {
                "type": "knn_vector",
                "dimension": 1024,
                "method": {
                    "name": "hnsw",
                    "space_type": "cosinesimil",
                    "engine": "faiss"
                }
            },
            "text": {"type": "text"},
            "metadata": {"type": "text"}
        }
    }
}

response = requests.put(
    f"{collection_endpoint}/{index_name}",
    auth=awsauth,
    json=index_body,
    headers={"Content-Type": "application/json"}
)
```

#### D. Update Knowledge Base Storage Configuration

```python
# REPLACE storageConfiguration with:
storageConfiguration={
    'type': 'OPENSEARCH_SERVERLESS',
    'opensearchServerlessConfiguration': {
        'collectionArn': collection_arn,
        'vectorIndexName': 'kb-index',
        'fieldMapping': {
            'vectorField': 'vector_field',
            'textField': 'text',
            'metadataField': 'metadata'
        }
    }
}
```

---

### Option 2: Amazon Aurora PostgreSQL (pgvector)

#### Infrastructure Changes Required

**File: `prerequisite/infrastructure.yaml`**

| Location | What to Change |
|----------|----------------|
| Lines 861-874 | Replace with RDS and Secrets Manager permissions |
| New resources | Add Aurora cluster, subnet group, security group |
| Lines 1166-1206 | Replace with pgvector extension setup |
| Lines 1224-1229 | Change storage type to `RDS` |

#### A. Add Aurora Resources

```yaml
# ADD: VPC for Aurora (if not exists)
AuroraSecurityGroup:
  Type: AWS::EC2::SecurityGroup
  Properties:
    GroupDescription: Security group for Aurora PostgreSQL
    VpcId: !Ref VPC
    SecurityGroupIngress:
      - IpProtocol: tcp
        FromPort: 5432
        ToPort: 5432
        CidrIp: 10.0.0.0/16

# ADD: Aurora Cluster
AuroraCluster:
  Type: AWS::RDS::DBCluster
  Properties:
    Engine: aurora-postgresql
    EngineVersion: '15.4'
    DatabaseName: knowledgebase
    MasterUsername: !Sub '{{resolve:secretsmanager:${AuroraSecret}:SecretString:username}}'
    MasterUserPassword: !Sub '{{resolve:secretsmanager:${AuroraSecret}:SecretString:password}}'
    DBSubnetGroupName: !Ref AuroraSubnetGroup
    VpcSecurityGroupIds:
      - !Ref AuroraSecurityGroup
    EnableHttpEndpoint: true  # For Data API

# ADD: Aurora Instance
AuroraInstance:
  Type: AWS::RDS::DBInstance
  Properties:
    DBClusterIdentifier: !Ref AuroraCluster
    DBInstanceClass: db.r6g.large
    Engine: aurora-postgresql

# ADD: Secret for credentials
AuroraSecret:
  Type: AWS::SecretsManager::Secret
  Properties:
    Name: aurora-kb-credentials
    GenerateSecretString:
      SecretStringTemplate: '{"username": "postgres"}'
      GenerateStringKey: password
      PasswordLength: 32
      ExcludeCharacters: '"@/\'
```

#### B. Update KnowledgeBaseSetupFunction

```python
# Initialize pgvector extension and create table
import psycopg2

conn = psycopg2.connect(
    host=os.environ['AURORA_ENDPOINT'],
    database='knowledgebase',
    user=os.environ['DB_USERNAME'],
    password=os.environ['DB_PASSWORD']
)
cursor = conn.cursor()

# Enable pgvector extension
cursor.execute("CREATE EXTENSION IF NOT EXISTS vector;")

# Create table with vector column
cursor.execute("""
    CREATE TABLE IF NOT EXISTS kb_embeddings (
        id SERIAL PRIMARY KEY,
        embedding vector(1024),
        text TEXT,
        metadata JSONB
    );
""")

# Create index for fast similarity search
cursor.execute("""
    CREATE INDEX IF NOT EXISTS kb_embedding_idx
    ON kb_embeddings
    USING ivfflat (embedding vector_cosine_ops)
    WITH (lists = 100);
""")

conn.commit()
```

#### C. Update Storage Configuration

```python
storageConfiguration={
    'type': 'RDS',
    'rdsConfiguration': {
        'resourceArn': aurora_cluster_arn,
        'credentialsSecretArn': secret_arn,
        'databaseName': 'knowledgebase',
        'tableName': 'kb_embeddings',
        'fieldMapping': {
            'primaryKeyField': 'id',
            'vectorField': 'embedding',
            'textField': 'text',
            'metadataField': 'metadata'
        }
    }
}
```

---

### Option 3: Pinecone

#### Infrastructure Changes Required

**File: `prerequisite/infrastructure.yaml`**

| Location | What to Change |
|----------|----------------|
| Lines 861-874 | Add Secrets Manager permissions for Pinecone API key |
| New resources | Add Secrets Manager secret for Pinecone credentials |
| Lines 1166-1206 | Replace with Pinecone index creation via API |
| Lines 1224-1229 | Change storage type to `PINECONE` |

#### A. Add Pinecone Secret

```yaml
# ADD: Secret for Pinecone API Key
PineconeSecret:
  Type: AWS::SecretsManager::Secret
  Properties:
    Name: pinecone-api-key
    Description: Pinecone API key for Knowledge Base
    # You'll need to manually set the secret value after stack creation
    SecretString: '{"apiKey": "YOUR_PINECONE_API_KEY"}'
```

#### B. Update Permissions

```yaml
# ADD to BedrockServiceRole:
- Effect: Allow
  Action:
    - secretsmanager:GetSecretValue
  Resource:
    - !Ref PineconeSecret
```

#### C. Update KnowledgeBaseSetupFunction

```python
import pinecone
import json

# Get Pinecone API key from Secrets Manager
secrets_client = boto3.client('secretsmanager')
secret = secrets_client.get_secret_value(SecretId='pinecone-api-key')
api_key = json.loads(secret['SecretString'])['apiKey']

# Initialize Pinecone
pinecone.init(api_key=api_key, environment='us-west1-gcp')

# Create index
index_name = f"kb-{account_id}"
if index_name not in pinecone.list_indexes():
    pinecone.create_index(
        name=index_name,
        dimension=1024,
        metric='cosine',
        pod_type='p1.x1'  # or 's1.x1' for starter
    )

# Get connection URL
index_info = pinecone.describe_index(index_name)
connection_string = index_info.host
```

#### D. Update Storage Configuration

```python
storageConfiguration={
    'type': 'PINECONE',
    'pineconeConfiguration': {
        'connectionString': f'https://{connection_string}',
        'credentialsSecretArn': pinecone_secret_arn,
        'namespace': 'kb-namespace',
        'fieldMapping': {
            'textField': 'text',
            'metadataField': 'metadata'
        }
    }
}
```

---

### Option 4: Redis Enterprise Cloud

#### Infrastructure Changes Required

```yaml
# ADD: Redis credentials secret
RedisSecret:
  Type: AWS::SecretsManager::Secret
  Properties:
    Name: redis-kb-credentials
    SecretString: !Sub |
      {
        "endpoint": "YOUR_REDIS_ENDPOINT",
        "username": "default",
        "password": "YOUR_REDIS_PASSWORD"
      }
```

#### Update Storage Configuration

```python
storageConfiguration={
    'type': 'REDIS_ENTERPRISE_CLOUD',
    'redisEnterpriseCloudConfiguration': {
        'endpoint': redis_endpoint,
        'credentialsSecretArn': redis_secret_arn,
        'vectorIndexName': 'kb-index',
        'fieldMapping': {
            'vectorField': 'embedding',
            'textField': 'text',
            'metadataField': 'metadata'
        }
    }
}
```

---

### Option 5: MongoDB Atlas

#### Infrastructure Changes Required

```yaml
# ADD: MongoDB credentials secret
MongoDBSecret:
  Type: AWS::SecretsManager::Secret
  Properties:
    Name: mongodb-kb-credentials
    SecretString: !Sub |
      {
        "username": "YOUR_MONGODB_USERNAME",
        "password": "YOUR_MONGODB_PASSWORD"
      }
```

#### Update Storage Configuration

```python
storageConfiguration={
    'type': 'MONGO_DB_ATLAS',
    'mongoDbAtlasConfiguration': {
        'endpoint': 'YOUR_ATLAS_ENDPOINT',
        'credentialsSecretArn': mongodb_secret_arn,
        'databaseName': 'knowledge_base',
        'collectionName': 'embeddings',
        'vectorIndexName': 'vector_index',
        'fieldMapping': {
            'vectorField': 'embedding',
            'textField': 'text',
            'metadataField': 'metadata'
        }
    }
}
```

---

## Step-by-Step Migration Guide

### Phase 1: Preparation

1. **Choose your vector store** based on requirements:
   - Cost considerations
   - Latency requirements
   - Existing infrastructure
   - Team expertise

2. **Set up the new vector store** (if third-party):
   - Create Pinecone/Redis/MongoDB account
   - Generate API keys
   - Note endpoint URLs

3. **Backup current data**:
   ```bash
   # Export current KB data source files
   aws s3 sync s3://{account}-{region}-kb-data-bucket ./kb-backup/
   ```

### Phase 2: Infrastructure Updates

1. **Modify CloudFormation template**:
   ```bash
   cp prerequisite/infrastructure.yaml prerequisite/infrastructure-new.yaml
   # Edit infrastructure-new.yaml with changes above
   ```

2. **Create changeset for review**:
   ```bash
   aws cloudformation create-change-set \
     --stack-name CustomerSupportStackInfra \
     --template-body file://prerequisite/infrastructure-new.yaml \
     --change-set-name VectorDBMigration \
     --capabilities CAPABILITY_NAMED_IAM
   ```

3. **Review changes**:
   ```bash
   aws cloudformation describe-change-set \
     --stack-name CustomerSupportStackInfra \
     --change-set-name VectorDBMigration
   ```

### Phase 3: Deployment

1. **Execute changeset**:
   ```bash
   aws cloudformation execute-change-set \
     --stack-name CustomerSupportStackInfra \
     --change-set-name VectorDBMigration
   ```

2. **Wait for completion**:
   ```bash
   aws cloudformation wait stack-update-complete \
     --stack-name CustomerSupportStackInfra
   ```

3. **Trigger data ingestion**:
   ```python
   bedrock = boto3.client('bedrock-agent')

   # Get IDs from SSM
   kb_id = get_ssm_parameter(f"/{account_id}-{region}/kb/knowledge-base-id")
   ds_id = get_ssm_parameter(f"/{account_id}-{region}/kb/data-source-id")

   # Start ingestion
   bedrock.start_ingestion_job(
       knowledgeBaseId=kb_id,
       dataSourceId=ds_id
   )
   ```

### Phase 4: Validation

1. **Test Knowledge Base retrieval**:
   ```python
   bedrock_runtime = boto3.client('bedrock-agent-runtime')

   response = bedrock_runtime.retrieve(
       knowledgeBaseId=kb_id,
       retrievalQuery={'text': 'How do I troubleshoot WiFi issues?'}
   )

   print(f"Retrieved {len(response['retrievalResults'])} results")
   ```

2. **Run Lab 1 notebook** to verify agent works correctly.

---

## Adding a Second Vector Database

If you want to keep S3 Vectors AND add another vector store (e.g., for different use cases):

### Option A: Multiple Knowledge Bases

Create a second Knowledge Base with different storage:

```python
# Create second KB with OpenSearch
kb_response_2 = bedrock.create_knowledge_base(
    name=f"{account_id}-{region}-kb-opensearch",
    roleArn=execution_role_arn,
    knowledgeBaseConfiguration={
        'type': 'VECTOR',
        'vectorKnowledgeBaseConfiguration': {
            'embeddingModelArn': embedding_model_arn
        }
    },
    storageConfiguration={
        'type': 'OPENSEARCH_SERVERLESS',
        'opensearchServerlessConfiguration': {...}
    }
)
```

Then update `lab1_strands_agent.py` to use appropriate KB based on query type.

### Option B: Query Router

Create a routing function that chooses the right KB:

```python
def get_appropriate_kb(query_type: str) -> str:
    """Route to appropriate Knowledge Base based on query type."""
    kb_mapping = {
        'technical': get_ssm_parameter('/kb/technical/id'),      # OpenSearch
        'product': get_ssm_parameter('/kb/product/id'),          # S3 Vectors
        'warranty': get_ssm_parameter('/kb/warranty/id'),        # Aurora
    }
    return kb_mapping.get(query_type, kb_mapping['product'])
```

---

## Summary: Complete Change Checklist

| Change | File | Lines/Section |
|--------|------|---------------|
| IAM permissions for new vector store | `infrastructure.yaml` | 861-874 |
| IAM permissions for setup Lambda | `infrastructure.yaml` | 1346-1349 |
| Vector store resource creation | `infrastructure.yaml` | New resources section |
| Lambda code for vector index creation | `infrastructure.yaml` | 1166-1206 (inline Lambda) |
| KB storageConfiguration | `infrastructure.yaml` | 1224-1229 |
| CloudFormation Outputs | `infrastructure.yaml` | 1395-1398 |
| Secret for third-party credentials | `infrastructure.yaml` | New resource (if third-party) |

**Files that DON'T need changes**:
- `lab_helpers/lab1_strands_agent.py` - Uses KB abstraction
- `lab_helpers/lab2_memory.py` - Memory is separate from KB
- All notebook files - They reference KB by ID, not vector store type
- `prerequisite/cognito.yaml` - Auth is independent
- `scripts/prereq.sh` - No vector-specific logic

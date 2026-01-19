# Amazon Bedrock AgentCore Workshop: Complete Technical Guide

## Table of Contents

1. [Workshop Overview](#workshop-overview)
2. [Infrastructure Setup (Prerequisites)](#infrastructure-setup-prerequisites)
   - [CloudFormation: infrastructure.yaml](#cloudformation-infrastructureyaml)
   - [CloudFormation: cognito.yaml](#cloudformation-cognitoyaml)
   - [Prerequisite Script: prereq.sh](#prerequisite-script-prereqsh)
3. [Helper Files Deep Dive](#helper-files-deep-dive)
   - [lab_helpers/utils.py](#lab_helpersutilspy)
   - [lab_helpers/lab1_strands_agent.py](#lab_helperslab1_strands_agentpy)
   - [lab_helpers/lab2_memory.py](#lab_helperslab2_memorypy)
   - [lab_helpers/lab4_runtime.py](#lab_helperslab4_runtimepy)
4. [Lab 1: Creating a Simple Customer Support Agent Prototype](#lab-1-creating-a-simple-customer-support-agent-prototype)
5. [Lab 2: Personalize Your Agent with Memory](#lab-2-personalize-your-agent-with-memory)
6. [Lab 3: Scale with AgentCore Gateway and Identity](#lab-3-scale-with-agentcore-gateway-and-identity)
7. [Lab 4: Deploy to Production with AgentCore Runtime](#lab-4-deploy-to-production-with-agentcore-runtime)
8. [Lab 5: AgentCore Evaluations for Quality Monitoring](#lab-5-agentcore-evaluations-for-quality-monitoring)
9. [Lab 6: Build a Customer-Facing Frontend](#lab-6-build-a-customer-facing-frontend)
10. [Lab 7: Cleanup](#lab-7-cleanup)
11. [Architecture Evolution Summary](#architecture-evolution-summary)

---

## Workshop Overview

This workshop demonstrates the complete journey of building an AI-powered Customer Support Agent, taking it from a local prototype to a production-ready system using **Amazon Bedrock AgentCore**. The workshop uses:

- **Strands Agents SDK**: A code-first framework for building AI agents
- **Amazon Bedrock**: For foundation model access (Claude Haiku 4.5)
- **AgentCore Services**: Memory, Gateway, Runtime, Identity, Evaluations, and Observability

### What You'll Build

A Customer Support Agent for an electronics e-commerce company with capabilities to:
- Look up return policies for different product categories
- Provide product information and specifications
- Search the web for troubleshooting help
- Access a knowledge base for technical support
- Check warranty status from a database
- Remember customer preferences across sessions

### Workshop Journey

```
Lab 1: Prototype Agent (Local)
    ↓
Lab 2: Add Memory (Persistence)
    ↓
Lab 3: Add Gateway + Identity (Shared Tools, Security)
    ↓
Lab 4: Deploy to Runtime (Production, Observability)
    ↓
Lab 5: Add Evaluations (Quality Monitoring)
    ↓
Lab 6: Build Frontend (Customer Interface)
    ↓
Lab 7: Cleanup
```

---

## Infrastructure Setup (Prerequisites)

Before running any labs, the infrastructure must be provisioned. This is done via CloudFormation templates and a setup script.

### CloudFormation: infrastructure.yaml

**Location**: `prerequisite/infrastructure.yaml`

This 1,400+ line CloudFormation template creates the foundational AWS resources:

#### 1. IAM Roles

**RuntimeAgentCoreRole** - For AgentCore Runtime:
```yaml
Principal: bedrock-agentcore.amazonaws.com
Permissions:
  - ECR image access (pull container images)
  - CloudWatch Logs (create groups, streams, write logs)
  - X-Ray tracing (for observability)
  - Bedrock model invocation
  - SSM parameter access
  - AgentCore Memory operations
  - Secrets Manager access
```

**GatewayAgentCoreRole** - For AgentCore Gateway:
```yaml
Principal: bedrock-agentcore.amazonaws.com
Permissions:
  - Lambda invocation (to call tool Lambda functions)
```

#### 2. DynamoDB Tables

**WarrantyTable**:
```
Primary Key: serial_number (String)
GSI: customer-index on customer_id
Purpose: Store warranty information for products
Sample Data: Product warranties with serial numbers, dates, coverage details
```

**CustomerProfileTable**:
```
Primary Key: customer_id (String)
GSIs: email-index, phone-index
Purpose: Store customer profile information
Sample Data: Customer names, addresses, purchase history, tier levels
```

#### 3. Lambda Functions

**CustomerSupportLambda**:
```python
# Purpose: Backend for AgentCore Gateway tools
# Handler: lambda_function.lambda_handler
# Tools implemented:
#   - check_warranty_status: Query DynamoDB for warranty info
#   - web_search: Search web using DuckDuckGo API

def lambda_handler(event, context):
    tool_name = get_tool_name(event)
    if tool_name == "check_warranty_status":
        serial_number = get_named_parameter(event, "serial_number")
        return check_warranty_status(serial_number)
    elif tool_name == "web_search":
        keywords = get_named_parameter(event, "keywords")
        return web_search(keywords)
```

**DDGSLayer**: Lambda Layer containing the DuckDuckGo Search (DDGS) Python package.

**PopulateDataFunction**: Custom resource Lambda that seeds DynamoDB tables with synthetic test data (5 customers, 8 warranty records).

#### 4. Knowledge Base Setup

The template creates a complete Bedrock Knowledge Base infrastructure:

```
S3 Bucket (Data): {account}-{region}-kb-data-bucket
  └── Contains 6 technical documentation files:
      - troubleshooting-guide.txt
      - laptop-maintenance-guide.txt
      - smartphone-setup-guide.txt
      - monitor-calibration-guide.txt
      - wireless-connectivity-guide.txt
      - warranty-service-guide.txt

S3 Vectors Bucket: {account}-{region}-kb-vector-bucket
  └── Vector Index: {account}-{region}-kb-vector-index

Knowledge Base: {account}-{region}-kb
  └── Data Source: S3 bucket above
  └── Embedding Model: amazon.titan-embed-text-v2:0
  └── Vector Dimensions: 1024
```

#### 5. SSM Parameters Created

| Parameter Path | Purpose |
|----------------|---------|
| `/app/customersupport/dynamodb/warranty_table_name` | DynamoDB warranty table name |
| `/app/customersupport/dynamodb/customer_profile_table_name` | DynamoDB customer table name |
| `/app/customersupport/agentcore/gateway_iam_role` | Gateway IAM role ARN |
| `/app/customersupport/agentcore/runtime_iam_role` | Runtime IAM role ARN |
| `/app/customersupport/agentcore/lambda_arn` | Lambda function ARN |
| `/{account}-{region}/kb/knowledge-base-id` | Knowledge Base ID |
| `/{account}-{region}/kb/data-source-id` | Data Source ID |

---

### CloudFormation: cognito.yaml

**Location**: `prerequisite/cognito.yaml`

This template creates the authentication infrastructure:

#### 1. Cognito User Pool

```yaml
UserPool:
  Name: CustomerSupportGatewayPool
  UsernameAttributes: [email]  # Users sign in with email
  AutoVerifiedAttributes: [email]
  MfaConfiguration: OFF
```

#### 2. User Groups

```yaml
AdminGroup:
  Precedence: 1 (highest priority)

CustomerGroup:
  Precedence: 2
```

#### 3. App Clients

**WebUserPoolClient** (for frontend):
```yaml
GenerateSecret: false  # No secret for browser apps
AllowedOAuthFlows: [code]
AllowedOAuthScopes: [openid, email, profile, custom_read]
CallbackURLs: [http://localhost:8501/]
AccessTokenValidity: 60 minutes
RefreshTokenValidity: 30 days
```

**MachineUserPoolClient** (for internal services):
```yaml
GenerateSecret: true  # Secret for server-to-server
AllowedOAuthFlows: [client_credentials]
AccessTokenValidity: 60 minutes
```

#### 4. Resource Server

Creates OAuth2 scopes for machine-to-machine authentication:
```yaml
Identifier: default-m2m-resource-server-{stack-id}
Scopes:
  - ScopeName: read
    ScopeDescription: Read access scope
```

#### 5. SSM Parameters Created

| Parameter Path | Purpose |
|----------------|---------|
| `/app/customersupport/agentcore/client_id` | Machine client ID |
| `/app/customersupport/agentcore/web_client_id` | Web client ID |
| `/app/customersupport/agentcore/pool_id` | User Pool ID |
| `/app/customersupport/agentcore/cognito_discovery_url` | OIDC Discovery URL |
| `/app/customersupport/agentcore/cognito_token_url` | OAuth2 Token URL |
| `/app/customersupport/agentcore/cognito_auth_url` | OAuth2 Authorize URL |
| `/app/customersupport/agentcore/cognito_domain` | Cognito hosted domain |

---

### Prerequisite Script: prereq.sh

**Location**: `scripts/prereq.sh`

This shell script automates the entire prerequisite deployment:

```bash
#!/bin/sh
# Step 1: Detect AWS region and account
REGION=$(aws configure get region || echo "us-west-2")
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

# Step 2: Create S3 bucket for Lambda code
FULL_BUCKET_NAME="customersupport112-${ACCOUNT_ID}-${REGION}"
aws s3api create-bucket --bucket "$FULL_BUCKET_NAME" ...

# Step 3: Package Lambda code
cd prerequisite/lambda/python
zip -r lambda.zip .

# Step 4: Upload to S3
aws s3api put-object --bucket "$FULL_BUCKET_NAME" --key "lambda.zip" --body "lambda.zip"
aws s3api put-object --bucket "$FULL_BUCKET_NAME" --key "ddgs-layer.zip" --body "ddgs-layer.zip"

# Step 5: Deploy Infrastructure stack
aws cloudformation deploy \
    --stack-name CustomerSupportStackInfra \
    --template-file prerequisite/infrastructure.yaml \
    --parameter-overrides \
        LambdaS3Bucket="$FULL_BUCKET_NAME" \
        LambdaS3Key="lambda.zip" \
        LayerS3Key="ddgs-layer.zip"

# Step 6: Deploy Cognito stack
aws cloudformation deploy \
    --stack-name CustomerSupportStackCognito \
    --template-file prerequisite/cognito.yaml
```

**What Gets Created** (total):
- 2 DynamoDB tables with seed data
- 1 Lambda function with DDGS layer
- 4 IAM roles
- 1 S3 bucket for knowledge base data
- 1 S3 Vectors bucket with index
- 1 Bedrock Knowledge Base with data source
- 1 Cognito User Pool with 2 app clients
- 15+ SSM parameters

---

## Helper Files Deep Dive

### lab_helpers/utils.py

**Purpose**: Shared utility functions used across all labs.

#### Key Functions

**SSM Parameter Operations**:
```python
def get_ssm_parameter(name: str, with_decryption: bool = True) -> str:
    """Retrieve a parameter from AWS Systems Manager Parameter Store"""
    ssm = boto3.client("ssm")
    response = ssm.get_parameter(Name=name, WithDecryption=with_decryption)
    return response["Parameter"]["Value"]

def put_ssm_parameter(name: str, value: str, ...) -> None:
    """Store a parameter in SSM Parameter Store"""
    ssm.put_parameter(Name=name, Value=value, Type="String", Overwrite=True)
```

**Cognito Management**:
```python
def get_or_create_cognito_pool(refresh_token=False):
    """
    Creates or retrieves Cognito configuration:
    1. Check for existing config in Secrets Manager
    2. If exists and refresh_token=True, get new access token
    3. If not exists, create new User Pool, App Client, and test user
    4. Store config in Secrets Manager and SSM
    """
    # Creates user pool, app client, test user (testuser/MyPassword123!)
    # Returns: {pool_id, client_id, client_secret, bearer_token, discovery_url}
```

**IAM Role Creation**:
```python
def create_agentcore_runtime_execution_role():
    """
    Creates IAM role for AgentCore Runtime with permissions for:
    - ECR image access
    - CloudWatch Logs
    - X-Ray tracing
    - Bedrock model invocation
    - AgentCore Memory operations
    - Gateway access
    """
```

**Cleanup Functions**:
```python
def agentcore_memory_cleanup(memory_id)     # Delete memory resources
def gateway_target_cleanup(gateway_id)       # Delete gateway targets
def runtime_resource_cleanup(runtime_arn)    # Delete runtime and ECR repo
def delete_observability_resources()         # Delete CloudWatch logs
def local_file_cleanup()                     # Delete generated files
```

---

### lab_helpers/lab1_strands_agent.py

**Purpose**: Defines the base agent tools and system prompt.

#### System Prompt
```python
SYSTEM_PROMPT = """You are a helpful and professional customer support assistant
for an electronics e-commerce company.
Your role is to:
- Provide accurate information using the tools available to you
- Support the customer with technical information and product specifications
- Be friendly, patient, and understanding with customers
- Always offer additional help after answering questions

You have access to the following tools:
1. get_return_policy() - For warranty and return policy questions
2. get_product_info() - To get information about a specific product
3. web_search() - To access current technical documentation
4. get_technical_support() - For troubleshooting and technical assistance
"""
```

#### Tool Definitions

**Tool 1: get_return_policy**
```python
@tool
def get_return_policy(product_category: str) -> str:
    """Get return policy information for a specific product category."""
    # Mock database with policies for: smartphones, laptops, accessories
    # Returns formatted policy with:
    #   - Return window (30 days)
    #   - Condition requirements
    #   - Process steps
    #   - Refund timeline
    #   - Shipping info
    #   - Warranty info
```

**Tool 2: get_product_info**
```python
@tool
def get_product_info(product_type: str) -> str:
    """Get detailed technical specifications for electronics products."""
    # Mock catalog with: laptops, smartphones, headphones, monitors
    # Returns: warranty, specs, features, compatibility, support info
```

**Tool 3: web_search**
```python
@tool
def web_search(keywords: str, region: str = "us-en", max_results: int = 5) -> str:
    """Search the web for updated information using DuckDuckGo."""
    results = DDGS().text(keywords, region=region, max_results=max_results)
    return results
```

**Tool 4: get_technical_support**
```python
@tool
def get_technical_support(issue_description: str) -> str:
    """Query the Bedrock Knowledge Base for technical documentation."""
    # 1. Get KB ID from SSM Parameter Store
    # 2. Use strands_tools.retrieve to query the knowledge base
    # 3. Return relevant documentation
```

---

### lab_helpers/lab2_memory.py

**Purpose**: AgentCore Memory integration with Strands agents.

#### Memory Configuration
```python
ACTOR_ID = "customer_001"  # Unique identifier for the customer
SESSION_ID = str(uuid.uuid4())  # Unique session identifier
memory_name = "CustomerSupportMemory"

# Memory strategies define how information is extracted and stored
strategies = [
    {
        "USER_PREFERENCE": {
            "name": "CustomerPreferences",
            "description": "Captures customer preferences and behavior",
            "namespaces": ["support/customer/{actorId}/preferences"]
        }
    },
    {
        "SEMANTIC": {
            "name": "CustomerSupportSemantic",
            "description": "Stores facts from conversations",
            "namespaces": ["support/customer/{actorId}/semantic"]
        }
    }
]
```

#### Memory Creation
```python
def create_or_get_memory_resource():
    """Create AgentCore Memory with strategies for customer support."""
    # 1. Check if memory already exists (via SSM parameter)
    # 2. If not, create new memory with:
    #    - USER_PREFERENCE strategy (extracts preferences)
    #    - SEMANTIC strategy (stores facts)
    #    - 90-day event expiry
    # 3. Store memory ID in SSM for future use
```

#### Memory Hooks
```python
class CustomerSupportMemoryHooks(HookProvider):
    """Hooks that integrate memory into agent conversation flow."""

    def retrieve_customer_context(self, event: MessageAddedEvent):
        """Before processing a query, retrieve relevant customer context."""
        # 1. Extract user's query
        # 2. Query both namespaces (preferences + semantic)
        # 3. Inject context into the message for the agent

    def save_support_interaction(self, event: AfterInvocationEvent):
        """After agent responds, save the interaction to memory."""
        # 1. Extract user query and agent response
        # 2. Call memory_client.create_event() to save
        # 3. Memory service processes into LTM asynchronously
```

---

### lab_helpers/lab4_runtime.py

**Purpose**: Production-ready entrypoint for AgentCore Runtime.

```python
from bedrock_agentcore.runtime import BedrockAgentCoreApp

# Initialize the AgentCore Runtime App
app = BedrockAgentCoreApp()

@app.entrypoint
async def invoke(payload, context=None):
    """AgentCore Runtime entrypoint function."""

    # 1. Extract data from payload and context
    user_input = payload.get("prompt", "")
    session_id = context.session_id  # Provided by Runtime
    actor_id = payload.get("actor_id", ACTOR_ID)

    # 2. Get JWT token from request headers
    auth_header = context.request_headers.get('Authorization', '')

    # 3. Get Gateway URL from SSM
    gateway_id = get_ssm_parameter("/app/customersupport/agentcore/gateway_id")
    gateway_url = gateway_client.get_gateway(gatewayIdentifier=gateway_id)['gatewayUrl']

    # 4. Create MCP client with auth token
    mcp_client = MCPClient(lambda: streamablehttp_client(
        url=gateway_url,
        headers={"Authorization": auth_header}
    ))

    # 5. Create agent with local + MCP tools
    with mcp_client:
        tools = [get_product_info, get_return_policy, get_technical_support]
                + mcp_client.list_tools_sync()  # Gateway tools

        # 6. Configure memory
        memory_config = AgentCoreMemoryConfig(
            memory_id=memory_id,
            session_id=str(session_id),
            actor_id=actor_id,
            retrieval_config={...}
        )

        # 7. Create and invoke agent
        agent = Agent(
            model=model,
            tools=tools,
            system_prompt=SYSTEM_PROMPT,
            session_manager=AgentCoreMemorySessionManager(memory_config, REGION)
        )

        response = agent(user_input)
        return response.message["content"][0]["text"]

if __name__ == "__main__":
    app.run()  # Start HTTP server on port 8080
```

**What BedrockAgentCoreApp Provides**:
- HTTP server listening on port 8080
- `/invocations` endpoint for requests
- `/ping` endpoint for health checks
- Proper content types and response formats
- Error handling according to AWS standards

---

## Lab 1: Creating a Simple Customer Support Agent Prototype

### Objective
Build a functional customer support agent running locally with embedded tools.

### Architecture
```
┌─────────────────────────────────────────────┐
│              Local Environment              │
│  ┌─────────────────────────────────────┐   │
│  │         Customer Support Agent       │   │
│  │  ┌─────────────────────────────────┐│   │
│  │  │     Claude Haiku 4.5 Model     ││   │
│  │  │        (via Bedrock)           ││   │
│  │  └─────────────────────────────────┘│   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────┐│   │
│  │  │ Return   │ │ Product  │ │ Web  ││   │
│  │  │ Policy   │ │   Info   │ │Search││   │
│  │  └──────────┘ └──────────┘ └──────┘│   │
│  │  ┌──────────────────────────────┐  │   │
│  │  │    Technical Support (KB)    │  │   │
│  │  └──────────────────────────────┘  │   │
│  └─────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

### Step-by-Step Walkthrough

#### Step 1: Install Dependencies
```python
%pip install -U -r requirements.txt -q
```
Key packages: `strands-agents`, `strands-agents-tools`, `boto3`, `ddgs`

#### Step 2: Import Libraries
```python
import boto3
from strands.tools import tool
from ddgs import DDGS
```

#### Step 3: Define Tools with @tool Decorator

The `@tool` decorator from Strands Agents:
- Extracts function signature (name, arguments, types)
- Uses docstring as tool description for the LLM
- Automatically creates tool schema for the model

```python
@tool
def get_return_policy(product_category: str) -> str:
    """Get return policy information for a specific product category.

    Args:
        product_category: Electronics category (e.g., 'smartphones', 'laptops')

    Returns:
        Formatted return policy details
    """
    # Implementation...
```

#### Step 4: Download and Sync Knowledge Base
```python
# Download KB files from S3
s3.download_file(bucket_name, file_name, f"knowledge_base_data/{file_name}")

# Trigger ingestion job
bedrock.start_ingestion_job(knowledgeBaseId=kb_id, dataSourceId=ds_id)
```

#### Step 5: Create the Agent
```python
from strands import Agent
from strands.models import BedrockModel

# Initialize model
model = BedrockModel(
    model_id="global.anthropic.claude-haiku-4-5-20251001-v1:0",
    temperature=0.3,
    region_name=region
)

# Create agent with tools
agent = Agent(
    model=model,
    tools=[get_product_info, get_return_policy, web_search, get_technical_support],
    system_prompt=SYSTEM_PROMPT
)
```

#### Step 6: Test the Agent
```python
# Test return policy
response = agent("What's the return policy for my ThinkPad X1 Carbon?")

# Test troubleshooting
response = agent("My laptop won't turn on, what should I check?")

# Test product recommendations
response = agent("I bought an iPhone 14 last month. It heats up. How do I solve it?")
```

### What Happens During Agent Invocation

1. **User Query** → Agent receives text input
2. **Model Reasoning** → Claude analyzes query and decides which tool(s) to use
3. **Tool Selection** → Model outputs tool_use with name and parameters
4. **Tool Execution** → Strands calls the Python function
5. **Result Processing** → Tool output fed back to model
6. **Response Generation** → Model formulates final response
7. **Output** → Response returned to user

### Limitations Addressed in Later Labs
- Single user, single session only
- No persistent memory
- Tools duplicated per agent instance
- Running locally (not scalable)
- No authentication or access control
- No observability

---

## Lab 2: Personalize Your Agent with Memory

### Objective
Add persistent memory that survives across sessions and extracts customer preferences.

### Architecture
```
┌─────────────────────────────────────────────────────────────┐
│                     AgentCore Memory                         │
│  ┌───────────────────────┐  ┌───────────────────────────┐   │
│  │   Short-Term Memory   │  │    Long-Term Memory       │   │
│  │  (Immediate context)  │  │  ┌─────────────────────┐  │   │
│  └───────────────────────┘  │  │ USER_PREFERENCE     │  │   │
│                              │  │ (extracts prefs)    │  │   │
│                              │  └─────────────────────┘  │   │
│                              │  ┌─────────────────────┐  │   │
│                              │  │ SEMANTIC            │  │   │
│                              │  │ (stores facts)      │  │   │
│                              │  └─────────────────────┘  │   │
│                              └───────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              ↕
┌─────────────────────────────────────────────────────────────┐
│              Customer Support Agent + Memory                 │
│  ┌─────────────────────────────────────────────────────┐   │
│  │         Session Manager (AgentCoreMemorySession)    │   │
│  │   • Retrieves context before each query             │   │
│  │   • Saves interactions after each response          │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Key Concepts

#### Memory Strategies

**USER_PREFERENCE Strategy**:
- Automatically extracts customer preferences from conversations
- Example: "I prefer ThinkPad laptops with 16GB RAM and Linux"
- Stored as structured JSON with categories

**SEMANTIC Strategy**:
- Stores factual information using vector embeddings
- Enables similarity-based retrieval
- Example: "Customer plays competitive FPS games"

#### Namespaces
Logical grouping for multi-tenant isolation:
```
support/customer/{actorId}/preferences  → Customer preferences
support/customer/{actorId}/semantic     → Factual information
```

### Step-by-Step Walkthrough

#### Step 1: Create Memory Resource
```python
from bedrock_agentcore_starter_toolkit.operations.memory.manager import MemoryManager

memory_manager = MemoryManager(region_name=REGION)
memory = memory_manager.get_or_create_memory(
    name="CustomerSupportMemory",
    strategies=[
        {
            "USER_PREFERENCE": {
                "name": "CustomerPreferences",
                "description": "Captures customer preferences and behavior",
                "namespaces": ["support/customer/{actorId}/preferences"]
            }
        },
        {
            "SEMANTIC": {
                "name": "CustomerSupportSemantic",
                "description": "Stores facts from conversations",
                "namespaces": ["support/customer/{actorId}/semantic"]
            }
        }
    ]
)
```

**What Happens**: AgentCore provisions vector databases, processing pipelines, and storage. Takes 2-3 minutes.

#### Step 2: Seed Historical Data (For Demo)
```python
memory_client.create_event(
    memory_id=memory_id,
    actor_id=ACTOR_ID,
    session_id="previous_session",
    messages=[
        ("I need a laptop under $1200 for programming. Prefer 16GB RAM.", "USER"),
        ("I'd suggest ThinkPad E series with great Linux support.", "ASSISTANT"),
    ]
)
```

**Processing Flow**:
1. Messages stored in **Short-Term Memory** immediately
2. **Long-Term Memory** processes asynchronously (20-30 seconds)
3. USER_PREFERENCE extracts: "Budget: $1200, RAM: 16GB, Use: programming"
4. SEMANTIC stores the facts for similarity search

#### Step 3: Retrieve Processed Memories
```python
# Check for processed preferences
memories = memory_client.retrieve_memories(
    memory_id=memory_id,
    namespace=f"support/customer/{ACTOR_ID}/preferences",
    query="laptop requirements"
)
# Returns: [{"preference": "Good Linux compatibility", "categories": ["technology"]}]
```

#### Step 4: Create Agent with Memory Integration
```python
from bedrock_agentcore.memory.integrations.strands.config import AgentCoreMemoryConfig
from bedrock_agentcore.memory.integrations.strands.session_manager import AgentCoreMemorySessionManager

memory_config = AgentCoreMemoryConfig(
    memory_id=memory_id,
    session_id=str(uuid.uuid4()),
    actor_id=ACTOR_ID,
    retrieval_config={
        "support/customer/{actorId}/semantic": RetrievalConfig(top_k=3, relevance_score=0.2),
        "support/customer/{actorId}/preferences": RetrievalConfig(top_k=3, relevance_score=0.2)
    }
)

agent = Agent(
    model=model,
    session_manager=AgentCoreMemorySessionManager(memory_config, REGION),
    tools=[...],
    system_prompt=SYSTEM_PROMPT
)
```

#### Step 5: Test Personalization
```python
# Agent now remembers preferences from seeded data
response = agent("Which headphones would you recommend?")
# → Recommends low-latency headphones for competitive FPS gaming

response = agent("What is my preferred laptop brand and requirements?")
# → "ThinkPad, 16GB RAM, under $1200, good Linux compatibility"
```

### Memory Processing Diagram
```
User Message
     ↓
┌─────────────────────────────────────────┐
│        Session Manager                   │
│  1. Before Query:                        │
│     retrieve_memories() from both        │
│     namespaces                           │
│  2. Inject context into prompt           │
└─────────────────────────────────────────┘
     ↓
Agent Processing (with enriched context)
     ↓
Agent Response
     ↓
┌─────────────────────────────────────────┐
│        Session Manager                   │
│  3. After Response:                      │
│     create_event() with Q&A pair         │
│  4. STM stores immediately               │
│  5. LTM processes asynchronously         │
└─────────────────────────────────────────┘
```

---

## Lab 3: Scale with AgentCore Gateway and Identity

### Objective
Centralize tools using AgentCore Gateway with secure JWT authentication.

### Architecture
```
┌────────────────────────────────────────────────────────────────────────┐
│                         AgentCore Gateway                               │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                    MCP Server Endpoint                            │  │
│  │   https://{gateway-id}.gateway.bedrock-agentcore.{region}.aws.com │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                              │                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │              Lambda Target (LambdaUsingSDK)                       │  │
│  │  ┌─────────────────────┐  ┌─────────────────────┐                │  │
│  │  │ check_warranty_status│  │     web_search     │                │  │
│  │  │   (DynamoDB query)  │  │   (DDGS API)       │                │  │
│  │  └─────────────────────┘  └─────────────────────┘                │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                              │                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │              Inbound Authorization                                │  │
│  │   JWT Validator → Cognito Discovery URL → Allowed Clients        │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
                              ↕
┌────────────────────────────────────────────────────────────────────────┐
│                     Customer Support Agent                              │
│  ┌──────────────────┐  ┌──────────────────┐  ┌─────────────────────┐  │
│  │  Local Tools     │  │   MCP Client     │  │    Memory           │  │
│  │  - product_info  │  │  (Gateway tools) │  │  (AgentCore)        │  │
│  │  - return_policy │  │  - warranty      │  │                     │  │
│  │  - tech_support  │  │  - web_search    │  │                     │  │
│  └──────────────────┘  └──────────────────┘  └─────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
```

### Key Concepts

#### Model Context Protocol (MCP)
- Open protocol for standardizing tool/context provision to LLMs
- AgentCore Gateway exposes tools as MCP-compatible endpoints
- Any MCP client can connect and use the tools

#### Why Gateway?
| Before (Lab 1-2) | After (Lab 3+) |
|------------------|----------------|
| Tools duplicated per agent | Centralized, reusable tools |
| No access control | JWT-based authentication |
| Hard to maintain | Update once, all agents updated |
| Can't share enterprise APIs | Lambda integration for existing APIs |

### Step-by-Step Walkthrough

#### Step 1: Define Tool Schema
```json
// prerequisite/lambda/api_spec.json
[
    {
        "name": "check_warranty_status",
        "description": "Check the warranty status using serial number",
        "inputSchema": {
            "type": "object",
            "properties": {
                "serial_number": {"type": "string"},
                "customer_email": {"type": "string"}
            },
            "required": ["serial_number"]
        }
    },
    {
        "name": "web_search",
        "description": "Search the web using DuckDuckGo",
        "inputSchema": {
            "type": "object",
            "properties": {
                "keywords": {"type": "string"},
                "region": {"type": "string"},
                "max_results": {"type": "integer"}
            },
            "required": ["keywords"]
        }
    }
]
```

#### Step 2: Create Gateway with JWT Auth
```python
# Get Cognito config for authentication
cognito_config = get_or_create_cognito_pool(refresh_token=True)

auth_config = {
    "customJWTAuthorizer": {
        "allowedClients": [cognito_config["client_id"]],
        "discoveryUrl": cognito_config["discovery_url"]  # OIDC discovery
    }
}

# Create gateway
create_response = gateway_client.create_gateway(
    name="customersupport-gw",
    roleArn=get_ssm_parameter("/app/customersupport/agentcore/gateway_iam_role"),
    protocolType="MCP",
    authorizerType="CUSTOM_JWT",
    authorizerConfiguration=auth_config
)
```

#### Step 3: Add Lambda Target
```python
lambda_target_config = {
    "mcp": {
        "lambda": {
            "lambdaArn": get_ssm_parameter("/app/customersupport/agentcore/lambda_arn"),
            "toolSchema": {"inlinePayload": api_spec}  # Tool definitions
        }
    }
}

gateway_client.create_gateway_target(
    gatewayIdentifier=gateway_id,
    name="LambdaUsingSDK",
    targetConfiguration=lambda_target_config,
    credentialProviderConfigurations=[{"credentialProviderType": "GATEWAY_IAM_ROLE"}]
)
```

#### Step 4: Create MCP Client
```python
from strands.tools.mcp import MCPClient
from mcp.client.streamable_http import streamablehttp_client

mcp_client = MCPClient(
    lambda: streamablehttp_client(
        gateway["gateway_url"],
        headers={"Authorization": f"Bearer {cognito_config['bearer_token']}"}
    )
)
```

#### Step 5: Use Gateway Tools in Agent
```python
with mcp_client:
    # Get tools from gateway
    gateway_tools = mcp_client.list_tools_sync()

    # Combine local + gateway tools
    tools = [get_product_info, get_return_policy, get_technical_support] + gateway_tools

    agent = Agent(
        model=model,
        tools=tools,
        session_manager=AgentCoreMemorySessionManager(memory_config, REGION),
        system_prompt=SYSTEM_PROMPT
    )
```

### Authentication Flow
```
1. Client authenticates with Cognito → Gets JWT access token
2. Client calls Gateway with Authorization: Bearer {token}
3. Gateway validates JWT:
   - Checks signature against Cognito keys
   - Verifies client_id is in allowed list
   - Checks token expiration
4. If valid → Invoke Lambda target
5. Lambda executes tool → Returns result
```

---

## Lab 4: Deploy to Production with AgentCore Runtime

### Objective
Deploy the agent to a managed, scalable runtime with observability.

### Architecture
```
┌──────────────────────────────────────────────────────────────────────────┐
│                        AgentCore Runtime                                  │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │  Runtime Endpoint: https://{runtime-id}.runtime.bedrock-agentcore  │  │
│  │                                                                     │  │
│  │  ┌──────────────────────────────────────────────────────────────┐  │  │
│  │  │              Docker Container (ARM64)                        │  │  │
│  │  │  ┌────────────────────────────────────────────────────────┐  │  │  │
│  │  │  │  BedrockAgentCoreApp                                   │  │  │  │
│  │  │  │    @app.entrypoint → invoke(payload, context)          │  │  │  │
│  │  │  │                                                         │  │  │  │
│  │  │  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────┐   │  │  │  │
│  │  │  │  │ Local Tools │ │ MCP Client  │ │ Memory Config   │   │  │  │  │
│  │  │  │  │ + Gateway   │ │ (Gateway)   │ │ (AgentCore)     │   │  │  │  │
│  │  │  │  └─────────────┘ └─────────────┘ └─────────────────┘   │  │  │  │
│  │  │  └────────────────────────────────────────────────────────┘  │  │  │
│  │  └──────────────────────────────────────────────────────────────┘  │  │
│  │                                                                     │  │
│  │  Auto-scaling │ Health Checks │ Session Management │ JWT Auth       │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │                    AgentCore Observability                          │  │
│  │   CloudWatch Logs │ X-Ray Traces │ GenAI Dashboard │ Metrics       │  │
│  └────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

### Key Concepts

#### BedrockAgentCoreApp
The Runtime SDK provides a simple decorator-based pattern:

```python
from bedrock_agentcore.runtime import BedrockAgentCoreApp

app = BedrockAgentCoreApp()

@app.entrypoint
async def invoke(payload, context=None):
    """Entry point for all invocations."""
    # payload: JSON body from request
    # context: Runtime context with session_id, request_headers, etc.
    return response_text

if __name__ == "__main__":
    app.run()  # Starts HTTP server
```

**Automatically Provides**:
- HTTP server on port 8080
- `/invocations` endpoint
- `/ping` health check
- Session ID generation/management
- Header propagation

#### Deployment Process
```
1. Configure → Generate Dockerfile + config
2. Build    → CodeBuild creates ARM64 image
3. Push     → Image pushed to ECR
4. Deploy   → Runtime pulls image, creates endpoint
5. Ready    → Endpoint accepts requests
```

### Step-by-Step Walkthrough

#### Step 1: Create Runtime Entry Point
The key changes from local agent (only 4 lines added):

```python
from bedrock_agentcore.runtime import BedrockAgentCoreApp  # LINE 1

app = BedrockAgentCoreApp()  # LINE 2

@app.entrypoint  # LINE 3
async def invoke(payload, context=None):
    user_input = payload.get("prompt", "")
    session_id = context.session_id  # Runtime provides this
    auth_header = context.request_headers.get('Authorization', '')

    # ... create agent and invoke ...
    return response.message["content"][0]["text"]

if __name__ == "__main__":
    app.run()  # LINE 4
```

#### Step 2: Configure Deployment
```python
from bedrock_agentcore_starter_toolkit import Runtime

runtime = Runtime()
runtime.configure(
    entrypoint="lab_helpers/lab4_runtime.py",
    execution_role=execution_role_arn,
    auto_create_ecr=True,
    requirements_file="requirements.txt",
    agent_name="customer_support_agent",
    authorizer_configuration={
        "customJWTAuthorizer": {
            "allowedClients": [client_id],
            "discoveryUrl": discovery_url
        }
    },
    request_header_configuration={
        "requestHeaderAllowlist": ["Authorization"]  # Pass JWT to agent
    }
)
```

**Generated Files**:
- `Dockerfile`: Container definition
- `.bedrock_agentcore.yaml`: Deployment config
- `.dockerignore`: Build exclusions

#### Step 3: Launch
```python
launch_result = runtime.launch(env_vars={"MEMORY_ID": memory_id})
# agent_arn: arn:aws:bedrock-agentcore:{region}:{account}:runtime/{id}
```

**What Happens**:
1. Source code uploaded to S3
2. CodeBuild project created (ARM64)
3. Docker image built and pushed to ECR
4. Runtime creates agent with image
5. Endpoint provisioned and becomes READY

#### Step 4: Invoke Deployed Agent
```python
# Get fresh access token
access_token = get_or_create_cognito_pool(refresh_token=True)

# Invoke with session continuity
response = runtime.invoke(
    {"prompt": "What tools do you have?", "actor_id": ACTOR_ID},
    bearer_token=access_token["bearer_token"],
    session_id=str(uuid.uuid4())
)
```

### Observability

AgentCore automatically instruments with OpenTelemetry:

```
CloudWatch GenAI Observability Dashboard:
├── Agents → List of deployed agents
├── Sessions → Conversations grouped by session_id
├── Traces → Full request flow visualization
│   ├── Request received
│   ├── Tool invocations
│   ├── Memory operations
│   ├── Model calls
│   └── Response sent
└── Metrics → Latency, success rate, token usage
```

---

## Lab 5: AgentCore Evaluations for Quality Monitoring

### Objective
Set up continuous quality monitoring using built-in evaluators.

### Architecture
```
┌────────────────────────────────────────────────────────────────────────┐
│                      AgentCore Evaluations                              │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                  Online Evaluation Config                         │  │
│  │                                                                   │  │
│  │  Sampling: 100% of sessions                                       │  │
│  │                                                                   │  │
│  │  Evaluators:                                                      │  │
│  │  ├── Builtin.GoalSuccessRate  (Did agent achieve user's goal?)   │  │
│  │  ├── Builtin.Correctness      (Is information accurate?)         │  │
│  │  └── Builtin.ToolSelectionAccuracy (Right tools used?)          │  │
│  │                                                                   │  │
│  │  Data Source: CloudWatch logs from Runtime                        │  │
│  │  Output: /aws/bedrock-agentcore/evaluations/results/{config-id}  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│                              ↓                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │               CloudWatch Dashboard                                │  │
│  │                                                                   │  │
│  │  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐   │  │
│  │  │ Goal Success    │  │   Correctness   │  │ Tool Selection  │   │  │
│  │  │    Rate: 94%    │  │     Score: 87%  │  │   Accuracy: 91% │   │  │
│  │  └─────────────────┘  └─────────────────┘  └─────────────────┘   │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
```

### Built-in Evaluators

| Evaluator | What It Measures | Low Score Indicates |
|-----------|------------------|---------------------|
| **GoalSuccessRate** | Did agent achieve user's goal? | Unmet needs, incomplete responses |
| **Correctness** | Is information factually accurate? | Wrong facts, outdated info |
| **ToolSelectionAccuracy** | Were appropriate tools used? | Wrong tools, missed tool usage |

### Step-by-Step Walkthrough

#### Step 1: Create Evaluation Config
```python
from bedrock_agentcore_starter_toolkit import Evaluation

eval_client = Evaluation(region=region)

response = eval_client.create_online_config(
    agent_id=agent_id,
    config_name="customer_support_agent_eval",
    sampling_rate=100,  # Evaluate 100% of sessions
    evaluator_list=[
        "Builtin.GoalSuccessRate",
        "Builtin.Correctness",
        "Builtin.ToolSelectionAccuracy"
    ],
    auto_create_execution_role=True
)
```

#### Step 2: Generate Test Interactions
```python
# Different scenarios to test
test_prompts = [
    "What are the specifications for laptops?",  # Product info
    "My laptop won't start up. Help!",           # Technical support
    "What's your return policy for smartphones?", # Return policy
    "Check warranty for serial MNO33333333"       # Warranty check
]

for prompt in test_prompts:
    response = runtime.invoke(
        {"prompt": prompt},
        bearer_token=access_token,
        session_id=str(uuid.uuid4())
    )
```

#### Step 3: View Results in Dashboard

Navigate to: CloudWatch → GenAI Observability → Bedrock AgentCore

- **Agents tab**: See evaluation scores per agent
- **Sessions tab**: Individual session evaluations
- **Traces tab**: Detailed trace with evaluation annotations

### Using Evaluation Results

**Low Goal Success Rate**:
- Refine system prompt
- Improve tool descriptions
- Add training examples

**Low Correctness**:
- Update knowledge base
- Improve tool responses
- Add fact-checking

**Low Tool Selection**:
- Better tool descriptions
- Clearer parameter schemas
- Add examples to system prompt

---

## Lab 6: Build a Customer-Facing Frontend

### Objective
Create a Streamlit web application for customers to interact with the agent.

### Architecture
```
┌────────────────────────────────────────────────────────────────────────┐
│                    Streamlit Application                                │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  main.py                                                          │  │
│  │  ├── CognitoAuthenticator → Login/Logout                         │  │
│  │  ├── Session State → messages, session_id, auth tokens           │  │
│  │  └── Chat Interface → st.chat_message, st.chat_input             │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                              │                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  chat.py                                                          │  │
│  │  ├── ChatManager → Endpoint management                           │  │
│  │  └── invoke_endpoint_streaming() → Real-time response streaming  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                              │                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  chat_utils.py                                                    │  │
│  │  ├── make_urls_clickable() → Markdown formatting                 │  │
│  │  └── get_ssm_parameter() → AWS config retrieval                  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────────────────┐
│                    AgentCore Runtime Endpoint                           │
│  Authentication: JWT Bearer Token                                       │
│  Session ID: Passed per request                                         │
│  Streaming: Server-sent events                                          │
└────────────────────────────────────────────────────────────────────────┘
```

### Key Components

#### Authentication (main.py)
```python
from streamlit_cognito_auth import CognitoAuthenticator

# Load Cognito config from Secrets Manager
secret = get_customer_support_secret()

authenticator = CognitoAuthenticator(
    pool_id=secret["pool_id"],
    app_client_id=secret["client_id"],
    app_client_secret=secret["client_secret"]
)

is_logged_in = authenticator.login()
if not is_logged_in:
    st.stop()  # Block access until logged in
```

#### Chat Interface
```python
# Display chat history
for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.markdown(message["content"])

# Handle new input
if prompt := st.chat_input("What is up?"):
    # Display user message
    with st.chat_message("user"):
        st.markdown(prompt)

    # Invoke agent with streaming
    for chunk in invoke_endpoint_streaming(
        agent_arn=st.session_state["agent_arn"],
        payload=json.dumps({"prompt": prompt}),
        session_id=st.session_state["session_id"],
        bearer_token=st.session_state["auth_access_token"]
    ):
        accumulated_response += chunk
        message_placeholder.markdown(accumulated_response)
```

#### Context Window Management
```python
CONTEXT_WINDOW = 10  # Last 10 turns

def build_context(messages, context_window=CONTEXT_WINDOW):
    """Build conversation context for the agent."""
    history = messages[-context_window * 2:]  # User + assistant pairs
    context = ""
    for msg in history:
        role = "User" if msg["role"] == "user" else "Assistant"
        context += f"{role}: {msg['content']}\n"
    return context
```

### Features

| Feature | Implementation |
|---------|----------------|
| **Authentication** | Cognito login with JWT tokens |
| **Chat History** | Stored in `st.session_state.messages` |
| **Streaming** | Real-time response display |
| **Session Continuity** | Same session_id across refreshes |
| **Response Timing** | Shows elapsed time per response |
| **URL Formatting** | Clickable links in responses |

### Running the Frontend
```bash
cd lab_helpers/lab5_frontend/
streamlit run main.py
```

Access at: `http://localhost:8501`

---

## Lab 7: Cleanup

### Resources Deleted

| Resource Type | What's Deleted |
|---------------|----------------|
| **Memory** | AgentCore Memory resource |
| **Runtime** | Agent runtime + ECR repository |
| **Gateway** | Gateway + all targets |
| **Security** | Execution roles, Cognito pool, secrets |
| **Observability** | CloudWatch log groups |
| **Local Files** | Dockerfile, config files |

### Cleanup Order

```python
# 1. Memory
agentcore_memory_cleanup(memory_id)

# 2. Runtime (must be before Gateway if interconnected)
runtime_resource_cleanup(runtime_arn)

# 3. Gateway
gateway_target_cleanup(gateway_id)

# 4. Security
delete_agentcore_runtime_execution_role()
delete_ssm_parameter("/app/customersupport/agentcore/runtime_arn")
cleanup_cognito_resources(pool_id)
delete_customer_support_secret()

# 5. Observability
delete_observability_resources()

# 6. Local files
local_file_cleanup()
```

---

## Architecture Evolution Summary

### Lab 1: Prototype
```
[Local Python] → [Bedrock API] → [Claude Model]
     │
     └── [Local Tools]
```

### Lab 2: + Memory
```
[Local Python] → [Bedrock API] → [Claude Model]
     │
     ├── [Local Tools]
     │
     └── [AgentCore Memory] ←→ [Vector DB + Processing]
              │
              └── [DynamoDB for STM]
```

### Lab 3: + Gateway
```
[Local Python] → [Bedrock API] → [Claude Model]
     │
     ├── [Local Tools]
     │
     ├── [AgentCore Memory]
     │
     └── [AgentCore Gateway] → [Lambda] → [DynamoDB]
              │
              └── [Cognito JWT Auth]
```

### Lab 4: + Runtime
```
[AgentCore Runtime (Container)]
     │
     ├── [BedrockAgentCoreApp]
     │         │
     │         ├── [Local Tools]
     │         ├── [MCP Client → Gateway]
     │         └── [Memory Session Manager]
     │
     ├── [Observability] → [CloudWatch + X-Ray]
     │
     └── [Auto-scaling + Health Checks]
```

### Lab 5: + Evaluations
```
[Runtime + Gateway + Memory]
     │
     └── [CloudWatch Logs] → [Evaluations Service]
                                   │
                                   ├── GoalSuccessRate
                                   ├── Correctness
                                   └── ToolSelectionAccuracy
                                           │
                                           └── [Dashboard + Alerts]
```

### Lab 6: + Frontend
```
[Streamlit App] ←→ [Cognito Auth]
     │
     └── [AgentCore Runtime] ←→ [Gateway] ←→ [Lambda]
              │
              └── [Memory] ←→ [Evaluations]
```

---

## Quick Reference

### Key SSM Parameters
```
/app/customersupport/agentcore/
├── gateway_id
├── gateway_arn
├── gateway_url
├── runtime_arn
├── memory_id
├── client_id
├── pool_id
├── cognito_discovery_url
├── lambda_arn
├── gateway_iam_role
└── runtime_iam_role
```

### Model Used
```
Model ID: global.anthropic.claude-haiku-4-5-20251001-v1:0
Temperature: 0.3
Provider: Amazon Bedrock
```

### Key Libraries
```
strands-agents          # Agent framework
strands-agents-tools    # Tool integrations
bedrock-agentcore       # AgentCore SDK
bedrock-agentcore-starter-toolkit  # Deployment helpers
boto3                   # AWS SDK
streamlit              # Frontend framework
ddgs                   # DuckDuckGo search
```

### Ports
```
8080  - AgentCore Runtime (internal)
8501  - Streamlit frontend
```

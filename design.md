# Design Document: eCommerce AI Analytics Platform

## Overview

The eCommerce AI Analytics Platform is a comprehensive, cloud-native solution built on AWS that provides five integrated AI-powered systems for retail intelligence, demand forecasting, compliance monitoring, AI assistance, and global market analysis. The platform features a unified React frontend, serverless authentication, continuous data replication from on-premise MySQL to AWS S3, automated data quality processing, and Athena-based analytics.

### System Names and Purposes

1. **Market Intelligence Hub** - Market intelligence, forecasting, and analytics
2. **Demand Insights Engine** - Customer insights, demand forecasting, pricing intelligence
3. **Compliance Guardian** - Risk analysis, compliance monitoring, document understanding
4. **Retail Copilot** - AI assistant for retail teams, marketplaces, and small businesses
5. **Global Market Pulse** - Global and regional market trends and price analysis

### Key Design Principles

- **Serverless-First**: Leverage AWS Lambda, Athena, and managed services to minimize operational overhead
- **Event-Driven**: Use S3 events and EventBridge for automated data pipeline orchestration
- **Separation of Concerns**: Clear boundaries between data ingestion, processing, storage, and analytics
- **Extensibility**: Design for easy addition of new systems without infrastructure changes
- **Security by Default**: Encryption at rest and in transit, least-privilege access, credential rotation

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "On-Premise"
        MySQL[(MySQL DB<br/>172.20.10.2:3306)]
    end
    
    subgraph "AWS Cloud"
        subgraph "Data Ingestion Layer"
            DMS[AWS DMS<br/>CDC Replication]
            S3Raw[S3 Raw Buckets<br/>system/schema/table-raw]
        end
        
        subgraph "Data Processing Layer"
            EventBridge1[EventBridge<br/>S3 Events]
            Batch1[AWS Batch<br/>Validation Job]
            S3Curated[S3 Curated Buckets<br/>system/schema/bucket-curated]
            EventBridge2[EventBridge<br/>S3 Events]
            Batch2[AWS Batch<br/>Transform Job]
            S3Prod[S3 Prod Buckets<br/>system/schema/bucket-prod]
        end
        
        subgraph "Data Catalog Layer"
            Crawler[Glue Crawler]
            Catalog[Glue Data Catalog]
            Athena[Amazon Athena]
        end
        
        subgraph "Application Layer"
            APIGateway[API Gateway]
            AuthLambda[Auth Lambda<br/>Java]
            AnalyticsLambda[Analytics Lambda<br/>Python]
        end
        
        subgraph "Frontend"
            React[React SPA<br/>Multi-Dashboard UI]
        end
        
        subgraph "Security & Monitoring"
            Secrets[Secrets Manager]
            IAM[IAM Roles & Policies]
            CloudWatch[CloudWatch Logs & Metrics]
        end
    end
    
    MySQL -->|CDC| DMS
    DMS -->|Parquet/CSV| S3Raw
    S3Raw -->|Event| EventBridge1
    EventBridge1 -->|Trigger| Batch1
    Batch1 -->|Validated Data| S3Curated
    S3Curated -->|Event| EventBridge2
    EventBridge2 -->|Trigger| Batch2
    Batch2 -->|Transformed Data| S3Prod
    S3Prod -->|Scan| Crawler
    Crawler -->|Register| Catalog
    Catalog -->|Query| Athena
    
    React -->|HTTPS| APIGateway
    APIGateway -->|Auth| AuthLambda
    APIGateway -->|Analytics| AnalyticsLambda
    AnalyticsLambda -->|Query| Athena
    
    AuthLambda -.->|Read| Secrets
    Batch1 -.->|Read| Secrets
    Batch2 -.->|Read| Secrets
```

### Data Flow

1. **Ingestion**: DMS continuously replicates changes from on-premise MySQL to S3 raw buckets using CDC
2. **Validation**: S3 events trigger AWS Batch jobs that validate, deduplicate, and check compliance
3. **Curation**: Validated data is written to curated buckets in Parquet format
4. **Transformation**: S3 events trigger transformation jobs that prepare analyst-ready data
5. **Production**: Transformed data is written to production buckets with optimized partitioning
6. **Cataloging**: Glue Crawlers scan production buckets and register tables in Glue Data Catalog
7. **Querying**: Athena queries data through Glue Catalog for analytics and reporting
8. **Consumption**: Python analytics services query Athena and serve results through API Gateway


## Components and Interfaces

### 1. Data Migration Platform

#### DMS Replication Instance

**Purpose**: Continuously replicate data from on-premise MySQL to S3

**Configuration**:
- Instance class: `dms.c5.xlarge` (adjustable based on load)
- Multi-AZ: Enabled for high availability
- Storage: 200 GB with auto-scaling
- VPC: Private subnet with NAT gateway for on-premise connectivity

**Source Endpoint**:
```json
{
  "EndpointType": "source",
  "EngineName": "mysql",
  "ServerName": "172.20.10.2",
  "Port": 3306,
  "Username": "dms_remote",
  "Password": "${SECRET:onprem-mysql-password}",
  "DatabaseName": "ecommerce",
  "SslMode": "require"
}
```

**Target Endpoint**:
```json
{
  "EndpointType": "target",
  "EngineName": "s3",
  "S3Settings": {
    "BucketName": "${system-name}-raw",
    "BucketFolder": "${schema-name}/${table-name}-raw",
    "DataFormat": "parquet",
    "CompressionType": "gzip",
    "EnableStatistics": true,
    "CdcPath": "cdc",
    "TimestampColumnName": "dms_timestamp"
  }
}
```

**Replication Task**:
- Migration type: `full-load-and-cdc`
- CDC start mode: `Enable CDC`
- Target table preparation: `DO_NOTHING` (preserve existing data)
- LOB mode: `LIMITED_LOB_MODE` with max size 32 MB
- Validation: Enabled
- CloudWatch logging: Enabled


#### S3 Bucket Structure

**Bucket Naming Convention**:
- Raw: `{system-name}-raw-{aws-account-id}`
- Curated: `{system-name}-curated-{aws-account-id}`
- Prod: `{system-name}-prod-{aws-account-id}`

**Folder Structure**:
```
{system-name}-raw-{account-id}/
├── {schema-name}/
│   ├── {table-name}-raw/
│   │   ├── year=2025/
│   │   │   ├── month=01/
│   │   │   │   ├── day=16/
│   │   │   │   │   ├── data-001.parquet
│   │   │   │   │   └── data-002.parquet

{system-name}-curated-{account-id}/
├── {schema-name}/
│   ├── {bucket-name}-curated/
│   │   ├── year=2025/
│   │   │   ├── month=01/
│   │   │   │   └── data.parquet

{system-name}-prod-{account-id}/
├── {schema-name}/
│   ├── {bucket-name}-prod/
│   │   ├── year=2025/
│   │   │   ├── month=01/
│   │   │   │   └── data.parquet
```

**Bucket Policies**:
- Encryption: AES-256 (SSE-S3) or KMS
- Versioning: Enabled for curated and prod buckets
- Lifecycle: Move raw data to Glacier after 90 days
- Access logging: Enabled
- Block public access: All enabled


### 2. Data Processing Pipeline

#### Raw to Curated Processing (Python Job)

**Purpose**: Validate, deduplicate, and ensure compliance of raw data

**Trigger**: S3 event notification when new objects are created in raw buckets

**Processing Logic**:

```python
# Pseudocode for raw-to-curated processing
def process_raw_to_curated(s3_event):
    # Extract bucket and key from event
    bucket = s3_event['bucket']
    key = s3_event['key']
    
    # Parse system, schema, table from key
    system, schema, table = parse_s3_key(key)
    
    # Read raw data
    df = read_parquet_from_s3(bucket, key)
    
    # Data quality validation
    validation_results = validate_data_quality(df, get_schema_rules(system, schema, table))
    if not validation_results.passed:
        log_validation_errors(validation_results.errors)
        send_alert(validation_results.errors)
        return
    
    # Deduplication
    df_deduped = deduplicate_records(df, get_primary_keys(system, schema, table))
    
    # Compliance checks
    compliance_results = check_compliance(df_deduped, ['PCI_DSS', 'ECOMMERCE'])
    if not compliance_results.passed:
        df_deduped = mask_sensitive_fields(df_deduped, compliance_results.sensitive_fields)
    
    # Determine curated bucket name (may combine multiple tables)
    curated_bucket_name = determine_curated_bucket(system, schema, table)
    
    # Write to curated bucket
    write_parquet_to_s3(df_deduped, f"{system}-curated", f"{schema}/{curated_bucket_name}-curated")
    
    # Log metrics
    log_processing_metrics(len(df), len(df_deduped), validation_results, compliance_results)
```

**Validation Rules**:
- Schema validation: Check column names, data types, nullable constraints
- Range validation: Numeric fields within expected ranges
- Format validation: Email, phone, date formats
- Referential integrity: Foreign key constraints
- Business rules: Order total = sum(order_items), inventory >= 0

**Deduplication Strategy**:
- Identify duplicates by primary key
- Keep most recent record based on `dms_timestamp`
- Log duplicate count and keys for audit

**Compliance Checks**:
- PCI DSS: Mask credit card numbers, CVV
- GDPR: Flag PII fields for encryption
- eCommerce: Validate price > 0, quantity > 0


#### Curated to Production Processing (Python Job)

**Purpose**: Transform curated data into analyst-ready format with optimizations

**Trigger**: S3 event notification when new objects are created in curated buckets

**Processing Logic**:

```python
# Pseudocode for curated-to-prod processing
def process_curated_to_prod(s3_event):
    # Extract bucket and key from event
    bucket = s3_event['bucket']
    key = s3_event['key']
    
    # Parse system, schema, bucket_name from key
    system, schema, bucket_name = parse_s3_key(key)
    
    # Read curated data
    df = read_parquet_from_s3(bucket, key)
    
    # Apply transformations
    df_transformed = apply_transformations(df, get_transformation_rules(system, schema, bucket_name))
    
    # Optimize for Athena
    df_optimized = optimize_for_athena(df_transformed)
    
    # Partition by date
    df_partitioned = partition_by_date(df_optimized, partition_column='created_date')
    
    # Write to prod bucket with partitioning
    write_parquet_to_s3_partitioned(
        df_partitioned,
        f"{system}-prod",
        f"{schema}/{bucket_name}-prod",
        partition_cols=['year', 'month', 'day']
    )
    
    # Trigger Glue Crawler
    trigger_glue_crawler(f"{system}-{schema}-crawler")
```

**Transformations**:
- Denormalization: Join related tables for query performance
- Aggregations: Pre-compute common metrics (daily sales, customer totals)
- Derived columns: Calculate fields like `order_age_days`, `customer_lifetime_value`
- Type conversions: Ensure Athena-compatible data types

**Athena Optimizations**:
- Convert to Parquet with Snappy compression
- Partition by date (year/month/day) for time-based queries
- Sort by frequently filtered columns
- Limit file size to 128-512 MB for optimal query performance


### 3. AWS Batch Configuration

**Compute Environment**:
- Type: `MANAGED`
- Compute resources: `FARGATE` or `EC2` (EC2 for large jobs)
- Instance types: `c5.xlarge`, `c5.2xlarge` (compute-optimized)
- Min vCPUs: 0
- Max vCPUs: 256
- Desired vCPUs: 0 (scale to zero when idle)

**Job Queue**:
- Priority: 1
- State: `ENABLED`
- Compute environments: Link to compute environment above

**Job Definition** (Raw to Curated):
```json
{
  "jobDefinitionName": "raw-to-curated-processor",
  "type": "container",
  "containerProperties": {
    "image": "${AWS_ACCOUNT}.dkr.ecr.${AWS_REGION}.amazonaws.com/data-processor:latest",
    "vcpus": 4,
    "memory": 8192,
    "command": ["python", "raw_to_curated.py"],
    "jobRoleArn": "${JOB_ROLE_ARN}",
    "executionRoleArn": "${EXECUTION_ROLE_ARN}",
    "environment": [
      {"name": "AWS_REGION", "value": "${AWS_REGION}"},
      {"name": "LOG_LEVEL", "value": "INFO"}
    ]
  },
  "retryStrategy": {
    "attempts": 3,
    "evaluateOnExit": [
      {"action": "RETRY", "onStatusReason": "Task failed to start"},
      {"action": "EXIT", "onStatusReason": "Essential container exited"}
    ]
  },
  "timeout": {
    "attemptDurationSeconds": 3600
  }
}
```

**Job Definition** (Curated to Prod):
- Similar to above but with command: `["python", "curated_to_prod.py"]`
- Timeout: 1800 seconds (30 minutes)


### 4. AWS Glue Configuration

#### Glue Databases

One database per system:
- `market_intelligence_hub`
- `demand_insights_engine`
- `compliance_guardian`
- `retail_copilot`
- `global_market_pulse`

#### Glue Tables

Tables registered by crawlers with naming: `{schema}_{table}_prod`

Example:
- Database: `market_intelligence_hub`
- Table: `ecommerce_orders_prod`
- Location: `s3://market-intelligence-hub-prod-{account}/ecommerce/orders-prod/`

#### Glue Crawlers

**Configuration**:
```json
{
  "Name": "market-intelligence-hub-crawler",
  "Role": "${GLUE_CRAWLER_ROLE_ARN}",
  "DatabaseName": "market_intelligence_hub",
  "Targets": {
    "S3Targets": [
      {
        "Path": "s3://market-intelligence-hub-prod-${ACCOUNT}/",
        "Exclusions": []
      }
    ]
  },
  "SchemaChangePolicy": {
    "UpdateBehavior": "UPDATE_IN_DATABASE",
    "DeleteBehavior": "LOG"
  },
  "Configuration": "{\"Version\":1.0,\"Grouping\":{\"TableGroupingPolicy\":\"CombineCompatibleSchemas\"}}",
  "Schedule": "cron(0 */6 * * ? *)"
}
```

**Crawler Behavior**:
- Run on-demand when triggered by Lambda after prod data write
- Run on schedule every 6 hours as backup
- Update schema if changes detected
- Log deleted tables but don't remove from catalog


### 5. Amazon Athena Configuration

**Workgroup**:
```json
{
  "Name": "ecommerce-analytics",
  "Configuration": {
    "ResultConfigurationUpdates": {
      "OutputLocation": "s3://athena-query-results-${ACCOUNT}/",
      "EncryptionConfiguration": {
        "EncryptionOption": "SSE_S3"
      }
    },
    "EnforceWorkGroupConfiguration": true,
    "PublishCloudWatchMetricsEnabled": true,
    "BytesScannedCutoffPerQuery": 10737418240,
    "RequesterPaysEnabled": false
  },
  "Description": "Workgroup for eCommerce analytics queries"
}
```

**Query Optimization**:
- Use partitioning in WHERE clauses: `WHERE year=2025 AND month=1`
- Use columnar format (Parquet) for selective column reads
- Use CTAS (Create Table As Select) for complex transformations
- Use views for commonly used joins
- Limit result set size with LIMIT clause

**Example Query**:
```sql
-- Query orders for a specific date range
SELECT 
    order_id,
    customer_id,
    order_total,
    order_date
FROM market_intelligence_hub.ecommerce_orders_prod
WHERE year = 2025 
    AND month = 1 
    AND day BETWEEN 1 AND 15
    AND order_status = 'completed'
ORDER BY order_date DESC
LIMIT 1000;
```


### 6. Authentication Service (Java Lambda)

**Purpose**: Handle user registration, login, and password recovery

**API Endpoints**:

1. **POST /auth/register**
   - Input: `{ "email": "user@example.com", "password": "SecurePass123!", "name": "John Doe" }`
   - Output: `{ "userId": "uuid", "message": "Registration successful" }`
   - Validation: Email format, password strength (min 8 chars, uppercase, lowercase, number, special char)

2. **POST /auth/login**
   - Input: `{ "email": "user@example.com", "password": "SecurePass123!" }`
   - Output: `{ "token": "jwt-token", "userId": "uuid", "name": "John Doe", "expiresIn": 3600 }`
   - Returns JWT token valid for 1 hour

3. **POST /auth/forgot-password**
   - Input: `{ "email": "user@example.com" }`
   - Output: `{ "message": "Password reset email sent" }`
   - Sends email with reset token

4. **POST /auth/reset-password**
   - Input: `{ "token": "reset-token", "newPassword": "NewSecurePass123!" }`
   - Output: `{ "message": "Password reset successful" }`

**JWT Token Structure**:
```json
{
  "sub": "user-uuid",
  "email": "user@example.com",
  "name": "John Doe",
  "iat": 1705392000,
  "exp": 1705395600,
  "iss": "ecommerce-ai-platform"
}
```

**Implementation**:
```java
// Pseudocode for authentication service
public class AuthHandler implements RequestHandler<APIGatewayProxyRequestEvent, APIGatewayProxyResponseEvent> {
    
    private final DynamoDBClient dynamoDb;
    private final SecretsManagerClient secretsManager;
    private final SESClient ses;
    
    public APIGatewayProxyResponseEvent handleRequest(APIGatewayProxyRequestEvent request, Context context) {
        String path = request.getPath();
        String method = request.getHttpMethod();
        
        if (path.equals("/auth/register") && method.equals("POST")) {
            return handleRegister(request);
        } else if (path.equals("/auth/login") && method.equals("POST")) {
            return handleLogin(request);
        } else if (path.equals("/auth/forgot-password") && method.equals("POST")) {
            return handleForgotPassword(request);
        } else if (path.equals("/auth/reset-password") && method.equals("POST")) {
            return handleResetPassword(request);
        }
        
        return createResponse(404, "Not Found");
    }
    
    private APIGatewayProxyResponseEvent handleLogin(APIGatewayProxyRequestEvent request) {
        LoginRequest loginReq = parseBody(request.getBody(), LoginRequest.class);
        
        // Retrieve user from DynamoDB
        User user = getUserByEmail(loginReq.getEmail());
        if (user == null) {
            return createResponse(401, "Invalid credentials");
        }
        
        // Verify password
        if (!verifyPassword(loginReq.getPassword(), user.getPasswordHash())) {
            return createResponse(401, "Invalid credentials");
        }
        
        // Generate JWT token
        String token = generateJWT(user);
        
        LoginResponse response = new LoginResponse(token, user.getId(), user.getName(), 3600);
        return createResponse(200, response);
    }
    
    private String generateJWT(User user) {
        // Use JWT library to create token
        // Sign with secret from Secrets Manager
        String secret = getJWTSecret();
        return JWT.create()
            .withSubject(user.getId())
            .withClaim("email", user.getEmail())
            .withClaim("name", user.getName())
            .withIssuedAt(new Date())
            .withExpiresAt(new Date(System.currentTimeMillis() + 3600000))
            .withIssuer("ecommerce-ai-platform")
            .sign(Algorithm.HMAC256(secret));
    }
}
```

**Storage**: User data stored in DynamoDB table `ecommerce-users`


### 7. Analytics Service (Python Lambda)

**Purpose**: Execute analytics queries and serve results to frontend

**API Endpoints**:

1. **GET /analytics/{system}/query**
   - Query parameters: `sql`, `limit`, `offset`
   - Headers: `Authorization: Bearer {jwt-token}`
   - Output: Query results as JSON

2. **POST /analytics/{system}/forecast**
   - Input: `{ "metric": "sales", "horizon": 30, "model": "prophet" }`
   - Output: Forecast data with confidence intervals

3. **GET /analytics/{system}/insights**
   - Query parameters: `type`, `date_range`
   - Output: Pre-computed insights

**Implementation**:
```python
# Pseudocode for analytics service
import boto3
import pandas as pd
from prophet import Prophet
import jwt

athena_client = boto3.client('athena')
s3_client = boto3.client('s3')

def lambda_handler(event, context):
    # Verify JWT token
    token = extract_token(event['headers'])
    user = verify_jwt(token)
    if not user:
        return create_response(401, {'error': 'Unauthorized'})
    
    path = event['path']
    method = event['httpMethod']
    
    if '/query' in path and method == 'GET':
        return handle_query(event, user)
    elif '/forecast' in path and method == 'POST':
        return handle_forecast(event, user)
    elif '/insights' in path and method == 'GET':
        return handle_insights(event, user)
    
    return create_response(404, {'error': 'Not Found'})

def handle_query(event, user):
    system = extract_system_from_path(event['path'])
    sql = event['queryStringParameters']['sql']
    
    # Validate SQL (prevent injection)
    if not is_safe_sql(sql):
        return create_response(400, {'error': 'Invalid SQL'})
    
    # Execute Athena query
    query_execution_id = execute_athena_query(sql, system)
    
    # Wait for completion
    wait_for_query_completion(query_execution_id)
    
    # Get results
    results = get_query_results(query_execution_id)
    
    return create_response(200, {'data': results})

def handle_forecast(event, user):
    body = json.loads(event['body'])
    metric = body['metric']
    horizon = body['horizon']
    model_type = body.get('model', 'prophet')
    
    # Fetch historical data from Athena
    historical_data = fetch_historical_data(metric)
    
    # Run forecasting model
    if model_type == 'prophet':
        forecast = run_prophet_forecast(historical_data, horizon)
    elif model_type == 'arima':
        forecast = run_arima_forecast(historical_data, horizon)
    elif model_type == 'lstm':
        forecast = run_lstm_forecast(historical_data, horizon)
    else:
        return create_response(400, {'error': 'Invalid model type'})
    
    return create_response(200, {'forecast': forecast})

def run_prophet_forecast(data, horizon):
    # Prepare data for Prophet
    df = pd.DataFrame({
        'ds': data['dates'],
        'y': data['values']
    })
    
    # Fit model
    model = Prophet(
        yearly_seasonality=True,
        weekly_seasonality=True,
        daily_seasonality=False
    )
    model.fit(df)
    
    # Make forecast
    future = model.make_future_dataframe(periods=horizon)
    forecast = model.predict(future)
    
    return {
        'dates': forecast['ds'].tail(horizon).tolist(),
        'values': forecast['yhat'].tail(horizon).tolist(),
        'lower_bound': forecast['yhat_lower'].tail(horizon).tolist(),
        'upper_bound': forecast['yhat_upper'].tail(horizon).tolist()
    }
```


### 8. Frontend Application (React)

**Technology Stack**:
- React 18+
- React Router for navigation
- Axios for API calls
- Recharts for data visualization
- Material-UI or Tailwind CSS for styling
- JWT for authentication state management

**Application Structure**:
```
src/
├── components/
│   ├── Auth/
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   └── ForgotPassword.jsx
│   ├── Home/
│   │   ├── HomePage.jsx
│   │   └── SystemCard.jsx
│   ├── Dashboards/
│   │   ├── MarketIntelligenceHub.jsx
│   │   ├── DemandInsightsEngine.jsx
│   │   ├── ComplianceGuardian.jsx
│   │   ├── RetailCopilot.jsx
│   │   └── GlobalMarketPulse.jsx
│   └── Common/
│       ├── Navigation.jsx
│       ├── Chart.jsx
│       └── DataTable.jsx
├── services/
│   ├── authService.js
│   ├── analyticsService.js
│   └── apiClient.js
├── utils/
│   ├── tokenManager.js
│   └── validators.js
├── App.jsx
└── index.jsx
```

**Authentication Flow**:
```javascript
// Pseudocode for authentication flow
class AuthService {
    async login(email, password) {
        const response = await apiClient.post('/auth/login', { email, password });
        const { token, userId, name } = response.data;
        
        // Store token in localStorage
        localStorage.setItem('authToken', token);
        localStorage.setItem('userId', userId);
        localStorage.setItem('userName', name);
        
        return { token, userId, name };
    }
    
    async register(email, password, name) {
        const response = await apiClient.post('/auth/register', { email, password, name });
        return response.data;
    }
    
    logout() {
        localStorage.removeItem('authToken');
        localStorage.removeItem('userId');
        localStorage.removeItem('userName');
    }
    
    isAuthenticated() {
        const token = localStorage.getItem('authToken');
        if (!token) return false;
        
        // Check if token is expired
        const payload = parseJWT(token);
        return payload.exp * 1000 > Date.now();
    }
    
    getToken() {
        return localStorage.getItem('authToken');
    }
    
    getUserId() {
        return localStorage.getItem('userId');
    }
}
```

**Home Page Component**:
```javascript
// Pseudocode for home page
function HomePage() {
    const navigate = useNavigate();
    const userId = authService.getUserId();
    const userName = localStorage.getItem('userName');
    
    const systems = [
        {
            name: 'Market Intelligence Hub',
            description: 'Market intelligence, forecasting, and analytics',
            icon: 'chart-line',
            route: '/dashboard/market-intelligence'
        },
        {
            name: 'Demand Insights Engine',
            description: 'Customer insights, demand forecasting, pricing intelligence',
            icon: 'users',
            route: '/dashboard/demand-insights'
        },
        {
            name: 'Compliance Guardian',
            description: 'Risk analysis, compliance, document understanding',
            icon: 'shield',
            route: '/dashboard/compliance'
        },
        {
            name: 'Retail Copilot',
            description: 'AI assistant for retail teams and marketplaces',
            icon: 'robot',
            route: '/dashboard/retail-copilot'
        },
        {
            name: 'Global Market Pulse',
            description: 'Global and regional market trends and price analysis',
            icon: 'globe',
            route: '/dashboard/global-market'
        }
    ];
    
    const handleSystemClick = (system) => {
        navigate(system.route, { state: { userId, userName } });
    };
    
    return (
        <div className="home-page">
            <h1>Welcome, {userName}!</h1>
            <div className="systems-grid">
                {systems.map(system => (
                    <SystemCard 
                        key={system.name}
                        system={system}
                        onClick={() => handleSystemClick(system)}
                    />
                ))}
            </div>
        </div>
    );
}
```


## Data Models

### On-Premise MySQL Schema

#### Main eCommerce Schema

**customers**
```sql
CREATE TABLE customers (
    customer_id VARCHAR(36) PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    address_line1 VARCHAR(255),
    address_line2 VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(50),
    postal_code VARCHAR(20),
    country VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_email (email),
    INDEX idx_created_at (created_at)
);
```

**products**
```sql
CREATE TABLE products (
    product_id VARCHAR(36) PRIMARY KEY,
    sku VARCHAR(100) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category_id VARCHAR(36),
    price DECIMAL(10, 2) NOT NULL,
    cost DECIMAL(10, 2),
    weight DECIMAL(10, 2),
    dimensions VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_category (category_id),
    INDEX idx_sku (sku),
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);
```

**categories**
```sql
CREATE TABLE categories (
    category_id VARCHAR(36) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    parent_category_id VARCHAR(36),
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_parent (parent_category_id),
    FOREIGN KEY (parent_category_id) REFERENCES categories(category_id)
);
```

**orders**
```sql
CREATE TABLE orders (
    order_id VARCHAR(36) PRIMARY KEY,
    customer_id VARCHAR(36) NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    order_status ENUM('pending', 'processing', 'shipped', 'delivered', 'cancelled') NOT NULL,
    subtotal DECIMAL(10, 2) NOT NULL,
    tax DECIMAL(10, 2) NOT NULL,
    shipping_cost DECIMAL(10, 2) NOT NULL,
    total DECIMAL(10, 2) NOT NULL,
    shipping_address_line1 VARCHAR(255),
    shipping_address_line2 VARCHAR(255),
    shipping_city VARCHAR(100),
    shipping_state VARCHAR(50),
    shipping_postal_code VARCHAR(20),
    shipping_country VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_customer (customer_id),
    INDEX idx_order_date (order_date),
    INDEX idx_status (order_status),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

**order_items**
```sql
CREATE TABLE order_items (
    order_item_id VARCHAR(36) PRIMARY KEY,
    order_id VARCHAR(36) NOT NULL,
    product_id VARCHAR(36) NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL,
    discount DECIMAL(10, 2) DEFAULT 0,
    total DECIMAL(10, 2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_order (order_id),
    INDEX idx_product (product_id),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

**inventory**
```sql
CREATE TABLE inventory (
    inventory_id VARCHAR(36) PRIMARY KEY,
    product_id VARCHAR(36) NOT NULL,
    warehouse_id VARCHAR(36) NOT NULL,
    quantity INT NOT NULL,
    reserved_quantity INT DEFAULT 0,
    available_quantity INT GENERATED ALWAYS AS (quantity - reserved_quantity) STORED,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_product (product_id),
    INDEX idx_warehouse (warehouse_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

**payments**
```sql
CREATE TABLE payments (
    payment_id VARCHAR(36) PRIMARY KEY,
    order_id VARCHAR(36) NOT NULL,
    payment_method ENUM('credit_card', 'debit_card', 'paypal', 'bank_transfer') NOT NULL,
    payment_status ENUM('pending', 'completed', 'failed', 'refunded') NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    transaction_id VARCHAR(255),
    payment_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_order (order_id),
    INDEX idx_status (payment_status),
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);
```

**shipments**
```sql
CREATE TABLE shipments (
    shipment_id VARCHAR(36) PRIMARY KEY,
    order_id VARCHAR(36) NOT NULL,
    carrier VARCHAR(100),
    tracking_number VARCHAR(255),
    shipment_status ENUM('pending', 'in_transit', 'delivered', 'returned') NOT NULL,
    shipped_date TIMESTAMP,
    estimated_delivery TIMESTAMP,
    actual_delivery TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_order (order_id),
    INDEX idx_tracking (tracking_number),
    INDEX idx_status (shipment_status),
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);
```

**reviews**
```sql
CREATE TABLE reviews (
    review_id VARCHAR(36) PRIMARY KEY,
    product_id VARCHAR(36) NOT NULL,
    customer_id VARCHAR(36) NOT NULL,
    rating INT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    title VARCHAR(255),
    comment TEXT,
    review_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    verified_purchase BOOLEAN DEFAULT FALSE,
    helpful_count INT DEFAULT 0,
    INDEX idx_product (product_id),
    INDEX idx_customer (customer_id),
    INDEX idx_rating (rating),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

**promotions**
```sql
CREATE TABLE promotions (
    promotion_id VARCHAR(36) PRIMARY KEY,
    code VARCHAR(50) UNIQUE NOT NULL,
    description TEXT,
    discount_type ENUM('percentage', 'fixed_amount') NOT NULL,
    discount_value DECIMAL(10, 2) NOT NULL,
    min_purchase_amount DECIMAL(10, 2),
    max_discount_amount DECIMAL(10, 2),
    start_date TIMESTAMP NOT NULL,
    end_date TIMESTAMP NOT NULL,
    usage_limit INT,
    usage_count INT DEFAULT 0,
    active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_code (code),
    INDEX idx_dates (start_date, end_date),
    INDEX idx_active (active)
);
```


#### System-Specific Schemas

**market_intelligence_schema**
```sql
-- Market trends tracking
CREATE TABLE market_trends (
    trend_id VARCHAR(36) PRIMARY KEY,
    category_id VARCHAR(36),
    trend_date DATE NOT NULL,
    search_volume INT,
    avg_price DECIMAL(10, 2),
    competitor_count INT,
    market_share DECIMAL(5, 2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_category_date (category_id, trend_date)
);

-- Sales forecasts
CREATE TABLE sales_forecasts (
    forecast_id VARCHAR(36) PRIMARY KEY,
    product_id VARCHAR(36),
    forecast_date DATE NOT NULL,
    predicted_quantity INT,
    confidence_lower INT,
    confidence_upper INT,
    model_used VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_product_date (product_id, forecast_date)
);
```

**demand_insights_schema**
```sql
-- Customer segments
CREATE TABLE customer_segments (
    segment_id VARCHAR(36) PRIMARY KEY,
    segment_name VARCHAR(100) NOT NULL,
    description TEXT,
    criteria JSON,
    customer_count INT,
    avg_lifetime_value DECIMAL(10, 2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Price elasticity
CREATE TABLE price_elasticity (
    elasticity_id VARCHAR(36) PRIMARY KEY,
    product_id VARCHAR(36) NOT NULL,
    base_price DECIMAL(10, 2),
    elasticity_coefficient DECIMAL(10, 4),
    optimal_price DECIMAL(10, 2),
    calculated_date DATE NOT NULL,
    INDEX idx_product (product_id)
);
```

**compliance_schema**
```sql
-- Risk scores
CREATE TABLE risk_scores (
    risk_id VARCHAR(36) PRIMARY KEY,
    entity_type ENUM('customer', 'transaction', 'product') NOT NULL,
    entity_id VARCHAR(36) NOT NULL,
    risk_score DECIMAL(5, 2) NOT NULL,
    risk_factors JSON,
    flagged BOOLEAN DEFAULT FALSE,
    reviewed BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_entity (entity_type, entity_id),
    INDEX idx_flagged (flagged)
);

-- Compliance checks
CREATE TABLE compliance_checks (
    check_id VARCHAR(36) PRIMARY KEY,
    check_type VARCHAR(100) NOT NULL,
    entity_type VARCHAR(50),
    entity_id VARCHAR(36),
    status ENUM('passed', 'failed', 'warning') NOT NULL,
    details JSON,
    checked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_entity (entity_type, entity_id),
    INDEX idx_status (status)
);
```

**retail_copilot_schema**
```sql
-- Conversation history
CREATE TABLE conversations (
    conversation_id VARCHAR(36) PRIMARY KEY,
    user_id VARCHAR(36) NOT NULL,
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ended_at TIMESTAMP,
    message_count INT DEFAULT 0,
    INDEX idx_user (user_id)
);

-- Messages
CREATE TABLE messages (
    message_id VARCHAR(36) PRIMARY KEY,
    conversation_id VARCHAR(36) NOT NULL,
    role ENUM('user', 'assistant') NOT NULL,
    content TEXT NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_conversation (conversation_id),
    FOREIGN KEY (conversation_id) REFERENCES conversations(conversation_id)
);
```

**global_market_schema**
```sql
-- Regional prices
CREATE TABLE regional_prices (
    price_id VARCHAR(36) PRIMARY KEY,
    product_id VARCHAR(36) NOT NULL,
    region VARCHAR(100) NOT NULL,
    country VARCHAR(50) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    currency VARCHAR(3) NOT NULL,
    price_date DATE NOT NULL,
    competitor_name VARCHAR(255),
    INDEX idx_product_region (product_id, region),
    INDEX idx_date (price_date)
);

-- Market opportunities
CREATE TABLE market_opportunities (
    opportunity_id VARCHAR(36) PRIMARY KEY,
    region VARCHAR(100) NOT NULL,
    category_id VARCHAR(36),
    opportunity_score DECIMAL(5, 2),
    market_size DECIMAL(15, 2),
    growth_rate DECIMAL(5, 2),
    competition_level ENUM('low', 'medium', 'high'),
    analysis_date DATE NOT NULL,
    INDEX idx_region (region),
    INDEX idx_score (opportunity_score DESC)
);
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Dashboard Navigation Passes User Context

*For any* system dashboard navigation, the navigation state must include the logged-in user's unique identifier and profile information (name).

**Validates: Requirements 2.4**

### Property 2: Successful Login Returns Complete Authentication Response

*For any* valid user credentials, a successful login must return a JWT token, user ID, user name, and token expiration time.

**Validates: Requirements 3.5, 3.6**

### Property 3: Weak Passwords Are Rejected

*For any* password that does not meet strength requirements (minimum 8 characters, at least one uppercase, one lowercase, one number, one special character), the registration must be rejected with an appropriate error message.

**Validates: Requirements 3.9**

### Property 4: Data Pipeline Outputs Valid Parquet Format

*For any* data written to S3 by the data pipeline (raw, curated, or prod buckets), the file must be in valid Parquet format with appropriate compression.

**Validates: Requirements 6.9, 9.6**

### Property 5: Data Validation Identifies Invalid Records

*For any* dataset with records that violate defined validation rules (schema, range, format, referential integrity, business rules), the validation process must identify and flag all invalid records.

**Validates: Requirements 8.4**

### Property 6: Deduplication Keeps Most Recent Record

*For any* set of duplicate records (same primary key), the deduplication process must keep only the record with the most recent timestamp and remove all others.

**Validates: Requirements 8.5, 8.6**

### Property 7: System Registration Creates Complete Bucket Structure

*For any* new system registered with the Data Migration Platform, the registration process must automatically create all required S3 buckets (raw, curated, prod) with the correct folder structure for each schema.

**Validates: Requirements 11.2**

### Property 8: High-Risk Transactions Trigger Alerts

*For any* transaction with a risk score above the defined threshold, the Compliance Guardian must generate and send an alert notification.

**Validates: Requirements 17.7**

### Property 9: Retry Logic Handles Transient Failures

*For any* operation that encounters a transient failure (network timeout, temporary service unavailability), the system must automatically retry the operation up to the configured maximum retry count with exponential backoff.

**Validates: Requirements 23.2**

### Property 10: Data Consistency Across Pipeline Stages

*For any* data record written to a raw bucket, if the record passes validation and transformation, it must eventually appear in the corresponding prod bucket with content integrity preserved (same primary key values and business-critical fields).

**Validates: Requirements 23.3**

### Property 11: PCI DSS Compliance for Payment Data

*For any* payment record containing credit card information, the credit card number must be masked (showing only last 4 digits) in all non-production environments and logs.

**Validates: Requirements 25.6**


## Error Handling

### Data Pipeline Errors

**Validation Failures**:
- Log detailed error information (record ID, field name, validation rule violated, actual value)
- Write failed records to a separate S3 bucket: `{system}-errors-{account}/validation-failures/`
- Send SNS notification to data engineering team
- Continue processing remaining records (fail-open for non-critical errors)

**Deduplication Errors**:
- If unable to determine most recent record (missing timestamps), log warning and keep first record encountered
- Track deduplication statistics (total duplicates found, records removed)

**S3 Write Failures**:
- Retry up to 3 times with exponential backoff (1s, 2s, 4s)
- If all retries fail, write to DLQ (Dead Letter Queue) in SQS
- Alert operations team via SNS

**Athena Query Failures**:
- Catch and log query execution errors
- Return user-friendly error messages (hide internal details)
- For timeout errors, suggest query optimization or data partitioning

### Authentication Errors

**Invalid Credentials**:
- Return 401 Unauthorized with message: "Invalid email or password"
- Implement rate limiting: max 5 failed attempts per email per 15 minutes
- After 5 failures, temporarily lock account for 15 minutes

**Expired Token**:
- Return 401 Unauthorized with message: "Token expired, please login again"
- Frontend should automatically redirect to login page

**Missing Token**:
- Return 401 Unauthorized with message: "Authentication required"

### API Errors

**Rate Limiting**:
- Implement per-user rate limits: 100 requests per minute
- Return 429 Too Many Requests with Retry-After header

**Invalid Input**:
- Return 400 Bad Request with detailed validation errors
- Example: `{"error": "Invalid input", "details": {"email": "Invalid email format"}}`

**Internal Server Errors**:
- Return 500 Internal Server Error with generic message
- Log full error details (stack trace, request context) to CloudWatch
- Alert on-call engineer if error rate exceeds threshold

### DMS Replication Errors

**Connection Failures**:
- DMS automatically retries connection to source database
- If connection fails for > 5 minutes, send SNS alert
- Monitor CloudWatch metrics: `CDCLatencySource`, `CDCLatencyTarget`

**Schema Changes**:
- DMS logs schema change events
- Pause replication if incompatible schema change detected
- Require manual intervention to update table mappings


## Testing Strategy

### Dual Testing Approach

The platform will use both unit tests and property-based tests to ensure comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs

Both testing approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide range of inputs.

### Unit Testing

**Scope**:
- Specific examples that demonstrate correct behavior
- Edge cases (empty inputs, boundary values, null handling)
- Error conditions and exception handling
- Integration points between components

**Framework**: 
- Python: `pytest`
- Java: `JUnit 5`
- JavaScript/React: `Jest` and `React Testing Library`

**Example Unit Tests**:

```python
# Python unit test example
def test_validate_email_format():
    assert validate_email("user@example.com") == True
    assert validate_email("invalid-email") == False
    assert validate_email("") == False
    assert validate_email(None) == False

def test_deduplicate_empty_list():
    result = deduplicate_records([], primary_keys=['id'])
    assert result == []

def test_mask_credit_card():
    card = "1234567890123456"
    masked = mask_credit_card(card)
    assert masked == "************3456"
```

### Property-Based Testing

**Framework**:
- Python: `Hypothesis`
- Java: `jqwik`
- JavaScript: `fast-check`

**Configuration**:
- Minimum 100 iterations per property test
- Each test must reference its design document property
- Tag format: `# Feature: ecommerce-ai-platform, Property {number}: {property_text}`

**Example Property Tests**:

```python
# Python property test example using Hypothesis
from hypothesis import given, strategies as st

# Feature: ecommerce-ai-platform, Property 3: Weak Passwords Are Rejected
@given(st.text(min_size=1, max_size=7))  # Passwords shorter than 8 chars
def test_short_passwords_rejected(password):
    result = validate_password_strength(password)
    assert result.is_valid == False
    assert "minimum 8 characters" in result.error_message

# Feature: ecommerce-ai-platform, Property 6: Deduplication Keeps Most Recent Record
@given(st.lists(
    st.fixed_dictionaries({
        'id': st.integers(min_value=1, max_value=100),
        'timestamp': st.datetimes(),
        'value': st.text()
    }),
    min_size=2,
    max_size=50
))
def test_deduplication_keeps_most_recent(records):
    # Ensure we have at least one duplicate
    if len(set(r['id'] for r in records)) == len(records):
        records[0]['id'] = records[1]['id']  # Force a duplicate
    
    result = deduplicate_records(records, primary_keys=['id'])
    
    # For each unique ID, verify only the most recent record is kept
    for unique_id in set(r['id'] for r in records):
        matching_records = [r for r in records if r['id'] == unique_id]
        most_recent = max(matching_records, key=lambda r: r['timestamp'])
        result_record = [r for r in result if r['id'] == unique_id][0]
        assert result_record['timestamp'] == most_recent['timestamp']

# Feature: ecommerce-ai-platform, Property 10: Data Consistency Across Pipeline Stages
@given(st.fixed_dictionaries({
    'order_id': st.uuids(),
    'customer_id': st.uuids(),
    'total': st.decimals(min_value=0, max_value=10000, places=2),
    'order_date': st.datetimes()
}))
def test_data_consistency_through_pipeline(order_record):
    # Write to raw bucket
    write_to_raw_bucket(order_record)
    
    # Process through pipeline
    process_raw_to_curated(order_record)
    process_curated_to_prod(order_record)
    
    # Read from prod bucket
    prod_record = read_from_prod_bucket(order_record['order_id'])
    
    # Verify critical fields are preserved
    assert prod_record['order_id'] == order_record['order_id']
    assert prod_record['customer_id'] == order_record['customer_id']
    assert prod_record['total'] == order_record['total']
```

### Integration Testing

**Scope**:
- End-to-end data pipeline flows
- Authentication and authorization flows
- API Gateway → Lambda → Athena integration
- DMS → S3 → Glue → Athena integration

**Approach**:
- Use LocalStack for local AWS service emulation
- Use Testcontainers for MySQL database
- Mock external services (email, SMS)

**Example Integration Test**:

```python
def test_end_to_end_data_pipeline():
    # Setup: Create test data in MySQL
    test_order = create_test_order_in_mysql()
    
    # Trigger DMS replication (or simulate)
    trigger_dms_replication()
    
    # Wait for data to appear in raw bucket
    wait_for_s3_object(f"system-raw/ecommerce/orders-raw/")
    
    # Trigger raw-to-curated processing
    trigger_raw_to_curated_job()
    
    # Wait for curated data
    wait_for_s3_object(f"system-curated/ecommerce/orders-curated/")
    
    # Trigger curated-to-prod processing
    trigger_curated_to_prod_job()
    
    # Wait for prod data
    wait_for_s3_object(f"system-prod/ecommerce/orders-prod/")
    
    # Query via Athena
    result = query_athena(f"SELECT * FROM orders_prod WHERE order_id = '{test_order.id}'")
    
    # Verify data integrity
    assert len(result) == 1
    assert result[0]['order_id'] == test_order.id
    assert result[0]['total'] == test_order.total
```

### Performance Testing

**Scope**:
- API response times under load
- Athena query performance with large datasets
- Data pipeline throughput

**Tools**:
- Apache JMeter or Locust for load testing
- AWS CloudWatch for monitoring

**Targets**:
- Frontend page load: < 2 seconds
- API response time: < 500ms (p95)
- Athena query time: < 10 seconds (p95)
- Data pipeline latency: < 5 minutes (CDC to prod)

### Security Testing

**Scope**:
- Authentication and authorization
- SQL injection prevention
- XSS prevention in frontend
- Sensitive data masking

**Approach**:
- OWASP ZAP for vulnerability scanning
- Manual penetration testing
- Code review for security best practices


## AI/ML Algorithms and Implementation

### Market Intelligence Hub

**Forecasting Algorithms**:

1. **ARIMA (AutoRegressive Integrated Moving Average)**
   - Use case: Short to medium-term sales forecasting
   - Implementation: `statsmodels.tsa.arima.model.ARIMA`
   - Best for: Stationary time series with clear trends
   - Parameters: Auto-select using AIC (Akaike Information Criterion)

2. **Prophet (Facebook Prophet)**
   - Use case: Long-term forecasting with seasonality
   - Implementation: `prophet.Prophet`
   - Best for: Daily/weekly/yearly seasonality, holidays, trend changes
   - Configuration:
     ```python
     model = Prophet(
         yearly_seasonality=True,
         weekly_seasonality=True,
         daily_seasonality=False,
         seasonality_mode='multiplicative',
         changepoint_prior_scale=0.05
     )
     ```

3. **LSTM (Long Short-Term Memory Networks)**
   - Use case: Complex patterns, long-term dependencies
   - Implementation: `tensorflow.keras.layers.LSTM`
   - Best for: Multi-variate forecasting, non-linear patterns
   - Architecture:
     ```python
     model = Sequential([
         LSTM(50, return_sequences=True, input_shape=(lookback, n_features)),
         Dropout(0.2),
         LSTM(50, return_sequences=False),
         Dropout(0.2),
         Dense(25),
         Dense(1)
     ])
     ```

**Model Selection Strategy**:
- Train all three models on historical data
- Evaluate using RMSE, MAE, MAPE metrics
- Select best-performing model for each product/category
- Re-train monthly with new data

### Demand Insights Engine

**Customer Segmentation**:
- Algorithm: K-Means Clustering
- Features: RFM (Recency, Frequency, Monetary), demographics, behavior
- Implementation: `sklearn.cluster.KMeans`
- Optimal clusters: Elbow method or Silhouette score

**Demand Forecasting**:
- Algorithm: XGBoost (Extreme Gradient Boosting)
- Features: Historical sales, seasonality, promotions, price, inventory
- Implementation: `xgboost.XGBRegressor`
- Configuration:
  ```python
  model = XGBRegressor(
      n_estimators=1000,
      learning_rate=0.01,
      max_depth=7,
      subsample=0.8,
      colsample_bytree=0.8,
      objective='reg:squarederror'
  )
  ```

**Price Optimization**:
- Algorithm: Price Elasticity Modeling + Optimization
- Method: Log-log regression for elasticity, then optimize revenue
- Formula: `log(quantity) = β0 + β1 * log(price) + ε`
- Elasticity coefficient: β1
- Optimal price: Maximize `price * predicted_quantity(price)`

**Customer Lifetime Value (CLV)**:
- Algorithm: Random Forest Regression
- Features: Purchase history, engagement, demographics
- Implementation: `sklearn.ensemble.RandomForestRegressor`

### Compliance Guardian

**Fraud Detection**:
- Algorithm: Isolation Forest (Anomaly Detection)
- Implementation: `sklearn.ensemble.IsolationForest`
- Features: Transaction amount, frequency, location, time, device
- Configuration:
  ```python
  model = IsolationForest(
      contamination=0.01,  # Expected fraud rate
      max_samples=256,
      random_state=42
  )
  ```

**Risk Scoring**:
- Algorithm: Gradient Boosting Classifier
- Implementation: `sklearn.ensemble.GradientBoostingClassifier`
- Output: Risk probability (0-1), converted to score (0-100)
- Threshold: Flag transactions with score > 80

**Document Understanding**:
- Algorithm: NLP with Transformer models
- Implementation: `transformers` library (BERT, RoBERTa)
- Tasks: Named Entity Recognition, Document Classification
- Use case: Extract key information from invoices, contracts, compliance documents

### Retail Copilot

**Natural Language Understanding**:
- Model: Large Language Model (GPT-4, Claude, or open-source alternative)
- Implementation: API integration or self-hosted
- Context: Inject relevant data from Athena queries
- Prompt engineering:
  ```
  You are a helpful retail assistant. You have access to the following data:
  - Customer information
  - Order history
  - Product inventory
  - Sales analytics
  
  User question: {user_query}
  
  Relevant data: {context_from_athena}
  
  Provide a helpful, accurate response based on the data.
  ```

**Query Generation**:
- Convert natural language to SQL
- Use few-shot learning with examples
- Validate generated SQL before execution

### Global Market Pulse

**Market Trend Analysis**:
- Algorithm: Time Series Decomposition + Trend Detection
- Implementation: `statsmodels.tsa.seasonal.seasonal_decompose`
- Components: Trend, Seasonality, Residual
- Change point detection: PELT algorithm

**Competitor Price Analysis**:
- Algorithm: Comparative Analysis + Statistical Tests
- Method: Compare price distributions across regions
- Tests: t-test, ANOVA for significance

**Market Opportunity Scoring**:
- Algorithm: Multi-Criteria Decision Analysis (MCDA)
- Factors: Market size, growth rate, competition, entry barriers
- Weights: Configurable based on business strategy
- Formula: `Score = Σ(weight_i * normalized_factor_i)`

### Model Training and Deployment

**Training Pipeline**:
1. Data extraction from Athena
2. Feature engineering
3. Train/validation/test split (70/15/15)
4. Model training with hyperparameter tuning
5. Model evaluation and selection
6. Model serialization (pickle, joblib, or ONNX)
7. Upload to S3 model registry

**Deployment**:
- Models stored in S3: `s3://models-{account}/{system}/{model-name}/version/`
- Lambda functions load models from S3
- Model versioning for rollback capability
- A/B testing for new model versions

**Monitoring**:
- Track prediction accuracy over time
- Alert on model drift (accuracy degradation)
- Retrain models when drift detected or monthly


## Security Architecture

### IAM Roles and Policies

**DMS Replication Role**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:PutObjectTagging"
      ],
      "Resource": "arn:aws:s3:::*-raw-*/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource": "${KMS_KEY_ARN}"
    }
  ]
}
```

**Batch Job Execution Role**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::*-raw-*/*",
        "arn:aws:s3:::*-curated-*/*",
        "arn:aws:s3:::*-prod-*/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:*:*:secret:ecommerce/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "glue:StartCrawler",
        "glue:GetCrawler"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    }
  ]
}
```

**Lambda Execution Role (Auth)**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:*:*:table/ecommerce-users"
    },
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue"
      ],
      "Resource": "arn:aws:secretsmanager:*:*:secret:ecommerce/jwt-secret-*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ses:SendEmail"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "ses:FromAddress": "noreply@ecommerce-platform.com"
        }
      }
    }
  ]
}
```

**Lambda Execution Role (Analytics)**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "athena:StartQueryExecution",
        "athena:GetQueryExecution",
        "athena:GetQueryResults"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::*-prod-*/*",
        "arn:aws:s3:::athena-query-results-*/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "glue:GetDatabase",
        "glue:GetTable",
        "glue:GetPartitions"
      ],
      "Resource": "*"
    }
  ]
}
```

### Secrets Management

**Secrets in AWS Secrets Manager**:

1. `ecommerce/onprem-mysql-password` - On-premise MySQL root password
2. `ecommerce/jwt-secret` - JWT signing secret
3. `ecommerce/encryption-key` - Application-level encryption key
4. `ecommerce/api-keys/{service}` - External API keys

**Secret Rotation**:
- Automatic rotation every 90 days
- Lambda function for rotation logic
- Zero-downtime rotation using dual-secret strategy

**Access Pattern**:
```python
import boto3
import json

def get_secret(secret_name):
    client = boto3.client('secretsmanager')
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response['SecretString'])

# Usage
mysql_password = get_secret('ecommerce/onprem-mysql-password')['password']
```

### Encryption

**Data at Rest**:
- S3: Server-side encryption with AWS KMS (SSE-KMS)
- DynamoDB: Encryption at rest enabled
- RDS (if used): Encryption enabled with KMS

**Data in Transit**:
- All API calls: HTTPS/TLS 1.2+
- DMS replication: SSL/TLS enabled
- Internal service communication: VPC with security groups

**KMS Key Policy**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Enable IAM User Permissions",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::${ACCOUNT_ID}:root"
      },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "Allow services to use the key",
      "Effect": "Allow",
      "Principal": {
        "Service": [
          "s3.amazonaws.com",
          "dms.amazonaws.com",
          "lambda.amazonaws.com"
        ]
      },
      "Action": [
        "kms:Decrypt",
        "kms:GenerateDataKey"
      ],
      "Resource": "*"
    }
  ]
}
```

### Network Security

**VPC Configuration**:
- Public subnets: NAT Gateway, Application Load Balancer
- Private subnets: Lambda functions, Batch jobs, DMS replication instance
- Isolated subnets: Databases (if RDS used)

**Security Groups**:

DMS Replication Instance:
- Inbound: MySQL (3306) from on-premise IP (172.20.10.2)
- Outbound: HTTPS (443) to S3 endpoints

Lambda Functions:
- Outbound: HTTPS (443) to AWS services

**Network ACLs**:
- Default allow for VPC internal traffic
- Deny known malicious IPs (managed list)

### API Security

**API Gateway Configuration**:
- CORS: Restrict to frontend domain
- Throttling: 10,000 requests per second (burst), 5,000 steady state
- WAF: Enable AWS WAF with OWASP Top 10 rules
- API Keys: Required for programmatic access

**Lambda Authorizer**:
```python
def lambda_authorizer(event, context):
    token = event['authorizationToken'].replace('Bearer ', '')
    
    try:
        # Verify JWT
        payload = jwt.decode(token, get_jwt_secret(), algorithms=['HS256'])
        
        # Generate IAM policy
        policy = generate_policy(payload['sub'], 'Allow', event['methodArn'])
        
        # Add user context
        policy['context'] = {
            'userId': payload['sub'],
            'email': payload['email']
        }
        
        return policy
    except jwt.ExpiredSignatureError:
        raise Exception('Unauthorized: Token expired')
    except jwt.InvalidTokenError:
        raise Exception('Unauthorized: Invalid token')

def generate_policy(principal_id, effect, resource):
    return {
        'principalId': principal_id,
        'policyDocument': {
            'Version': '2012-10-17',
            'Statement': [{
                'Action': 'execute-api:Invoke',
                'Effect': effect,
                'Resource': resource
            }]
        }
    }
```

### Compliance and Auditing

**CloudTrail**:
- Enable for all regions
- Log to dedicated S3 bucket with MFA delete
- Integrate with CloudWatch Logs for real-time monitoring

**CloudWatch Logs**:
- Centralized logging for all services
- Log retention: 90 days for application logs, 1 year for audit logs
- Log encryption with KMS

**Audit Events to Log**:
- Authentication attempts (success/failure)
- Authorization decisions
- Data access (who accessed what data when)
- Configuration changes
- Sensitive data access (payment info, PII)

**Compliance Reports**:
- Generate monthly compliance reports
- Track: Failed login attempts, data access patterns, policy violations
- Store in S3 with restricted access


## Infrastructure as Code

### Technology Choice

**Terraform** will be used for infrastructure as code due to:
- Multi-cloud support (AWS + potential future GCP/Azure)
- Strong state management
- Rich ecosystem of providers and modules
- Better support for complex dependencies

### Project Structure

```
terraform/
├── modules/
│   ├── dms/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── s3-data-lake/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── batch/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── glue/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── lambda-auth/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── lambda-analytics/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── api-gateway/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   └── prod/
│       ├── main.tf
│       ├── variables.tf
│       └── terraform.tfvars
└── README.md
```

### Example Module: S3 Data Lake

**modules/s3-data-lake/main.tf**:
```hcl
resource "aws_s3_bucket" "raw" {
  bucket = "${var.system_name}-raw-${data.aws_caller_identity.current.account_id}"
  
  tags = {
    Name        = "${var.system_name}-raw"
    Environment = var.environment
    System      = var.system_name
  }
}

resource "aws_s3_bucket_versioning" "raw" {
  bucket = aws_s3_bucket.raw.id
  
  versioning_configuration {
    status = "Disabled"  # Raw data doesn't need versioning
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "raw" {
  bucket = aws_s3_bucket.raw.id
  
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = var.kms_key_id
    }
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "raw" {
  bucket = aws_s3_bucket.raw.id
  
  rule {
    id     = "archive-old-data"
    status = "Enabled"
    
    transition {
      days          = 90
      storage_class = "GLACIER"
    }
    
    expiration {
      days = 365
    }
  }
}

resource "aws_s3_bucket_notification" "raw" {
  bucket = aws_s3_bucket.raw.id
  
  eventbridge = true
}

# Curated bucket
resource "aws_s3_bucket" "curated" {
  bucket = "${var.system_name}-curated-${data.aws_caller_identity.current.account_id}"
  
  tags = {
    Name        = "${var.system_name}-curated"
    Environment = var.environment
    System      = var.system_name
  }
}

resource "aws_s3_bucket_versioning" "curated" {
  bucket = aws_s3_bucket.curated.id
  
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "curated" {
  bucket = aws_s3_bucket.curated.id
  
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = var.kms_key_id
    }
  }
}

resource "aws_s3_bucket_notification" "curated" {
  bucket = aws_s3_bucket.curated.id
  
  eventbridge = true
}

# Prod bucket
resource "aws_s3_bucket" "prod" {
  bucket = "${var.system_name}-prod-${data.aws_caller_identity.current.account_id}"
  
  tags = {
    Name        = "${var.system_name}-prod"
    Environment = var.environment
    System      = var.system_name
  }
}

resource "aws_s3_bucket_versioning" "prod" {
  bucket = aws_s3_bucket.prod.id
  
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "prod" {
  bucket = aws_s3_bucket.prod.id
  
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = var.kms_key_id
    }
  }
}

data "aws_caller_identity" "current" {}
```

**modules/s3-data-lake/variables.tf**:
```hcl
variable "system_name" {
  description = "Name of the system (e.g., market-intelligence-hub)"
  type        = string
}

variable "environment" {
  description = "Environment (dev, staging, prod)"
  type        = string
}

variable "kms_key_id" {
  description = "KMS key ID for encryption"
  type        = string
}
```

### Credential Placeholders

**terraform.tfvars (template)**:
```hcl
# AWS Configuration
aws_region     = "us-east-1"
aws_account_id = "PLACEHOLDER_ACCOUNT_ID"

# Environment
environment = "dev"

# On-Premise Database
onprem_mysql_host     = "172.20.10.2"
onprem_mysql_port     = 3306
onprem_mysql_username = "dms_remote"
# Password stored in AWS Secrets Manager: ecommerce/onprem-mysql-password

# Systems
systems = [
  "market-intelligence-hub",
  "demand-insights-engine",
  "compliance-guardian",
  "retail-copilot",
  "global-market-pulse"
]

# JWT Configuration
# JWT secret stored in AWS Secrets Manager: ecommerce/jwt-secret

# Email Configuration
ses_from_email = "noreply@PLACEHOLDER_DOMAIN.com"
ses_verified   = false  # Set to true after verifying email in SES

# Tags
tags = {
  Project     = "eCommerce AI Platform"
  ManagedBy   = "Terraform"
  Owner       = "sales@futureim.in"
  Environment = "dev"
}
```

### Deployment Instructions

**Prerequisites**:
1. Install Terraform >= 1.5
2. Configure AWS CLI with credentials
3. Create S3 bucket for Terraform state: `terraform-state-{account-id}`
4. Create DynamoDB table for state locking: `terraform-locks`

**Deployment Steps**:

```bash
# 1. Initialize Terraform
cd terraform/environments/dev
terraform init \
  -backend-config="bucket=terraform-state-${ACCOUNT_ID}" \
  -backend-config="key=ecommerce-platform/dev/terraform.tfstate" \
  -backend-config="region=us-east-1" \
  -backend-config="dynamodb_table=terraform-locks"

# 2. Create secrets in AWS Secrets Manager
aws secretsmanager create-secret \
  --name ecommerce/onprem-mysql-password \
  --secret-string '{"password":"Srikar@123"}'

aws secretsmanager create-secret \
  --name ecommerce/jwt-secret \
  --secret-string '{"secret":"GENERATE_RANDOM_SECRET_HERE"}'

# 3. Review plan
terraform plan -out=tfplan

# 4. Apply infrastructure
terraform apply tfplan

# 5. Verify deployment
terraform output
```

### State Management

**Backend Configuration**:
```hcl
terraform {
  backend "s3" {
    bucket         = "terraform-state-${ACCOUNT_ID}"
    key            = "ecommerce-platform/${ENVIRONMENT}/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}
```

**State Locking**:
- DynamoDB table prevents concurrent modifications
- Automatic locking/unlocking during apply/destroy

### Modular Design Benefits

1. **Reusability**: Modules can be used across environments
2. **Maintainability**: Changes to a module affect all instances
3. **Testing**: Modules can be tested independently
4. **Scalability**: Easy to add new systems by instantiating modules


## Implementation Phases

### Phase 1: Infrastructure and Data Migration Platform (Weeks 1-3)

**Objectives**:
- Set up AWS infrastructure using Terraform
- Establish data pipeline from on-premise MySQL to S3
- Implement data validation and transformation jobs

**Deliverables**:
1. Terraform modules for all AWS resources
2. DMS replication instance and tasks configured
3. S3 buckets with proper structure and policies
4. AWS Batch jobs for raw-to-curated and curated-to-prod processing
5. EventBridge rules for pipeline orchestration
6. Glue Crawlers and Data Catalog configured
7. Athena workgroup and sample queries

**Success Criteria**:
- Data flows from MySQL to S3 to Athena within 5 minutes
- Validation catches and logs data quality issues
- Deduplication removes duplicate records correctly
- Athena queries return correct results

### Phase 2: Authentication and Frontend Framework (Weeks 4-5)

**Objectives**:
- Implement authentication service
- Build frontend application structure
- Create home page and navigation

**Deliverables**:
1. Java Lambda functions for auth endpoints
2. DynamoDB table for user storage
3. JWT token generation and validation
4. React application with routing
5. Login, registration, and forgot password pages
6. Home page with system cards
7. API Gateway with Lambda authorizer

**Success Criteria**:
- Users can register, login, and reset passwords
- JWT tokens are validated correctly
- Frontend navigates between pages smoothly
- User context is passed to dashboards

### Phase 3: On-Premise Database Setup and Sample Data (Week 6)

**Objectives**:
- Create comprehensive eCommerce schemas
- Generate realistic sample data
- Verify DMS replication

**Deliverables**:
1. MySQL schemas for main eCommerce and 5 systems
2. Python scripts to generate sample data
3. 10,000+ customer records
4. 50,000+ order records
5. 100,000+ order item records
6. 5,000+ product records
7. System-specific data for each AI system

**Success Criteria**:
- All tables have referential integrity
- Sample data is realistic and diverse
- DMS successfully replicates all tables
- Data appears in Athena within 5 minutes

### Phase 4: AI Systems Implementation (Weeks 7-12)

**Phase 4A: Market Intelligence Hub (Weeks 7-8)**

**Deliverables**:
1. Python Lambda for forecasting (ARIMA, Prophet, LSTM)
2. Dashboard with trend charts and forecasts
3. API endpoints for market intelligence queries
4. Model training pipeline
5. Forecast accuracy tracking

**Phase 4B: Demand Insights Engine (Weeks 9-10)**

**Deliverables**:
1. Customer segmentation using K-Means
2. Demand forecasting using XGBoost
3. Price elasticity analysis
4. CLV prediction models
5. Dashboard with insights and recommendations

**Phase 4C: Compliance Guardian (Week 11)**

**Deliverables**:
1. Fraud detection using Isolation Forest
2. Risk scoring system
3. PCI DSS compliance checks
4. Document understanding with NLP
5. Compliance dashboard with alerts

**Phase 4D: Retail Copilot (Week 11)**

**Deliverables**:
1. LLM integration (GPT-4 or alternative)
2. Natural language to SQL conversion
3. Conversational interface
4. Context management
5. Chat dashboard

**Phase 4E: Global Market Pulse (Week 12)**

**Deliverables**:
1. Regional price comparison
2. Market trend analysis
3. Opportunity scoring
4. Geospatial visualizations
5. Global market dashboard

### Phase 5: Integration, Testing, and Deployment (Weeks 13-14)

**Objectives**:
- End-to-end integration testing
- Performance testing and optimization
- Security testing
- Documentation
- Production deployment

**Deliverables**:
1. Integration test suite
2. Property-based test suite
3. Performance test results
4. Security audit report
5. User documentation
6. Deployment runbook
7. Monitoring dashboards
8. Production deployment

**Success Criteria**:
- All integration tests pass
- All property tests pass (100+ iterations each)
- Performance meets SLAs
- Security vulnerabilities addressed
- Documentation complete
- Production system operational

### Timeline Summary

| Phase | Duration | Key Milestone |
|-------|----------|---------------|
| Phase 1 | Weeks 1-3 | Data pipeline operational |
| Phase 2 | Weeks 4-5 | Authentication and frontend ready |
| Phase 3 | Week 6 | Sample data flowing through pipeline |
| Phase 4A | Weeks 7-8 | Market Intelligence Hub live |
| Phase 4B | Weeks 9-10 | Demand Insights Engine live |
| Phase 4C | Week 11 | Compliance Guardian live |
| Phase 4D | Week 11 | Retail Copilot live |
| Phase 4E | Week 12 | Global Market Pulse live |
| Phase 5 | Weeks 13-14 | Production deployment |

**Total Duration**: 14 weeks (approximately 3.5 months)

### Dependencies

- Phase 2 depends on Phase 1 (API Gateway needs infrastructure)
- Phase 3 depends on Phase 1 (DMS needs to be configured)
- Phase 4 depends on Phases 1, 2, and 3 (needs data, auth, and frontend)
- Phase 5 depends on all previous phases

### Risk Mitigation

**Risk**: DMS replication performance issues
- **Mitigation**: Start with small data volumes, scale gradually, monitor CloudWatch metrics

**Risk**: ML model accuracy below expectations
- **Mitigation**: Use ensemble methods, try multiple algorithms, tune hyperparameters

**Risk**: Athena query performance issues
- **Mitigation**: Optimize partitioning, use Parquet format, limit query scope

**Risk**: Frontend performance issues
- **Mitigation**: Implement lazy loading, code splitting, caching

**Risk**: Security vulnerabilities
- **Mitigation**: Regular security scans, code reviews, penetration testing


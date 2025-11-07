# Google Cloud API Gateway Configuration

This repository contains OpenAPI 2.0 (Swagger) configuration files for deploying API Gateways on Google Cloud Platform. The gateway acts as a secure entry point for your microservices, providing authentication, routing, and traffic management.

## 📋 Overview

API Gateway enables you to provide secure access to your backend services through a well-defined REST API that is consistent across all your services, regardless of the service implementation. It offers:

- **Authentication & Authorization**: Firebase Authentication integration
- **Traffic Management**: Request routing, rate limiting, and quotas
- **Monitoring**: Built-in logging and monitoring with Cloud Logging
- **Version Management**: Support for multiple API versions
- **Security**: HTTPS-only access with OAuth2 authentication

## 🏗️ Project Structure

```
.
├── example-gateway.yml          # Example gateway configuration with various endpoint types
├── cloudbuild/
│   └── cloudbuilddev.yaml      # Cloud Build configuration for automated deployment
└── README.md                    # This file
```

## 🚀 Getting Started

### Prerequisites

1. **Google Cloud Project** with the following APIs enabled:
   - API Gateway API
   - Service Management API
   - Service Control API
   - Cloud Run API (if using Cloud Run backends)

2. **gcloud CLI** installed and configured:
   ```bash
   gcloud auth login
   gcloud config set project YOUR_PROJECT_ID
   ```

3. **Firebase Authentication** configured (if using authenticated endpoints)

### Manual Deployment

#### Step 1: Create an API

```bash
gcloud api-gateway apis create YOUR_API_ID \
  --project=YOUR_PROJECT_ID
```

#### Step 2: Create an API Config

```bash
gcloud api-gateway api-configs create YOUR_CONFIG_ID \
  --api=YOUR_API_ID \
  --openapi-spec=example-gateway.yml \
  --project=YOUR_PROJECT_ID
```

#### Step 3: Create or Update Gateway

**Create a new gateway:**
```bash
gcloud api-gateway gateways create YOUR_GATEWAY_ID \
  --api=YOUR_API_ID \
  --api-config=YOUR_CONFIG_ID \
  --location=us-central1 \
  --project=YOUR_PROJECT_ID
```

**Update an existing gateway:**
```bash
gcloud api-gateway gateways update YOUR_GATEWAY_ID \
  --api=YOUR_API_ID \
  --api-config=YOUR_CONFIG_ID \
  --location=us-central1 \
  --project=YOUR_PROJECT_ID
```

#### Step 4: Get Gateway URL

```bash
gcloud api-gateway gateways describe YOUR_GATEWAY_ID \
  --location=us-central1 \
  --project=YOUR_PROJECT_ID
```

The output will include the `defaultHostname` which is your gateway URL.

## 🤖 Automated Deployment with Cloud Build

The `cloudbuild/cloudbuilddev.yaml` file automates the deployment process using Google Cloud Build.

### Cloud Build Configuration Explained

```yaml
steps:
  # Step 1: Enable API Gateway API
  - name: 'gcr.io/cloud-builders/gcloud'
    args: ['services', 'enable', 'apigateway.googleapis.com']

  # Step 2: Create a new API configuration
  - name: 'gcr.io/cloud-builders/gcloud'
    args:
      - 'api-gateway'
      - 'api-configs'
      - 'create'
      - '${_API_CONFIG_NAME}-${BUILD_ID}'  # Unique config name with build ID
      - '--api=${_API_ID}'                  # API identifier
      - '--openapi-spec=${_YAML_FILE_NAME}' # Your gateway YAML file
      - '--project=${PROJECT_ID}'

  # Step 3: Update the gateway with new configuration
  - name: 'gcr.io/cloud-builders/gcloud'
    args:
      - 'api-gateway'
      - 'gateways'
      - 'update'
      - '${_GATEWAY_ID}'                    # Gateway identifier
      - '--api=${_API_ID}'
      - '--api-config=${_API_CONFIG_NAME}-${BUILD_ID}'
      - '--location=us-central1'            # Gateway location
      - '--project=${PROJECT_ID}'

options:
  logging: CLOUD_LOGGING_ONLY  # Store logs in Cloud Logging
```

### Substitution Variables

The Cloud Build configuration uses the following substitution variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `_API_ID` | API identifier | `my-api` |
| `_API_CONFIG_NAME` | Base name for API config | `my-api-config` |
| `_GATEWAY_ID` | Gateway identifier | `my-gateway` |
| `_YAML_FILE_NAME` | Gateway YAML file name | `example-gateway.yml` |
| `BUILD_ID` | Auto-generated build ID | `abc123-def456` |
| `PROJECT_ID` | GCP project ID | `my-project-123` |

### Trigger Cloud Build

**Using gcloud:**
```bash
gcloud builds submit \
  --config=cloudbuild/cloudbuilddev.yaml \
  --substitutions=_API_ID="my-api",_API_CONFIG_NAME="my-config",_GATEWAY_ID="my-gateway",_YAML_FILE_NAME="example-gateway.yml" \
  .
```

**Set up automated triggers:**
1. Go to Cloud Build > Triggers in Google Cloud Console
2. Create a new trigger
3. Connect your repository
4. Configure trigger settings:
   - **Event**: Push to branch
   - **Branch**: `^main$` or `^master$`
   - **Build configuration**: Cloud Build configuration file
   - **Location**: `cloudbuild/cloudbuilddev.yaml`
5. Add substitution variables
6. Save the trigger

## 📝 Gateway Configuration Guide

### Example Endpoint Types

The `example-gateway.yml` file demonstrates various endpoint patterns:

#### 1. **GET with Path Parameters**
```yaml
/apis/v1/users/{userId}:
  get:
    parameters:
      - name: userId
        in: path
        required: true
        type: string
```

#### 2. **GET with Query Parameters**
```yaml
/apis/v1/search:
  get:
    parameters:
      - name: query
        in: query
        required: true
        type: string
```

#### 3. **POST Endpoint (Create)**
```yaml
/apis/v1/items:
  post:
    x-google-backend:
      address: https://items-service.run.app/apis/v1/items
```

#### 4. **PUT Endpoint (Update)**
```yaml
/apis/v1/items/{itemId}:
  put:
    parameters:
      - name: itemId
        in: path
        required: true
```

#### 5. **DELETE Endpoint**
```yaml
/apis/v1/items/{itemId}:
  delete:
    parameters:
      - name: itemId
        in: path
        required: true
```

#### 6. **Versioned Endpoints**
```yaml
/apis/v1/data:
  get: ...
/apis/v2/data:
  get: ...
```

### Backend Configuration

#### Path Translation Options

**APPEND_PATH_TO_ADDRESS**: Appends the request path to the backend address
```yaml
x-google-backend:
  address: https://service.run.app
  path_translation: APPEND_PATH_TO_ADDRESS
# Request: /apis/v1/users/123
# Backend: https://service.run.app/apis/v1/users/123
```

**CONSTANT_ADDRESS**: Uses the exact address without appending
```yaml
x-google-backend:
  address: https://service.run.app/apis/v1/endpoint
  path_translation: CONSTANT_ADDRESS
# Request: /apis/v1/generator?prompt=test
# Backend: https://service.run.app/apis/v1/endpoint?prompt=test
```

#### Deadline Configuration

Set request timeout in seconds:
```yaml
x-google-backend:
  address: https://service.run.app
  deadline: 60.0  # 60 seconds timeout
```

### Authentication

#### Firebase Authentication

```yaml
security:
  - firebase: []

securityDefinitions:
  firebase:
    authorizationUrl: ""
    flow: "implicit"
    type: "oauth2"
    x-google-issuer: "https://securetoken.google.com/YOUR_PROJECT_ID"
    x-google-jwks_uri: "https://www.googleapis.com/service_accounts/v1/metadata/x509/securetoken@system.gserviceaccount.com"
    x-google-audiences: "YOUR_PROJECT_ID"
```

#### Public Endpoints

Omit the `security` section for public endpoints:
```yaml
/apis/v1/public/health:
  get:
    # No security definition
    x-google-backend:
      address: https://health-service.run.app/health
```

## 🔧 Configuration Best Practices

1. **Use Versioning**: Always version your APIs (`/apis/v1/`, `/apis/v2/`)
2. **Set Appropriate Deadlines**: Configure timeouts based on expected response times
3. **Secure by Default**: Use Firebase auth for all non-public endpoints
4. **Descriptive Operation IDs**: Use clear, unique operation IDs for each endpoint
5. **Document Parameters**: Always include descriptions for parameters
6. **Response Codes**: Define all possible response codes
7. **Global Defaults**: Use global `x-google-backend` for common settings
8. **Path Translation**: Choose the right path translation strategy for your use case

## 🔍 Monitoring and Debugging

### View Gateway Logs

```bash
gcloud logging read "resource.type=api_gateway" \
  --project=YOUR_PROJECT_ID \
  --limit=50
```

### Check Gateway Status

```bash
gcloud api-gateway gateways describe YOUR_GATEWAY_ID \
  --location=us-central1 \
  --project=YOUR_PROJECT_ID
```

### List API Configs

```bash
gcloud api-gateway api-configs list \
  --api=YOUR_API_ID \
  --project=YOUR_PROJECT_ID
```

## 🛠️ Troubleshooting

### Common Issues

**Issue**: `PERMISSION_DENIED` errors
- **Solution**: Ensure the API Gateway service account has permissions to invoke your backend services

**Issue**: `DEADLINE_EXCEEDED` errors
- **Solution**: Increase the `deadline` value in your backend configuration

**Issue**: Authentication failures
- **Solution**: Verify Firebase project ID in `securityDefinitions` matches your Firebase project

**Issue**: 404 errors
- **Solution**: Check `path_translation` setting and ensure backend URLs are correct

### Enable Debug Logging

Add to your Cloud Build configuration:
```yaml
options:
  logging: CLOUD_LOGGING_ONLY
  logStreamingOption: STREAM_ON
```

## 📚 Additional Resources

- [Google Cloud API Gateway Documentation](https://cloud.google.com/api-gateway/docs)
- [OpenAPI 2.0 Specification](https://swagger.io/specification/v2/)
- [Cloud Build Documentation](https://cloud.google.com/build/docs)
- [Firebase Authentication](https://firebase.google.com/docs/auth)

## 📄 License

This project is provided as an example and can be freely used and modified for your needs.

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

---

**Note**: Remember to replace placeholder values like `YOUR_PROJECT_ID`, `YOUR_API_ID`, `YOUR_GATEWAY_ID`, etc., with your actual project values before deploying.
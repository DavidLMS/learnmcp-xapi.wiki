# Veracity Learning LRS Setup Guide

Veracity Learning provides a full-featured xAPI 1.0.3 compliant Learning Record Store available both as a cloud service (SaaS) and for self-hosted deployments. It supports all 1,200 requirements of the xAPI specification and includes advanced analytics and visualization tools.

## What is Veracity Learning LRS?

Veracity Learning LRS is a comprehensive learning analytics platform that offers:

- **Full xAPI 1.0.3 Compliance**: Supports all features including digital signatures and attachments
- **Cloud and Self-Hosted Options**: Available as SaaS at lrs.io or for on-premises deployment
- **Advanced Analytics**: Built-in visualization tools and learning analytics dashboards
- **Multi-Tenant Architecture**: Support for multiple LRS instances within a single deployment
- **Enterprise Security**: Comprehensive access control and audit logging
- **High Performance**: Designed to handle millions of learning statements efficiently
- **Cross-Platform**: Available for Windows, Linux, and other operating systems

## Installation Options

### Option 1: Cloud Service (lrs.io) - Recommended for Getting Started

The easiest way to get started with Veracity Learning is using their cloud service.

#### Step 1: Create an Account

1. **Visit lrs.io**: Go to https://lrs.io and create an account
2. **Choose a Plan**: Free accounts support up to 100MB storage and ~100,000 statements
3. **Verify Your Email**: Complete the email verification process

#### Step 2: Create an LRS Instance

1. **Login to your lrs.io account**
2. **Create a New LRS**: Click "Create LRS" and give it a name (e.g., "my-learning-analytics")
3. **Note Your LRS Details**: Record the LRS endpoint URL provided

#### Step 3: Generate Access Keys

**⚠️ Important**: You must use access keys, not your lrs.io account credentials.

1. **Navigate to Access Keys**: In your LRS dashboard, find the "Access Keys" or "API Keys" section
2. **Create New Access Key**: Click "Generate New Access Key"
3. **Configure Permissions**: Ensure the key has read and write permissions for statements
4. **Record Credentials**: Save both the username and password for the access key

Your endpoint will look like: `https://your-lrs-name.lrs.io`

### Option 2: Self-Hosted Installation

For organizations requiring on-premises deployment, Veracity Learning can be self-hosted.

#### Prerequisites

- **MongoDB**: Must be installed and running
- **Server**: Windows or Linux server with appropriate resources
- **Network**: Properly configured firewall and network access
- **SSL Certificate**: Recommended for production deployments

#### Installation Steps

1. **Download the Software**: Contact Veracity for download links or purchase the enterprise version
2. **Extract the Archive**: Unzip to your desired installation directory
3. **Install MongoDB**: Ensure MongoDB is installed and running
4. **Run Configuration**: Execute the installer with `--configure` option:

```bash
# On Linux
./lrs2-linux --configure

# On Windows
lrs2-windows.exe --configure
```

5. **Follow Configuration Prompts**: Answer the setup questions (see Configuration section below)
6. **Start the Service**: Run the executable to start the LRS server

For detailed self-hosted installation instructions, refer to the [[official Veracity documentation](https://veracitytech.zohodesk.com/portal/en/kb/articles/installation)](https://veracitytech.zohodesk.com/portal/en/kb/articles/installation).

## Configuring LearnMCP-xAPI

### Cloud Service Configuration

For lrs.io cloud service, configure your `.env` file:

```env
# Plugin Selection
LRS_PLUGIN=veracity

# Veracity LRS Cloud Configuration
VERACITY_ENDPOINT=https://your-lrs-name.lrs.io
VERACITY_USERNAME=your-access-key-username
VERACITY_PASSWORD=your-access-key-password

# Optional: LRS name for multi-tenant setups
VERACITY_LRS_NAME=mylrs

# Actor Configuration (unique per student)
ACTOR_UUID=student-alice-12345

# Optional Configuration
ENV=development
LOG_LEVEL=INFO
```

### Self-Hosted Configuration

For self-hosted installations:

```env
# Plugin Selection
LRS_PLUGIN=veracity

# Veracity LRS Self-Hosted Configuration
VERACITY_ENDPOINT=https://your-lrs-server.example.com
VERACITY_USERNAME=your-access-key-username
VERACITY_PASSWORD=your-access-key-password

# Optional: LRS name for multi-tenant setups
VERACITY_LRS_NAME=main-lrs

# Actor Configuration (unique per student)
ACTOR_UUID=student-alice-12345

# SSL Configuration for production
VERACITY_VERIFY_SSL=true

# Optional Configuration
ENV=production
LOG_LEVEL=INFO
```

### Configuration Parameters

**Required Parameters:**
- `VERACITY_ENDPOINT`: Your LRS endpoint URL (without `/xapi` - the plugin adds this automatically)
- `VERACITY_USERNAME`: Access key username (not your lrs.io account username)
- `VERACITY_PASSWORD`: Access key password (not your lrs.io account password)

**Optional Parameters:**
- `VERACITY_LRS_NAME`: LRS name for multi-tenant setups (default: "default")
- `VERACITY_VERIFY_SSL`: Enable SSL certificate verification (default: true)
- `VERACITY_TIMEOUT`: Request timeout in seconds (default: 30)
- `VERACITY_RETRY_ATTEMPTS`: Number of retry attempts for failed requests (default: 3)

## Testing the Integration

### Step 1: Verify Configuration

Ensure your `.env` file is properly configured with the correct endpoint and access key credentials.

### Step 2: Start LearnMCP-xAPI

```bash
python -m learnmcp_xapi.main
```

### Step 3: Check Connection

If configured correctly, you should see log messages indicating successful connection to Veracity LRS:

```
INFO: Successfully connected to Veracity LRS
INFO: LRS endpoint: https://your-lrs-name.lrs.io
INFO: Ready to record learning statements
```

### Step 4: Test Statement Recording

You can test the integration by using the MCP tools to record a test learning statement. The statement should appear in your Veracity LRS dashboard.

## Self-Hosted Configuration Details

If you're setting up a self-hosted Veracity Learning instance, you'll need to answer several configuration questions during installation:

### Key Configuration Questions

1. **MongoDB Connection**: Provide the MongoDB connection string
2. **External Hostname**: The public DNS name users will access
3. **Port Configuration**: Internal and external port numbers
4. **SSL Certificate**: Whether to use SSL/TLS
5. **Super-Admin Email**: Administrator account email
6. **Subdomain Routing**: Enable/disable subdomain-based LRS routing
7. **Database Name**: MongoDB database name for system data
8. **Encryption Key**: Random string for encryption functions
9. **Email Configuration**: SMTP settings for user notifications

### Example Configuration

```bash
MongoDB Connection: mongodb://localhost:27017
External Hostname: lrs.yourcompany.com
Internal Port: 8080
External Port: 443
SSL Enabled: Yes
Super-Admin Email: admin@yourcompany.com
Disable Subdomains: No
Database Name: VeracityLRS
Encryption Key: your-random-encryption-key-here
```

## Advanced Configuration

### Multi-Tenant Setup

Veracity Learning supports multiple LRS instances within a single deployment:

```env
# Different LRS instances for different courses/programs
VERACITY_LRS_NAME=course-math-101
# or
VERACITY_LRS_NAME=program-computer-science
# or
VERACITY_LRS_NAME=department-engineering
```

### Production Environment Variables

For production deployments:

```env
# Production Veracity Configuration
VERACITY_ENDPOINT=https://lrs.yourcompany.com
VERACITY_USERNAME=production-api-key-username
VERACITY_PASSWORD=production-api-key-password
VERACITY_LRS_NAME=production-lrs
VERACITY_VERIFY_SSL=true
VERACITY_TIMEOUT=60
VERACITY_RETRY_ATTEMPTS=5

# Security
ENV=production
LOG_LEVEL=WARNING
```

### Performance Tuning

For high-volume deployments:

```env
# Connection Pool Settings
VERACITY_MAX_CONNECTIONS=20
VERACITY_CONNECTION_POOL_SIZE=10

# Batch Processing
VERACITY_BATCH_SIZE=100
VERACITY_BATCH_TIMEOUT=5

# Retry Configuration
VERACITY_RETRY_BACKOFF=exponential
VERACITY_MAX_RETRY_DELAY=300
```

## Troubleshooting

### Common Issues

**Connection Refused Error**
- Verify the endpoint URL is correct and accessible
- Check that you're not including `/xapi` in the endpoint URL
- Ensure firewall/network rules allow access to the LRS

**Authentication Failed Error**
- Verify you're using access key credentials, not account credentials
- Check that the access key has proper read/write permissions
- Ensure the access key hasn't expired or been revoked

**SSL Certificate Errors**
- For self-hosted: Verify SSL certificate is properly configured
- For cloud service: Ensure `VERACITY_VERIFY_SSL=true` (default)
- Check system clock synchronization

**Multi-Tenant Issues**
- Verify the `VERACITY_LRS_NAME` matches an existing LRS in your Veracity instance
- Check access key permissions for the specific LRS
- Ensure proper subdomain configuration (self-hosted only)

### Viewing Learning Records

#### Cloud Service (lrs.io)

1. **Login to lrs.io**: Access your account dashboard
2. **Select Your LRS**: Choose the appropriate LRS instance
3. **View Statements**: Navigate to the statements or analytics section
4. **Filter by Actor**: Use the actor UUID to view specific student records

#### Self-Hosted

1. **Access Admin Interface**: Go to your LRS server URL
2. **Login as Super-Admin**: Use the administrator credentials
3. **Navigate to LRS**: Select the appropriate LRS instance
4. **View Analytics**: Access the built-in analytics and visualization tools

### Performance Monitoring

Monitor your Veracity LRS performance:

```bash
# Check connection status
curl -u username:password https://your-lrs.lrs.io/xapi/about

# Test statement submission
curl -X POST -u username:password \
  -H "Content-Type: application/json" \
  -H "X-Experience-API-Version: 1.0.3" \
  -d '{"actor":{"name":"Test"},"verb":{"id":"http://adlnet.gov/expapi/verbs/experienced"},"object":{"id":"http://example.com/test"}}' \
  https://your-lrs.lrs.io/xapi/statements
```

### Analytics and Reporting

Veracity Learning provides comprehensive analytics tools:

- **Real-time Dashboards**: Monitor learning activity as it happens
- **Custom Reports**: Create reports based on specific learning objectives
- **Data Export**: Export statements for external analysis
- **Visualization Tools**: Built-in charts and graphs for learning analytics
- **API Access**: Programmatic access to analytics data

## Migration and Backup

### Cloud Service Backup

- **Export Statements**: Use the export functionality to download your data
- **Access Keys**: Keep a secure backup of your access key credentials
- **Configuration**: Document your LRS configuration and setup

### Self-Hosted Backup

```bash
# MongoDB backup
mongodump --db your-lrs-database --out /backup/mongodb/

# Configuration backup
cp .env /backup/config/
cp /etc/vtclrs/* /backup/config/

# Complete system backup
tar -czf veracity-backup-$(date +%Y%m%d).tar.gz /etc/vtclrs/ /backup/mongodb/
```

Veracity Learning LRS provides a comprehensive, enterprise-ready platform for xAPI-based learning analytics. Whether using the cloud service or self-hosted deployment, this setup will enable robust learning record storage and analysis through LearnMCP-xAPI integration!
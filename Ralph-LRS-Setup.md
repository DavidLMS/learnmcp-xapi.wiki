# Ralph LRS Setup Guide

Ralph LRS is an enterprise-grade xAPI Learning Record Store developed by France Université Numérique (FUN). It provides a robust, scalable solution for storing and managing learning records with support for multiple authentication methods including Basic Auth and OpenID Connect (OIDC).

## What is Ralph LRS?

Ralph LRS is designed for production environments and offers:

- **Enterprise-Grade Performance**: Built to handle high-volume xAPI statement ingestion
- **Multiple Authentication Methods**: Supports Basic Authentication and OIDC for flexible integration
- **xAPI 1.0.3 Compliance**: Full conformance with the xAPI specification
- **Scalable Architecture**: Designed for institutional and enterprise deployments
- **Open Source**: Released under the MIT license by France Université Numérique
- **Container-Ready**: Docker support for easy deployment and scaling

## Installation Options

### Option 1: Docker Compose (Recommended)

Ralph LRS provides official Docker images for easy deployment. This is the recommended approach for both development and production.

#### Step 1: Download Docker Compose Configuration

Create a new directory for your Ralph LRS setup:

```bash
mkdir ralph-lrs
cd ralph-lrs
```

Create a `docker-compose.yml` file:

```yaml
version: '3.8'

services:
  postgresql:
    image: postgres:13
    environment:
      POSTGRES_DB: ralph
      POSTGRES_USER: ralph
      POSTGRES_PASSWORD: ralph_password
    volumes:
      - postgresql_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  ralph:
    image: fundocker/ralph:latest
    environment:
      RALPH_DATABASE_URL: postgresql://ralph:ralph_password@postgresql:5432/ralph
      RALPH_SECRET_KEY: your-secret-key-here-change-this
      RALPH_ALLOWED_HOSTS: localhost,127.0.0.1
    ports:
      - "8100:8100"
    depends_on:
      - postgresql
    volumes:
      - ralph_data:/app/data

volumes:
  postgresql_data:
  ralph_data:
```

#### Step 2: Start Ralph LRS

```bash
# Start the services
docker-compose up -d

# Check the logs to ensure everything started correctly
docker-compose logs ralph
```

#### Step 3: Verify Installation

Open your browser and navigate to `http://localhost:8100`. You should see the Ralph LRS interface.

### Option 2: Manual Installation

For more control over the installation, you can install Ralph LRS manually. See the [[Ralph LRS documentation](https://github.com/openfun/ralph)](https://github.com/openfun/ralph) for detailed instructions.

## Authentication Configuration

Ralph LRS supports two authentication methods. Choose the one that best fits your deployment needs.

### Method 1: Basic Authentication (Simpler)

Basic Authentication is easier to set up and perfect for development or simple deployments.

#### Step 1: Create User Credentials

Access the Ralph LRS admin interface and create a user account:

1. **Open your browser** and go to `http://localhost:8100`
2. **Create an admin account** (if this is your first setup)
3. **Navigate to User Management** and create a new user for LearnMCP-xAPI
4. **Record the username and password** for configuration

#### Step 2: Configure LearnMCP-xAPI

Create or edit your `.env` file:

```env
# Plugin Selection
LRS_PLUGIN=ralph

# Ralph LRS Basic Authentication
RALPH_ENDPOINT=http://localhost:8100
RALPH_USERNAME=your-ralph-username
RALPH_PASSWORD=your-ralph-password

# Actor Configuration (unique per student)
ACTOR_UUID=student-alice-12345

# Optional Configuration
ENV=development
LOG_LEVEL=INFO
```

### Method 2: OpenID Connect (OIDC) - Recommended for Production

OIDC provides more secure authentication and is recommended for production deployments.

#### Step 1: Set up Keycloak (Identity Provider)

If you don't have an existing OIDC provider, you can use Keycloak. Add this to your `docker-compose.yml`:

```yaml
  keycloak:
    image: quay.io/keycloak/keycloak:latest
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin_password
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgresql:5432/keycloak
      KC_DB_USERNAME: ralph
      KC_DB_PASSWORD: ralph_password
    ports:
      - "8080:8080"
    depends_on:
      - postgresql
    command: start-dev
```

Update your PostgreSQL service to create the Keycloak database:

```yaml
  postgresql:
    image: postgres:13
    environment:
      POSTGRES_DB: ralph
      POSTGRES_USER: ralph
      POSTGRES_PASSWORD: ralph_password
    volumes:
      - postgresql_data:/var/lib/postgresql/data
      - ./init-keycloak-db.sql:/docker-entrypoint-initdb.d/init-keycloak-db.sql
    ports:
      - "5432:5432"
```

Create `init-keycloak-db.sql`:

```sql
CREATE DATABASE keycloak;
```

#### Step 2: Configure OIDC Client

1. **Access Keycloak Admin**: Go to `http://localhost:8080` and login with admin credentials
2. **Create a Realm**: Create a new realm (e.g., "ralph")
3. **Create a Client**: 
   - Client ID: `ralph-lrs`
   - Client Protocol: `openid-connect`
   - Access Type: `confidential`
4. **Record Client Credentials**: Note the client ID and client secret

#### Step 3: Configure LearnMCP-xAPI for OIDC

Update your `.env` file:

```env
# Plugin Selection
LRS_PLUGIN=ralph

# Ralph LRS OIDC Authentication
RALPH_ENDPOINT=http://localhost:8100
RALPH_OIDC_TOKEN_URL=http://localhost:8080/auth/realms/ralph/protocol/openid-connect/token
RALPH_OIDC_CLIENT_ID=ralph-lrs
RALPH_OIDC_CLIENT_SECRET=your-client-secret-here

# Actor Configuration (unique per student)
ACTOR_UUID=student-alice-12345

# Optional Configuration
ENV=development
LOG_LEVEL=INFO
```

## Testing the Integration

### Step 1: Start LearnMCP-xAPI

```bash
python -m learnmcp_xapi.main
```

### Step 2: Verify Connection

If configured correctly, you should see log messages indicating successful authentication and connection to Ralph LRS.

### Step 3: Test Statement Recording

You can test the integration by recording a test statement using the MCP tools. The statement should appear in the Ralph LRS interface.

## Configuration Options

### Advanced Ralph LRS Configuration

You can customize Ralph LRS behavior by modifying the Docker environment variables:

```yaml
ralph:
  image: fundocker/ralph:latest
  environment:
    # Database Configuration
    RALPH_DATABASE_URL: postgresql://ralph:ralph_password@postgresql:5432/ralph
    
    # Security
    RALPH_SECRET_KEY: your-very-long-secret-key-here
    RALPH_ALLOWED_HOSTS: localhost,127.0.0.1,your-domain.com
    
    # Performance Tuning
    RALPH_STATEMENT_MAX_LENGTH: 1000000
    RALPH_BATCH_SIZE: 1000
    
    # Logging
    RALPH_LOG_LEVEL: INFO
    
    # CORS (if needed for web applications)
    RALPH_CORS_ALLOWED_ORIGINS: http://localhost:3000,https://your-app.com
```

### LearnMCP-xAPI Plugin Configuration

Additional configuration options for the Ralph plugin:

```env
# Connection Settings
RALPH_TIMEOUT=30
RALPH_RETRY_ATTEMPTS=3

# SSL Configuration (for production)
RALPH_VERIFY_SSL=true

# Connection Pool Settings
RALPH_MAX_CONNECTIONS=10
```

## Troubleshooting

### Common Issues

**Connection Refused Error**
- Verify Ralph LRS is running on the correct port (default: 8100)
- Check Docker container status: `docker-compose ps`
- Review Ralph logs: `docker-compose logs ralph`

**Authentication Failed Error**
- **Basic Auth**: Verify username and password are correct
- **OIDC**: Check token URL, client ID, and client secret
- Ensure the user has appropriate permissions in Ralph LRS

**Database Connection Issues**
- Check PostgreSQL container is running: `docker-compose ps postgresql`
- Verify database credentials in docker-compose.yml
- Check database logs: `docker-compose logs postgresql`

**OIDC Token Issues**
- Verify Keycloak is accessible at the token URL
- Check client configuration in Keycloak admin interface
- Ensure client secret is correctly copied
- Verify realm name in token URL matches Keycloak configuration

### Viewing Learning Records

To view recorded xAPI statements in Ralph LRS:

1. Access the Ralph admin interface at `http://localhost:8100`
2. Login with your admin credentials
3. Navigate to the xAPI statements section
4. Filter by actor UUID to see specific student records

### Performance Monitoring

Monitor Ralph LRS performance:

```bash
# Check container resource usage
docker stats

# View detailed logs
docker-compose logs -f ralph

# Check database performance
docker-compose exec postgresql psql -U ralph -d ralph -c "SELECT COUNT(*) FROM xapi_statement;"
```

## Production Deployment Considerations

### Security

- **Use HTTPS**: Configure SSL/TLS certificates for production
- **Strong Secrets**: Use strong, unique secret keys
- **Network Security**: Implement proper firewall rules and network segmentation
- **Regular Updates**: Keep Ralph LRS and dependencies updated

### Scalability

- **Database Optimization**: Consider PostgreSQL tuning for high-volume deployments
- **Load Balancing**: Use multiple Ralph instances behind a load balancer
- **Monitoring**: Implement application and infrastructure monitoring
- **Backup Strategy**: Regular database backups and disaster recovery planning

### Environment Variables for Production

```env
# Production Ralph Configuration
RALPH_ENDPOINT=https://your-ralph-lrs.example.com
RALPH_OIDC_TOKEN_URL=https://your-keycloak.example.com/auth/realms/production/protocol/openid-connect/token
RALPH_VERIFY_SSL=true
RALPH_TIMEOUT=60
RALPH_RETRY_ATTEMPTS=5
```

Ralph LRS provides a robust, enterprise-ready foundation for xAPI-based learning analytics. With this setup complete, you're ready to capture and analyze learning activities at scale through the LearnMCP-xAPI integration!
LRS SQL is an open-source xAPI Learning Record Store from Yet Analytics that provides a simple, lightweight solution for storing and managing learning records. This guide will walk you through the complete setup process, from downloading LRS SQL to testing your integration with LearnMCP-xAPI.

## What is LRS SQL?

LRSQL is a SQL-based Learning Record Store that supports multiple SQL database management systems (DBMSs) like SQLite and Postgres. It's perfect for development and testing because:

- **Zero Configuration Database**: Uses SQLite by default - no database setup required
- **Web-Based Interface**: Built-in admin dashboard for managing statements and credentials
- **xAPI 1.0.3 Compliant**: Conformant with the ADL LRS Test Suite
- **Cross-Platform**: Runs on Windows, Linux, and macOS
- **Open Source**: Released under the Apache 2.0 license

## Downloading and Starting LRS SQL

### Step 1: Download LRS SQL

1. **Visit the GitHub Releases page**: Go to https://github.com/yetanalytics/lrsql/releases

2. **Download the latest release**: Download lrsql.zip from the latest release

3. **Extract the package**: Unzip the package to a directory of your choice (e.g., `C:\lrsql` on Windows or `~/lrsql` on macOS/Linux)

### Step 2: Configure Admin Credentials

Before starting LRS SQL, you need to set up admin credentials:

1. **Navigate to the config directory** in the extracted LRS SQL folder

2. **Rename lrsql.json.example to lrsql.json**

3. **Edit the config/lrsql.json file** using any text editor and remove the object `database`

4. **Set your admin credentials** by updating these fields:
   ```json
     "adminUserDefault": "your-admin-username",
     "adminPassDefault": "your-admin-password"
   ```

### Step 3: Start LRS SQL

1. **Open a terminal/command prompt** in the extracted LRS SQL directory

2. **Run LRS SQL with SQLite** (simplest option):
   ```bash
   # On Windows
   .\bin\run_sqlite.bat
   
   # On macOS/Linux
   ./bin/run_sqlite.sh
   ```

3. **Wait for startup**: You should see output indicating that LRS SQL is starting up. Look for a message like:
   ```
   LRS SQL started on port 8080
   Access the admin interface at http://localhost:8080
   ```

4. **Verify it's running**: Open your web browser and navigate to `http://localhost:8080`. You should see the LRS SQL admin interface.

## Creating API Credentials

Once LRS SQL is running, you need to create API credentials for LearnMCP-xAPI to authenticate with the LRS.

### Step 1: Access the Admin Interface

1. **Open your browser** and go to `http://localhost:8080`
2. **Login with default credentials** (check the startup logs for the admin username and password)

### Step 2: Create New Credentials

1. **Navigate to Credentials**: Look for a "Credentials" or "API Keys" section in the admin interface
2. **Click "Create New Credential"** or similar button
3. **Configure the credential**:
   - **Name**: Give it a descriptive name like "LearnMCP-xAPI"
   - **Permissions**: Ensure it has read and write permissions for statements
   - **Scope**: Set to "All" or configure specific permissions as needed

4. **Save the credential**: Click "Create" or "Save"

### Step 3: Record Your API Key and Secret

After creating the credential, you'll see:
- **API Key**: A string like `abc123def456` (this is your LRS_KEY)
- **API Secret**: A longer string like `xyz789uvw012` (this is your LRS_SECRET)

**⚠️ Important**: Copy both values immediately and store them securely.

## Configuring LearnMCP-xAPI to Connect

Now that LRS SQL is running and you have API credentials, configure LearnMCP-xAPI to connect.

### Step 1: Update Your Environment Configuration

Create or edit your `.env` file in the LearnMCP-xAPI directory:

```env
# LRS Configuration
LRS_ENDPOINT=http://localhost:8080
LRS_KEY=your-api-key-here
LRS_SECRET=your-api-secret-here

# Actor Configuration (unique per student)
ACTOR_UUID=student-alice-12345

# Optional Configuration
ENV=development
LOG_LEVEL=INFO
```

**Replace the placeholders**:
- `your-api-key-here`: Use the API Key from Step 3
- `your-api-secret-here`: Use the API Secret from Step 3
- `student-alice-12345`: Use a unique identifier for each student

LRS SQL provides a robust foundation for xAPI-based learning analytics. With this setup complete, you're ready to start capturing and analyzing learning activities through the LearnMCP-xAPI integration!
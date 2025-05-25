This comprehensive guide will walk you through setting up Claude Desktop to work with LearnMCP-xAPI using the Model Context Protocol (MCP). By the end of this guide, you'll have Claude functioning as an intelligent learning companion that can record and analyze learning activities.

## What is Claude Desktop + MCP Integration?

Claude Desktop with MCP integration transforms Claude from a general AI assistant into a personalized learning coach that can:

- **Record Learning Activities**: Log practice sessions, achievements, and progress automatically
- **Analyze Learning Patterns**: Review your learning history and identify trends
- **Provide Personalized Recommendations**: Suggest next learning steps based on your data
- **Track Skill Development**: Monitor progress across different subjects and skills

The integration works by connecting Claude Desktop (the client) to LearnMCP-xAPI (the MCP server), which then communicates with your Learning Record Store.

## Prerequisites

Before starting, ensure you have:

- **Claude Desktop Application**: Latest version installed
- **LearnMCP-xAPI Server**: Set up and running
- **Python Environment**: With LearnMCP-xAPI dependencies installed
- **LRS Running**: LRS SQL or another compatible LRS

## Setting Up the MCP Server Connection

### Step 1: Locate Configuration File

The Claude Desktop configuration file location depends on your operating system:

**macOS:**
```
~/Library/Application Support/Claude/claude_desktop_config.json
```

**Windows:**
```
%APPDATA%\Claude\claude_desktop_config.json
```

**Linux:**
Claude Desktop is not yet available on Linux. Linux users should build a custom MCP client to connect to LearnMCP-xAPI.

### Step 2: Create Configuration File

1. **Navigate to the configuration directory**: Use your file manager or command line

2. **Create the file if it doesn't exist**: The `claude_desktop_config.json` file might not exist initially

3. **Open in a text editor**: Use any text editor (VS Code, Notepad++, TextEdit, etc.)

### Step 3: Configure LearnMCP-xAPI Server

Add the following configuration to your `claude_desktop_config.json` file:

```json
{
  "mcpServers": {
    "learnmcp-xapi": {
      "command": "/absolute/path/to/python",
      "args": [
        "/absolute/path/to/learnmcp-xapi/run_server.py"
      ],
      "env": {
        "ENV": "development",
        "LRS_ENDPOINT": "http://localhost:8080",
        "LRS_KEY": "your-lrs-api-key",
        "LRS_SECRET": "your-lrs-api-secret",
        "ACTOR_UUID": "student-alice-12345",
        "LOG_LEVEL": "INFO"
      }
    }
  }
}
```

**⚠️ Important Configuration Notes:**

- **Use absolute paths**: Relative paths like `~/` or `.\` won't work
- **Replace placeholders**: Update all the placeholder values with your actual configuration
- **JSON syntax**: Ensure proper JSON formatting (use a JSON validator if needed)

### Step 4: Find Your Absolute Paths

**Python Path:**
```bash
# On macOS/Linux
which python3

# On Windows
where python
```

**Project Path:**
```bash
# Navigate to your LearnMCP-xAPI directory and get the full path
cd /path/to/learnmcp-xapi
pwd  # On macOS/Linux
cd  # On Windows (shows current directory)
```

**Example configurations:**

**macOS Example:**
```json
{
  "mcpServers": {
    "learnmcp-xapi": {
      "command": "/usr/local/bin/python3",
      "args": [
        "/Users/alice/projects/learnmcp-xapi/run_server.py"
      ],
      "env": {
        "ENV": "development",
        "LRS_ENDPOINT": "http://localhost:8080",
        "LRS_KEY": "abc123def456",
        "LRS_SECRET": "xyz789uvw012pqr345stu678",
        "ACTOR_UUID": "student-alice-12345",
        "LOG_LEVEL": "INFO"
      }
    }
  }
}
```

**Windows Example:**
```json
{
  "mcpServers": {
    "learnmcp-xapi": {
      "command": "C:\\Python39\\python.exe",
      "args": [
        "C:\\Users\\Alice\\learnmcp-xapi\\run_server.py"
      ],
      "env": {
        "ENV": "development",
        "LRS_ENDPOINT": "http://localhost:8080",
        "LRS_KEY": "abc123def456",
        "LRS_SECRET": "xyz789uvw012pqr345stu678",
        "ACTOR_UUID": "student-alice-12345",
        "LOG_LEVEL": "INFO"
      }
    }
  }
}
```

## Configuring Unique Student Identifiers

Each student must have a unique ACTOR_UUID to ensure their learning records are tracked separately.

### Understanding ACTOR_UUID

The ACTOR_UUID serves as:
- **Student Identity**: Unique identifier for each learner.
- **Data Separation**: Ensures learning records don't mix between students.
- **Privacy Protection**: No personal information is stored, just a unique ID.

### Choosing Good ACTOR_UUIDs

**Good examples:**
- `student-alice-12345` (descriptive + unique number)
- `learner-cs-major-001` (role + identifier)
- `user-spring2025-alice` (semester + name)

**Avoid:**
- Personal information (email addresses, full names, SSNs)
- Common patterns that might collide (`student-1`, `user-a`)
- Sensitive identifiers that could be guessed

### Multi-Student Setup Example

For different students using the same LRS:

**Student Alice Configuration:**
```json
{
  "mcpServers": {
    "learnmcp-xapi": {
      "command": "/usr/local/bin/python3",
      "args": ["/Users/alice/learnmcp-xapi/run_server.py"],
      "env": {
        "LRS_ENDPOINT": "https://school.edu/lrs",
        "LRS_KEY": "shared-api-key",
        "LRS_SECRET": "shared-api-secret",
        "ACTOR_UUID": "student-alice-12345",
        "LOG_LEVEL": "INFO"
      }
    }
  }
}
```

**Student Bob Configuration:**
```json
{
  "mcpServers": {
    "learnmcp-xapi": {
      "command": "/usr/local/bin/python3",
      "args": ["/Users/bob/learnmcp-xapi/run_server.py"],
      "env": {
        "LRS_ENDPOINT": "https://school.edu/lrs",
        "LRS_KEY": "shared-api-key",
        "LRS_SECRET": "shared-api-secret",
        "ACTOR_UUID": "student-bob-67890",
        "LOG_LEVEL": "INFO"
      }
    }
  }
}
```

## Testing the Integration with Example Activities

Once your configuration is complete, test the integration to ensure everything works.

### Step 1: Restart Claude Desktop

1. **Quit Claude Desktop** completely (don't just close the window)
2. **Restart the application**
3. **Wait for startup**: Give Claude Desktop a moment to initialize the MCP servers

### Step 2: Test Available Tools

Ask Claude to list the available learning tools:

> "What learning tools do you have available?"

Claude should respond with information about the three LearnMCP-xAPI tools:
- **record_xapi_statement**: For logging learning activities
- **get_xapi_statements**: For retrieving learning history  
- **list_available_verbs**: For seeing available learning actions

### Step 3: Test Statement Recording

Try recording a simple learning activity:

> "Record that I practiced Python programming with level 2"

Claude should:
1. Ask for permission to use the MCP tools (click "Allow")
2. Process the request and record the statement
3. Confirm that the statement was successfully recorded with a statement ID

### Step 4: Test Statement Retrieval

Check your learning history:

> "Show me my recent learning activities"

Claude should retrieve and display your recorded learning statements, including the Python practice session you just recorded.

The combination of Claude Desktop and LearnMCP-xAPI creates a powerful personalized learning environment that grows smarter as you use it. Your AI learning companion is now ready to help you achieve your educational goals!
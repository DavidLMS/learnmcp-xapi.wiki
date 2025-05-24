LearnMCP-xAPI is designed to work seamlessly with any xAPI 1.0.3 compliant Learning Record Store (LRS). This page provides comprehensive guides for integrating with different LRS solutions, from local development setups to production-ready deployments.

## What is an LRS?

A Learning Record Store (LRS) is a server that stores and provides access to learning records. In the xAPI ecosystem, the LRS serves as the central repository for all learning activities, storing statements that describe what learners have done, achieved, or experienced.

## Available Integrations

### SQL LRS - Local Development Setup

[SQL LRS](https://github.com/yetanalytics/lrsql) is an open-source, lightweight LRS perfect for development and testing. It's easy to set up and runs locally on your machine.

**Key Features:**
- Optional SQLite backend (no additional database setup required)
- Web-based admin interface
- Full xAPI 1.0.3 compliance
- Perfect for development and prototyping

**Setup Guide:** [SQL LRS Integration Guide](SQL-LRS-Setup)

This guide covers:
- Downloading and starting LRSQL
- Creating API credentials
- Configuring LearnMCP-xAPI to connect
- Testing the integration
- Viewing learning statements in the web interface

**More LRS integration guides coming soon...**
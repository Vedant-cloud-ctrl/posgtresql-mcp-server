# PostgreSQL MCP Server

A Model Context Protocol (MCP) server that provides PostgreSQL database access to Claude and other MCP clients.

## Features

- **Query Execution**: Run SELECT queries on your PostgreSQL database
- **Data Modification**: Execute INSERT, UPDATE, and DELETE statements
- **Schema Exploration**: List tables and inspect table structures
- **Connection Pooling**: Efficient database connection management
- **Environment Configuration**: Easy setup with .env files

## Prerequisites

- Node.js (v16 or higher)
- PostgreSQL database (local or remote)
- npm or yarn

## Installation

1. Clone or download this repository

2. Install dependencies:
\\\ash
npm install
\\\

3. Create a \.env\ file based on \.env.example\:
\\\ash
cp .env.example .env
\\\

4. Edit \.env\ with your PostgreSQL credentials:
\\\env
DB_HOST=localhost

DB_PORT=5432

DB_NAME=your_database

DB_USER=your_username

DB_PASSWORD=your_password

DB_MAX_POOL_SIZE=10

DB_QUERY_TIMEOUT=30000
\\\

## Usage

### Running the Server

\\\ash
npm start
\\\

### Configuring with Claude Desktop

Add this server to your Claude Desktop configuration file:

**Windows**: \%APPDATA%\\Claude\\claude_desktop_config.json\
**macOS**: \~/Library/Application Support/Claude/claude_desktop_config.json\

\\\json
{
  "mcpServers": {
    "postgres": {
      "command": "node",
      "args": ["C:\\\\path\\\\to\\\\postgres-mcp-server\\\\src\\\\index.js"],
      "env": {
        "DB_HOST": "localhost",
        "DB_PORT": "5432",
        "DB_NAME": "your_database",
        "DB_USER": "your_username",
        "DB_PASSWORD": "your_password"
      }
    }
  }
}
\\\

## Available Tools

### 1. query
Execute SELECT queries to retrieve data.

**Example**:
\\\
SELECT * FROM users WHERE age > 18
\\\

### 2. execute
Run INSERT, UPDATE, or DELETE statements.

**Example**:
\\\
INSERT INTO users (name, email) VALUES ('John', 'john@example.com')
\\\

### 3. list_tables
List all tables in the current database schema.

### 4. describe_table
Get detailed information about a table's structure including columns, data types, and constraints.

**Example**:
\\\
Table name: users
\\\

## Security Considerations

- **Never commit your .env file** to version control
- Use read-only database users when possible
- Limit database permissions to only what's necessary
- Consider using SSL/TLS for database connections
- Validate and sanitize user inputs

## Troubleshooting

### Connection Issues

If you can't connect to the database:
1. Verify PostgreSQL is running
2. Check your credentials in .env
3. Ensure PostgreSQL is configured to accept connections
4. Check firewall settings

### Permission Errors

If you get permission errors:
1. Verify your database user has necessary privileges
2. Check schema permissions
3. Ensure the database exists

## Development

To contribute or modify:

1. Make changes to \src/index.js\
2. Test thoroughly with your PostgreSQL database
3. Update documentation as needed

## License

ISC

## Support

For issues and questions, please create an issue on the project repository.

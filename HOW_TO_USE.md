# How to Use Your PostgreSQL MCP Server with Claude Desktop

## Step 1: Update Your Password
Edit the .env file and replace YOUR_ACTUAL_PASSWORD_HERE with your real PostgreSQL password.

## Step 2: Install Dependencies (if not done)
Run: npm install

## Step 3: Add to Claude Desktop Configuration

1. Open your Claude Desktop config file:
   - Location: %APPDATA%\Claude\claude_desktop_config.json
   - Full path: C:\Users\Vedant\AppData\Roaming\Claude\claude_desktop_config.json

2. Copy the configuration from claude_desktop_config_example.json 

3. Paste it into your Claude Desktop config file

4. Update the password in the config file to match your PostgreSQL password

5. Restart Claude Desktop

## Step 4: Using the MCP Server

Once configured, you can ask Claude to:

### List All Tables
"Show me all the tables in my database"

### Describe a Table
"What columns does the users table have?"

### Query Data
"Get all records from the customers table where age > 25"

### Insert Data
"Add a new user with name 'John' and email 'john@example.com' to the users table"

### Update Data
"Update the status to 'active' for user with id 5"

### Delete Data
"Delete all orders where status is 'cancelled'"

## Important Notes

- Make sure PostgreSQL is running before using the MCP
- Your database credentials must be correct
- Claude Desktop needs to be restarted after config changes

## Testing

You can test the server manually by running:
npm start

Then it will wait for input via stdio (this is how Claude communicates with it).

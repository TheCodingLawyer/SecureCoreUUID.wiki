# Setup Guide

This guide walks you through installing and configuring SecureCoreUUID on your backend servers and proxy.

---

## Requirements

- **Minecraft Server:** Paper 1.21.x (or compatible Spigot fork)
- **Java:** Java 21 or higher
- **Database:** SQLite (built-in) or MySQL (required for proxy reservations)
- **Proxy:** Velocity or BungeeCord (optional, recommended in ONLINE mode)

---

## Quick Start

### Step 1: Install Backend Plugin

1. Download `SecureCoreUUID-1.0.0.jar`
2. Place in your `plugins/` folder
3. Start the server

```bash
# Linux/Mac
./start.sh

# Windows
start.bat
```

### Step 2: Initial Configuration

The plugin creates a default config on first run:
```
plugins/SecureCoreUUID/config.yml
```

**Default behavior:**
- Protection enabled
- Premium blocked from offline usernames
- Offline blocked from premium usernames  
- Cleanup disabled (data preserved)
- SQLite database

### Step 3: Restart

Restart your server and the plugin is ready!

```
[INFO] [SecureCoreUUID] Enabling SecureCoreUUID v1.0.0
[INFO] [SecureCoreUUID] Plugin initialized successfully
```

---

## Configuration

See [Configuration Guide](Configuration) for detailed options.

**Basic configuration** (`config.yml`):

```yaml
plugin:
  enabled: true

protection:
  prevent-premium-from-offline: true
  prevent-offline-from-premium: true
  proxy-bypass-protection: true

cleanup:
  enabled: false  # Keep all data

database:
  type: "sqlite"  # or "mysql"
```

---

## Multi-Server Network Setup

### Install on Each Backend

1. Install `SecureCoreUUID-1.0.0.jar` on each backend server
2. Configure all backends to use the same MySQL database (recommended)
3. Plugin protects independently but shares data

### Install Proxy Plugin (Optional)

For enhanced UUID detection and proxy-level reservation checks:

- **Velocity:** `SecureCoreProxy-1.0.0.jar` in `plugins/` folder
- **BungeeCord:** `SecureCoreBungee-1.0.0.jar` in `plugins/` folder

These are **optional** but recommended for:
- Better UUID type detection
- Proxy-level username reservation enforcement
- Extra layer of security
- Future-proofing if proxy mode changes

---

## Database Setup

### SQLite (Single Server Only)

**No setup required!** Database file created automatically:
```
plugins/SecureCoreUUID/securecoreuuid.db
```

**Note:** SQLite is suitable for single backend servers. For proxy-level reservation checks or multi-server networks, MySQL is required.

### MySQL (Recommended for Networks and Proxy Reservations)

MySQL is **required** if you want:
- Username reservation checks at the proxy level
- Shared database across multiple backend servers
- Real-time synchronization across your network

#### Step 1: Create MySQL Database

Run these commands in your MySQL server:

```sql
CREATE DATABASE securecoreuuid;
CREATE USER 'secureuuid'@'localhost' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON securecoreuuid.* TO 'secureuuid'@'localhost';
FLUSH PRIVILEGES;
```

For remote connections (if proxy and backends are on different machines):

```sql
CREATE USER 'secureuuid'@'%' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON securecoreuuid.* TO 'secureuuid'@'%';
FLUSH PRIVILEGES;
```

#### Step 2: Configure Backend Server(s)

Edit `plugins/SecureCoreUUID/config.yml` on each backend:

```yaml
database:
  type: "mysql"
  host: "localhost"        # Your MySQL server IP
  port: 3306
  name: "securecoreuuid"
  user: "secureuuid"
  password: "your_secure_password"
  max-connections: 10
```

#### Step 3: Configure Proxy (If Using Reservation System)

**For Velocity:** Edit `plugins/SecureCoreProxy/config.toml`

```toml
[database]
type = "mysql"
host = "localhost"
port = 3306
name = "securecoreuuid"
user = "secureuuid"
password = "your_secure_password"
max-connections = 5

[reservation]
enabled = true
```

**For BungeeCord:** Edit `plugins/SecureCoreBungee/config.yml`

```yaml
database:
  type: "mysql"
  host: "localhost"
  port: 3306
  name: "securecoreuuid"
  user: "secureuuid"
  password: "your_secure_password"
  max-connections: 5

reservation:
  enabled: true
```

#### Step 4: Restart All Servers

1. Restart backend server(s) first (creates database tables)
2. Then restart proxy

Plugin creates tables automatically on first startup.

### Database Configuration Notes

**All servers must connect to the same MySQL database:**
- Use the same `host`, `port`, `name`, `user`, and `password` values
- Backend servers create and manage the database schema
- Proxy plugins read from the database for reservation checks
- Changes are synchronized in real-time across all servers

**Connection Pooling:**
- Backend servers: 10 connections (default)
- Proxy servers: 5 connections (default)
- Adjust `max-connections` based on your server load

---

## Verification

### Check Plugin Loaded

```
/plugins
# Should show: SecureCoreUUID v1.0.0
```

### Check Configuration

```
/securecoreuuid status
```

Output:
```
Plugin Status:
  Status: ENABLED
  Database: CONNECTED
  Records: 0
  Debug: enabled
```

### Check Database Connection

**SQLite:** Check for file at `plugins/SecureCoreUUID/securecoreuuid.db`

**MySQL:** Check server logs for:
```
[INFO] [SecureCoreUUID] MySQL connection established: localhost:3306
```

### Test Proxy Connection (If Using Proxy Plugin)

**Velocity/BungeeCord logs should show:**
```
[INFO] [SecureCoreProxy/SecureCoreBungee] Reservation checks: ENABLED
[INFO] [Database] MySQL connection established
```

---

## Next Steps

1. **Configure behavior** - See [Configuration Guide](Configuration)
2. **Understand how it works** - See [How It Works](How-It-Works)
3. **Learn commands** - See [Commands](Commands)
4. **Review best practices** - See [Best Server Setup](Best-Server-Setup)

---

## Troubleshooting

If you encounter issues during setup, see:
- [Troubleshooting Guide](Troubleshooting)
- [FAQ](FAQ)

**Common issues:**
- Plugin not loading? Check Java version (need 21+)
- Database connection errors? Verify credentials and network access
- Protection not working? Check config is enabled
- Proxy reservation errors with SQLite? Switch to MySQL (required for proxy-level checks)



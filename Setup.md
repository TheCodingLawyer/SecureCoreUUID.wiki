# Setup Guide

This guide walks you through installing and configuring SecureCoreUUID on your backend servers.

---

## 📋 Requirements

- **Minecraft Server:** Paper 1.21.x (or compatible Spigot fork)
- **Java:** Java 21 or higher
- **Database:** SQLite (built-in, no setup) or MySQL (optional)
- **Proxy:** Velocity or BungeeCord (optional but recommended, in ONLINE mode)

---

## ⚡ Quick Start

### Step 1: Install JAR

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
- ✅ Protection enabled
- ✅ Premium blocked from offline usernames
- ✅ Offline blocked from premium usernames  
- ✅ Cleanup disabled (data preserved)
- ✅ SQLite database

### Step 3: Restart

Restart your server and the plugin is ready!

```
[INFO] [SecureCoreUUID] Enabling SecureCoreUUID v1.0.0
[INFO] [SecureCoreUUID] Plugin initialized successfully
```

---

## 🔧 Configuration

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

## 🌐 Multi-Server Network Setup

### Install on Each Backend

1. Install `SecureCoreUUID-1.0.0.jar` on each backend server
2. Each uses its own SQLite database (or shared MySQL)
3. Plugin protects independently

### Optional: Install Proxy Plugin

For enhanced UUID detection, install the companion plugin:

- **Velocity:** `SecureCoreProxy-1.0.0.jar` in `plugins/` folder
- **BungeeCord:** `SecureCoreBungee-1.0.0.jar` in `plugins/` folder

These are **optional** but recommended for:
- Better UUID type detection
- Extra layer of security
- Future-proofing if proxy mode changes

---

## 🗄️ Database Setup

### SQLite (Recommended for Single Server)

**No setup required!** Database file created automatically:
```
plugins/SecureCoreUUID/securecoreuuid.db
```

### MySQL (Recommended for Networks)

Update `config.yml`:

```yaml
database:
  type: "mysql"
  host: "your-mysql-host"
  port: 3306
  name: "securecoreuuid"
  user: "your_db_user"
  password: "your_db_password"
  max-connections: 10
```

**Create the database:**
```sql
CREATE DATABASE securecoreuuid;
```

Plugin creates tables automatically.

---

## ✔️ Verification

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

### Check Database

Database file location:
```
plugins/SecureCoreUUID/securecoreuuid.db
```

---

## 🚀 Next Steps

1. **Configure behavior** - See [Configuration Guide](Configuration)
2. **Understand how it works** - See [How It Works](How-It-Works)
3. **Learn commands** - See [Commands](Commands)
4. **Review best practices** - See [Best Server Setup](Best-Server-Setup)

---

## 🆘 Troubleshooting

If you encounter issues during setup, see:
- [Troubleshooting Guide](Troubleshooting)
- [FAQ](FAQ)

**Common issues:**
- Plugin not loading? Check Java version (need 21+)
- Database errors? Verify file permissions
- Protection not working? Check config is enabled


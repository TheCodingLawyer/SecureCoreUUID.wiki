# Troubleshooting Guide

Solutions for common SecureCoreUUID issues.

---

## 🔴 Plugin Not Loading

### Symptom
```
[INFO] Plugins: SecureCoreUUID is NOT loading
```

### Possible Causes & Solutions

**Cause 1: Wrong Java Version**

```
❌ Java 8, 11, or 17
✅ Java 21 required
```

**Solution:**
1. Check Java version: `java -version`
2. Update to Java 21+
3. Restart server

**Cause 2: JAR in Wrong Location**

```
❌ plugins/SecureCoreUUID-1.0.0.jar
✅ plugins/SecureCoreUUID.jar (no version in name)
   OR correct path with version
```

**Solution:**
1. Ensure JAR is in `plugins/` folder
2. Correct filename
3. Restart server

**Cause 3: Paper/Spigot Incompatibility**

```
❌ Bukkit, Glowstone, other forks
✅ Paper 1.21.x, Spigot 1.21.x
```

**Solution:**
1. Update to Paper 1.21.x
2. Check MC version: `/version`
3. Restart server

**Cause 4: Corrupted JAR**

**Solution:**
1. Delete JAR file
2. Re-download SecureCoreUUID-1.0.0.jar
3. Verify file size is not 0 bytes
4. Restart server

---

## 🟡 Plugin Loaded but Not Working

### Symptom
```
[INFO] [SecureCoreUUID] Enabling SecureCoreUUID v1.0.0
✅ Plugin shows as loaded
❌ But players can join freely, no protection
```

### Solution

**Check 1: Is plugin enabled?**

```
/securecoreuuid status
```

Look for: `Status: ENABLED`

If disabled:
```yaml
# Edit config.yml
plugin:
  enabled: true
```

Then reload: `/securecoreuuid reload`

**Check 2: Database Connected?**

```
/securecoreuuid status
```

Look for: `Database: CONNECTED`

If not connected:
- Check database type in config
- Verify SQLite file has permissions
- For MySQL: verify host/user/password
- Check file permissions: `chmod 755`

**Check 3: Protection Rules Enabled?**

```yaml
protection:
  prevent-premium-from-offline: true
  prevent-offline-from-premium: true
```

If false, enable and reload:
```
/securecoreuuid reload
```

**Check 4: Debug Logging**

Enable debug to see what's happening:

```
/securecoreuuid debug protection on
/securecoreuuid debug uuid-detection on
/securecoreuuid debug events on
```

Have a player join and check console output.

---

## 🔴 Database Connection Error

### Symptom

```
[ERROR] [SecureCoreUUID] Failed to enable plugin:
[SQLITE_ERROR] SQL error or missing database
```

### Cause: Incorrect Database Type

**Solution:**

Check Java version mismatch or permissions:

```bash
# For SQLite
ls -la plugins/SecureCoreUUID/
# Should show: securecoreuuid.db with read/write permissions

chmod 755 plugins/SecureCoreUUID/
chmod 644 plugins/SecureCoreUUID/securecoreuuid.db
```

### MySQL Connection Error

**Symptom:**
```
[ERROR] Cannot connect to MySQL database
java.sql.SQLException: Connection refused
```

**Solution:**

1. **Verify MySQL is running:**
   ```bash
   mysql -h localhost -u root -p
   ```

2. **Check credentials in config.yml:**
   ```yaml
   database:
     type: "mysql"
     host: "localhost"  # Verify correct host
     port: 3306         # Verify correct port
     name: "securecoreuuid"
     user: "correct_user"
     password: "correct_password"
   ```

3. **Verify database exists:**
   ```sql
   SHOW DATABASES;
   ```

4. **Create database if missing:**
   ```sql
   CREATE DATABASE securecoreuuid CHARACTER SET utf8mb4;
   ```

5. **Check user permissions:**
   ```sql
   GRANT ALL ON securecoreuuid.* TO 'user'@'localhost';
   FLUSH PRIVILEGES;
   ```

6. **Reload plugin:**
   ```
   /securecoreuuid reload
   ```

---

## 🔵 Players Being Blocked Incorrectly

### Symptom

```
[INFO] Disconnecting PlayerName: Your username is registered...
✅ Plugin working
❌ But legitimate players are blocked
```

### Cause 1: Wrong Username Already Registered

**Example:**
- Admin registered "Steve" as OFFLINE
- Real Steve (premium) joins later
- Steve is blocked

**Solution:**

```
/securecoreuuid check Steve
/securecoreuuid remove Steve
```

Player can rejoin and re-register.

### Cause 2: Same Username, Different Account

**Example:**
- Cracked "Alex" joined and registered
- Different person bought "Alex" on Minecraft.net
- Premium "Alex" joins
- Premium is blocked (correct behavior!)

**Solution:**

This is working as designed. Premium player needs different name.

**Alternative:** Use prefix system:
- Offline: `alex_cracked`
- Premium: `alex_premium`

### Cause 3: Proxy Not Forwarding UUID Type

**Symptom:**
- Proxy sending wrong UUID type
- Plugin receiving incorrect type
- Wrong players blocked

**Solution:**

1. **Verify companion plugin installed on proxy:**
   - Velocity: `SecureCoreProxy-1.0.0.jar`
   - BungeeCord: `SecureCoreBungee-1.0.0.jar`

2. **Check proxy logs for errors:**
   ```
   grep -i securecoreproxy logs/latest.log
   ```

3. **Restart proxy and backend:**
   ```
   # Proxy
   # Backend
   ```

4. **Test UUID detection:**
   ```
   /securecoreuuid debug uuid-detection on
   # Have player join
   # Check console output
   ```

---

## 🟢 Player Able to Bypass Protection

### Symptom

```
❌ Same username, different type, both players allowed to join
✅ Plugin should block second player
```

### Cause: Username Not in Database

**Example:**
- Cracked player joins
- Plugin should register username
- But username not in database
- Premium joins and gets through

**Solution:**

1. **Check if plugin registered player:**
   ```
   /securecoreuuid check playername
   ```

2. **If not registered, manually add:**
   ```
   /securecoreuuid scan
   ```

3. **Check database directly:**
   ```sql
   SELECT * FROM username_registry WHERE username = 'playername';
   ```

4. **Enable debug and test:**
   ```
   /securecoreuuid debug protection on
   /securecoreuuid test playername uuid
   ```

### Cause: Offline Mode Issues

If both clients have same UUID:

- Proxy in offline mode (should be online)
- Both get v3 offline UUID
- Plugin can't distinguish

**Solution:**

Set proxy to **online mode**:

```toml
# velocity.toml
[servers]
  online-mode = true  # Must be true
```

```yaml
# BungeeCord config.yml
online_mode: true  # Must be true
   ```

Restart proxy.

---

## Proxy Reservation Database Errors

### Symptom

```
[SEVERE] [SecureCoreBungee] Failed to initialize database
[SEVERE] [SecureCoreBungee] Reservation checks will be DISABLED!
java.sql.SQLException: No suitable driver
```

or

```
[SEVERE] [Database Error] Failed to check reservation for PlayerName:
[SQLITE_ERROR] SQL error or missing database (no such table: reserved_usernames)
```

### Cause: SQLite Not Supported for Proxy Reservations

SQLite JDBC drivers have classloader compatibility issues with proxy plugins (Velocity/BungeeCord). Additionally, SQLite does not support real-time synchronization across multiple servers.

**Solution: Use MySQL for Proxy-Level Reservations**

Username reservation checks at the proxy level require MySQL.

**Step 1: Create MySQL Database**

```sql
CREATE DATABASE securecoreuuid;
CREATE USER 'secureuuid'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON securecoreuuid.* TO 'secureuuid'@'localhost';
FLUSH PRIVILEGES;
```

For remote connections (proxy and backends on different machines):

```sql
CREATE USER 'secureuuid'@'%' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON securecoreuuid.* TO 'secureuuid'@'%';
FLUSH PRIVILEGES;
```

**Step 2: Configure All Servers to Use MySQL**

Backend config.yml:
```yaml
database:
  type: "mysql"
  host: "localhost"
  port: 3306
  name: "securecoreuuid"
  user: "secureuuid"
  password: "your_password"
  max-connections: 10
```

Proxy config (BungeeCord: config.yml):
```yaml
database:
  type: "mysql"
  host: "localhost"
  port: 3306
  name: "securecoreuuid"
  user: "secureuuid"
  password: "your_password"
  max-connections: 5

reservation:
  enabled: true
```

Proxy config (Velocity: config.toml):
```toml
[database]
type = "mysql"
host = "localhost"
port = 3306
name = "securecoreuuid"
user = "secureuuid"
password = "your_password"
max-connections = 5

[reservation]
enabled = true
```

**Step 3: Restart Backend First, Then Proxy**

1. Start backend server(s) first - they create the database tables
2. Then start proxy server - it will connect to existing database

**Alternative: Disable Proxy Reservation Checks**

If you do not want to setup MySQL, you can disable reservation checks at the proxy level:

BungeeCord config.yml:
```yaml
reservation:
  enabled: false
```

Velocity config.toml:
```toml
[reservation]
enabled = false
```

The backend servers will still enforce username reservations during the pre-login phase. This is less efficient but works with SQLite.

---

## 🟡 Mojang API Rate Limit

### Symptom

```
[WARN] [Mojang API] Rate limit hit (429)
Players joining slowly or getting "Connection refused"
```

### Cause: Too Many API Requests

Mojang allows 600 requests per 10 minutes per IP.

**Solution:**

**Option 1: Disable Mojang API** (Recommended if rate limited)

```yaml
mojang-api:
  enabled: false
```

Reload: `/securecoreuuid reload`

**Option 2: Increase Timeout**

```yaml
mojang-api:
  timeout-seconds: 10  # Give more time
```

**Option 3: Reduce Requests**

- Disable debug logging
- Disable re-validation
- Use only local UUID detection

---

## 🟠 High Server Latency After Plugin Install

### Symptom

```
❌ Server is slow after installing SecureCoreUUID
❌ Player lag during login
```

### Possible Causes & Solutions

**Cause 1: Mojang API Timeouts**

```yaml
mojang-api:
  enabled: false  # Disable if causing lag
```

**Cause 2: Debug Logging Too Verbose**

```yaml
debug:
  general: false
  protection: false
  events: false
```

Disable unnecessary debug categories.

**Cause 3: Database Connection Pooling**

For MySQL, increase connection pool:

```yaml
database:
  max-connections: 20  # Increase if many servers
```

---

## ✅ Check Plugin Status

Always start troubleshooting here:

```
/securecoreuuid status
```

**What to look for:**

```
Plugin Status:
  Status: ENABLED          ✅ or ❌
  Database: CONNECTED      ✅ or ❌
  Protected Usernames: 42  ✅ Should be > 0 after players join
  Debug: enabled           ✅ or ❌

Database Info:
  Type: SQLite             ✅ or MySQL
  Connection: Active       ✅ or Failed
```

---

## 📊 Diagnostic Commands

### Enable All Debug Logging

```
/securecoreuuid debug all on
```

Watch console while players join. You'll see detailed output.

### Test UUID Detection

```
/securecoreuuid test PlayerName 550e8400-e29b-41d4-a716-446655440000
```

Returns whether player would be allowed or blocked.

### Check All Registered Names

```
/securecoreuuid list
/securecoreuuid list 1
/securecoreuuid list 2
```

Pages through all registered usernames.

### Check Database File

```bash
# SQLite location
ls -lah plugins/SecureCoreUUID/securecoreuuid.db
```

Should be > 0 bytes and readable.

---

## 📝 Collecting Logs

If needing to ask for help, collect these logs:

1. **Plugin startup logs:**
   ```bash
   grep -i "securecoreuuid" logs/latest.log | head -50
   ```

2. **Last hour of logs:**
   ```bash
   tail -n 1000 logs/latest.log > recent-logs.txt
   ```

3. **Error logs:**
   ```bash
   grep -i "error\|exception\|failed" logs/latest.log | grep -i securecoreuuid
   ```

4. **Config file:**
   ```bash
   cat plugins/SecureCoreUUID/config.yml
   ```

Provide these when reporting issues.

---

## 🆘 Still Having Issues?

1. **Check [Commands](Commands)** - Make sure you're using commands correctly
2. **Check [Configuration](Configuration)** - Verify settings match your setup
3. **Check [Best-Server-Setup](Best-Server-Setup)** - Ensure network topology correct
4. **Review logs** - Always check latest.log for clues
5. **Enable debug** - Turn on debug logging to see what plugin is doing

### Common Mistake Checklist

- [ ] Java version is 21+
- [ ] JAR is in plugins/ folder
- [ ] Plugin actually loaded
- [ ] Config.yml has `plugin.enabled: true`
- [ ] Protection rules are enabled
- [ ] Proxy is in online mode (if multi-server)
- [ ] Database has permissions
- [ ] Player actually joined (check logs)

Most issues are configuration or environment, not plugin bugs.

---

## 📞 Getting Help

When reporting issues, provide:

1. **Server type:** Paper, Spigot, version
2. **Java version:** `java -version`
3. **Setup:** Single server or network
4. **Recent logs:** Last 50 lines of console
5. **Config.yml:** Your configuration
6. **Error message:** Exact error from console
7. **What you tried:** Steps already attempted

The more information, the faster we can help!



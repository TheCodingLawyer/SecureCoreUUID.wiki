# Configuration Guide

Complete reference for all SecureCoreUUID configuration options.

---

## 📍 Config Location

```
plugins/SecureCoreUUID/config.yml
```

Default config is created on first run with recommended settings.

---

## 🔌 Plugin Settings

### Enable/Disable Plugin

```yaml
plugin:
  enabled: true
```

- `true`: Plugin active, protection enabled
- `false`: Plugin disabled, all protection bypassed

---

## 🔒 Protection Rules

### Prevent Premium From Offline Usernames

```yaml
protection:
  prevent-premium-from-offline: true
```

**Effect:** If a cracked player uses a username first, premium players cannot use that username.

**Example:**
- Cracked "Steve" joins → Registered as OFFLINE
- Premium "Steve" tries to join → BLOCKED ✅

### Prevent Offline From Premium Usernames

```yaml
protection:
  prevent-offline-from-premium: true
```

**Effect:** If a premium player uses a username first, cracked players cannot use that username.

**Example:**
- Premium "Alex" joins → Registered as PREMIUM
- Cracked "Alex" tries to join → BLOCKED ✅

### Proxy Bypass Protection

```yaml
protection:
  proxy-bypass-protection: true
```

**Effect:** Plugin works on backend even if someone bypasses proxy.

**When this matters:**
- Someone connects directly to backend server (bypasses proxy)
- Plugin still detects their UUID type and blocks conflicts
- Security measure for firewall gaps

---

## 💬 Kick Messages

Customize the messages players see when blocked.

### Premium Blocked Message

```yaml
messages:
  premium-blocked: "§cYour username is registered as an offline account. Please use a different username or contact admins."
```

Shown when: Premium player tries to use offline-claimed username

**Color codes:**
- `§a` = Green
- `§c` = Red (error)
- `§e` = Yellow
- `§6` = Gold
- `§f` = White

### Offline Blocked Message

```yaml
messages:
  offline-blocked: "§cYour username is registered as a premium account. Please use a different username or contact admins."
```

Shown when: Cracked player tries to use premium-claimed username

---

## 🧹 Automatic Cleanup (FULLY OPTIONAL)

### Enable/Disable

```yaml
cleanup:
  enabled: false
```

- `false` (**DEFAULT**): All username claims kept forever ✅
- `true`: Old records deleted after retention period

### Retention Days

```yaml
cleanup:
  retention-days: 90
```

If cleanup is enabled, how many days of inactivity before a username claim is removed.

**Default:** 90 days

### Cleanup Interval

```yaml
cleanup:
  interval-hours: 24
```

If cleanup is enabled, how often to run cleanup checks.

**Default:** Every 24 hours

**Note:** Cleanup is disabled by default to preserve all player data. Enable only if you need to clean old records.

---

## 🔐 AuthMe Integration

If using AuthMe authentication plugin:

```yaml
authme:
  enabled: true
  use-same-database: true
  table-name: "authme"
```

### Enabled

- `true`: Check AuthMe for registered offline players
- `false`: AuthMe integration disabled

### Use Same Database

- `true`: Share same database as SecureCoreUUID
- `false`: Separate AuthMe database (specify connection details)

### Table Name

Default AuthMe table: `authme`

If you renamed it, update this value.

**Effect:** Premium players cannot steal usernames of registered AuthMe players.

---

## 🌐 Mojang API Integration

For authoritative premium account detection:

```yaml
mojang-api:
  enabled: true
  timeout-seconds: 5
  fallback-to-local-detection: true
```

### Enabled

- `true`: Use Mojang's API for verification
- `false`: Rely only on UUID version detection

### Timeout Seconds

How long to wait for Mojang API response before timeout.

**Default:** 5 seconds

**Note:** Longer timeout = more reliable but slower joins

### Fallback to Local

- `true`: If Mojang API fails, use local UUID detection
- `false`: If Mojang API fails, deny join (strict)

**Recommended:** Leave as `true` for reliability

---

## 🔄 Re-validation (ADVANCED)

⚠️ **WARNING:** Re-validation can cause issues! Only enable if you understand implications.

```yaml
revalidation:
  enabled: false
  interval-minutes: 60
  check-on-join: false
```

### Enabled

- `false` (**DEFAULT**): Recommended, prevents false upgrades
- `true`: Periodically check if OFFLINE accounts became PREMIUM

### Interval Minutes

If enabled, how often to re-check accounts.

**Default:** 60 minutes (1 hour)

### Check On Join

- `false` (**DEFAULT**): Only check on scheduled interval
- `true`: Also check when player joins

**Why disabled by default:** In mixed environments, a cracked player might have the same username as someone who later bought Minecraft. Re-validation would incorrectly upgrade them.

---

## 🗄️ Database Configuration

### Database Type

```yaml
database:
  type: "sqlite"
```

Options:
- `"sqlite"` (**RECOMMENDED**): File-based, no setup, single server
- `"mysql"`: Network database, multi-server networks

### SQLite Settings

```yaml
database:
  type: "sqlite"
  # No other settings needed - database file created automatically
```

**File location:**
```
plugins/SecureCoreUUID/securecoreuuid.db
```

### MySQL Settings

```yaml
database:
  type: "mysql"
  host: "localhost"
  port: 3306
  name: "securecoreuuid"
  user: "root"
  password: ""
  max-connections: 10
```

- `host`: MySQL server hostname/IP
- `port`: MySQL port (default 3306)
- `name`: Database name
- `user`: MySQL username
- `password`: MySQL password
- `max-connections`: Connection pool size

**Create database first:**
```sql
CREATE DATABASE securecoreuuid CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

---

## 🐛 Debug Logging

Enable specific debug categories to troubleshoot issues:

```yaml
debug:
  general: true
  database: false
  protection: true
  uuid-detection: true
  whitelist: false
  events: true
  authme: false
  mojang-api: true
```

### Debug Categories

- `general`: General plugin operations
- `database`: Database queries and connections
- `protection`: Protection logic and decisions
- `uuid-detection`: UUID type detection process
- `whitelist`: Whitelist operations
- `events`: Player join/login events
- `authme`: AuthMe integration checks
- `mojang-api`: Mojang API requests and responses

### Enabling Debug

1. Open `config.yml`
2. Change `false` to `true` for category
3. Reload plugin: `/securecoreuuid reload`
4. Watch console for debug output
5. Check latest logs in `logs/latest.log`

---

## 📝 Example Configurations

### Minimal (Single Offline Server)

```yaml
plugin:
  enabled: true

protection:
  prevent-premium-from-offline: true
  prevent-offline-from-premium: true

cleanup:
  enabled: false

database:
  type: "sqlite"
```

### Production (Multi-Server Network with MySQL)

```yaml
plugin:
  enabled: true

protection:
  prevent-premium-from-offline: true
  prevent-offline-from-premium: true
  proxy-bypass-protection: true

cleanup:
  enabled: false

authme:
  enabled: true
  use-same-database: false

mojang-api:
  enabled: true
  timeout-seconds: 5

database:
  type: "mysql"
  host: "db.myserver.com"
  port: 3306
  name: "securecoreuuid"
  user: "secure_user"
  password: "secure_password"
  max-connections: 20

debug:
  protection: true
  uuid-detection: true
```

### Development (Debugging Enabled)

```yaml
debug:
  general: true
  database: true
  protection: true
  uuid-detection: true
  events: true
  authme: true
  mojang-api: true
```

---

## 🔄 Reloading Configuration

After editing `config.yml`:

```
/securecoreuuid reload
```

Changes take effect immediately without restarting server.

---

## ✔️ Verify Configuration

Check if config loaded correctly:

```
/securecoreuuid status
```

Output shows current settings and database connection status.



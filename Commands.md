# Commands Reference

Complete command reference for SecureCoreUUID admin operations.

---

## 📋 Permission Node

All admin commands require:

```
securecoreuuid.admin
```

---

## 🎯 Main Commands

### /securecoreuuid

Shows plugin information and command help.

**Usage:**
```
/securecoreuuid
/securecoreuuid help
```

**Output:**
```
SecureCoreUUID v1.0.0 - Username Protection Plugin
Available commands:
  /securecoreuuid status - Show plugin status
  /securecoreuuid reload - Reload configuration
  ...
```

---

### /securecoreuuid status

Display current plugin status and statistics.

**Usage:**
```
/securecoreuuid status
```

**Output:**
```
Plugin Status:
  Status: ENABLED
  Database: CONNECTED
  Protected Usernames: 42
  Debug: enabled

Database Info:
  Type: SQLite
  Location: plugins/SecureCoreUUID/securecoreuuid.db
  Connection: Active
```

---

### /securecoreuuid reload

Reload configuration from file without restarting server.

**Usage:**
```
/securecoreuuid reload
```

**Output:**
```
[SecureCoreUUID] Configuration reloaded successfully!
```

**Effect:**
- Reloads `config.yml`
- Restarts debug settings
- Applies new protection rules
- No player data affected

---

### /securecoreuuid check \<username\>

Check protection status for a specific username.

**Usage:**
```
/securecoreuuid check Steve
/securecoreuuid check MyPremiumName
```

**Output (if registered):**
```
Username: Steve
Type: OFFLINE (Cracked)
Registered: 2025-01-15 14:30:45
Last Join: 2025-01-16 10:20:13
Status: Protected (Locked to OFFLINE)

This username will block:
  - Premium players from joining with this name
```

**Output (if not registered):**
```
Username: UnknownPlayer
Status: Not registered
Availability: Available for next player to claim
```

---

### /securecoreuuid list

List all protected usernames in database.

**Usage:**
```
/securecoreuuid list
/securecoreuuid list 1          # Page 1
/securecoreuuid list 2          # Page 2
```

**Output:**
```
Protected Usernames (Page 1/3 - 15 per page):

1. Steve (OFFLINE) - Registered: 2025-01-15 14:30:45
2. Alex (PREMIUM) - Registered: 2025-01-14 09:15:22
3. MyName (OFFLINE) - Registered: 2025-01-13 16:45:30
...

Type '/securecoreuuid list 2' for more
```

---

### /securecoreuuid remove \<username\>

Remove a username from protection (admin override).

**Usage:**
```
/securecoreuuid remove Steve
```

**Confirmation:**
```
Are you sure? Type: /securecoreuuid confirm remove Steve
```

**After confirmation:**
```
Username 'Steve' removed from protection.
Next player to join with this name will claim it.
```

**Warning:** This allows the username to be claimed by the next player!

---

### /securecoreuuid whitelist add \<username\>

Add a username to the admin whitelist (bypass protection).

**Usage:**
```
/securecoreuuid whitelist add MyAdminName
```

**Output:**
```
Added 'MyAdminName' to whitelist.
This player can use any username, bypassing protection.
```

**Effect:** Whitelisted players can join with any username, even if it conflicts with existing registrations.

---

### /securecoreuuid whitelist remove \<username\>

Remove a username from the whitelist.

**Usage:**
```
/securecoreuuid whitelist remove MyAdminName
```

**Output:**
```
Removed 'MyAdminName' from whitelist.
This player is now subject to normal protection rules.
```

---

### /securecoreuuid whitelist list

List all whitelisted usernames.

**Usage:**
```
/securecoreuuid whitelist list
```

**Output:**
```
Whitelisted Players:

1. AdminPlayer1
2. AdminPlayer2
3. Moderator1

Total: 3 players whitelisted
```

---

### /securecoreuuid cleanup

Manually trigger the cleanup scheduler (if enabled).

**Usage:**
```
/securecoreuuid cleanup
```

**Output:**
```
Cleanup started...
Cleanup completed: 5 inactive records removed
(Retention period: 90 days)
```

**Note:** Only works if cleanup is enabled in config. Otherwise:
```
Cleanup is disabled in configuration.
Enable cleanup in config.yml if you wish to run this command.
```

---

### /securecoreuuid cleanup info

Show cleanup status and information.

**Usage:**
```
/securecoreuuid cleanup info
```

**Output (if enabled):**
```
Cleanup Status:
  Status: ENABLED
  Interval: 24 hours
  Retention: 90 days
  Next cleanup: 2025-01-17 14:30:45
```

**Output (if disabled):**
```
Cleanup Status: DISABLED
All protected usernames are kept indefinitely.
To enable cleanup, set 'cleanup.enabled: true' in config.yml
```

---

### /securecoreuuid scan

Run setup wizard to scan existing player data (first install only).

**Usage:**
```
/securecoreuuid scan
```

**Output:**
```
[World Scanner] Scanning existing players...
[1/5] UUID abc123... = PREMIUM (Steve)
[2/5] UUID def456... = OFFLINE (Bob)
...
[5/5] [████████████████████] 100%
Registered 5 usernames from existing player data.
```

**Purpose:** Imports existing player UUIDs and protects their usernames on first install.

---

### /securecoreuuid debug \<category\> \<on|off\>

Toggle debug output for specific category at runtime.

**Usage:**
```
/securecoreuuid debug protection on
/securecoreuuid debug uuid-detection off
/securecoreuuid debug all on
```

**Output:**
```
Debug 'protection' enabled. Check console for output.
```

**Categories:**
- `general`, `database`, `protection`, `uuid-detection`, `whitelist`, `events`, `authme`, `mojang-api`
- `all` - Toggle all categories at once

---

### /securecoreuuid test \<username\> \<uuid\>

Test protection logic against a hypothetical player login.

**Usage:**
```
/securecoreuuid test Steve acee2ec6-1014-3c40-a5f2-1e58723e92bc
/securecoreuuid test PremiumName 550e8400-e29b-41d4-a716-446655440000
```

**Output (allowed):**
```
Test Result: ALLOWED
Player: Steve (UUID: acee2ec6...)
Type: OFFLINE
Reason: New username, no conflicts
```

**Output (blocked):**
```
Test Result: BLOCKED
Player: Steve (UUID: acee2ec6...)
Type: OFFLINE
Reason: Username 'Steve' already claimed as PREMIUM
Kick message: Your username is registered as a premium account...
```

---

## 📊 Tab Completion

All commands support tab completion:

```
/securecoreuuid [TAB] → Shows available subcommands
/securecoreuuid check [TAB] → Shows registered usernames
/securecoreuuid whitelist [TAB] → Shows whitelist subcommands
/securecoreuuid debug [TAB] → Shows debug categories
```

---

## 🔐 Permission Examples

Grant admin access to a player:

**LuckPerms:**
```
/lp user PlayerName permission set securecoreuuid.admin true
```

**PermissionsEx:**
```
/pex user PlayerName add securecoreuuid.admin
```

**Default group (essentials):**
Add to `default` group permissions.

---

## 🚨 Common Scenarios

### Scenario 1: Fix Mistaken Registration

```bash
# Check current status
/securecoreuuid check Steve

# Remove incorrect registration
/securecoreuuid remove Steve

# Verify removed
/securecoreuuid check Steve
```

### Scenario 2: Protect Admin Account

```bash
# Add admin to whitelist
/securecoreuuid whitelist add AdminName

# Verify whitelisted
/securecoreuuid whitelist list
```

### Scenario 3: Monitor Protection

```bash
# Enable debug
/securecoreuuid debug protection on

# Watch console while players join

# Disable debug when done
/securecoreuuid debug protection off
```

### Scenario 4: Import Existing Players

```bash
# On first install, run scan
/securecoreuuid scan

# Check status
/securecoreuuid status
```

---

## 💡 Tips

- Use tab completion to avoid typos
- Check status regularly: `/securecoreuuid status`
- Monitor joins with debug enabled: `/securecoreuuid debug events on`
- Backup database before running cleanup: `securecoreuuid.db`



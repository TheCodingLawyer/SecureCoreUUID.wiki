# Frequently Asked Questions

Common questions about SecureCoreUUID.

---

## 🎯 General Questions

### Q: What does SecureCoreUUID do?

**A:** It prevents username conflicts and impersonation on offline-mode backend servers behind an online-mode proxy. If a cracked player claims a username first, premium players can't use it, and vice versa.

### Q: Do I need this plugin?

**A:** You need it if:
- ✅ You have offline-mode backend servers (logging in to backend directly)
- ✅ You have a network with cracked + premium players
- ✅ You want to protect against proxy bypass attacks
- ✅ You use AuthMe and want to prevent premium account stealing

You don't need it if:
- ❌ You're online-mode only (Mojang validates everything)
- ❌ Single cracked server with no proxy
- ❌ You don't care about username conflicts

### Q: Will this work with my current setup?

**Most likely yes!** The plugin is designed to work with:
- ✅ Paper/Spigot 1.21.x
- ✅ Velocity or BungeeCord proxies
- ✅ SQLite or MySQL databases
- ✅ AuthMe, LuckPerms, and other popular plugins
- ✅ Any network topology

See [Best Server Setup](Best-Server-Setup) for recommended configuration.

### Q: Is this plugin easy to install?

**Yes!** Installation is just 3 steps:
1. Download JAR to plugins/ folder
2. Start server (creates config)
3. Done! ✅

Optional: Edit config.yml for custom settings.

---

## 🔐 Protection & Security Questions

### Q: What happens when a player is blocked?

**A:** They see a kick message:
```
"Your username is registered as a premium account. 
Please use a different username or contact admins."
```

They can then rejoin with a different username.

### Q: Can I override the protection for specific players?

**A:** Yes! Use the whitelist:
```
/securecoreuuid whitelist add PlayerName
```

Whitelisted players can use any username, bypassing protection.

### Q: What if a player name changes on Minecraft.net?

**A:** The plugin protects usernames, not accounts. If someone buys "NewName" on Minecraft.net:
- The name "NewName" is now owned by a premium account
- Cracked players can't use "NewName" anymore
- This is working as designed

The old name they previously owned becomes available for others.

### Q: Does this prevent all hacking?

**A:** No! This prevents:
- ✅ Username impersonation (same name, different account)
- ✅ Premium accounts stealing cracked player progress
- ✅ Cracked players using admin names

But doesn't prevent:
- ❌ Direct database hacking
- ❌ Admin account compromise
- ❌ Malicious plugins
- ❌ Server exploits

Use in combination with firewalls, strong passwords, and security plugins.

---

## 💾 Database Questions

### Q: Should I use SQLite or MySQL?

**A:** 
- **SQLite:** Single server or test environment
- **MySQL:** Multi-server network (recommended)

**Why?**
- SQLite is simpler (no setup)
- MySQL scales better (network sharing, backups)

For production networks, use MySQL.

### Q: Where is the database file?

**SQLite:**
```
plugins/SecureCoreUUID/securecoreuuid.db
```

**MySQL:**
```
Specified in config.yml
```

### Q: Can I backup my database?

**SQLite:** Just copy the .db file
```bash
cp plugins/SecureCoreUUID/securecoreuuid.db backup/
```

**MySQL:** Use mysqldump
```bash
mysqldump -u user -p securecoreuuid > backup.sql
```

### Q: What if I lose my database?

**SQLite:** All registered usernames lost, but players can rejoin and re-register

**MySQL:** Same as above if backup exists, restore from backup

**Prevention:** Regular backups!

```bash
# Automated backup (cron job)
0 3 * * * mysqldump -u user -p securecoreuuid > /backups/securecoreuuid-$(date +\%Y\%m\%d).sql
```

---

## 🌐 Network & Proxy Questions

### Q: Do I need a proxy?

**A:**
- **For premium players only:** No, proxy is optional
- **For cracked + premium mix:** Yes, use online-mode proxy
- **For proxy bypass protection:** Yes, strongly recommended

See [Best Server Setup](Best-Server-Setup) for topology.

### Q: What if someone connects directly to my backend server?

**A:** The plugin still protects! 

```
Direct connection → Plugin detects locally → Still blocked ✅
```

This is the "proxy bypass protection" feature.

### Q: Does the proxy need the companion plugin?

**A:** No, but it's recommended!

- **Without:** Plugin uses local UUID detection (99% accurate)
- **With:** Plugin uses proxy-provided type (100% accurate)

The companion plugin improves reliability in edge cases.

### Q: Can I run multiple backend servers?

**A:** Yes! Use shared MySQL database:

```yaml
database:
  type: "mysql"
  host: "db.mynetwork.com"
```

All backends share the same username registry.

---

## 👥 Player & Admin Questions

### Q: Why was my player kicked?

**Common reasons:**
1. Username already claimed by different account type
2. Username is on whitelist (accidentally?)
3. Plugin misconfiguration
4. Debug

**To fix:**
1. Check status: `/securecoreuuid status`
2. Check username: `/securecoreuuid check PlayerName`
3. Remove if needed: `/securecoreuuid remove PlayerName`
4. Player rejoins and re-registers

### Q: Can players have the same username on different servers?

**A:** If using shared MySQL: No, usernames are global

If using separate SQLite on each server: Yes, each server manages independently

For network consistency, use shared MySQL.

### Q: How do I grant admin access?

**A:** Use your permission plugin:

```
/lp user PlayerName permission set securecoreuuid.admin true
```

Or add to admin group:
```
/lp group admin permission set securecoreuuid.admin true
```

See [Permissions](Permissions) for details.

### Q: What commands do admins have?

**A:** Many! See [Commands](Commands) for full list.

Most useful:
- `/securecoreuuid check <name>` - Check username status
- `/securecoreuuid remove <name>` - Remove username from protection
- `/securecoreuuid whitelist add <name>` - Exempt player from rules
- `/securecoreuuid status` - Check plugin status

---

## 🐛 Troubleshooting Questions

### Q: Plugin won't load!

**A:** Check these first:
1. Java 21+? `java -version`
2. Paper 1.21.x? `/version`
3. JAR in plugins/ folder?
4. File permissions correct?

See [Troubleshooting](Troubleshooting) for detailed fixes.

### Q: Players can bypass protection!

**A:** Likely causes:
1. Plugin not fully loaded
2. Config has protection disabled
3. Database not connected
4. Proxy in offline mode (should be online)

See [Troubleshooting](Troubleshooting) for solutions.

### Q: Server is laggy after installing plugin!

**A:** Try:
1. Disable Mojang API: `mojang-api.enabled: false`
2. Disable debug logging
3. Use SQLite instead of MySQL
4. Check [Troubleshooting](Troubleshooting)

### Q: My database won't connect!

**A:** 
1. Check database type in config
2. Verify credentials (user/password)
3. Verify database exists
4. Verify firewall allows connection
5. Check file permissions (SQLite)

See [Troubleshooting](Troubleshooting) for detailed steps.

---

## ⚙️ Configuration Questions

### Q: Where is the config file?

```
plugins/SecureCoreUUID/config.yml
```

### Q: How do I change kick messages?

**Edit config.yml:**
```yaml
messages:
  premium-blocked: "Custom message here"
  offline-blocked: "Another custom message"
```

Then reload: `/securecoreuuid reload`

### Q: Can I disable certain features?

**Yes! Everything is modular:**

```yaml
# Disable cleanup
cleanup:
  enabled: false

# Disable Mojang API
mojang-api:
  enabled: false

# Disable AuthMe integration
authme:
  enabled: false
```

Just reload after changes: `/securecoreuuid reload`

### Q: What are all the config options?

**A:** See [Configuration](Configuration) guide for complete reference.

Key sections:
- `plugin` - Enable/disable
- `protection` - Protection rules
- `messages` - Kick messages
- `cleanup` - Auto cleanup (disabled by default)
- `authme` - AuthMe integration
- `mojang-api` - Mojang API checks
- `database` - Database configuration
- `debug` - Debug logging

---

## 📊 Performance Questions

### Q: How much will this slow down my server?

**A:** Minimal impact! Pre-login checks take:
- **0ms** - Proxy-provided UUID (most common)
- **1-2ms** - Local UUID detection
- **50-200ms** - Mojang API (if enabled, only fallback)

Compared to player loading (~500ms+), this is negligible.

### Q: How many players can this support?

**A:** Depends on setup:
- **SQLite single server:** 500+ players
- **MySQL network:** 5000+ players

The plugin scales well!

### Q: Does this cause database lag?

**A:** No! Database queries are:
- **Indexed** for fast lookup
- **Asynchronous** (doesn't block main thread)
- **Cached** (repeated queries are fast)

Lag is from plugin features you enabled, not the core logic.

---

## 🔄 Update & Maintenance Questions

### Q: How do I update to a newer version?

**A:**
1. Download new JAR
2. Stop server
3. Replace old JAR with new JAR
4. Start server
5. Done! ✅

Config is preserved, no data loss.

### Q: Will I lose data when updating?

**A:** No! Database persists:
- ✅ All registered usernames kept
- ✅ All player history kept
- ✅ All settings preserved
- ✅ No data lost

Updates are safe!

### Q: How often are updates released?

**A:** As needed for:
- Bug fixes
- New MC versions
- Security patches
- Feature requests

Check GitHub for latest version.

---

## 💡 Pro Tips

**Tip 1: Enable debug initially**
```
/securecoreuuid debug all on
```
Watch console while testing, then disable when confident.

**Tip 2: Regular backups**
```bash
# Automate backups
0 3 * * * cp plugins/SecureCoreUUID/securecoreuuid.db backup/
```

**Tip 3: Monitor regularly**
```
/securecoreuuid status
```
Run daily to catch issues early.

**Tip 4: Use whitelist for admins**
```
/securecoreuuid whitelist add AdminName
```
Prevents accidental blocks of trusted players.

**Tip 5: Test configuration**
```
/securecoreuuid test PlayerName UUID
```
Verify logic before going live.

---

## 🚫 Known Limitations

- **Offline proxy mode:** Can't distinguish premium from cracked (by design)
- **Name changes:** Old names become available (Mojang limitation)
- **Rate limiting:** Mojang API has 600/10min limit
- **Cracked security:** No password validation for offline accounts

These are inherent to Minecraft's architecture, not plugin bugs.

---

## 📞 Need More Help?

1. **Read the guides:** [Home](Home) for navigation
2. **Check troubleshooting:** [Troubleshooting](Troubleshooting)
3. **Review setup:** [Best Server Setup](Best-Server-Setup)
4. **Check config:** [Configuration](Configuration)

Most questions are answered in the documentation!



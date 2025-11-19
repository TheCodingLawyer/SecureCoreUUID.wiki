# Best Server Setup

Recommended network topology and configuration for optimal SecureCoreUUID protection.

---

## 🏆 Recommended Architecture

### Best Configuration

```
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│                  INTERNET / PLAYERS                          │
│                                                              │
└──────────────────────────┬─────────────────────────────────┘
                           │
          ┌────────────────┴────────────────┐
          │                                 │
      ┌───▼───┐                        ┌───▼───┐
      │Premium│                        │Cracked│
      │Client │                        │Client │
      └───┬───┘                        └───┬───┘
          │                                │
          └────────────────┬───────────────┘
                           │
          ┌────────────────▼────────────────┐
          │   PROXY LAYER (ONLINE MODE)     │
          │   - Velocity or BungeeCord      │
          │   - Validates premium w/ Mojang │
          │   - Issues real Mojang UUIDs    │
          │   - Sends UUID type to backend  │
          │   - Firewall blocks direct IP   │
          └────────────────┬───────────────┘
                           │
       ┌───────────────────┼───────────────────┐
       │                   │                   │
    ┌──▼──┐            ┌──▼──┐            ┌──▼──┐
    │Login│            │Game │            │Game │
    │Lobby│            │1    │            │2    │
    │     │            │     │            │     │
    │OFF  │            │OFF  │            │OFF  │
    │MODE │            │MODE │            │MODE │
    │+SC  │            │+SC  │            │+SC  │
    │+Auth│            │+Auth│            │+Auth│
    │Me   │            │Me   │            │Me   │
    └─────┘            └─────┘            └─────┘
       │                  │                  │
       └──────────┬───────┴──────────┬──────┘
                  │                  │
            ┌─────▼──────────────────▼──┐
            │   MySQL Database           │
            │   (Shared for all servers) │
            │                            │
            │  ├─ SecureCoreUUID tables  │
            │  ├─ AuthMe tables          │
            │  └─ Essentials tables      │
            └────────────────────────────┘
```

---

## ✅ Setup Checklist

### Proxy Configuration

- [ ] Proxy type: Velocity or BungeeCord
- [ ] Proxy mode: `online-mode: true`
- [ ] Install companion plugin (optional but recommended)
- [ ] Configure proxy to reject direct backend connections
- [ ] Block backend server IPs at firewall level
- [ ] Enable plugin messaging channel `securecoreuuid:uuid_type`

### Backend Configuration

- [ ] Server mode: `online-mode: false`
- [ ] Install SecureCoreUUID-1.0.0.jar
- [ ] Install AuthMe (optional, recommended for offline support)
- [ ] Database: SQLite (single server) or MySQL (network)
- [ ] Configure config.yml with protection enabled
- [ ] Test with admin commands

### Network Security

- [ ] Firewall blocks direct access to backend servers
- [ ] Only proxy can reach backend IPs
- [ ] Proxy in trusted location (same data center if possible)
- [ ] Monitor for proxy bypass attempts in logs

---

## 📋 Configuration Recommendations

### By Server Scale

#### Small Server (Single Backend)

```yaml
# config.yml
plugin:
  enabled: true

protection:
  prevent-premium-from-offline: true
  prevent-offline-from-premium: true

cleanup:
  enabled: false

database:
  type: "sqlite"

authme:
  enabled: false  # Optional
```

**Database:** SQLite (default)  
**Proxy:** Velocity or BungeeCord (if allowing cracked)

#### Medium Network (2-5 Backends)

```yaml
# config.yml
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

mojang-api:
  enabled: true
  timeout-seconds: 5

database:
  type: "mysql"
  host: "db.mynetwork.com"
  port: 3306
  name: "securecoreuuid"
  user: "minecraft_user"
  password: "secure_password"
  max-connections: 10

debug:
  protection: true
  uuid-detection: true
```

**Database:** MySQL (shared)  
**Proxy:** Velocity or BungeeCord (online mode)  
**Companion Plugins:** Install on proxy

#### Large Network (5+ Backends)

```yaml
# config.yml (same as medium, with tuning)
database:
  type: "mysql"
  host: "db-primary.mynetwork.com"
  port: 3306
  max-connections: 20  # Increased

mojang-api:
  timeout-seconds: 3  # Optimized for speed
```

**Database:** MySQL with replication  
**Proxy:** Multiple Velocity/BungeeCord instances with load balancing  
**Companion Plugins:** Install on all proxies  
**Monitoring:** Enable performance tracking

---

## 🔐 Security Best Practices

### 1. Proxy Firewall Rules

```
Backend servers should ONLY be accessible from:
  - Proxy server IP(s)
  - Admin management IP (SSH/RDP only)

Block:
  - ❌ Direct player connections to backend
  - ❌ Other backend IPs accessing each other
  - ❌ WAN access to backend ports
```

### 2. Database Security

**For MySQL:**
```sql
-- Create restricted user
CREATE USER 'minecraft_user'@'proxy-ip' IDENTIFIED BY 'strong_password';
GRANT ALL ON securecoreuuid.* TO 'minecraft_user'@'proxy-ip';
FLUSH PRIVILEGES;

-- Restrict to proxy IP only (not wildcard)
-- Don't use '%' for production
```

**Connection:**
- Use separate credentials per environment (dev/prod)
- SSL/TLS connection if over network
- Firewall: Only proxy servers can reach MySQL

### 3. Backend Security

```
# Firewall rules
Port 25565 (Minecraft): Only from proxy
Port 25575 (RCON): Disabled or restricted
Port 3306 (MySQL): Firewall to proxy only
```

### 4. Logging & Monitoring

```yaml
debug:
  general: true        # Monitor plugin status
  protection: true     # Monitor protection decisions
  uuid-detection: true # Monitor UUID detection
  events: true         # Monitor player events
```

**Monitor for:**
- Repeated failed login attempts (brute force)
- Unusual UUID patterns (proxy bypass attempts)
- Database connection errors (security issue?)

---

## 🌐 Network Topology Examples

### Example 1: Small Cracked-Only Server

```
Players (cracked) → Server (offline) + SecureCoreUUID
```

**Why:** Single server, local UUID protection only

**Config:**
```yaml
database:
  type: "sqlite"
mojang-api:
  enabled: false  # Not needed
```

### Example 2: Premium-Only Server with Proxy

```
Premium Players → Proxy (online mode) → Backend (offline) + SecureCoreUUID
```

**Why:** All players are premium, proxy validates, backend enforces

**Config:**
```yaml
protection:
  prevent-offline-from-premium: true  # Unnecessary but safe
```

### Example 3: Hybrid Network (Cracked + Premium Support)

```
     ┌─ Premium Players
     │
Proxy ┤ (online mode, validates with Mojang)
(online)
     │ Cracked Players
     └─ (no validation needed, UUID locked)
         ↓
    Shared Backend
    (offline mode)
    + SecureCoreUUID
    + AuthMe (for offline players)
```

**Why:** Supports both player types, proxy validates premiums, plugin enforces

**Config:**
```yaml
protection:
  prevent-premium-from-offline: true
  prevent-offline-from-premium: true

authme:
  enabled: true

database:
  type: "mysql"
```

---

## 📊 Performance Tuning

### Optimization for High Load (500+ players)

```yaml
database:
  type: "mysql"
  max-connections: 30  # Increased for concurrent requests

mojang-api:
  timeout-seconds: 2   # Faster timeout
  enabled: false       # Disable if not needed

debug:
  general: true
  protection: false    # Reduce console spam
  events: false        # Reduce console spam
```

### Optimization for Low Load (50- players)

```yaml
database:
  type: "sqlite"       # Sufficient, simpler

mojang-api:
  enabled: true        # Safe with low load
  timeout-seconds: 5   # More lenient

debug:
  general: true
  protection: true     # Monitor carefully
  events: true
```

---

## 🚀 Deployment Steps

### Step 1: Pre-Deployment

- [ ] Backup existing databases
- [ ] Plan maintenance window
- [ ] Notify players of maintenance
- [ ] Test on staging environment first

### Step 2: Proxy Setup

- [ ] Update proxy config to online-mode if needed
- [ ] Install companion plugin (optional)
- [ ] Test proxy connection
- [ ] Verify UUID detection working

### Step 3: Backend Installation

- [ ] Download SecureCoreUUID-1.0.0.jar
- [ ] Place in `plugins/` folder on each backend
- [ ] Start each backend server
- [ ] Verify plugin loaded: `/plugins`

### Step 4: Configuration

- [ ] Edit `plugins/SecureCoreUUID/config.yml` on each backend
- [ ] Configure MySQL connection if using network database
- [ ] Set protection rules as needed
- [ ] Reload plugin: `/securecoreuuid reload`

### Step 5: Testing

- [ ] Join with premium account (if available)
- [ ] Join with cracked account (if supported)
- [ ] Try same username with different account type
- [ ] Verify blocking message appears
- [ ] Check logs for confirmation

### Step 6: Monitoring

- [ ] Enable debug logging initially
- [ ] Monitor console for errors
- [ ] Check player feedback
- [ ] Review logs regularly
- [ ] Disable debug after stabilization

---

## 🔄 Migration from Existing System

### From Non-Cracked Server (Online Mode Only)

```
Old: Premium only, online mode
New: Premium only, online proxy mode + SecureCoreUUID on backend
```

**Steps:**
1. Install proxy in online mode
2. Redirect players to proxy (DNS/IP change)
3. Install plugin on backend
4. Run setup wizard: `/securecoreuuid scan`
5. Existing usernames protected

### From Pure Offline (Cracked Only)

```
Old: Cracked only, offline mode
New: Cracked only, SecureCoreUUID protection
```

**Steps:**
1. Install plugin on backend
2. Run setup wizard: `/securecoreuuid scan`
3. All cracked player usernames locked
4. If allowing premium later, install proxy in online mode

### From Mixed Without Protection

```
Old: Cracked + Premium, no protection (chaos)
New: Cracked + Premium, SecureCoreUUID protection
```

**Steps:**
1. Back up all world data
2. Install proxy in online mode if not present
3. Install plugin on all backends
4. Run setup wizard: `/securecoreuuid scan`
5. Manually resolve conflicts if needed
6. Enable AuthMe if supporting offline accounts

---

## 💡 Pro Tips

1. **Use MySQL for networks** - SQLite works but scales better with MySQL
2. **Enable proxy plugins** - Improves UUID detection reliability
3. **Monitor logs** - Catch issues early
4. **Keep debug enabled initially** - Helps troubleshoot
5. **Regular backups** - Backup database regularly
6. **Test thoroughly** - Test with different account types before going live
7. **Document your setup** - Keep notes on your configuration

---

## 🆘 Common Issues

### Issue: Proxy not detecting UUID type

**Solution:**
- Verify proxy plugin installed
- Check plugin messaging channel configured
- Restart proxy and backend
- Check logs for errors

### Issue: Premium players getting blocked

**Solution:**
- Verify proxy is online mode
- Run `/securecoreuuid scan` to import existing players
- Check database has correct type
- Verify UUID detection working: `/securecoreuuid test <name> <uuid>`

### Issue: Cracked players can use any username

**Solution:**
- Verify protection rules enabled in config
- Check database has registered usernames
- Verify local UUID detection working
- Check if player is whitelisted

See [Troubleshooting](Troubleshooting) for more help.



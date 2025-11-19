# Permissions Guide

Complete permission reference for SecureCoreUUID.

---

## 📋 Permission Nodes

### Main Admin Permission

```
securecoreuuid.admin
```

**Grants access to:**
- All `/securecoreuuid` commands
- Configuration reload
- Player checking and removal
- Whitelist management
- Debug control
- Cleanup triggers

---

## 🔐 Setting Permissions

### Using LuckPerms (Recommended)

**Grant admin permission:**
```
/lp user PlayerName permission set securecoreuuid.admin true
```

**Add to admin group:**
```
/lp group admin permission set securecoreuuid.admin true
```

**Add to moderator group:**
```
/lp group moderator permission set securecoreuuid.admin true
```

**Check permissions:**
```
/lp user PlayerName permissions
```

### Using PermissionsEx

**Grant admin permission:**
```
/pex user PlayerName add securecoreuuid.admin
```

**Add to group:**
```
/pex group admin add securecoreuuid.admin
```

### Using EssentialsX

Add to `config.yml`:

```yaml
groups:
  admin:
    - securecoreuuid.admin
  moderator:
    - securecoreuuid.admin
```

### Using PurePerms

```
/pp user PlayerName add securecoreuuid.admin
```

---

## 👥 Permission Levels

### Level 1: Server Owner

Grant all permissions:
```
securecoreuuid.admin
```

Recommended for: Server owner, head admin

### Level 2: Admin Team

Grant admin permissions:
```
securecoreuuid.admin
```

Recommended for: Senior admins, network managers

### Level 3: Moderators

Grant limited permissions (optional):
```
securecoreuuid.admin
```

Recommended for: Moderators who need to check players

---

## 🚀 Setup Examples

### Small Server (Single Admin)

**Admin group:**
```
securecoreuuid.admin
```

### Medium Network (Multiple Admins)

**Owner group:**
```
securecoreuuid.admin
```

**Admin group:**
```
securecoreuuid.admin
```

### Large Network (Role-Based)

**Owner group:**
```
securecoreuuid.admin
```

**Senior admin group:**
```
securecoreuuid.admin
```

**Moderator group:**
```
securecoreuuid.admin
```

---

## ✔️ Verify Permissions

### Check Individual Player

```
/lp user PlayerName permissions
```

Look for: `✓ securecoreuuid.admin`

### Check Group

```
/lp group admin permissions
```

Look for: `✓ securecoreuuid.admin`

### Test Command

```
/securecoreuuid status
```

If you see status, you have permission. If denied, permissions aren't set.

---

## 🔒 Security Best Practices

1. **Only grant to trusted admins** - This command modifies protection settings
2. **Keep admin list small** - Limit who can modify protections
3. **Audit permissions regularly** - Check who has admin access
4. **Use groups** - Easier to manage than individual permissions
5. **Document admins** - Keep record of who has access

---

## 🆘 Permission Issues

### Player Says "You Don't Have Permission"

1. Check player has permission node:
   ```
   /lp user PlayerName permissions
   ```

2. If not present, add it:
   ```
   /lp user PlayerName permission set securecoreuuid.admin true
   ```

3. Player must rejoin for changes to take effect

### Permission Node Not Working

1. Verify permission manager is running: `/permissions` or `/lp`

2. Check for typos:
   ```
   securecoreuuid.admin  ✅ Correct
   securecoreUUID.admin  ❌ Wrong case
   securecore.uuid.admin ❌ Wrong format
   ```

3. Reload permissions plugin

---

## 📝 Permission List

| Permission | Description | Default |
|-----------|-------------|---------|
| `securecoreuuid.admin` | Access all commands and features | Op only |

**Note:** SecureCoreUUID uses single permission node for all admin functionality. More granular permissions available on request.

---

## 🎯 Command Permission Matrix

| Command | Required Permission | Notes |
|---------|-------------------|-------|
| `/securecoreuuid` | `securecoreuuid.admin` | Help and status |
| `/securecoreuuid status` | `securecoreuuid.admin` | View plugin status |
| `/securecoreuuid reload` | `securecoreuuid.admin` | Reload config |
| `/securecoreuuid check <name>` | `securecoreuuid.admin` | Check username |
| `/securecoreuuid list` | `securecoreuuid.admin` | List all usernames |
| `/securecoreuuid remove <name>` | `securecoreuuid.admin` | Remove protection |
| `/securecoreuuid whitelist add` | `securecoreuuid.admin` | Add to whitelist |
| `/securecoreuuid whitelist remove` | `securecoreuuid.admin` | Remove from whitelist |
| `/securecoreuuid whitelist list` | `securecoreuuid.admin` | View whitelist |
| `/securecoreuuid cleanup` | `securecoreuuid.admin` | Run cleanup |
| `/securecoreuuid scan` | `securecoreuuid.admin` | Scan existing players |
| `/securecoreuuid debug` | `securecoreuuid.admin` | Toggle debug |
| `/securecoreuuid test` | `securecoreuuid.admin` | Test protection |

---

## 🔄 Default Permissions

By default, only **ops** have admin access.

To grant to non-ops, use your permission manager (LuckPerms, PermissionsEx, etc.).

### OP Status

Give a player op:
```
/op PlayerName
```

Remove op:
```
/deop PlayerName
```

⚠️ **Note:** Giving op status grants ALL permissions, not just this plugin.

For better control, use a permission manager instead of op.

---

## 📞 Support

For permission-related issues:
- Verify permission node spelling
- Check permission manager is installed
- Ensure player rejoin after permission change
- Review permission manager logs for errors



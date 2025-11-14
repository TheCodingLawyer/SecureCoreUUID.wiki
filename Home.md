# SecureCoreUUID Wiki

Welcome to SecureCoreUUID! This wiki provides comprehensive documentation for setting up and using the username protection plugin.

## 📚 Documentation Overview

### Getting Started
- **[Setup Guide](Setup)** - Installation and initial configuration
- **[Quick Start](Setup#quick-start)** - Get running in 5 minutes

### User Guides
- **[How It Works](How-It-Works)** - Technical architecture and protection mechanisms
- **[Configuration Guide](Configuration)** - All configuration options explained
- **[Best Server Setup](Best-Server-Setup)** - Recommended network topology
- **[Commands](Commands)** - Admin command reference
- **[Permissions](Permissions)** - Permission nodes for admin controls

### Support
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions

---

## 🎯 What is SecureCoreUUID?

SecureCoreUUID is a **username protection plugin** designed for offline-mode Minecraft backend servers behind an online-mode proxy. It prevents UUID conflicts and name impersonation by:

- **Blocking premium players** from using usernames already claimed by offline/cracked players
- **Blocking offline players** from using usernames already claimed by premium players
- **Protecting against proxy bypass exploits** where attackers connect directly to backend servers
- **Preserving player data** without purging old records

---

## 🔒 Key Features

✅ **UUID Type Detection** - Automatically detects premium (v4) vs offline (v3) UUIDs  
✅ **First-Join Registration** - Username locks to the account type of first player to use it  
✅ **AuthMe Integration** - Works seamlessly with AuthMe authentication  
✅ **Proxy Companion Plugins** - Enhanced detection for Velocity and BungeeCord  
✅ **Mojang API Support** - Authoritative premium account verification  
✅ **Fully Modular** - Toggle features like cleanup on/off independently  
✅ **SQLite & MySQL** - Database flexibility for single/multi-server networks  
✅ **Fail-Open Safety** - Players aren't locked out if plugin has issues  

---

## 🚀 Quick Install

1. **Download** `SecureCoreUUID-1.0.0.jar` to `plugins/` folder
2. **Start server** - Plugin creates default config
3. **Configure** `plugins/SecureCoreUUID/config.yml` (optional)
4. **Restart server** or reload plugin
5. **Done!** Plugin is now protecting your server

For detailed setup, see [Setup Guide](Setup).

---

## 📖 Network Architecture

For best results, your network should follow this topology:

```
┌─────────────────────────────────────────┐
│   ONLINE MODE PROXY                     │
│   (Velocity or BungeeCord)              │
│   - Validates premium players           │
│   - Issues real Mojang UUIDs (v4)       │
└──────────┬──────────────────────────────┘
           │
     ┌─────┴─────┬──────────┬──────────┐
     │           │          │          │
  ┌──▼──┐    ┌──▼──┐   ┌──▼──┐   ┌──▼──┐
  │Login│    │Lobby│   │Game1│   │Game2│
  │OFFLINE  │OFFLINE  │OFFLINE  │OFFLINE
  │Backend  │Backend  │Backend  │Backend
  │+ Plugin │+ Plugin │+ Plugin │+ Plugin
  └───────┘    └───────┘   └───────┘   └───────┘
```

Each backend runs SecureCoreUUID in **OFFLINE mode**.

See [Best Server Setup](Best-Server-Setup) for more details.

---

## 📝 Documentation by Role

**Server Administrators:**
- [Setup Guide](Setup) - Installation and first-time setup
- [Configuration Guide](Configuration) - Customize plugin behavior
- [Troubleshooting](Troubleshooting) - Fix common issues

**Network Architects:**
- [How It Works](How-It-Works) - Technical deep-dive
- [Best Server Setup](Best-Server-Setup) - Network topology recommendations

**Server Operators:**
- [Commands](Commands) - Day-to-day management
- [Permissions](Permissions) - Grant admin access

---

## 🆘 Need Help?

- Check [Troubleshooting](Troubleshooting) page first
- Review [FAQ](FAQ) for common questions
- See [Configuration Guide](Configuration) for specific settings

---

## 🔄 Version Information

**Current Version:** 1.0.0  
**Minecraft Compatibility:** 1.21.x  
**Server Type:** Paper/Spigot  
**Java Version:** Java 21+  

---

## 📜 License

This plugin is provided as-is. Custom modifications available upon request.

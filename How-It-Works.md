# How It Works

Technical deep-dive into SecureCoreUUID's protection mechanisms.

---

## 🎯 Core Concept

SecureCoreUUID protects usernames by locking them to a **UUID type** (PREMIUM or OFFLINE) on first join.

Once claimed, only that type can use the username going forward.

---

## 🔍 UUID Types

### Premium UUID (v4)

**What it is:** UUID issued by Mojang for players with paid accounts

**Format:** `550e8400-e29b-41d4-a716-446655440000`

**How generated:** Mojang Session Server validates player and issues v4 UUID

**Detected as:** `PREMIUM`

**Set by:** Proxy (if online-mode) or Mojang API

### Offline UUID (v3)

**What it is:** UUID generated locally from username hash

**Format:** `acee2ec6-1014-3c40-a5f2-1e58723e92bc`

**How generated:** Hash of `OfflineMode:username`

**Detected as:** `OFFLINE`

**Set by:** Minecraft client or server

---

## 🔄 Login Flow

### Step 1: Player Connects

Player attempts to join backend server with:
- Username: `Steve`
- UUID: `acee2ec6...` (v3 offline UUID)
- Proxy info: OFFLINE (if proxy provides it)

### Step 2: Pre-Login Event

Plugin intercepts `AsyncPlayerPreLoginEvent` **before** player enters server

This happens **before** AuthMe, **before** inventory loading, **before** anything else.

### Step 3: UUID Type Detection

Plugin determines if player is PREMIUM or OFFLINE using priority system:

**Priority 1: Proxy-Provided Type** (Most Reliable)
- If proxy plugin sent UUID type → Use it
- Most reliable because proxy validated with Mojang
- Example: `OFFLINE` from proxy

**Priority 2: Local UUID Version Detection** (Fallback)
- Check UUID version number (v3 vs v4)
- v3 UUID = OFFLINE (cracked)
- v4 UUID = PREMIUM (paid)
- Less reliable but fast

**Priority 3: Mojang API Check** (Last Resort)
- Query Mojang's API about username
- "Does this username own a Minecraft account?"
- Used only for ambiguous cases or fallback

### Step 4: Username Lookup

Plugin queries database:

```sql
SELECT * FROM username_registry WHERE username = 'Steve'
```

**Two outcomes:**

#### Outcome A: Username Not Registered

- **Action:** Register new username
- **Set:** `username: Steve, uuid_type: OFFLINE, first_uuid: acee2ec6...`
- **Result:** ALLOWED ✅
- **Future:** Any PREMIUM player with "Steve" will be blocked

#### Outcome B: Username Already Registered

- **Get:** Current type from database
- **Compare:** With incoming player type

**Sub-case B1: Same Type**
```
Database: Steve = OFFLINE
Incoming: Steve = OFFLINE
Result: ALLOWED ✅ (Same player or same account type)
```

**Sub-case B2: Different Type**
```
Database: Steve = OFFLINE
Incoming: Steve = PREMIUM
Result: BLOCKED ❌
Message: "Username registered as offline account"
```

---

## 💾 Database Structure

### Username Registry Table

```sql
CREATE TABLE username_registry (
  id INTEGER PRIMARY KEY AUTO_INCREMENT,
  username VARCHAR(255) UNIQUE NOT NULL,
  uuid_type ENUM('PREMIUM', 'OFFLINE') NOT NULL,
  first_uuid VARCHAR(255),
  last_uuid VARCHAR(255),
  registered_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_join TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  join_count INTEGER DEFAULT 1
)
```

### Example Records

```
| id | username | uuid_type | first_uuid | registered_at | last_join | join_count |
|----|----------|-----------|------------|---------------|-----------|------------|
| 1  | Steve    | OFFLINE   | acee2ec6...| 2025-01-15    | 2025-01-16| 45         |
| 2  | Alex     | PREMIUM   | 550e8400...| 2025-01-14    | 2025-01-16| 12         |
| 3  | Bob      | OFFLINE   | def456...  | 2025-01-13    | 2025-01-13| 1          |
```

---

## 🔐 Protection Scenarios

### Scenario 1: Cracked Player First, Premium Second

**Timeline:**

```
T1: Cracked "Steve" joins
    UUID: acee2ec6... (v3 offline)
    → Plugin registers: Steve = OFFLINE
    → Database created
    → Allowed ✅

T2: Premium "Steve" joins (or tries to)
    UUID: 550e8400... (v4 Mojang)
    → Plugin checks database
    → Database says: Steve = OFFLINE
    → Incoming: PREMIUM
    → BLOCKED ❌
    → Message: "Username registered as offline account"
```

### Scenario 2: Premium Player First, Cracked Second

**Timeline:**

```
T1: Premium "Alex" joins via proxy
    UUID: 550e8400... (v4 from Mojang)
    → Plugin registers: Alex = PREMIUM
    → Database created
    → Allowed ✅

T2: Cracked "Alex" tries to join (bypasses proxy)
    UUID: abc123... (v3 offline)
    → Plugin checks database
    → Database says: Alex = PREMIUM
    → Incoming: OFFLINE
    → BLOCKED ❌
    → Message: "Username registered as premium account"
```

### Scenario 3: Same Player Rejoins

**Timeline:**

```
T1: Cracked "Bob" joins
    UUID: def456...
    → Plugin registers: Bob = OFFLINE
    → Allowed ✅

T2: Same player "Bob" rejoins (same UUID)
    UUID: def456... (same offline UUID)
    → Plugin checks database
    → Database says: Bob = OFFLINE
    → Incoming: OFFLINE (same)
    → ALLOWED ✅ (Same type)
```

---

## 🌐 Network Architecture

### Single Server Setup

```
┌─────────────────────────┐
│  Backend Server         │
│  - Paper 1.21.x         │
│  - SecureCoreUUID       │
│  - SQLite Database      │
│                         │
│  OFFLINE mode           │
└─────────────────────────┘
```

**Flow:**
1. Player connects directly (no proxy)
2. UUID generated locally (offline UUID)
3. Plugin protects based on type

### Recommended Network (Online Proxy + Offline Backend)

```
                                  Players
                                    │
                ┌───────────────────┴────────────────────┐
                │                                        │
        ┌───────▼────────────┐           ┌──────────────▼──────────┐
        │  Premium Client    │           │  Cracked Client        │
        │  (Minecraft.net)   │           │  (Username only)       │
        └────────┬───────────┘           └───────────┬────────────┘
                 │ Validates with Mojang              │ No validation
                 │ Gets v4 UUID                       │ Gets v3 UUID
                 │                                    │
        ┌────────▼────────────────────────────────────▼──────────┐
        │  ONLINE MODE PROXY (Velocity/BungeeCord)               │
        │  - Sees real Mojang UUIDs (v4)                         │
        │  - Sees offline UUIDs (v3)                             │
        │  - Sends UUID type to backend (plugin message)         │
        │  - Routes players to backend                           │
        └────┬──────────────────┬──────────────────┬──────────────┘
             │                  │                  │
      ┌──────▼──────┐   ┌──────▼──────┐   ┌──────▼──────┐
      │   Backend 1 │   │   Backend 2 │   │   Backend 3 │
      │  OFFLINE    │   │  OFFLINE    │   │  OFFLINE    │
      │  + Plugin   │   │  + Plugin   │   │  + Plugin   │
      │  SQLite DB  │   │  SQLite DB  │   │  SQLite DB  │
      └─────────────┘   └─────────────┘   └─────────────┘
```

**Flow:**
1. Premium player connects to proxy with v4 UUID
2. Proxy validates and forwards to backend
3. Backend plugin receives UUID type from proxy
4. Plugin trusts proxy info (most reliable)
5. Protection applied

---

## 🔄 UUID Type Detection Priority

The plugin uses a **priority system** to determine UUID type:

```
Priority 1: Proxy-Provided Type
├─ From ProxyMessageListener
├─ Sent by companion plugin (Velocity/BungeeCord)
├─ Most reliable (proxy validated with Mojang)
└─ Returned immediately if available

Priority 2: Local UUID Version Detection
├─ Check UUID version bits (v3 vs v4)
├─ v3 UUID = OFFLINE (99% accurate)
├─ v4 UUID = PREMIUM (99% accurate)
├─ Fast, no network calls
└─ Returned if proxy info not available

Priority 3: Mojang API Check
├─ Query: "Does username exist in Mojang?"
├─ Used only for ambiguous cases
├─ Subject to rate limits (600/10min)
├─ Timeout-safe with fallback
└─ Returned only if above fail
```

**Example Detection:**

```
Player joins: Steve (UUID: acee2ec6...)

1. Proxy provided type? → Check ProxyMessageListener → YES: OFFLINE
   → Result: OFFLINE ✅

If proxy info missing:

2. Check UUID version → v3 detected → OFFLINE
   → Result: OFFLINE ✅

If UUID version ambiguous:

3. Mojang API check → "Steve" exists as premium → PREMIUM
   → Result: PREMIUM ✅
```

---

## 🛡️ Proxy Bypass Protection

### What is a Proxy Bypass?

Player connects directly to backend server without going through proxy:

```
❌ BYPASS ATTEMPT:
Player → Backend (direct, no proxy)
Result: Plugin still protects!

✅ NORMAL:
Player → Proxy → Backend
Result: Proxy validates, then plugin protects!
```

### How Plugin Detects Bypass

1. **No proxy message received** → Backend detects connection came directly
2. **Local UUID detection only** → Falls back to UUID version check
3. **v3 UUID from direct connection** → Identified as offline/cracked
4. **v4 UUID from direct connection** → Would need Mojang API to verify

### Protection Applied

Even if someone bypasses proxy:

```
Scenario: Cracked player bypasses to steal premium player's progress

Cracked bypasses:
  ↓
Plugin detects: v3 UUID (offline)
  ↓
Database has: Username = PREMIUM
  ↓
Incoming: OFFLINE vs Database: PREMIUM
  ↓
BLOCKED! ✅
```

---

## 🔐 AuthMe Integration

If AuthMe is installed and enabled:

1. **Pre-login check** runs FIRST (before AuthMe)
2. **AuthMe-registered usernames** are locked as OFFLINE
3. Premium players cannot steal AuthMe player's progress
4. Shared or separate database supported

```
Player joins: "Steve"

1. SecureCoreUUID check:
   - Is "Steve" in AuthMe database? YES
   - AuthMe-registered = OFFLINE account
   - Incoming PREMIUM? → BLOCKED ❌

2. AuthMe never sees blocked player
   - Protection happens first
```

---

## 📊 Data Preservation

### Default: Cleanup Disabled

All registered usernames kept forever:

```yaml
cleanup:
  enabled: false
```

**Result:**
- ✅ Player data never deleted
- ✅ Usernames protected long-term
- ✅ Old account data intact

### Optional: Cleanup Enabled

Old records removed after retention period:

```yaml
cleanup:
  enabled: true
  retention-days: 90
```

**Only affects:** Usernames not joined in 90 days

**Does NOT affect:**
- ❌ Active player data
- ❌ Inventory/stats
- ❌ Recent registrations

---

## 🎯 Performance Characteristics

### Pre-Login Check Time

- **Proxy-provided UUID:** 0ms (immediate)
- **Local UUID detection:** 1-2ms (UUID version check)
- **Mojang API fallback:** 50-200ms (network call)

### Database Operations

- **Check username:** O(1) lookup (indexed)
- **Register username:** O(1) insert
- **List all usernames:** O(n) but paginated

### Resource Usage

- **Memory:** ~50-100 MB for 1000+ registered usernames
- **Database:** SQLite ~1 MB per 1000 registrations
- **Network:** Only Mojang API calls (if API enabled)

---

## 🔄 Failure Modes

### Database Offline

```
Fail-Open Strategy:
  ↓
Cannot check username
  ↓
Allow join (prevent lockout)
  ↓
Log error for admin
```

### Mojang API Offline

```
Fallback Active:
  ↓
API timeout or 429 rate limit
  ↓
Use local UUID detection
  ↓
If ambiguous, allow join
```

### Plugin Disabled

```
Config: plugin.enabled: false
  ↓
All checks bypassed
  ↓
Players can join freely
  ↓
No protection applied
```

---

## 📈 Scalability

### Single Server
- SQLite database
- Local UUID detection
- Supports 100+ concurrent players

### Multi-Server Network
- Shared MySQL database
- Proxy companion plugins for UUID detection
- Supports 1000+ concurrent players
- Scalable to multiple backend servers

### Enterprise
- MySQL with replication
- Multiple proxy layer
- Custom modifications for specific needs



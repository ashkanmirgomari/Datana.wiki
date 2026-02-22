# ⌨️ CLI Commands Reference

## User Management

### `useradd` - Add New User

> ```bash
> useradd -u USERNAME -p PASSWORD [-r ROLE] [-y]
> ```
>
> **Options:**
> - `-u` : Username (required)
> - `-p` : Password (required)
> - `-r` : Role: root/admin/staff/viewer (default: viewer)
> - `-y` : Auto confirm
>
> **Examples:**
> ```bash
> useradd -u john -p secret123
> useradd -u jane -p secure456 -r admin -y
> ```

### `userdel` - Delete User

> ```bash
> userdel -u USERNAME [-y]
> ```
>
> **Example:**
> ```bash
> userdel -u john -y
> ```

### `usermod` - Change User Role

> ```bash
> usermod -u USERNAME -r ROLE [-y]
> ```
>
> **Example:**
> ```bash
> usermod -u john -r staff
> ```

### `useredit` - Change Username/Password

> ```bash
> useredit -u USERNAME [-nu NEW_USERNAME] [-np NEW_PASSWORD] [-y]
> ```
>
> **Examples:**
> ```bash
> useredit -u john -np newpass123
> useredit -u john -nu johnsmith
> useredit -u john -np newpass -nu johnsmith -y
> ```

### `userlist` - List All Users

> ```bash
> userlist
> ```
>
> **Output:**
> ```
> Username          Role      Status
> ──────────────────────────────────
> root              root      Active *
> john              staff     Active
> jane              viewer    Active
> ```

---

## Record Operations

### `add` - Add New Record

> ```bash
> add -n FIRST_NAME -l LAST_NAME -nt NATIONAL_ID -p PHONE -c CITY [-y]
> ```
>
> **Options:**
> - `-n` : First name (required)
> - `-l` : Last name (required)
> - `-nt`: National ID (10 digits) (required)
> - `-p` : Phone (+98xxxxxxxxxx) (required)
> - `-c` : City (required)
> - `-y` : Auto confirm
>
> **Example:**
> ```bash
> add -n ashkan -l mirgomari -nt 1276297246 -p +989056703298 -c isfahan -y
> ```

### `edit` - Edit Record

> ```bash
> edit -id RECORD_ID
> ```
>
> **Process:**
> 1. Enter record ID
> 2. Enter new values (or leave blank to keep current)
> 3. Confirm changes
>
> **Example:**
> ```bash
> edit -id ABC123
> ```

### `delete` - Delete Record

> ```bash
> delete -id RECORD_ID [-y]
> ```
>
> **Example:**
> ```bash
> delete -id ABC123 -y
> ```

### `lists` - List All Records

> ```bash
> lists
> ```
>
> **Features:**
> - Page navigation (n/p)
> - Sort by column (1-6)
> - View record details
> - Delete from list (admin only)

---

## Search & View

### `search` - Search Records

> ```bash
> search [-fn FIRST] [-ln LAST] [-c CITY] [-nt ID] [-p PHONE] [-m MODE]
> ```
>
> **Options:**
> - `-fn` : First name filter
> - `-ln` : Last name filter
> - `-c`  : City filter
> - `-nt` : National ID filter
> - `-p`  : Phone filter
> - `-m`  : Search mode (and/or)
>
> **Examples:**
> ```bash
> search -fn ashkan -c isfahan -m and
> search -fn ashkan -c tehran -m or
> search ashkan
> ```

### Advanced Search

> **Regex Search:**
> ```bash
> search --regex "^a.*" first_name
> ```
>
> **Date Search:**
> ```bash
> search --date 2026-02-22
> ```
>
> **Empty Field Search:**
> ```bash
> search --empty phone
> ```

### `view` - View Single Record

> ```bash
> view -id RECORD_ID
> ```
>
> **Example:**
> ```bash
> view -id ABC123
> ```
>
> **Output:**
> ```
> id: ABC123
> first_name: ashkan
> last_name: mirgomari
> national_id: 1234567890
> phone: +989123456789
> address: isfahan
> created_at: 2026-02-22 10:30:15
> ```

---

## Bulk Operations

### `bulk delete` - Delete Multiple Records

> ```bash
> bulk delete --city CITY [--confirm]
> bulk delete --older-than DATE [--confirm]
> bulk delete --empty FIELD [--confirm]
> ```
>
> **Examples:**
> ```bash
> bulk delete --city tehran --confirm
> bulk delete --older-than 2026-01-01 --dry-run
> ```

### `bulk update` - Update Multiple Records

> ```bash
> bulk update --city OLD --set-city NEW [--confirm]
> bulk update --all --add-tag TAG [--confirm]
> ```
>
> **Examples:**
> ```bash
> bulk update --city tehran --set-city tehran-province
> bulk update --all --add-tag vip
> ```

### `bulk export` - Export Specific Records

> ```bash
> bulk export --ids ID1,ID2,ID3 --format csv
> ```
>
> **Example:**
> ```bash
> bulk export --ids ABC123,DEF456 --format csv
> ```

---

## System Commands

### `status` - System Status

> ```bash
> status
> ```

### `stats` - Database Statistics

> ```bash
> stats
> ```

### `logs` - View System Logs

> ```bash
> logs
> ```

### `config` - Configure Settings

> ```bash
> config
> ```

---

## Backup & Restore

### `backup` - Create Backup

> ```bash
> backup
> ```

### `restore` - Restore from Backup

> ```bash
> restore
> ```

### `autobackup` - Auto Backup Config

> ```bash
> autobackup [--enable|--disable] [--mode daily|weekly]
> ```

---

## Gamification

### `profile` - View Profile

> ```bash
> profile
> ```

### `leaderboard` - View Leaderboard

> ```bash
> leaderboard [LIMIT]
> ```

### `badges` - View Badges

> ```bash
> badges
> ```

---

## Fun Commands

### `joke` - Random Joke

> ```bash
> joke
> ```

### `tip` - Useful Tip

> ```bash
> tip
> ```

### `fact` - Datana Fact

> ```bash
> fact
> ```

### `reminder` - Manage Reminders

> ```bash
> reminder list
> reminder add "text" [--days N]
> reminder complete ID
> ```

---

## Help System

### `help` - Get Help

> ```bash
> help                    # All commands
> help useradd           # Specific command
> help data              # Command category
> ```

---

## 📚 Command Categories

> - `help user`    - User management
> - `help data`    - Data operations
> - `help system`  - System commands
> - `help utility` - Utility commands
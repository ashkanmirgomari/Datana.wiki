# 🔧 Troubleshooting Guide

## Installation Issues

### "pip not found"

> **Windows:**
> ```bash
> python -m pip install -r requirements.txt
> ```
>
> **Linux/macOS:**
> ```bash
> python3 -m pip install -r requirements.txt
> ```

### "ModuleNotFoundError"

> ```bash
> pip install --upgrade -r requirements.txt
> ```

### Permission Denied (Linux/macOS)

> ```bash
> chmod +x datana.py
> chmod +x run_web.py
> ```

---

## CLI Issues

### "Command not found"

> Make sure you're in Datana CLI:
> ```bash
> python datana.py
> ```
> Then type your command.

### "Unknown command"

> Check available commands:
> ```bash
> help
> ```

### Login failed

> Default credentials:
> ```
> Username: root
> Password: root
> ```
>
> If changed and forgotten, delete `data/users.enc` and restart.

---

## Web Panel Issues

### Web panel won't start

> **Check if port is in use:**
> ```bash
> # Windows
> netstat -ano | findstr :5000
> taskkill /F /PID [PID]
>
> # Linux/macOS
> lsof -i :5000
> kill -9 [PID]
> ```

### "Internal Server Error"

> Check the terminal for errors. Common causes:
> - Missing dependencies
> - File permission issues
> - Corrupted data files

### Can't access from another device

> 1. Find your IP:
>    ```bash
>    # Windows: ipconfig
>    # Linux/macOS: ifconfig
>    ```
> 2. Start with:
>    ```bash
>    run webpanel -p 5000 --host-all
>    ```
> 3. Access: `http://YOUR_IP:5000`

### Web panel is slow

> - Reduce number of records
> - Close other applications
> - Check system resources with `monitoring` page

---

## Database Issues

### Can't add record

> Check validation rules:
> - National ID: 10 digits
> - Phone: +98xxxxxxxxxx format
> - Names: letters only

### Duplicate record error

> Datana prevents duplicates by:
> - National ID
> - Phone number

### Data won't save

> Check disk space and file permissions on `data/` directory.

---

## Backup Issues

### Backup fails

> ```bash
> # Check disk space
> # Check write permissions on data/backups/
> # Try manual backup:
> backup
> ```

### Restore fails

> Make sure backup file exists:
> ```bash
> ls data/backups/
> ```

### Auto-backup not working

> Check configuration:
> ```bash
> autobackup
> ```
>
> Enable if disabled:
> ```bash
> autobackup --enable
> ```

---

## Gamification Issues

### Points not increasing

> Points are awarded for:
> - Adding records (+2)
> - Creating backups (+5)
> - Searching (+1)
> - Daily login (+5)
>
> Check your stats:
> ```bash
> profile
> ```

### Badges not showing

> Badges are awarded automatically. Check earned badges:
> ```bash
> badges
> ```

### Leaderboard not updating

> Leaderboard updates in real-time. Try:
> ```bash
> leaderboard
> ```

---

## Performance Issues

### CLI is slow

> - Reduce number of records
> - Use search filters
> - Close other applications

### Web panel is slow

> - Use Chrome/Firefox (not IE)
> - Clear browser cache
> - Reduce records per page
> - Check monitoring page for system load

### High memory usage

> Datana loads all records into memory. For large datasets:
> - Use search filters
> - Export/backup large data
> - Consider splitting data

---

## File Issues

### Can't find data files

> Data is stored in `data/` directory:
> ```
> data/
> ├── records.enc
> ├── users.enc
> ├── logs.txt
> └── backups/
> ```

### Can't open .enc files

> These are encrypted files. Only Datana can read them with the correct key.

### Log file is huge

> ```bash
> # Clear logs (safe)
> echo "" > data/logs.txt
> ```

---

## Network Issues

### Port already in use

> **Windows:**
> ```bash
> netstat -ano | findstr :5000
> taskkill /F /PID [PID]
> ```
>
> **Linux/macOS:**
> ```bash
> lsof -i :5000
> kill -9 [PID]
> ```

### Firewall blocking

> **Windows:**
> - Open Windows Defender Firewall
> - Allow Python through firewall
>
> **Linux:**
> ```bash
> sudo ufw allow 5000
> ```

---

## Error Messages

### "No module named 'core'"

> Run from the correct directory:
> ```bash
> cd /path/to/datana
> python datana.py
> ```

### "Permission denied"

> **Linux/macOS:**
> ```bash
> chmod +x datana.py
> chmod +x run_web.py
> chmod 755 data/
> ```

### "File exists"

> The file you're trying to create already exists. Use a different name or delete the existing one.

### "Invalid input"

> Check the required format:
> - National ID: 10 digits
> - Phone: +98xxxxxxxxxx
> - Names: letters only

---

## Recovery

### Forgot password

> Delete `data/users.enc` and restart. Default credentials will be restored.

### Corrupted data

> Try restoring from backup:
> ```bash
> restore
> ```

### Complete reset

> ```bash
> # Backup your data first!
> rm -rf data/
> # Restart Datana
> ```

---

## Still Having Issues?

> **Check these resources:**
> - [FAQ](FAQ) - Frequently asked questions
> - [GitHub Issues](https://github.com/ashkanmirgomari/datana/issues) - Report bugs
> - Email: ashkanmirgomari@gmail.com

---

<div align="center">
  <sub>Found a new issue? [Report it on GitHub](https://github.com/ashkanmirgomari/datana/issues)</sub>
</div>
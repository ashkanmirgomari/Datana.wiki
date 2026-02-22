# ❓ Frequently Asked Questions

## General Questions

### What is Datana?

> Datana is a **mini local database manager** with both CLI and web interfaces. It stores data encrypted on your local machine and provides features like user management, gamification, backup, and monitoring.

### Is Datana free?

> Yes! Datana is completely **free and open-source** under the MIT license.

### Do I need an internet connection?

> No, Datana runs **completely offline** on your local machine. Internet is only needed for installation.

### Which operating systems are supported?

> Datana works on:
> - Windows 10/11
> - Linux (Ubuntu, Debian, CentOS)
> - macOS

---

## Installation Questions

### How do I install Datana?

> ```bash
> git clone https://github.com/ashkanmirgomari/datana.git
> cd datana
> pip install -r requirements.txt
> python datana.py
> ```

### I get "pip not found" error

> **Windows:**
> ```bash
> python -m pip install -r requirements.txt
> ```
>
> **Linux/macOS:**
> ```bash
> python3 -m pip install -r requirements.txt
> ```

### Can I install Datana with pip?

> Not yet, but it's coming soon! You can star the repository to get updates.

---

## Login Questions

### What are the default credentials?

> **Username:** `root`  
> **Password:** `root`

### How do I change the default password?

> ```bash
> useredit -u root -np YOUR_NEW_PASSWORD
> ```

### I forgot my password. What should I do?

> Delete the `data/users.enc` file and restart Datana. It will recreate with default credentials.

---

## Web Panel Questions

### How do I start the web panel?

> **From CLI:**
> ```bash
> run webpanel -p 5000
> ```
>
> **Directly:**
> ```bash
> python run_web.py
> ```

### How do I access the web panel from another device?

> 1. Find your IP: `ipconfig` (Windows) or `ifconfig` (Linux/macOS)
> 2. Start with: `run webpanel -p 5000 --host-all`
> 3. Access from other device: `http://YOUR_IP:5000`

### The web panel doesn't load. What's wrong?

> Check these:
> - Is the port correct? (default 5000)
> - Is another app using the port?
> - Check firewall settings
> - Look at `webpanel.log` for errors

---

## Data Questions

### Where is my data stored?

> All data is in the `data/` directory:
> - `records.enc` - Your records (encrypted)
> - `users.enc` - User accounts (encrypted)
> - `logs.txt` - System logs
> - `backups/` - Backup files

### Is my data secure?

> Yes! Datana uses:
> - **AES-256 encryption** for all stored data
> - **bcrypt hashing** for passwords
> - **HMAC integrity checking** for logs

### How do I backup my data?

> **Manual backup:**
> ```bash
> backup
> ```
>
> **Auto backup:**
> ```bash
> autobackup --enable --mode daily
> ```

### Can I export my data?

> Yes! Use:
> ```bash
> export
> ```
> Exported CSV files are saved in `exports/` directory.

---

## Gamification Questions

### How do I earn points?

> - Add records: +2 points
> - Create backups: +5 points
> - Search: +1 point
> - Login streak: bonus points
> - Complete daily tasks: +5-15 points

### What are the ranks?

> | Level | Rank | Points |
> |-------|------|--------|
> | 1 | Novice | 0-100 |
> | 2 | Apprentice | 101-300 |
> | 3 | Active User | 301-600 |
> | 4 | Professional | 601-1000 |
> | 5 | Master | 1001-1500 |
> | 6 | Legend | 1500+ |

### How do I get badges?

> Badges are automatically awarded when you achieve certain milestones:
> - First record: 🥇 First Step
> - 10 records: 📚 Collector
> - 50 records: 📊 Data Writer
> - 100 records: 💿 Data Lord
> - First backup: 💾 Guardian
> - 7-day streak: 🔥 Regular
> - 30-day streak: ⚡ Dedicated

---

## Technical Questions

### What Python version do I need?

> Python 3.8 or higher.

### What are the main dependencies?

> - cryptography (encryption)
> - bcrypt (password hashing)
> - tabulate (CLI tables)
> - psutil (system monitoring)
> - Flask (web interface)

### Can I contribute to Datana?

> Absolutely! Fork the repository on GitHub and submit a pull request.

---

## Troubleshooting Questions

### The CLI shows "Command not found"

> Make sure you're in the Datana directory and ran `python datana.py` first.

### Web panel shows "Internal Server Error"

> Check the terminal for error messages. Common issues:
> - Port already in use
> - Missing dependencies
> - File permission problems

### My data is corrupted. Can I recover?

> Try restoring from a backup:
> ```bash
> restore
> ```

### How do I completely reset Datana?

> Delete the `data/` directory and restart. This will recreate everything with default settings.

---

## Feature Questions

### Does Datana support multiple users?

> Yes! With role-based access:
> - **root**: Full access
> - **admin**: Manage data, view logs
> - **staff**: Add/edit records
> - **viewer**: Read-only

### Can I schedule automatic backups?

> Yes! Use:
> ```bash
> autobackup --enable --mode daily
> ```

### Is there a mobile app?

> Not yet, but the web panel is mobile-responsive!

### Does Datana have an API?

> Coming soon! REST API is in development.

---

## Support Questions

### Where can I get help?

> - Check this FAQ
> - Read [Troubleshooting](Troubleshooting)
> - [Open an issue](https://github.com/ashkanmirgomari/datana/issues) on GitHub
> - Email: support@datana.local

### How do I report a bug?

> Open an issue on GitHub with:
> - Description of the problem
> - Steps to reproduce
> - Your OS and Python version
> - Error messages (if any)

### Can I request a feature?

> Yes! Open a feature request issue on GitHub.

---

## Miscellaneous

### Why the name "Datana"?

> It's a combination of "Data" and "Persian" - a mini database with Persian support.

### Is there a GUI version?

> The web panel is the GUI version! Access it at `http://localhost:5000`

### Can I use Datana in production?

> Datana is designed for local/personal use. For production, consider enterprise solutions.

---

<div align="center">
  <sub>Still have questions? [Open an issue](https://github.com/ashkanmirgomari/datana/issues)</sub>
</div>
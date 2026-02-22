# 📦 Installation Guide

## System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| Python | 3.8 | 3.10+ |
| RAM | 512 MB | 2 GB |
| Disk Space | 100 MB | 1 GB |
| OS | Windows/Linux/macOS | Any |

---

## 📥 One-Line Installation

> ```bash
> git clone https://github.com/ashkanmirgomari/datana.git && cd datana && python -m venv venv && source venv/bin/activate && pip install -r requirements.txt && python datana.py
> ```

---

## 📋 Step-by-Step Installation

> **For Windows:**
> ```bash
> git clone https://github.com/ashkanmirgomari/datana.git
> cd datana
> python -m venv venv
> venv\Scripts\activate
> pip install -r requirements.txt
> python datana.py
> ```

> **For Linux/macOS:**
> ```bash
> git clone https://github.com/ashkanmirgomari/datana.git
> cd datana
> python3 -m venv venv
> source venv/bin/activate
> pip install -r requirements.txt
> python3 datana.py
> ```

---

## 🚀 Quick Start After Installation

> ```bash
> # After logging in with root/root, start web panel:
> run webpanel -p 5000
> 
> # Or access directly:
> python run_web.py
> ```

---

## 📦 Method 2: Using pip (Coming Soon)

> ```bash
> pip install datana
> datana
> ```

---

## 🐳 Method 3: Using Docker (Coming Soon)

> ```bash
> docker pull ashkan/datana
> docker run -p 5000:5000 -v datana-data:/app/data ashkan/datana
> ```

---

## 🔧 Post-Installation

### First Login Credentials

> **Username:** `root`  
> **Password:** `root`

> ⚠️ **IMPORTANT:** Change the default password immediately!

### Change Password

> ```bash
> useredit -u root -np YOUR_NEW_PASSWORD
> ```

### Verify Installation

> ```bash
> status
> ```
> 
> Expected output:
> ```
> Datana v1.2.0
> System initialized successfully
> ```

---

## 📁 Directory Structure After Installation

> ```
> datana/
> ├── core/           # Core modules
> ├── web/            # Web interface
> ├── data/           # Your data (encrypted)
> │   ├── records.enc
> │   ├── users.enc
> │   ├── logs.txt
> │   └── backups/
> └── exports/        # Exported CSV files
> ```

---

## ⚙️ Configuration

### Change Data Directory

> ```bash
> export DATANA_DATA_DIR=/path/to/your/data
> ```

### Change Web Panel Port

> ```bash
> # From CLI
> run webpanel -p 8080
> 
> # Or directly
> python run_web.py --port 8080
> ```

---

## 🐛 Troubleshooting

### "pip not found"

> ```bash
> # Windows
> python -m pip install -r requirements.txt
> 
> # Linux/macOS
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

### Port Already in Use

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

---

## 🚀 Next Steps

> - Read [Getting Started](Getting-Started) guide
> - Explore [CLI Commands](CLI-Commands)
> - Check out [Web Interface](Web-Interface)

---

<div align="center">
  <sub>Installation complete? Continue to <a href="Getting-Started">Getting Started</a> 🚀</sub>
</div>
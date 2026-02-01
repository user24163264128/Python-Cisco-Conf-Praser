# 📡 Cisco Configuration Analyzer

A modern, extensible Python tool for parsing and auditing Cisco network device configurations using clean design patterns and best practices.

This project helps network engineers and security teams automatically validate configurations, extract insights, and export structured compliance reports.

---

## 🚀 Features

✅ Object‑oriented & modular architecture
✅ Security, AAA, VTY, BGP, NTP, Network checks
✅ CSV export for large configuration sets
✅ Progress tracking with error handling
✅ Built on `cisco_config_parser`

---

## 📂 Project Structure

```
.
├── conf_parser3v2_test.py   # Main analyzer and processing logic
├── output/                 # Generated CSV reports
├── errorlog.txt            # Error tracking (optional)
└── README.md
```

---

## ⚙️ Installation

```bash
pip install cisco-config-parser tqdm
```

(Optional for progress bar)

---

## 📄 Basic Usage

### Analyze a single config file

```python
from pathlib import Path
from conf_parser3v2_test import CiscoConfigAnalyzer

analyzer = CiscoConfigAnalyzer(Path("config.txt"))
results = analyzer.export_all_checks()
print(results)
```

---

### Process a directory and export CSV

```python
from conf_parser3v2_test import process_directory_to_csv_with_progress

process_directory_to_csv_with_progress(
    "configs/",
    "output/report.csv"
)
```

---

## 🧪 What Gets Analyzed

### 🔐 Security

* SSH version
* HTTP/HTTPS services
* Domain lookup
* Password policies

### 🌐 Network

* VLAN/VTP mode
* Storm control
* SNMP location
* Interface tuning

### 👤 AAA

* Authentication
* Authorization
* TACACS groups & keys

### 🧾 VTY

* SSH-only access
* ACL enforcement
* Timeout settings

### 📡 BGP

* Neighbors
* Router ID
* Synchronization
* Aggregates

### ⏱ NTP

* Server configuration

---

## 📊 Output

✔ Structured CSV with all checks per device
✔ Timestamped runs
✔ Error isolation

Perfect for:

• Compliance audits
• Security reviews
• Network modernization
• Automation pipelines

---

## 🧠 Design Principles Used

* Strategy pattern for checks
* Composition over inheritance
* Dataclasses for clean models
* Lazy loading for heavy parsers
* Type hints everywhere

---

## 📈 Future Enhancements

* JSON & Excel export
* Web dashboard
* Compliance scoring
* Rule engine
* Device vendor expansion

---

## 🤝 Contributing

Pull requests welcome!

Ideas for new checks or performance improvements are encouraged.

---

## 📜 License

MIT License

---

## ⭐ If this helped you — star the repo!

Happy networking 🚀

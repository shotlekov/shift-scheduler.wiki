# Shift Scheduler Wiki

Welcome to the Shift Scheduler documentation wiki. This wiki contains comprehensive documentation for users, developers, and administrators.

## 📚 Documentation Index

### For Users
- **[User Guide](User-Guide)** — Complete guide to using the application
- **[Getting Started](User-Guide#getting-started)** — First-time setup
- **[Schedule View](User-Guide#schedule-view)** — Configuring and generating schedules
- **[Schedule Grid](User-Guide#schedule-grid)** — Viewing schedules with search and tooltips
- **[Teams & People](User-Guide#teams--people)** — Managing teams and members
- **[Availability](User-Guide#availability-exceptions)** — Setting unavailable periods
- **[Shift Swaps](User-Guide#shift-swaps)** — Requesting and managing swaps
- **[Notifications](User-Guide#notifications)** — Configuring Telegram/Email alerts
- **[Exporting](User-Guide#exporting-schedules)** — CSV export

### For Developers
- **[Architecture](Architecture)** — System design and components
- **[API Reference](API-Reference)** — Complete shiftcore library API
- **[Developer Guide](Developer-Guide)** — Development setup and contributing
- **[Running Tests](Developer-Guide#running-tests)** — Test suite usage
- **[Code Style](Developer-Guide#code-style)** — Formatting and linting
- **[Adding Features](Developer-Guide#adding-features)** — Extension guide

### For Administrators
- **[Deployment Guide](Deployment-Guide)** — Building and distributing
- **[Linux Deployment](Deployment-Guide#linux-deployment)** — Linux executable deployment
- **[Windows Deployment](Deployment-Guide#windows-deployment)** — Windows executable deployment
- **[Configuration](Deployment-Guide#configuration)** — Notification and system config
- **[Troubleshooting](Deployment-Guide#troubleshooting-builds)** — Build and runtime issues

## 🚀 Quick Links

| Resource | Link |
|----------|------|
| **GitHub Repository** | https://github.com/shotlekov/shift-scheduler |
| **Releases** | https://github.com/shotlekov/shift-scheduler/releases |
| **Issues** | https://github.com/shotlekov/shift-scheduler/issues |
| **PyPI (shiftcore)** | https://pypi.org/project/shiftcore/ |

## 📦 Project Overview

Shift Scheduler is a desktop application for managing team shift schedules with:
- **Rotation patterns** — 2-shift (6-day) and 3-shift (10-day) cycles
- **Constraint validation** — Rest hours, max consecutive, availability
- **Fairness balancing** — 28-day rolling window distribution
- **Automatic substitution** — Finds replacements from OFF teams
- **Shift swaps** — Validated peer-to-peer exchanges
- **Notifications** — Telegram (DM, groups) and Email
- **Cross-platform** — Linux and Windows executables
- **Schedule Grid** — Searchable, filterable view with hover tooltips

## 🏗️ Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Tkinter UI    │────▶│  shiftcore_adapter│────▶│   shiftcore     │
│   (src/app.py)  │     │  (compatibility) │     │  (core library) │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                          │
                                                          ▼
                                                 ┌─────────────────┐
                                                 │   SQLite DB     │
                                                 │ (data/shift_    │
                                                 │  scheduler.db)  │
                                                 └─────────────────┘
```

## 🧪 Testing

```bash
# Run all tests
python -m pytest tests/ -v

# With coverage
python -m pytest tests/ --cov=shiftcore --cov-report=html
```

**83 tests passing** across 6 modules.

## 📄 License

MIT License — see [LICENSE](https://github.com/shotlekov/shift-scheduler/blob/master/LICENSE) file.
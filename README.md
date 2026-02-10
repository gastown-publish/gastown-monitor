# 🎨 Gas Town Monitor

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.6+](https://img.shields.io/badge/python-3.6+-blue.svg)](https://www.python.org/downloads/)

A beautiful, live-updating TUI (Text User Interface) dashboard for monitoring [Gas Town](https://github.com/steveyegge/gastown) multi-agent orchestration systems.

![Gas Town Monitor Demo](docs/screenshot.png)

## Features

- 🌐 **Live Session Monitoring** - Real-time view of all tmux sessions
- 📊 **Statistics Dashboard** - Beads counts, git status, system health
- 🎨 **Beautiful Interface** - Rich terminal UI with colors and emoji
- 🔄 **Auto-Refresh** - Updates every 5 seconds (configurable)
- 🏷️ **Categorized View** - Sessions grouped by agent type
- ⚡ **Lightweight** - Pure Python with minimal dependencies

## What It Shows

### Session Monitoring
- **Mayor** 🎩 - Central coordination agent
- **Deacon** 🐺 - Task dispatch and patrol management
- **Witness** 🦉 - Rig monitoring agent
- **Refinery** 🏭 - Merge request processing
- **Crew** 👷 - Persistent worker agents
- **Polecats** 😺 - Ephemeral task workers
- **Monitors** 🔍 - System health checkers

For each session:
- Process running (kimi, claude, bash, etc.)
- Session age (e.g., "23h 5m", "2d 3h")
- Attachment status (● attached, ○ detached)

### Statistics Panel
- **Sessions**: Total alive count
- **Beads**: Total, Open, Ready, Closed issue counts
- **Git**: Ahead/behind commits, uncommitted changes

## Installation

### Prerequisites

- Python 3.6 or higher
- Gas Town installation
- `rich` library for terminal UI

### Install from GitHub

```bash
# Clone the repository
git clone https://github.com/gastown-publish/gastown-monitor.git
cd gastown-monitor

# Install dependencies
pip install -r requirements.txt

# Make executable
chmod +x gastown-monitor

# Run it
./gastown-monitor
```

### Install via pip (planned)

```bash
pip install gastown-monitor
gastown-monitor
```

## Usage

### Basic Usage

```bash
# From the project directory
./gastown-monitor

# From anywhere (if installed)
gastown-monitor
```

### With Custom Gas Town Path

```bash
GT_ROOT=/path/to/your/gastown ./gastown-monitor
```

### Configuration

The monitor looks for Gas Town in these locations (in order):
1. `$GT_ROOT` environment variable
2. `/home/gastown/gt` (default)

### Controls

- **Ctrl+C** - Exit the monitor
- Auto-refreshes every 5 seconds

## Display Layout

```
╔══════════════════════════════════════════════════════════════════╗
║ ⚙️  GAS TOWN MONITOR  ⚙️                                        ║
║ Town: gt | Updated: 2026-02-10 06:45:00 UTC                    ║
║ Press Ctrl+C to exit                                           ║
╚══════════════════════════════════════════════════════════════════╝

┌─ 🌐 Gas Town Sessions ─────────────────┐  ┌─ 📈 Statistics ──┐
│ Type       Session          Process Age │  │ 📊 Sessions: 17  │
├────────────────────────────────────────┤  │                  │
│ 🎩 Mayor   hq-mayor         kimi   23h │  │ 📦 Beads:       │
│ 🐺 Deacon  hq-deacon        kimi   30m │  │   Total: 7636   │
│ 🦉 Witness gt-villa-witness kimi   23h │  │   Open: 6202    │
│ 🏭 Refinery gt-villa-refine kimi   23h │  │   Ready: 1548   │
│ 👷 Crew    gt-villa-uitester claude 23h │  │   Closed: 1284  │
│ 😺 Polecat gt-villa-amber   claude 2h  │  │                  │
│ 🔍 Monitor gt-automonitor   bash   1d  │  │ 🔀 Git:         │
└────────────────────────────────────────┘  │   ✓ Clean       │
                                             └─────────────────┘
╭──────────────────────────────────────────╮
│ 🔄 Auto-refresh: 5s | Gas Town Dashboard │
╰──────────────────────────────────────────╯
```

## Customization

Edit `gastown-monitor` to customize:

```python
# Change refresh interval (seconds)
monitor.run(refresh_interval=10)

# Modify colors in create_sessions_table()
table.add_column("Status", style="bold green")

# Adjust layout ratios in create_layout()
layout["body"].split_row(
    Layout(name="main", ratio=3),
    Layout(name="sidebar", ratio=1)
)
```

## Integration with Gas Town

The monitor reads data from:
- `tmux list-sessions` - Session information
- `bd stats` - Beads database statistics
- `git status` - Repository state
- `daemon/activity.json` - Automonitor status

## Development

### Project Structure

```
gastown-monitor/
├── gastown-monitor        # Main executable script
├── README.md             # This file
├── requirements.txt      # Python dependencies
├── LICENSE              # MIT License
└── docs/
    └── screenshot.png   # Demo screenshot
```

### Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

### Running Tests

```bash
# Syntax check
python3 -m py_compile gastown-monitor

# Test run (exits after 5 seconds)
timeout 5 ./gastown-monitor || true
```

## Requirements

- **Python**: 3.6+
- **Dependencies**: `rich` (terminal UI library)
- **System**: Linux/macOS with tmux
- **Gas Town**: Any version with tmux sessions

## Troubleshooting

### "rich library not found"

```bash
pip install rich
```

### "Gas Town root not found"

Set the `GT_ROOT` environment variable:

```bash
export GT_ROOT=/path/to/gastown
./gastown-monitor
```

### No sessions showing

Check if tmux is running:

```bash
tmux list-sessions
```

### Permission issues

Ensure you have access to:
- tmux sessions
- Gas Town directory
- Git repository

## Related Projects

- [Gas Town](https://github.com/steveyegge/gastown) - Multi-agent orchestration system
- [Kimigas](https://github.com/gastown-publish/kimigas) - Kimi Code CLI for Gas Town

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Credits

Created for the Gas Town multi-agent orchestration ecosystem.

Built with:
- [Rich](https://github.com/Textualize/rich) - Terminal UI library
- [Gas Town](https://github.com/steveyegge/gastown) - Multi-agent orchestration

## Support

- **Issues**: [GitHub Issues](https://github.com/gastown-publish/gastown-monitor/issues)
- **Gas Town**: [Main Repository](https://github.com/steveyegge/gastown)
- **Discussions**: [GitHub Discussions](https://github.com/gastown-publish/gastown-monitor/discussions)

---

**Made with ❤️ for Gas Town agents everywhere**

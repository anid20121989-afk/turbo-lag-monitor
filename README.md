# ⚡ Turbo

**Find out what your server was doing when it lagged.**

Turbo is a performance monitoring and lag investigation plugin for Paper servers.

📖 **[Read the Wiki](https://github.com/anid20121989-afk/turbo-lag-monitor/wiki)**

## ✨ Features

- 🧠 **Slow-tick capture:** samples the server thread during slow ticks
- 📊 **Reports and trends:** review tick times and recent lag spikes
- 🖥️ **Resource monitoring:** TPS, CPU and memory
- 🚨 **Lag-machine review:** flags heavy redstone activity for staff
- 🧾 **Cleaner console:** groups repeated errors and saves details

## 📋 Requirements

- Paper 1.21.8
- Java 21

## 🚀 Quick start

1. Stop your server.
2. Put the Turbo JAR in the `plugins` folder.
3. Start the server.
4. Run `/tb status`.

## ⚠️ Check these defaults

Out of the box, Turbo:

- restarts the server after 12 hours of uptime (requires a working restart script)
- deletes archived logs older than 14 days
- can briefly pause redstone in confirmed lag chunks
- can lower simulation distance under sustained pressure

See the [Wiki](https://github.com/anid20121989-afk/turbo-lag-monitor/wiki) for the settings.

## 💻 Main commands

| Command | Purpose |
|---|---|
| `/tb status` | Server health |
| `/tb trends 15` | Recent performance |
| `/tb spikes 15` | Recent lag spikes |
| `/tb capture start` | Investigate slow ticks |
| `/tb report` | Create a report |
| `/tb help` | Help |

## 🤖 AI disclosure

AI tools (including Codex and Claude) were used to write and update the code and documentation.

## 📜 License

Released under the MIT License. See [LICENSE](LICENSE).

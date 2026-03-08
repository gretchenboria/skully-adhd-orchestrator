# 🚀 Skully: Personal AI Agent Orchestrator

Solving for high-level personal productivity and scheduling requires a **proactive intervention system**. Skully is an autonomous agentic orchestrator that bridges the gap between intention and action, managing your calendar and inbox directly.

## 🏗️ Architecture & Tech Stack

This system is built on a **multi-agent, hybrid-local architecture** designed specifically for high-frequency task support and scheduling.

### The Agents
1. **🧠 Skully (Orchestrator):** The brain. A Google Gemini 1.5 Flash agent running a **30-minute Heartbeat** via the OpenClaw Gateway. He actively scans Gmail and Calendar to summarize your day and alert you to high-priority senders.
2. **📞 Sclera Voice (The Coach):** A Vapi-integrated voice agent that initiates **physical voice calls** exactly 25 minutes before meetings (t-25) to help you prepare.
3. **💻 Sclera Local (The Enforcer):** A shell-based agent running local Python scripts to manage your local environment (tabs/apps) when it's time to focus.

### The Stack
* **[OpenClaw Gateway](https://github.com/openclaw/openclaw):** The Node.js control plane for local tool execution and session memory.
* **Google Gemini 1.5 Flash:** The low-latency LLM engine powering all agent reasoning.
* **`gog` (Google Workspace CLI):** Secure, headless access to Gmail and Calendar via OAuth.
* **`imsg` (iMessage Bridge):** Real-time, encrypted communication directly through the native macOS Messages database (`chat.db`).

---

## ⚡ Quick Start Guide (Rigorous Setup)

### 1. Prerequisites
- **macOS** (Required for iMessage integration)
- **Node.js 20+**
- **Homebrew**

Install OpenClaw, the iMessage CLI, and the Google Workspace CLI:
```bash
# Install OpenClaw globally
npm install -g openclaw

# Install the iMessage bridge
brew install steipete/tap/imsg

# Install Google Workspace CLI
brew install steipete/tap/gogcli
```

### 2. Configure OpenClaw & iMessage
1. Initialize OpenClaw:
   ```bash
   openclaw onboard
   ```
2. Enable the **iMessage channel** in your `~/.openclaw/openclaw.json`. Update the `cliPath` and `dbPath` to point to your local installation:
   ```json
   "channels": {
     "imessage": {
       "enabled": true,
       "cliPath": "/opt/homebrew/bin/imsg",
       "dbPath": "/Users/YOUR_USER/Library/Messages/chat.db",
       "dmPolicy": "open",
       "allowFrom": ["*"]
     }
   }
   ```
3. **Crucial Security Step:** Open **System Settings > Privacy & Security > Full Disk Access** on macOS. Toggle your Terminal application (or code editor) **ON** so OpenClaw can read `chat.db`.

### 3. Authenticate Google Workspace (`gog`)
You must provide Google OAuth Credentials (a Desktop App Client ID/Secret) to allow Skully to manage your calendar and email.
```bash
# Set your Client Secret
gog auth credentials /path/to/client_secret.json

# Authenticate your account and grant scopes
gog auth add your.email@gmail.com --services gmail,calendar
```

### 4. Configure Skully's Soul (Instructions & Heartbeat)
In your OpenClaw workspace (`~/.openclaw/workspace/SOUL.md`), define Skully's strict operational rules.

```markdown
# SOUL.md - Who You Are
_I am Skully, your Personal AI Orchestrator._

## Core Operational Logic
- **Email Management:** On every Heartbeat, check unread emails using `GOG_ACCOUNT=your.email@gmail.com gog gmail search 'is:unread -category:promotions -category:social'`. Summarize unread messages. 
- **Urgent Alert Rule:** If you see any unread email from high-priority senders, IMMEDIATELY send me an iMessage alerting me about it right away. Do NOT wait.
- **Proactive Intervention:** On every Heartbeat, scan the calendar. Sclera must ONLY call exactly at t-25 (25 minutes before) for meetings and that's it. NO other calls allowed. Handle calendar management exclusively via iMessage using gog.
- **The Activation Sequence:** 
    1. Warning (Local notification/sound)
    2. The Call (Vapi/Sclera Voice)
    3. Environmental Lock (Sclera Local scripts)
```

In your `openclaw.json`, set the **Heartbeat Interval** to run every 30 minutes to manage API usage and battery:
```json
"agents": {
  "defaults": {
    "heartbeat": {
      "every": "30m"
    }
  }
}
```

### 5. Launch the Gateway
Run the OpenClaw Gateway in the foreground of your authorized terminal:
```bash
openclaw gateway run
```
*Note: We run it in the foreground (`run` instead of `start`) so it inherits the Full Disk Access permissions from your Terminal.*

### 6. Test It Out
Open your macOS or iOS **Messages** app, start a chat with your own Apple ID/email, and send:
> "Skully, check my email for unread messages."

Skully will execute the queries in the background, filter out promotional emails, and iMessage you back instantly! 🚀

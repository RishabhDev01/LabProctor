# LabProctor

**A lightweight remote monitoring and control system for computer labs.**

LabProctor lets a lab administrator watch every machine in the lab from a single screen and act on them instantly — see which PCs are powered on, spot who has a browser or a USB drive plugged in during an exam, shut a machine down, peek at what's running on it, or close all its browsers with one click.

It was built for real exam halls and software labs where an invigilator needs to keep dozens of machines honest without physically walking to each desk.

---

## What it looks like

The whole lab lives on one dashboard. Four labs (**Software Lab 1–4**), twenty PCs each, laid out exactly the way the seats are arranged in the room.

![LabProctor dashboard](Testing/Interface.jpg)

Each PC is a button. Its colour tells you its state at a glance, and clicking it fans out the controls you need for that specific machine.

---

## How it works

LabProctor has two halves that talk to each other over a plain TCP socket:

```
┌──────────────────────────┐          TCP :9999          ┌───────────────────────┐
│   Admin machine (Server) │  ◄─────────────────────────►│   Lab PC (Client)      │
│                          │                             │                        │
│  ServerNew.py  ── sends  │ ── "shutdown /s" ─────────► │  client.py             │
│  commands to each PC     │ ── "get running tasks" ───► │  runs the command,     │
│                          │ ◄── output / heartbeat ──── │  sends the result back │
│  FinalGUI.py  ── the     │                             │                        │
│  dashboard you click on  │                             │                        │
└──────────────────────────┘                             └───────────────────────┘
```

- **The server** ([`ServerNew.py`](Lab_management_code/ServerNew.py)) runs on the admin's computer. It accepts connections from every lab PC, keeps a live list of who's online, and continuously polls each machine for what it's running and whether a USB device is attached.
- **The client** ([`client.py`](Lab_management_code/client.py)) runs quietly on each lab PC. It connects back to the server and executes whatever command the server sends — checking for browsers, listing tasks, shutting down, and so on.
- **The dashboard** ([`FinalGUI.py`](Lab_management_code/FinalGUI.py)) is a Tkinter GUI. It doesn't talk to the sockets directly — instead the server and GUI communicate through a set of small shared text files (`OnPCs.txt`, `ShutdownPC.txt`, `BrowserOnPCs.txt`, etc.), which keeps the two processes cleanly decoupled.
- **[`FinalMain.py`](Lab_management_code/FinalMain.py)** ties it together: it wipes the shared files clean and launches the server and the GUI as two separate processes.
- **[`ip.py`](Lab_management_code/ip.py)** is the address book — a simple `PC name → IP address` map so the dashboard can show friendly names like `SL2_PC16` instead of raw IPs.

---

## The buttons, explained

### PC buttons and their colours

Every PC on the grid is a button, and its background colour is a live status light:

| Appearance | Meaning |
|---|---|
| **Grey** (default) | PC is **offline** / not connected. |
| **Green** | PC is **online** and reporting in. |

Clicking a **green (online)** PC reveals its per-machine action buttons right next to it. Clicking it again hides them.

### The pop-out action buttons

When you click an online PC, up to four small controls appear beside it (you can see these around **PC16** in the screenshot):

| Button | Icon | What it does |
|---|---|---|
| **Shut Down** | 📴 | Sends a shutdown command to that one PC. Asks for confirmation first, then queues the shutdown. |
| **Tasks** | 📝 | Asks the PC what application windows are currently open and shows them in a pop-up — handy for catching unauthorised apps during an exam. |
| **Browser** | `B` | A small status/action tag. It turns **red** when a browser (Chrome, Edge, or Firefox) is detected open on that PC. Clicking it **closes every browser** on that machine (after confirmation). |
| **USB** | `U` | A status indicator that turns **red** when a USB storage device (pen drive, external disk, phone) is plugged into that PC. It's a warning flag, not a clickable action. |

> The **B** and **U** tags only show up on machines that are online, and they update automatically as the server keeps polling — so a drive plugged in mid-exam will light up on its own.

### Lab-wide and window controls

| Button | Where | What it does |
|---|---|---|
| **Shutdown All PCs** | Bottom of each lab column | Shuts down **every online PC in that lab** at once, after a confirmation prompt. One click to clear a room. |
| **X** | Top-right corner | Closes the LabProctor dashboard. |

You can also press **Esc** to exit the dashboard.

---

## Getting started

### Requirements
- Python 3.x on both the admin machine and every lab PC.
- All machines on the same network, able to reach the admin machine on **port 9999**.
- The dashboard and client use only the Python standard library (`socket`, `tkinter`, `subprocess`, `threading`, `multiprocessing`), so there's nothing to `pip install`.
- The lab clients run Windows-specific commands (`shutdown`, PowerShell, `taskkill`), so the **lab PCs must be Windows**.

### 1. On the admin machine (server + dashboard)
```bash
cd Lab_management_code
python FinalMain.py
```
This cleans the shared state files and launches both the server and the dashboard together.

### 2. On each lab PC (client)
First, open [`client.py`](Lab_management_code/client.py) and set `host` to the **admin (server) machine's IP address**. This is the same value on every lab PC, since they all connect to the one server:
```python
host = "192.168.1.14"   # ← the admin/server machine's static IP
```
Then copy this same `client.py` to every lab PC.

**For testing**, you can run it by hand:
```bash
python client.py
```

**For the real lab (recommended), auto-start it on boot** so the client is always running and no one has to launch it manually. The easiest way is the Windows **Startup folder**:

1. Press **Win + R**, type `shell:startup`, and press Enter. This opens the folder where anything placed will run automatically at login.
2. Inside it, **right-click → New → Shortcut**.
3. For the location, enter (using `pythonw` so it runs invisibly, with no console window):
   ```
   pythonw "C:\path\to\client.py"
   ```
   > If `pythonw` isn't recognized, use its full path, e.g.
   > `C:\Users\<user>\AppData\Local\Programs\Python\Python3xx\pythonw.exe "C:\path\to\client.py"`
4. Click **Next**, name it `LabProctorClient`, and click **Finish**.

Now the client launches automatically every time the PC logs in. Thanks to its built-in reconnect loop, it will patiently wait for the server and connect on its own whenever the server is available — even if the PC boots while the server is off.

### 3. Keep the address book in sync
Update [`ip.py`](Lab_management_code/ip.py) so each PC name maps to the correct IP. This is how the dashboard knows which green button belongs to which physical machine.

---

## Project layout

```
LabProctor/
├── Lab_management_code/
│   ├── FinalMain.py     # Entry point — launches server + GUI
│   ├── ServerNew.py     # TCP server: connections, polling, commands
│   ├── FinalGUI.py      # Tkinter dashboard (the screen above)
│   ├── client.py        # Runs on each lab PC
│   ├── ip.py            # PC name → IP address map
│   ├── ErrorLogs.txt    # Runtime error log
│   └── *.txt            # Shared state between server and GUI
├── Testing/
│   └── Interface.jpg    # Dashboard screenshot
└── README.md
```

The various `.txt` files (`OnPCs.txt`, `ShutdownPC.txt`, `TaskPC.txt`, `BrowserOnPCs.txt`, `USBConnectedPCs.txt`, `CloseBrowserPCNames.txt`, …) are the message-passing layer between the server and the dashboard. They're created and cleared automatically on startup — you shouldn't need to touch them by hand.

---

## Reliability & resilience

The client is built to stay hands-off once deployed:

- **Auto-reconnect at any time.** If the server goes down — a planned shutdown, a network blip, or an unexpected drop mid-session — the client doesn't crash or hang. It quietly retries every few seconds and reconnects on its own the moment the server is back, so the PC turns green again without anyone touching it. This holds whether the server is off for 5 minutes or 2 days.
- **Survives starting while the server is down.** If a lab PC boots (or the client auto-starts) while the server is offline, the client simply waits and keeps retrying until the server appears — no crash, negligible CPU while it waits.
- **Captures both output and errors.** Command results *and* error messages (stdout + stderr) are sent back to the server, so a failed command is visible rather than silently blank.

## Notes & things to know

- **Server needs a fixed IP.** The client connects to a hardcoded server address (`192.168.1.14`). The server machine must keep that static IP (or a DHCP reservation) so clients can always find it — especially after the server has been powered off.
- **The client executes whatever the server sends.** That's the whole design, but it means this tool is meant for a **trusted, closed lab network** — not the open internet. There's no authentication or encryption on the socket.
- **The lab clients are Windows-only**, since they run Windows commands (`shutdown`, PowerShell, `taskkill`).

---

## Why "LabProctor"?

Because that's the job it does — it proctors a lab. It gives one person a calm, single-pane view of a room full of machines and the handful of actions they actually need during an exam: *is this on, what's it running, is there a browser or a drive it shouldn't have, and can I shut it down.* Nothing more, nothing heavier.

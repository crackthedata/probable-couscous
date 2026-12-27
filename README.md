# Self-Hosted Email Tracker

This project is a lightweight email tracking system for logging opens and clicks of emails sent from Gmail (including mobile). It uses a Google Apps Script to process drafted emails and a Python FastAPI backend deployed via Docker to a Raspberry Pi (or any server).

## Components
- Python FastAPI Server (Dockerized, Multi-arch for Raspberry Pi).
- SQLite Database for logging tracking data locally.
- Google Apps Script snippet for injecting tracking links/pixels into drafts.

## Setup Instructions

### 1. Server Setup (Raspberry Pi/Linux)

1. Make sure Docker and Docker Compose are installed on your device.
   - For Ubuntu/Debian, you can install them by running:
     ```bash
     # Add Docker's official GPG key:
     sudo apt-get update
     sudo apt-get install -y ca-certificates curl
     sudo install -m 0755 -d /etc/apt/keyrings
     sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
     sudo chmod a+r /etc/apt/keyrings/docker.asc

     # Add the repository to Apt sources:
     echo \
       "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
       $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
       sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
     sudo apt-get update

     # Install Docker Engine
     sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
     sudo usermod -aG docker $USER
     ```
     *(Log out and log back in, or run `newgrp docker` so your group membership is re-evaluated)*
2. Clone this repository to your Raspberry Pi.
3. Open a terminal in the repository folder and run the following to create the database file and start the server:
   ```bash
   touch tracking.db
   docker compose up -d --build
   ```
4. The service will be running on port `8081` (you can change this in `docker-compose.yml` if it conflicts with another service).
5. Check if it's working by visiting `http://<your-pi-ip>:8081/dashboard`.
6. To make the service accessible from the outside (which is required for tracking to work), we recommend using **Cloudflare Tunnels**.
   - Install `cloudflared` on your Raspberry Pi and configure a Tunnel.
   - **Permanent Tunnel with Custom Domain**: 
     Log into the Cloudflare Zero Trust Dashboard, go to Networks -> Tunnels, create a new tunnel, and follow the installation command provided to point it to `http://localhost:8081`.
   - **Securing Your Tunnel**: In the Cloudflare Zero Trust Dashboard (Access -> Applications), secure your tunnel's domain by requiring authentication (e.g., email OTP). **Crucially**, you must create "Bypass" rules for the `/open*` and `/click*` paths. This ensures your dashboard remains private while the tracking pixels and links remain publicly accessible.
   - Make a note of your public URL to use in the Google Apps Script setup.

### 2. Google Apps Script Setup

1. In your Gmail account, create a new label named `TrackMe`.
2. Go to [script.google.com](https://script.google.com) and create a new project.
3. Copy the contents of the `google_apps_script.js` file into the editor.
4. Update the `TRACKING_SERVER_URL` variable at the top of the file to your public URL from the server setup phase.
5. Save the project setup.
6. Set up a Time-driven Trigger:
   - Click the **Triggers** icon (the clock 🕒 on the left).
   - Click **Add Trigger**.
   - Choose `processTrackedDrafts` as the function to run.
   - Set the event source to **Time-driven**.
   - Set the type to **Minutes timer** (e.g., every 1 or 5 minutes).
   - Save the trigger. (Google might ask you to authorize the script; follow the prompts to grant permission).

## Usage

1. In Gmail (desktop or your mobile app), compose a new email or a reply.
2. Save it as a Draft.
3. Apply the `TrackMe` label:
   - **For new emails**: Click the 3 dots at the bottom of the compose window -> Label -> Check `TrackMe`.
   - **For replies**: You cannot label the draft directly. Instead, apply the `TrackMe` label to the entire email conversation (thread) using the "Labels" icon at the top of the screen.
4. Let the Google Apps Script run (based on your timer). The script will append a tracking pixel, wrap any links for tracking, send the email automatically, and delete the draft.
5. You can view your tracking stats by visiting `http://<your-public-url>/dashboard`.

### Mail Merge (Multiple Recipients)
If you address a draft to multiple people in the "To" field (e.g., `alice@example.com, bob@example.com`), the script automatically converts it into a mail merge:
- It sends individual, separately tracked emails to each person.
- CC and BCC fields are completely removed for multi-recipient drafts to prevent spamming those addresses with multiple duplicate emails.
- Your dashboard will show separate opens and clicks for each individual recipient.

## Database

The tracking events are logged into a local `tracking.db` SQLite file (configurable via `DB_PATH`, defaulting to `tracking.db`).

### Headless Windows + WSL2 Docker Deployment & Google Drive Backups
To run 24/7 inside Ubuntu WSL2 with native Docker Engine (using a Linux ext4 directory mount so SQLite WAL/SHM sidecars persist cleanly):

```bash
mkdir -p ~/probable-couscous/data ~/probable-couscous/exports
docker build -t probable-couscous /mnt/c/path/to/probable-couscous

docker run -d \
  --restart unless-stopped \
  --name probable-couscous \
  -p 8081:8080 \
  -e DB_PATH=/app/data/tracking.db \
  -e BACKUP_PATH=/app/exports/tracking_backup.db \
  -v "$HOME/probable-couscous/data:/app/data" \
  -v "$HOME/probable-couscous/exports:/app/exports" \
  probable-couscous
```

**Daily Google Drive backup (`rclone` + `systemd` timer):**
`POST http://127.0.0.1:8081/api/backup-db` uses SQLite's online backup API to write an atomic, self-contained snapshot to `exports/tracking_backup.db` (safe while WAL mode is active).

```bash
sudo tee /etc/systemd/system/probable-couscous-backup.service > /dev/null <<'EOF'
[Unit]
Description=Backup Probable Couscous SQLite snapshot to Google Drive
After=network-online.target docker.service

[Service]
Type=oneshot
User=<your-wsl-user>
ExecStartPre=-/usr/bin/curl -sf -X POST http://127.0.0.1:8081/api/backup-db
ExecStart=/usr/bin/rclone copy /home/<your-wsl-user>/probable-couscous/exports/tracking_backup.db gdrive:/EmailTracker/ --log-level INFO
EOF

sudo tee /etc/systemd/system/probable-couscous-backup.timer > /dev/null <<'EOF'
[Unit]
Description=Daily Probable Couscous Google Drive Backup

[Timer]
OnCalendar=*-*-* 03:05:00 UTC
Persistent=true

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now probable-couscous-backup.timer
```

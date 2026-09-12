# Remote Desktop: Mac → Raspberry Pi (Ubuntu)

A guide for connecting to a headless Raspberry Pi 5 running Ubuntu from a Mac, using RDP.

**Setup used in this guide:**
- **Host:** Raspberry Pi 5, Ubuntu 26.04.1 LTS
- **Client:** MacBook Pro (M3, 14"), macOS 26.5.2
- **Protocol:** RDP, via Ubuntu's built-in GNOME Remote Desktop and Windows App on the Mac

---

## 1. Host Setup (Pi / Ubuntu)

1. **Enable Remote Desktop**
   Settings → System → Remote Desktop → toggle **Remote Login** on.

2. **Set RDP credentials**
   Use a username/password specific to the RDP connection — these are separate from your normal login and should be different.

3. **Turn off Auto Login**
   Settings → Users → **Automatic Login: Off**.
   Auto-login creates a local user session at boot. RDP creates its *own* session for the same user, and the two conflict — this causes the connection issues in the Troubleshooting section below. Leaving auto-login off keeps the Pi sitting at the system greeter, which is what RDP expects.

4. **(Optional) Force a virtual display for headless use**
   If you're running with no monitor ever attached, you may need to force a virtual display resolution so the system has something to render. Not fully confirmed as necessary with auto-login off, but if you hit issues:
   ```
   sudo nano /boot/firmware/current/cmdline.txt
   ```
   Add to the end of the (single) line:
   ```
   video=HDMI-A-1:1920x1080@60D
   ```
   Reboot afterward.

---

## 2. Client Setup (Mac / Windows App)

1. **Add the connection**
   Open Windows App → **+** → **Add PC** → enter the Pi's IP address and your RDP credentials.

2. **Fix the redirection bug**
   Ubuntu's GNOME Remote Desktop sends redirection parameters that the current Windows App mishandles — this causes a second login prompt pre-filled with garbled characters that rejects any credentials. Fix it by editing the connection file:

   1. Right-click your saved Pi connection in Windows App → **Export...** → save the `.rdp` file.
   2. Open it with TextEdit.
   3. Find (or add) the line:
      ```
      use redirection server name:i:0
      ```
      Change the `0` to a `1`:
      ```
      use redirection server name:i:1
      ```
   4. Save, then double-click the file to connect, or drag it back into Windows App to replace the old entry.

---

## 3. Troubleshooting

### Gray / black screen on connect
Caused by a local and remote session both existing for the same user — GNOME Remote Desktop doesn't support this. Fix with one of:

- **Monitor attached:** log all the way out locally (not just lock the screen), then connect from the Mac.
- **Headless:** SSH in and run:
  ```
  sudo loginctl terminate-user <your-username>
  ```
  then reconnect.
- **Permanent fix:** make sure Auto Login is off (see Host Setup step 3) so this doesn't happen after every reboot.

### Can't connect after a reboot (keyring locked)
If the login keyring is locked (no physical user has logged in since boot), Ubuntu may refuse the RDP connection or scramble the token. To prevent this on a headless setup:

1. Open **Passwords and Keys** (Seahorse) on the Pi.
2. Right-click the **Login** keyring → Change Password.
3. Set it to blank/empty.

### Useful diagnostic commands

| Command | What it checks |
|---|---|
| `grdctl status` | Whether GNOME Remote Desktop / RDP is enabled and what credentials are configured. |
| `ss -tulpn \| grep 3389` | Whether anything is actually listening on the RDP port. |
| `loginctl list-sessions` | Whether an active graphical session exists for your user. |
| `nc -vz <pi-ip> 3389` (run on the Mac) | Whether the Pi is reachable on the RDP port at all — isolates network issues from RDP/session issues. |
| `sudo ufw status` | Whether the firewall is blocking the RDP port. |
| `sudo journalctl -u gnome-remote-desktop.service -f` | Live server-side log — run this, then attempt a connection from the Mac, to see the real error as it happens. |
| `sudo loginctl terminate-user <username>` | Force-clears a stuck/conflicting local session. |
| `cat /proc/cmdline` | Confirms which kernel boot parameters are actually active (useful after editing `cmdline.txt`). |
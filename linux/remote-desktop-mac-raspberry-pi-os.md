# Remote Desktop: Mac → Raspberry Pi (Raspberry Pi OS)

A guide for connecting to a Raspberry Pi 5 running Raspberry Pi OS from a Mac, using RDP.

**Setup used in this guide:**
- **Host:** Raspberry Pi 5, Raspberry Pi OS
- **Client:** MacBook Pro (M3, 14"), macOS 26.5.2
- **Protocol:** RDP, via `xrdp` on the Pi and Windows App on the Mac

---

## 1. Host Setup (Pi / Raspberry Pi OS)

1. **Install xrdp**
   In a terminal on the Pi (or over SSH):
   ```
   sudo apt update
   sudo apt install xrdp
   sudo adduser xrdp ssl-cert
   sudo systemctl enable xrdp
   sudo systemctl restart xrdp
   ```

2. **Turn off desktop auto-login (the catch)**
   `xrdp` starts its *own* desktop session instead of mirroring the Pi's screen. The same user generally can't have a local desktop session and an `xrdp` session at the same time. With auto-login on, a local session is created at every boot, which can cause a black screen or an immediate disconnect.
   ```
   sudo raspi-config
   ```
   Go to **System Options → Auto Login** and turn desktop auto-login **off**.

3. **Reboot**
   ```
   sudo reboot
   ```

4. **Find the Pi's IP address**
   ```
   hostname -I
   ```

---

## 2. Client Setup (Mac / Windows App)

1. **Add the connection**
   Open Windows App → **+** → **Add PC** → enter the Pi's IP address or `<hostname>.local`.

2. **Log in**
   Connect using your normal Pi username and password.

3. **Accept the certificate warning**
   Check that the address is your Pi's, then continue.

---

## 3. Troubleshooting

### Black screen or immediate disconnect
Usually caused by the same user already being logged in locally.

- **Monitor attached:** log all the way out on the Pi (locking the screen isn't enough), then connect again.
- **Headless:** SSH in and run the command below. It ends **all** of that user's sessions, including your SSH session, and unsaved work is lost.
  ```
  sudo loginctl terminate-user <your-username>
  ```
- **Permanent fix:** make sure desktop auto-login is off (Host Setup step 2).
- **Alternative:** create a separate user just for remote access:
  ```
  sudo adduser remote
  ```

### Useful diagnostic commands

| Command | What it checks |
|---|---|
| `systemctl status xrdp` | Whether the RDP server is running. |
| `sudo ss -tulpn \| grep 3389` | Whether anything is listening on the RDP port. |
| `nc -vz <pi-ip> 3389` (run on the Mac) | Whether the Mac can reach the RDP port. |
| `loginctl list-sessions` | Which sessions currently exist. |
| `sudo journalctl -u xrdp -u xrdp-sesman -f` | Live service messages while you try to connect. |
| `sudo tail -f /var/log/xrdp.log /var/log/xrdp-sesman.log` | Detailed connection and login errors. |
| `sudo ufw status` | Whether a firewall is blocking the port (only if `ufw` is installed). |

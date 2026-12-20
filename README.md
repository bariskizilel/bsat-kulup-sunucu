# bsat-kulup-sunucu

- **Name:** Barış Kızılel
- **Port:** 8017
- **Server:** Ubuntu 24.04 virtual machine (`bsat`) created with Multipass on a Mac

## Steps

### 1. Getting to know the machine

- Commands: `free -h`, `df -h /`, `nproc`, `ip -br a`
- Memory: 1.9 GiB
- Disk: 8.7 GB, 23% used
- CPU cores: 1
- IP address: `192.168.252.2` on `eth0`

### 2. Club folder

- Created the `kulup` group and added my user to it.
- Created `/srv/kulup`. Owner: `ubuntu`, group: `kulup`.
- Permissions: `775` (`drwxrwxr-x`).
  - Owner and group can read, write and enter the folder.
  - Others can only read and enter it.

### 3. Nginx

- Installed Nginx with `apt`.
- Changed three lines in `/etc/nginx/sites-available/default`:
  - `listen 8017 default_server;`
  - `listen [::]:8017 default_server;`
  - `root /srv/kulup;`
- `nginx -t` first failed with `unexpected ";"`. I had left a double semicolon on the `root` line.
- After the fix the test passed. I restarted and enabled the service.

### 4. Announcement script and cron

- `duyuru.sh` reads `duyurular.txt` and builds `/srv/kulup/index.html`.
- The page shows the update time and the number of announcements.
- Completed lines:
  - `SAYI=$(cat "$KAYNAK" | wc -l)`
  - `ZAMAN=$(date)`
- Made the script executable with `chmod +x duyuru.sh`.
- Cron job, runs every 5 minutes:
  ```
  */5 * * * * /home/ubuntu/kulup-sunucu/duyuru.sh
  ```
- Test: I added a fourth line. At 21:05:01 the page updated by itself and showed 4 announcements.

### 5. Network check

- `ss -tln`: Nginx listens on port 8017 on IPv4 (`0.0.0.0`) and IPv6 (`[::]`).
- `curl -I http://localhost:8017`: returned `HTTP/1.1 200 OK` from nginx.
- Opened the page from the Mac at `http://192.168.252.2:8017`.

### 6. Logs

- `journalctl -u nginx`: the service stopped and started at 17:04:08, when I restarted it.
- `access.log`, line from my Mac's browser:
  - Who: `192.168.252.1`
  - When: 20 Dec 2026, 21:15:15
  - Page: `GET /`
  - Status: `200`
- The browser also asked for `favicon.ico` and got `404`, because that file does not exist.

### 7. Backup

- Created `~/yedek`.
- Archived `/srv/kulup` with `tar -czf` into `kulup-2026-12-20.tar.gz`.
- The date in the name comes from `$(date +%F)`.
- Archive size: 445 bytes.
- Contents (listed with `tar -tzf`): `srv/kulup/` and `srv/kulup/index.html`.
- tar removes the leading `/` from the paths.

## AI usage

I used Claude in this assignment, to find the commands in the lecture notes and to understand what each command does.

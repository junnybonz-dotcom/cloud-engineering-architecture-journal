# 📅 December 2026 — Containers: Docker Basics, Dockerfiles, Volumes & Networking

## 🚀 Weekly Breakdown & Key Highlights

### Week 1 (Dec 7–13): Docker Basics & Container Lifecycle
- **Core Concepts:** Images (blueprints) vs. Containers (running instances), port mapping (`-p 8080:80`), and inspecting active processes (`ss -tulpn`).
- **Docker CLI:** Ran `nginx` and `python:3.12-slim` containers using `docker run -d`, `docker ps -a`, `docker logs`, `docker exec -it`, `docker stop`, and `docker rm`.
- **Milestone:** Created `docker/notes.md` explaining image vs. container architecture and port publishing in plain language.

### Week 2 (Dec 14–20): Custom Dockerfiles & Layer Caching
- **Image Building:** Authored Dockerfiles using `FROM`, `WORKDIR`, `COPY`, `RUN pip install`, `USER`, and `CMD`, plus `.dockerignore` to exclude local clutter.
- **Debugging & Logs:** Deliberately broke a build path to read Docker build errors and inspected daemon logs via `journalctl -u docker -n 50`.
- **Milestone:** Containerized both `log-scanner` and `weather-logger` with bind-mounted log directories (`-v`).

### Week 3 (Dec 21–27): Persistent Volumes & Environment Config
- **Storage Persistence:** Created named volumes (`docker volume create`) and mounted them (`-v name:/path`) so SQLite data survives container deletion (`docker rm -f`).
- **Configuration Hygiene:** Kept runtime secrets and environment variables out of image layers using `--env-file .env`.
- **Milestone:** Verified Weather Logger retains historical readings across container rebuilds and monitored disk usage (`df -h`, `docker system df`).

### Week 4 (Dec 28–Jan 3): Container Networking & Isolation
- **Private Networks:** Built custom bridge networks (`docker network create`) and attached containers (`--network`) for internal DNS resolution by container name.
- **Security Boundaries:** Distinguished between publishing a container port (`-p`) and exposing it externally through cloud Security Group rules.
- **Milestone:** Connected two containers over a private network without exposing public host ports and updated `docker/notes.md`.

---

## 💡 In My Own Words

- **Images vs. Containers:** An image is the frozen recipe card; a container is the live meal cooking on the stove—you can spin up ten identical containers from one blueprint.
- **Volumes Outlive Containers:** Containers are temporary rental rooms that get wiped on checkout; named volumes act like external storage units that keep your SQLite database safe when a container gets replaced.
- **Private Networks Beat Public Ports:** Putting containers on the same Docker network lets them talk directly by name without cutting unnecessary doors into the host server's outer wall.
- **Layer Caching Saves Time:** Putting `COPY requirements.txt` and `RUN pip install` before copying app code lets Docker skip reinstalling dependencies every time I tweak a Python script.

---

## 🛠️ How I Solved Problems (My Debugging Process)

- **Lost SQLite Data on Container Restart:** Deleting and recreating the Weather Logger container wiped my database. Solved by creating a named volume (`docker volume create`) and mounting the database directory so storage lives outside the container lifecycle.
- **Broken `COPY` Paths During Builds:** Purposefully triggered build failures to learn how Docker reads context; fixed path errors by verifying relative paths from the build root and adding `.dockerignore`.
- **Published Port Still Unreachable:** Mapped `-p 8080:80` on the container, but external requests timed out. Traced it back to the AWS Security Group blocking port 8080—confirming that Docker port publishing only opens the host door, not the cloud firewall.

# Everday Documentation and my learning progress

## December 1(Preparing)

On this day I was preparing and waiting for my exam schedule tho I still hadn't done any self study here

## December 2(Still Preparing)

Still the same I expect an exam schedule on my first day on 2nd semester Freshman Year but no updates

## December 3 (Network Foundations Review)

1. DNS - its an domain name system that lets an IP address translate it into an human-readable name so users dont have to memorize numbers and periods anymore using an AWS key services Route 53.
2. TCP vs UDP - Transmission Control Protocol is an reliable connection its used for delivery if the packet is lost it would try again, the speed is slower because it used for API or websites(HTTP/HTTPS)
User Datagram Protocol is an fast connection for delivery if the packet is lost it would be gone forever, the speed is faster because its used in Live-Stream and Video Calls.
3. IP Address and Ports - IP Address is an unique Adress of the computer and ports is the traffic finder like for HTTP is 443 or SSH 22 
4. Routing and default gateways - Routing is to go to other local network and the default gateways is how to find that location if not specifically giving he route direction of that location.
5. HTTP and HTTPS - HTTP is combine the TCP it is used for website for delivery but its risky because that delivery came in plain text and HTTPS is combine the TLS that plain text is encrypted so no hackers can read it.

(THIS IS MY OWN WORDS NO AI)

## December 4 (Linux Independence Review)

1. Mission 1 - Linux permission:
  - "r"(4) is for Read only the user ONLY VIEW
  - "w"(2) is for Write users can modify files
  - "x"(1) is for execute users can run the program
 
 chmod and chown are different thing chown is for the owner changer and the chmod if for the premission iamgine I the permission is set to 700 it means only the owner can do anything and not the groups and the others

 * THIS STUDY IS TO LET ME TO PROTECT AN CONFIGURATION FILE, SENSITIVE KEYS, OR APPILICATION SCRIPTS ON A FILE.

2. Mission 2 - Linux Process:
 - ps aux - This lets me see which process are running or not running
 - top - Lets me monitor system activity 
 - jobs - Lets me check my background jobs (This is)

 * IMAGINE MY CAPSTONES HAS STOP WORKING I CAN JUST INVESTIGATE WHETHER THE CPU HAS CONSUME TOO MUCH, SEE THE RUNNING ACTIVITIES OR JUST STOPPED.

3. Mission 3 - Bash scripting
 - I want an bash script that gives me the disk usage and the memory without manually writing commands everytime

 #!/usr/bin/env bash - Lets me runs the script using bash
 
 set -euo pipefail - Strictly handles error

 echo "=====SYSTEM REPORT====="

 echo ""
 echo "Total disk usage:"
 df -h /

 echo ""
 echo "Total memory usage:"
 free -h

 echo "=====TASK COMPLETED====="

 1. Save it ctrl + O, Enter, ctrl + X
 2. MAKE IT EXECUTABLE = chmod +x hello.sh
 3. run it = ./hello.sh

 * THIS STUDY IS TOO LET THE BASIC TASK GETS COMPLETED AUTOMATICALLY WITHOUT MANUALLY DOING IT  

4. Mission 4 - Secure Shell and Sytem Services
 - SSH is used to connect an remote terminal 
 FROM CLIENT(COMPUTER) TO AN REMOTE SERVER WITH THE TUNNEL CONTAINING DATA IS ENCRYPTED

 - Typical Connection Format = ssh username@server.address
 - PRIVATE CONNECTION FORMAT = ssh -i keysomething.pm username@server.address

 1. What is a system servies? = Some programs like cron,ssh,docker or network troubleshooting needs to run without manually launching them Ubuntu commonly uses systemd to manage system

 - Check Docker servies: systemctl status dockler --no-pager
 - List running units: systemctl list-units --type=service --state=running 

 * When an Docker service failed in EC2 instance knowing how to diagonse with journalctl and systemctl might solve the issue


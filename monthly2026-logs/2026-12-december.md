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

# Week 0: Freshman 2nd Year Preparation.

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

## December 5 (Monitoring Fundementals Review)

1. Mission 1 - Understanding Logs

 * Imagine when Im the manager of an resturant and something is wrong with the order. I will investigate the digital order history and find the issue, logs are like records.

 - FOR EXAMPLE MY CAPSTONE IN EC2 HAS A RECORD OF:
 - - INFO API requests successfuly
 - - WARNING API requests is slow and a bum
 - - ERROR API requests timeout

 **LOGS** are basically record like an history book

 - HOW DO I INVESTIGATE IN EC2?
 - -  if necessary use **cat app.log(app.log is like the information)** to display all report
 - -  display the last or first entries used both **tail -n 5 app.log or head -n 5 app.log** 
 - -  display only the MATCHES TEXT used **grep -i "ERROR" app.log** or you can use both WARNING AND ERROR **grep -Ei "WARNING|ERROR" app.log** and you can count how many errors! **grep -ic "ERROR" app.log**

 * THIS IS ABSOLUTELY RELEVANT FOR CLOUD ENGINEERS BECAUSE WHEN SOMETHING GOES WRONG ENGINEERS GO TO THE LOGS TO FIND THE ISSUE.

2. Mission 2 - Understanding Metrics

 * Previously on the resturant theres something wrong with the order I check the activities records and then found an ERROR on the logs and now I check the metrics meaning the machines or virtual performance, the numerical measurements shows that the machine CPU has been processing power too much, RAM used too much memory, Disk used too much storage, Network Traffic the amount of data transfer from phone from a person from home to the machine order and Uptime how long does order to finally get sent to the machine.

 - Some important system metrics:
 - - Metric	| What it measures
 - - CPU usage |	How much processing power is being used
 - - Memory usage |	How much RAM is occupied
 - - Disk usage |	How much storage is occupied
 - - Network traffic |	How much data is being transmitted 
 - - Uptime |	How long a system has been running

 - Practice on my Ubuntu machine:
 - - Check the memory: **free -h**
 - - Check the disk: **df -h**
 - - Check the process: **ps aux**
 - - Check the uptime: **uptime**
 - - Check the listing ports: **ss -tulpn**
 - - Check the monitoring activities: **top**
 - - Check the processes using the most CPU: **ps -eo pid,comm,%cpu,%mem --sort=%cpu | head -6**

 * THIS IS ABSOLUTELY IMPORTANT FOR CLOUD ENMGINEERS BECAUSE THEY BE ABLE TO SEE THE NUMERIC MEASUREMNTS OF THESE COMPONENTS?????

3. Mission 3 - Understanding Alerts

 * NOW THIS ISNT RELATED TO THE 2 MISSION BUT IMAGINE THERES AN FIRE ALERT IN THE KITCHEN YOU GO THE KITCHEN AND THERE IS AN EXPECTED FIRE WHAT ALERT DOES IS TO NOTIFY YOU IF SOMETHING IS PREDEFINED IS GONNA HAPPEND.

 - Now Lets create an simple alert bash script connecting on app.log this meant the new alert bash script will summarize in the app.log data if there is any error here is the code:

 **#!/usr/bin/env bash** (THIS MAKES THE BASH SCRIPT EXECUTABLE)

 **set -euo pipefail** (THIS HANDLES STRICT ERROR HANDLING)

 **LOG_FILE="${1:-app.log}"** (THIS IS AN CONSTANT THAT CONNECTS TO THE app.log)

 **if [[ ! -f "$LOG_FILE" ]]; then** (WHAT THIS DOES IT CHECKS WHETHER THE app.log FILE EXISTS OR NOT)
  **echo "ERROR: Log file not found"**
  **exit 2**
 **fi**  

 **ERROR_COUNT=$(grep -ic "ERROR" "$LOG_FILE" || true)** (THIS TO COUNT HOW MUCH ERRORS IN THE app.log)

 **if (( ERROR_COUNT > 0)); then** (SAME AS THE if/else FUNCTION)
  **echo "ALERT: Found $ERROR_COUNT error entries!"**
  **exit 1**
 **fi**

 **echo "OK: no errors found** (IF THERE IS NO ERRORS AT ALL THE ERROR HANDLING WILL BE IGNORED)

 * THIS IS JUST AN DEMONSTRATION REAL MONITORING IS HANDLED CAREFULLY

4. Mission 4 — Troubleshooting Application Failures

 This is one of the most important skills for a Cloud/DevOps engineer.

 Imagine this scenario:
 Weather Logger
 Problem detected

 No new weather readings
 Your application was supposed to retrieve weather information, but the database hasn't received a new record.
 How do we investigate?

 Follow this order:
 1. Check application logs
   **tail -n 20 app.log**
   
   Look for errors, timeouts and warnings.
 2. Check whether the process is running
   **ps aux**
   
   Look for your application process.
 3. Check listening ports
   **ss -tuln**
   
   Check whether the expected service is listening.
 4. Check system resources
   **free -h**
   **df -h**
   
   Investigate memory and storage problems.
 5. Check network connectivity
   **getent hosts api.open-meteo.com**
   
   Check whether DNS can resolve the API hostname.
 6. Verify the application recovered
   
   Look for a successful API request and confirm new records are being stored.
 The important lesson: don't randomly restart everything. Gather evidence, identify the likely cause, make a controlled fix, then verify recovery.
 Real Cloud Engineering connection
 Our upcoming roadmap actually includes a more advanced version of today's exercise.

 The plan is to create a healthcheck.py for Weather Logger that checks the newest SQLite reading and sends a Discord notification when that reading is older than two hours. It will eventually run through cron.

 That's a real application monitoring workflow.

## December 6 (REST DAY)

 Snore MIMIMIMIMIMI

# Week 1: Boxes that run anywhere.
*Analogy: a container is a shipping container for your app: same box, same contents, on any ship. The image is the blueprint; the container is the running box.*

## December 7 (First Containers)

**Mission 1 - First Containers**
 
 1. Understand the containers first:

  - Imagine I want to ship a container overseas but digitally first we use the nginx a web server **Image/Package** It means the **Image** contains the code, environemnt, libraries and dependencies.
  
  - Docker creates an container use a running copy of the Package and docker uses the image to create an isolated enviroment where the application runs.

  - Now nginx the web server is running inside the application.

  - Now Users can access the webpage.
  
  * REMINDER: An image(blueprint) can create multiple containers like a blueprint that can be used to build multiple houses 

 2. Connect To Your Instance
  
  * I open my terminal and ssh into my cloud instances using ssh commands 
  - **hostname** (THIS TELLS THE IP)
  - **docker --version** (IDENTIFY WHAT VERSION)
  - **docker info** (If its say "permission denied" try **sudo docker info** to retry the commands)

 3. Run Your First Container (CORE)
  
  RUN:
   **docker run hello-world**

  What is happening? 
   - Docker checks whether "hello-world" image is available locally 
   - If it isnt; Docker downloads it froma registry
   - Docker creates an container and runs from that image
   - The containers prints success and exits.

  * **WHAT THIS PROVES?**: IT PROVES THAT DOCKER CAN SUCCESSFULLY RUN A CONTAINER FROM MY INSTANCES.

 4. LAUNCH AN ACTUAL WEB SERVER (CORE)

  EXECUTE:
   **docker run -d -p 8080:80 --name web nginx** or **sudo docker run -d -p 8080:80 --name nginx**

   **docker run** | Creates and start a container
   **-d** | This runs in the background
   **-p 8080:80** | Map instance port 8080 to a container port 80 
   **--name web** | Names it "web"
   **nginx** | Use the nginx image

   My Cloud Instance **8080** (local host) forward to Nginx container port **80**

  * WHEN SOMETHING CONNECTS TO PORT 8080 ON THE CLOUD INSTANCE. DOCKER FORWARDS THAT TRAFFIC PORT 80 TO A NGINX CONTAINER.
 
 5. TEST THE WEB SERVER

  RUN:
   **curl localhost:8080**

   if an HTML shows up IT WORKS!!

  Check the running container:
   **docker ps** 

  * ALSO "localhost" means the cloud instance itself  

## December 8 (Inside Of The Container)

**Mission 2 - Look inside a container**

 1. Analogy: My Container is a small apartment.
  
  * Yesterday I create a container named web
  - **docker logs**: It lets you read the acitivity outisde of the apartment
  - **docker exec**  Lets you enter the apartment
  - **ls** Lets you see inside the room
  - **docker inspect** Lets you inspect the techinical blueprint

 2. Check Whether The Container is Running.

  * Connect it to my cloud instance run:
   **docker ps** or **sudo docker ps**
  - Find the container name "web"
  - Check if the status is running.
  - If it isnt running but still exists: **sudo docker start web**

 3. Read the container logs.
   RUN:
   **sudo docker logs web**
   **Logs are an recorded event in the application. It help engineers to identify the problem and check the application. For nginx I might see a HTTP request or a startup mesasges**

   * FOR EXAMPLE I WANT THE HTML STRUCTURE FROM NGINX I USED THE **curl localhost:8080** COMMAND TO CHECK WHETHER THE **sudo docker logs web** RECORDS THAT GET REQUEST FROM NGINX. (it works)
   * THE MOST IMPORTANT THING IS TO KNOW WHAT LOGS ARE USED FOR.

 4. Enter the container.
  
   * Enter in the shell inside the running Nginx container:
    **sudo docker exec -it web sh**
   - I am no longer in the Ubuntu instance I am in the nginx container and I am executing commands in the container.

   * Explore the nginx files:
    **ls /usr/share/nginx/html**
   - This lets me see the Nginx content: **index.html or 50x.html**

   * Now Inspect or Display the HTML file:
    **cat /usr/share/nginx/html/index.html**
   - I would see the HTML default page contents

   * Identify the container's operating system:
    **cat /etc/os-release**
   - This lets me see the Docker environemnt filesystem   
  
   * **IMPORTANT: DOCKER CONTAINER HAS ITS OWN ISOLATED FILESYSTEM AND PROCESS ENVIRONMENT; BUT ITS STILL CONNECTED TO THE LINUX KERNEL**

   * Exit the container:
    **exit**

 5. Inspect the container configuration.   
   RUN: 
    **sudo docker inspect web | head -40**

    * THIS DESPLAYS THE BIGGINING OF THE JSON CONFIGURATION DATA
    I MIGHT SEE THE:
    - ID
    - CREATION DATE
    - STATUS
    - NAME
    - ETC.
     
    - BUT THE INSPECT COMMAND IS QUITE LONG SO MAKE THE COMMAND SPECIFC EXAMPLE:
     **sudo docker inspect --format '{{json .NetworkSettings.Ports}}' web**
    - OUTPUT: 
     **{"80/tcp":[{"HostIp":"0.0.0.0","HostPort":"8080"},{"HostIp":"::","HostPort":"8080"}]}**
    -  THIS SHOWS PORT 80 IS CONNECTED ON NGINX CONTAINER

   Field	Meaning"
   80/tcp |	Port 80 inside the container 
   HostIp |	Host interface Docker publishes on
   HostPort |	Port 8080 on your instance  

 6. Linux sidebar — inspect listening ports.
  RUN:
   **ss -tulpn**

   Here's what the flags mean:
   Flag	 Meaning
   **-t**	TCP sockets
   **-u**	UDP sockets
   **-l**	Listening sockets
   **-p**	Process information
   **-n**	Numeric addresses and ports

   * You're checking which network sockets are listening on your cloud instance.

   * Don't be concerned if Docker's port mapping doesn't appear as a normal listening process on every Docker configuration. The command is still useful for inspecting host networking.

   7. Why this matters in cloud engineering
   * Imagine you're responsible for a production web application running inside a container on an AWS instance.

   * A user reports that the website isn't working.

   An engineer might investigate in this order:
   1. **docker ps** — Is the container running?
   2. **docker logs web** — Are there application errors?
   3. **docker exec** — Can we inspect the running environment?
   4. **docker inspect** — Is the container configured correctly?
   5. **ss -tulpn** — What ports are listening on the host?
   This is the beginning of container troubleshooting.   

## December 9 (Container Life Cycle)

**Mission 3 - Stop, Remove, Repeat**
 
 1. Understand the concept.
   * Think of the docker container as an temporary workplace

   1. **Stop** - is when the application stop running but the container still exists.
   2. **Remove** - Is when the container is deleted.
   3. **Repeat** - The Reusable blueprint remains available.

   - Here is an important distinction:
    - Docker Image: Reusable template - stays on my machine
    - Docker Container: Created from Image can be stopped,removed and started.

 2. Stop your nginx container.
   * First stop it:
    **sudo docker stop web**
   - This stops the running application inside in the container.

   * Now inspect all containers including the stopped ones:
    **sudo docker ps -a**
   - Output:
                                         STATUS                        NAMES
                                        Exited (0)                     web
                                        Exited (0) 2 days ago                
                                        Exited (0) 13 days ago                
   - You should see the "Exited (0):
    **Important: -a in for inspecting the container list all the container including the stopped ones.**

  3. Remove the nginx container.
   * Remove it:
    **sudo docker rm web**

   * Inspect again use the same command:
    **sudo docker ps -a**
   - Output:
            STATUS                   PORTS     NAMES
         Exited (0) 2 days ago             
         Exited (0) 13 days ago             
   **IMPORTANT: WE REMOVE THE CONTAINER NOT THE NGINX IMAGE**

   * Lets check what images remain:
    **sudo docker images**
   - Output:
    IMAGE               
    hello-world:latest      
    nginx:alpine                
    nginx:latest         
   **IMPORATANT: REMOVING THE CONTAINER DOES NOT AUTOMATICALLY DELETE THE IMAGE**

  4. Run Python Inside Docker.   
   * Now for something different we use an Python image this time.
     - Run:
      **sudo docker run -it --rm python:3.12-slim python**

      * Lets Break it down:
      Part	| Meaning
      **docker run** |	Create and start a container
     **-it** |	Interactive terminal
     **--rm**	 | Automatically remove the container when it exits
     **python:3.12-slim** |	Python 3.12 slim image
     **python**	| Start the Python interpreter

   * Run the first python command inside of the container.
     - In the ">>>" type:
      **print("Hello from the docker python container)**
     Output:
      **Hello from the docker python container**
     - Kill it.
      **exit()**
     - This means im running an python command inside an isolated docker container.

   * Verify if its there:
    **sudo docker ps -a**
    - the web isnt here but the image is this there:
    **sudo docker images**

  5. Cloud engineering connection.
  Why does this matter?

  Imagine a company deploys a Python application using Docker.

  During development, engineers might create temporary containers to run scripts, test dependencies, or execute automated tests.

  Once testing is complete, those temporary containers can be removed automatically using --rm.

  That is useful because it helps keep cloud environments organized and reduces leftover containers.

  You'll see this concept again when we study:
  - Dockerized Python applications.
  - Automated testing with GitHub Actions.
  - Container deployment on cloud infrastructure.
  - Kubernetes workloads and temporary jobs.
  Today's Python container is a small example of running an application without having to manually configure its environment on the host.     

## December 10 (Ports vs AWS Security Groups)

**Mission 4 - Ports vs AWS Security Groups**

 1. Understand the concept first.
   * Imagine my EC2 instance is the apartment building. Inside that building, Docker runs nginx in an apartment.
     1. Nginx listens **port 80** inside the container.
     2. Docker creates a doorway from the EC2 instance **port 8081** to the container.
     3. AWS Security Groups acts like the security guard.

   * Example:
     My Laptop (The visitor) to
     AWS Security group (inbound traffic rule) = Is TCP port 8081 has a permission to enter to
     EC2 instance - port 8081 (Docker host port) to
     Nginx container port 80 (The web server)

  2. Launch Nginx on port 8081.
    * Firstly check the existing container:
     **sudo docker ps -a**

    * Launch the instance:
     **sudo docker run -d -p 8081:80 --name web-8081 nginx**

    * Lets understand each line:
     **docker run** = Creates and run a container.
     **-d** = Runs in the background.
     **-p 8081:80** = Maps the cloud instance port 8081 to nginx port 80.
     **--name web-8081** = Names the container web-8081.
     **nginx** = Use the nginx image.

  3. Test the web server locally:
    * Run:
     **curl localhost:8081**
     - If it outputs and HTML structure from the nginx welcome page its working.

    * Check the container:
     **sudo docker ps**
     - You should see: **PORTS: 8081->80**
     - This means the Docker published an port 8081 and forwards traffic towards to port 80

     **IMPORTANT DISCOVERY: WHY THE NGINX SERVER IS WORKING LOCALLY EVEN THOUGH I HAVENT CHANGE THE AWS SECURITY GROUP? WHY? ITS BECAUSE THE LOCALHOST IS THE EC2 INSTANCE ITSELF NOT THE INCOMING TRAFFIC FROM THE INTERNET TO THE LAPTOP**

  4. Inspect my AWS Security group.
   * Follow these steps:
   1. Open EC2.
   2. Go to Instances.
   3. Select the EC2 instance where Docker is running.
   4. Open its Security tab.
   5. Find the Security groups section.
   6. Click the security group attached to your instance.
   7. Examine its Inbound rules.
   - Look for a rule similar to:
   Type	Protocol	Port range	Source
   Custom TCP	TCP	8081	Your allowed source

   * What are you looking for?
    - Check whether an inbound rule permits TCP traffic on port 8081.

    - The usual default security group setup does not automatically allow arbitrary inbound web ports. But inspect your actual configuration rather than assuming.

  6. How this connects to real cloud engineering
   * Picture a company deploying an application to an AWS EC2 instance.

   - The developer successfully runs:
     **sudo docker run -d -p 8081:80 nginx**


   * But customers still cannot access the website.

   * A common troubleshooting mistake is assuming Docker is broken.

   Layer |	Question
   Application |	Is Nginx running?
   Container |	Is the container healthy and running?
   Docker networking |	Is port 8081 mapped to port 80?
   AWS networking |	Does the security group permit inbound traffic?
   Internet connectivity |	Is the instance publicly reachable?

   This is called **layered troubleshooting.**

   You'll encounter this repeatedly when deploying applications to AWS, configuring load balancers, and eventually learning Kubernetes networking.  
  
## December 11 (Clean Up and Write it Down)

**Mission 5 - Clean up and write it down**
 1. Understand Docker Cleanup.
   
   * Imagine my cloud server as a storage room.
   * Everytime I create an container,build applications and download images. Docker uses server storage.
   * Some resources are still needed but some leftovers are still there.
   **IMPORTANT DISTINCTION: IMAGES ARE TEMPLATES USED FOR CONTAINERS, REMOVING A STOPPED CONTAINER DOES NOT AUTOMATICALLY REMOVE THE IMAGE, AND CONTAINERS CAN BE STOPPED OR RUN.**

 2. Inspect all cotnainers. 
  RUN:
   **sudo docker ps -a** - the same but include the stopped ones.
   **sudo docker ps** - list running containers

 3. Inspect Docker storage.
  RUN:
   **sudo docker system df**
  EXAMPLE OUTPUT: TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
                 Images          3         1         200MB     100MB
                 Containers      2         1         1MB       1MB
                 Local Volumes   0         0         0B        0B
                 Build Cache     0         0         0B        0B

                 * Understand the columns:
                 Column	Meaning
                 TYPE	Resource category
                 TOTAL	Number of resources
                 ACTIVE	Resources currently in use
                 SIZE	Storage consumed
                 RECLAIMABLE	Estimated storage that can be reclaimed
   * Cloud connection: Disk usage matters because cloud instances have finite storage. Unnecessary resources can   eventually contribute to storage pressure.

  4. Remove stopped containers
   CORE TASK ★ · Review before deleting
   Now we can clean up stopped containers.

   First, check again:
   **docker ps -a**


   Make sure there are no stopped containers you need to keep.

   Our web-8081 container should remain running. The hello-world container from your first exercise may be stopped and disposable.

   Now run:
   docker container prune


   Docker will ask for confirmation.

   You'll see a prompt similar to:
   WARNING! This will remove all stopped containers.
   Are you sure you want to continue? [y/N]


   Only type y if you've reviewed the list and are comfortable deleting every stopped container.

   What this command does:
   - Removes stopped containers.
   - Keeps running containers. 
   - Does not remove Docker images.
   - Does not remove volumes.
   Avoid docker system prune today. That's a broader cleanup command, and we don't need it for this mission.

   Verify the result:
   docker ps -a


   And inspect storage again:
   docker system df


   Compare the output with your earlier result. 

 7. Why this matters in cloud engineering
  Imagine you're managing an EC2 instance running several applications.

  Over time, unused containers accumulate. Images occupy storage. Build caches can also grow.

   An engineer needs to understand:
   1. What resources exist?
   2. Which resources are active?
   3. Which resources are safe to remove?
   4. How much storage can be recovered?
   5. How do we document the cleanup?
   This is basic infrastructure maintenance.

   Eventually, similar resource-management principles will appear in Docker image optimization, CI/CD pipelines, and Kubernetes cluster management.  
                 
## December 12 (Run your own script in a container.)                 

**Mission 6 -  Run your own script in a container**

 1. Understand the concept.
  * Imagine my Log scanner capstone is like a new phone,  I wanted to download apps so I manually go to the play store and download some.
  * Now for Docker, I used Docker to clone the HTTPS code and is ready-made python environment inside of the container so that means I dont have to manually execute the script python
  * What this correlates? It just means my new phone already has apps downlaoded without manually downloading it myself.

  **Today's Architecture:**
   - EC2 instance (Log Scanner Capstone stays here) -> bind mount(means make the project files accessible inside that container) -> Docker container (already installed python and its reads mounted the project and then execute the scanner.py)

 2. Find the Log Scanner inside on EC2.
  * List all the files and directory:
   **pwd && ls -la**
   - If it isnt there:
   **git clone THE_REPOSITORY_URL** this means the code HTTPS

  * Check again if its there:
    **pwd && ls -la**
   - If its there change the actual directory:
    **cd ~/log-scanner-capstone**
   - The very important thing is to verify the scanner.py is inside the directory.

  * Test if the scanner.py is there:
   **test -f scanner.py && echo "scanner.py found"**
   - If success:
    **scapper.py found**

 3. Run Log Scanner Inside Docker.
  * RUN:
   **sudo docker run --rm -v "$PWD:/work" -w /work python:3.12-slim python scanner.py -p ERROR logs**
   - Understand Each commands:
    1. **sudo docker run** - Create and start container.
    2. **--rm** - Removes container if exits.
    3. **-v "$PWD:/work** - Mounts my project directory into /work.
    4. **-w /work** - Sets /work as an containers directory.
    5. **python:3.12-slim** - Provides the python 3.12 environment.
    6. **python scanner.py** - Runs the logscanner script.
    7. **-p ERROR** -  Searches the word ERROR.
    8. **logs** - Search inside the logs directory.

    **The most important is: -v**
    - Because it connects the ec2 instance directory into the a directory inside a container.
    EC2 instance                  Docker container
      $PWD          ──────────────>  /work   
    The container can read your project's scanner.py and logs directory through that mount.

    * The first run may download the Python image.

     - Your script should then execute using Python inside Docker.

     - The output depends on the actual contents of your logs directory and your script's implementation.

     - A successful run should execute without a Python traceback. It may display matching error entries or report that no matches were found.

     - If you get an error, don't immediately change the code. Read the error first. We'll use it to understand what's wrong.      

  4. Now let's intentionally create a path mistake.

   * Why? Because engineers need to understand errors, not just successful commands.

   * We'll mount an empty temporary directory instead of your Log Scanner project.

   * Run these commands in your SSH terminal:
     **wrong_dir="$(mktemp -d)"**

     **docker run --rm -v "$wrong_dir:/work" -w /work python:3.12-slim python scanner.py logs ERROR**

     **rmdir "$wrong_dir"**


     - You should receive an error resembling:
     python: can't open file '/work/scanner.py':
     [Errno 2] No such file or directory


     The exact wording can vary.
     Why did it fail?
     Because our container is looking for:
     /work/scanner.py


     But we mounted an empty directory.

     Our actual project files are somewhere else.

     We intentionally mounted the wrong location.

     This demonstrates an important lesson:

     A working Python environment does not guarantee that your application files are available inside the container.

  5. Verify that Docker cleaned up the temporary container
   * Run:
    **docker ps -a**

  * Then:
    **docker images**

  * You should observe:
   - No leftover container from today's --rm executions.
   - The python:3.12-slim image should remain available.
  * This is the behavior we studied on December 9!

  * The container is temporary, but the image remains reusable.    

  6. Real cloud engineering connection
  * What did we actually accomplish?

  * We used Docker as a portable runtime environment for an existing Python application.

  * This is a common pattern in cloud engineering:
   - **What we practiced** |	**Where it becomes useful**
    1. Python image	| Standardized runtime environments
    2. Bind mount |	Sharing files between host and container
    3. Working directory |	Running applications from the correct location
    4. --rm | Temporary execution environments
    5. Reading errors | Troubleshooting deployments

  * Later, we'll build on this when we learn how to create our own Docker images using Dockerfiles.

  * That will let us package applications into reproducible images rather than mounting the source directory each time.

  * But today, you learned the underlying concept first. That's important.

## December 13 (Week 1: BOXES THAT RUN EVERYWHERE SUMMARY)

 * Week 1 is almost complete!
   **Boxes that run anywhere**
   1. `December 7` — **First containers**
    `Completed lesson`
   Launch Nginx and understand images vs. containers.
   2. `December 8` — **Look inside**
   Inspect logs, files, operating-system information, and ports.
   3. `December 9` — **Stop, remove, repeat**
   Understand container lifecycle and temporary Python containers.
   4. `December 10` — **Ports vs. security groups**
   Understand Docker networking and AWS inbound traffic controls.
   5. `December 11` — **Clean up and document**
   Inspect Docker storage, clean stopped containers, and document work.
   6. `December 12` — **Run your own script**
   Execute Log Scanner through Docker without a Dockerfile.
   `Today's mission`
   7. `December 13` — **Rest**
   No roadmap tasks. Enjoy your Sunday.

# Week 2: Recipe Cards Dockerfiles
*Analogy: a Dockerfile is a recipe card. Each line is a step, and Docker remembers finished steps so rebuilds are fast (the layer cache).*

## December 14 (First Dockerfile)

**Mission 7 -  My First Dockerfile**
 1. *Understand the Analogy.*
   * Imagine I'm cooking an meal.

     - A recipe tells me:
       1. What ingredients to start with.
       2. When to prepare everything.
       3. Whats files ingredients to add.
       4. What to do when the preparation is complete.
    
   * Last week I use this:
    **sudo docker run --rm -v "$PWD:/work" -w /work python:3.12-slim python scanner.py -p ERROR logs**
    - We told docker to run the environment command 

    - Today we are putting instructions in the Dockerfile so we can reuse them. 
 
 2. *Navigate to your Log Scanner repository.*
   * SSH into my EC2 instance.

   * Navigate to my Log-Scanner-Capstone:
    **cd ~/log-scanner-capstone**

   * Verify it:
    **pwd** and **ls -la**
    - Check if the directory **logs/** and the file **scanner.py** is there.

   * Check if both are actually there:
    **test -f scanner.py && echo "File Found!"**
    **test -d logs && echo "Directory Found!"**
    - If both Displays It exists.
    
 3. *Create your first Dockerfile.*
   * Inside my Log Scanner repository root, create a file name EXACTLY:
    **Dockerfile**
    - NO `.txt` or `.py`

   * Run:
    **nano Dockerfile**
    
   * Put this inside:
    **FROM python:3.12-slim**
    **WORKDIR /app**
    **COPY scanner.py .**
    **CMD ["python", "scanner.py", "logs", "ERROR"]**

   * Line-by-line breakdown:
    1. `FROM`
    - This tells the Docker which base image to start from.
    - Think of it Im choosing the kitchen before cooking.
    - I'm starting with an environment where python 3.12 from.

    2. `WORKDIR`
    - This sets the working directory inside the image `/app`
    - This `/app` as an application worksplace
    - Docker creates a directory

    3. `COPY`
    - This copies the `scanner.py` from my build context into the working directory inside the image `/app`
    - Because we set `WORKDIR /app` the destination is: `app/scanner.py`

    4. `CMD`
    - The default command prompt when someone start a container from the image.
    - In our case docker execute: `python scanner.py logs ERROR`
    - The JSON-array is called `exec form`. It passes the excutable arguments directly instead of running inside of a shell
      
 4. *Build your Docker image.*
   * Run:
    **docker build -t log-scanner .**
    - Lets break it down:
    1. `docker build` - Build an image inside of a docker file
    2. `-t` - Assign a tag/name
    3. `log-scanner` - Our image name
    4. `.` - Use the current directory as the build context

   * **Whats an build context?**
   - Its the sets of files Docker can access when building the image

   * Once successful check:
    **docker images**
    - Look for:
     REPOSITORY      TAG       IMAGE ID
     log-scanner     latest    ... 
     - Congratulations we have made our first custom docker image 

 5. *Run your custom image*
   * Now execute:
    **docker run --rm -v "$PWD/logs:/app/logs" log-scanner**

   * Notice how its shorter?
   That's because the Dockerfile already defines:
    - The Python environment.
    - The working directory.
    - The scanner script.
    - The default command.
   We only need to provide the logs directory at runtime. 
   *Today's application architecture:*
   `Dockerfile`
   Instructions for creating the image
   `log-scanner image`
   Python + scanner.py + default command
   `Running container`
   Reads mounted logs and executes the scanner

   * The logs directory isn't copied into the image. It's mounted when the container starts.

   * This means you can change your log files on EC2 without rebuilding the image.

 6. *Troubleshooting corner.*
   * Here are common issues you might encounter.
   `Error`	`Possible cause`
   `Dockerfile: no such file` |	You're building from the wrong directory or named the file incorrectly
   `COPY failed` |	Docker cannot find scanner.py in the build context
   `scanner.py not found` |	The image or command points to the wrong location
   `logs not found` |	Your host directory or mount destination is incorrect
   `permission denied` |	Docker socket or file permissions need investigation
   On an EC2 terminal, if Docker reports permission denied, retry the Docker command with sudo.

   * For example:
    **sudo docker build -t log-scanner .**


   * And:
    **sudo docker run --rm -v "$PWD/logs:/app/logs" log-scanner**


   * Don't randomly modify permissions. Read the error first.

 7. *Cloud engineering connection.*
   * Why are Dockerfiles important?

   * Imagine your company has a Python application that must run on multiple cloud servers.

   * Without a Dockerfile, engineers might manually specify the environment and startup command every time.

   * With a Dockerfile, they can build a reusable image and deploy containers based on that image.

   * This is useful for:
    - Reproducible deployments: Build the application environment consistently.
    - CI/CD: Automatically build images whenever code changes.
    - Team collaboration: Share build instructions with other developers.
    - Cloud infrastructure: Deploy the same application image across compatible environments.
   - Eventually, your CI/CD pipeline will be able to build log-scanner automatically after you push changes to GitHub.

   * That's one of the reasons we're learning Dockerfiles before GitHub Actions.

## December 15 (CMD vs ENTRYPOINT)

**Mission 8 - CMD vs ENTRYPOINT**
  1. *Understand the analogy.*
    * Imagine my Log Scanner is an worker.
    - **ENTRYPOINT** = Tells the worker what job they were hired to do.
    - **CMD** = Provides default instructions on what to do.
  
    * For our applications:
    - ENTRYPOINT IS TO RUN THE LOG SCANNER.
    - ARGUMENTS IS TO TELL WHICH DIRECTORY TO SCAN AND TO SEARCH FOR LOG LEVELS.

    * Our new Docker design:
    1. ENTRYPONT: (python scanner.py) - The application that always runs +
    2. Arguments supplied at runtime `/logs` `WARNING` What directory and log level to scan to
    3. Final excutable command: `python scanner.py /logs WARNING`

  2. *Review yesterday's Dockerfile.*
    * SSH into my EC2 instance and navigate to my Log Scanner repository:
     **cd ~/log-scanner-capstone**

    * Verify if im in the correct directory and check if the file `scanner.py` and directory `/logs` is there:
     **pwd && ls -la**

    * Open the Dockerfile:
      **nano Dockerfile**
      - Im too Lazy to copy whats inside of the file so go to the December 14.
      - Anyway what is the problem?
      - Our command is hardcoded to scan `logs` for `ERROR`
      - We want to choose different arguments so we dont have to change the Dockerfile everytime.  

  3. *Replace CMD with ENTRYPOINT.*
    * Change the Dockerfile to: 
     **FROM python:3.12-slim**
     **WORKDIR /app**
     **COPY scanner.py .**
     **ENTRYPOINT ["python", "scanner.py"]**

    * Why?
      - The python application is now an fixed ENTRYPOINT. We'll supply the directory and log level when launching the container.
      - **Important distinction: With an exec-form ENTRYPOINT, arguments supplied after the image name are appended to ENTRYPOINT. They replace any default CMD arguments if a CMD instruction is also present.**

  4. *Rebuild the image.*
    * Whenever we modify the Dockefile, we need to rebuild the image to include the new configuration.
     **sudo docker build -t log-scanner .**

    * Check the changes:
     **sudo docker images**
     -  I should see `log-scanner` listed. 

  5. *Run Log Scanner with custom arguments.*
    * Run it using `WARNING`:
     **sudo docker run --rm -v "$PWD/logs:/app/logs" log-scanner /logs WARNING**
     - Lets break it down:
     `docker run` |	Create and start a container
     `--rm` |	Remove it after execution
     `-v "$PWD/logs:/logs"` |	Mount your EC2 logs directory into /logs
     `log-scanner` |	Use your custom image
     `/logs` |	Directory argument passed to Python
     `WARNING` |  Log level argument passed to Python

    * The final command executed the container is:
     **python scanner.py /logs WARNING**

    * Now let's try another log level:
     **sudo docker run --rm -v "$PWD/logs:/app/logs" log-scanner /logs ERROR**
     - Notice something?
     - We didnt modify the Dockerfile.
     - We simply passed different arguments when starting the container.  

  6. *CMD vs ENTRYPOINT — when do we use each?*
   * `Feature` | *CMD* |	**ENTRYPOINT**
     `Main purpose` |	*Default command or arguments* |	**Main executable or command**
     `Can runtime arguments replace it?` |	*Yes* |	**Not in the same way**
     `Common use` |	*Default behavior* |	**Fixed application behavior**

   * **Pro tip: You can also combine both:**
     **ENTRYPOINT ["python", "scanner.py"]**
     **CMD ["logs", "ERROR"]**
     - Now the image has default arguments. Running the image without extra arguments uses `logs ERROR`, while supplying new runtime arguments replaces those defaults.
     - This command is very common in Dockerfiles.

  7. *Cloud engineering connection.*
   * Imagine an organization has a Dockerized monitoring tool.

   * It needs to scan different application logs depending on the environment.

   * Instead of building separate images for every log level, the organization can use one image and pass different arguments when launching it.

   * For example: 
     **docker run log-scanner /logs ERROR** or **docker run log-scanner /logs WARNING**
     - This makes the container reusable.
     - The same principle appears in deployment tools, background workers, scheduled jobs, and CI/CD pipelines.

## December 16 (Break It On Purpose)

**Mission 9 - Break it on purpose**
 1. *Understand the analogy.*
   * Imagine you're following a cooking recipe.

   * I accidentally:
     - Write the wrong ingredient name.
     - Forget to bring an ingredient.
     - Remove an instruction telling you where to prepare everything.

   * This recipe might fail and might produce an unexpected result.

   * Dockerfiles work similarly. Each instruction depends on the files and the environments available during the build.   

   * Our trouble shooting process:
     1. `Symptom` - What error or unexpected behavior occured?
     2. `Cause` - Which instruction or configuration caused it?
     3. `Fix` - What change resolves the problem?

 2. *Prepare your project.*
   * SSH into my EC2 Log Scanner:
     **cd ~/log-scanner-capstone**

   * Verify:
     **pwd** and **ls -la**

   * Check if the files existed:
     **test -f Dockerfile && echo "Dockerfile found!"**
     **test -f scanner.py && echo "Scanner file found!**
     **test -d logs && echo "Log directory found!**

   * Before changing anything make an back up:
     **cp Dockerfile /tmp/Dockerfile.dec16.backup**  
     - This gives us an recovery copy    

 **EXPERIMENT 1 - TYPO IN COPY**
  3. *Introduce the mistake.*
     * Open the Dockerfile:
       **nano Dockerfile**
       - Change:
       **COPY scanner.py .** 
       - Into:
       **COPY scaner.py .**
       - The `n` is missing.

     * Save the build:
       **sudo docker build -t log-scanner-test .**

     * What should happend?
       - Docker should report that it cannot find the source file:
       - `failed to calculate checksum:`
         `"/scaner.py": not found`

     * Diagnose the error:
       1. `Symptom` - Docker cannot find `scanner.py`
       2. `Cause` - The Dockerfile references a filename that doesn't exist in the build context.
       3. `Fix` - Restore the correct filename.

     * Fix it again:
       **COPY scanner.py .**

     * **Lesson: The source argument of COPY must refer to an actual available file in the build context.**

 **EXPERIMENT 2 - RENAME THE PYTHON SCRIPT**
  4. *Introduce another mistake.*
     * Now we'll temporarily rename the script, First check:
       **ls -l scanner.py**
       - Rename it:
         **mv scanner.py scanner.py.day16-temp**
       - Now try building:
         **sudo docker build -t log-scanner-test .**

     * What should happend?
       - Docker still expects:
         **scanner.py**
       - But the actual filename is now:
         **scanner.py.day16-temp**
       - The `COPY scanner.py .` instruction cannot find its source.         

     * Diagnose of the error: 
       1. `Symptom` - Docker cannot find `scanner.py`. 
       2. `Cause` - We renamed the source file but Dockerfile still references the original name.
       3. `Fix` - Restore the filename.
         **mv scanner.py.day16-temp scanner.py**
         - Verify: 
           **ls -l scanner.py**

     * **Lesson: We didn't modify the code of the script we temporarly modify the filename.**    

 **EXPERIMENT 3 - REMOVE WORKDIR**
  5. *Introduce a configuration change.*
     * Now let's investigate something slightly different.
       - Open:
         **nano Dockfile**
       - Remove:
         **WORKDIR /app**

     * Build a seperate test image:
       **docker build -t log-scanner-no-workdir .**
       - Here is something intresting:

     * Removing WORKDIR may not actually cause the application to fail.
       - Why?
       
       - Because Docker has a default working directory when no `WORKDIR` is specified. For a base image without its own configured working directory, this defaults to /.

       - The `COPY scanner.py .` instruction uses that working directory, and `python scanner.py` also executes relative to it.

       - So the script may still work!     

     * Inspect what happened
       - Run:
         **docker run --rm --entrypoint sh log-scanner-no-workdir -c 'pwd && ls -l scanner.py'**
       - This overrides the entrypoint temporarily so we can inspect the container.

       - Look at:
         - **pwd**: Where are we inside the container?
         - **ls -l scanner.py**: Is the script there?
       - You may see the script located in `/` instead of `/app`.

       - The important discovery is that `WORKDIR` isn't mandatory, but it establishes a predictable application directory.  
       
     * Restore the Dockerfile
      - Bring back the original version:
        **cp /tmp/Dockerfile.dec16.backup Dockerfile**
        - Check it:
        **cat Dockerfile**

     **Lesson: Not every removed instruction produces an error. Sometimes it causes a configuration change that works today but makes the application less predictable.**

     * That's why engineers inspect behavior rather than assuming every mistake produces a failure.   

 6. *Rebuild and verify your original application.*
   * Now that we've restored the Dockerfile and script, rebuild the proper image:
     **docker build -t log-scanner .**

   * Run it: 
     **docker run --rm -v "$PWD/logs:/logs" log-scanner /logs WARNING**
     - Check that the image works as expected.

   * Then try:
     **docker run --rm -v "$PWD/logs:/logs" log-scanner /logs ERROR**
     - You should be back to the flexible Log Scanner configuration from yesterday.        

 7. *Linux sidebar — Docker daemon logs.*
   * Today your roadmap also introduces:
     **sudo journalctl -u docker -n 50**
     Let's understand it.
     `Part` |	Meaning
     `sudo` |	Run with administrative privileges
     `journalctl` |	Read systemd journal logs
     `-u docker` |	Filter for the Docker service
     `-n 50` |	Show the latest 50 entries

   * A useful variation:
     **sudo journalctl -u docker -n 50 --no-pager**
     - This displays the output without opening an interactive pager.
     **Important distinction:**
     `Command` |	What it investigates
     `docker logs web` |	Output from a particular container
     `journalctl -u docker` |	Logs from the Docker daemon service
     - The Docker daemon manages Docker operations on your host machine.

     - If Docker itself is failing to start or manage containers, daemon logs can be valuable.  

 8. *Cloud engineering connection.*  
   * Imagine your company's CI/CD pipeline automatically builds Docker images after developers push code.

   * A Dockerfile has a typo:
     **COPY scaner.py .**

   * The build fails.

   * Instead of deploying a broken image, the pipeline stops and reports the failure.

   * An engineer then investigates:
     1. Read the build output.
     2. Identify the failed instruction.
     3. Check the source filename and build context.
     4. Fix the Dockerfile.
     5. Rebuild and verify.
     - That's exactly the troubleshooting process we're practicing today.

## December 17 (Weather Logger Dockerfile)
  
**Mission 10 - Weather Logger Dockerfile**
 1. *Understand the analogy.*
   * Imagine im moving to a new apartment.

   * I bring my application, but it needs certain things to function: furniture, appliances and other supplies.

   * For a python application, those supplies are the `dependencies`

   * For example: 
     - My Weather Logger is an application
     - Python is the runtime environment
     - `requests` is a dependency used to make HTTP requests.
     - `requirements.txt` is the shopping list of dependencies.
     - The Dockerfile tells Docker how to prepare everything.

   * Today's build process:
     1. requirements.txt(`requests`) - Dependency list
     2. Dockerfile - Installs dependencies and copies application files
     3. weather-logger image - Python + requests + Weather Logger source code  

 2. *Locate your Weather Logger repository.*
   * SSH into my EC2 instance and navigate into my Weather Logger repository:
     **cd ~/weather-logger-capstone**

   * Verify the location:
     **pwd && ls -la**

   * Find my application entrypoint:
     **test -f main.py && echo "hello there"**

   * We also want to check if its exists:
     **ls -l requirements.txt**

 3. *Create requirements.txt*
   * Open the requirements file:
     **nano requirements.txt**
     - Making sure it contains `requests`

   * What does requirements.txt do?
     - It tells Python's package installer which external packages the application needs.
     - Instead of manually installing packages individually, we can use:
       **pip install -r requirements.txt**
       - The `-r` means read the requirements from a file.      
       - We'll have Docker execute this command during the image build.

 4. *Create the Weather Logger Dockerfile.*
   * Create a file named:
     **Dockerfile**
     - Run:
       **nano Dockerfile**

   * Put this inside:
     **FROM python:3.12-slim**
     **WORKDIR /app**
     **COPY requirements.txt .**
     **RUN pip install --no-cache-dir -r requirements.txt**
     **COPY . .**
     **CMD ["python", "main.py"]**

   * Lets understand every instruction:
     1. Line 1 - **FROM python:3.12-slim**
       - Starts with the Python 3.12 slim image.
       - We already studied this with Log Scanner.
     2. Line 2 - **WORKDIR /app**
       - Sets the application's working directory inside the image.
       - Our files will be placed in `/app`.    
     3. Line 3 - **COPY requirements.txt .**
       - Copies only the dependency list into `/app`.
       - This happens before copying your application source code.  
       - Why? We'll explore the reason tomorrow when we study Docker's layer cache.
     4. Line 4 - **RUN pip install --no-cache-dir -r requierments.txt**
       - This installs the dependencies while Docker builds the image.
       - Lets break it down:
       `Part` |	Meaning
       `RUN` |	Executes a command during image building
       `pip install` |	Installs Python packages
       `--no-cache-dir` |	Avoids retaining pip's package download cache
       `-r`	Reads dependencies from a requirements file
       - After this instruction, the image has the requests package installed.  
     5. Line 5 - **COPY . .**
       - Copies the remaining project files from your build context into /app.
       Host repository             Container image

       main.py          ────────>  /app/main.py
       requirements.txt ────────>  /app/requirements.txt  
       * **Security note: COPY . . includes files in the build context unless they're excluded. Check whether your repository contains .env files, API credentials, or other private configuration. Never bake secrets into an image. If you have an .env file, create a .dockerignore containing .env before building; we'll expand that file tomorrow.**
     6. Line 6 - **CMD ["python", "main.py"]**  
       - It executes: 
         **python main.py**
         - This is the application's startup command.

 5. *Build the Weather Logger image.*
   * Run this from the directory containing your Dockerfile:
     **sudo docker build -t weather-logger .**

   * Lets break it down:
     `Part` |	Meaning
     `docker build` |	Builds an image
     `-t` |	Assigns a name/tag
     `weather-logger` |	Our image name
     `.` |	Current directory is the build context  

   * Docker should process these instructions:
     1. Pull or use the Python base image.
     2. Set `/app` as the working directory.
     3. Copy `requirements.txt`.
     4. Install `requests`.
     5. Copy the application files.
     6. Configure the startup command.  

   * Now verify it:
     **sudo docker images**

 6. *Common troubleshooting.*
   * `Error` |	Likely explanation
     `requirements.txt not found` |	Wrong directory or missing file in build context
     `Could not find a requirements file` |	Incorrect filename or COPY destination
     `No matching distribution found` |	Package/version or Python compatibility issue
     `COPY failed` |	Source files unavailable in build context
     `main.py not found` |	Entry-point file is missing or named differently

   * One additional detail: `pip install` downloads packages from a package index, so the EC2 instance needs working network access during the build.

 7. *Cloud engineering connection.*
   * Imagine a company has a Python application that needs several external libraries.

   * Without a dependency manifest, another engineer might have to guess which packages to install.

   * With `requirements.txt` and a Dockerfile, the application environment can be built consistently.
 
   * This becomes useful in:
     - **CI/CD:** Automated pipelines can build the same environment.
     - **Deployment:** The application dependencies are packaged into an image.
     - **Team collaboration:** Other engineers can reproduce the environment.
     - **Cloud infrastructure:** The image can be deployed to compatible container platforms.

   * And notice something important: Log Scanner and Weather Logger are two separate applications, but both can use the same Python base image.

   * That's reusable infrastructure thinking.

## December 18 (The Layer Cache)

**Mission 11 — Understand the Docker layer cache.**
 1. *The analogy: preparing a recipe.*
   * Imagine im making the same meal everyday.

   * I already have:
     - The kitchen ready.
     - The ingredients prepared.
     - The equipment arranged.

   * Would you redo all those steps just because you changed the seasoning?
     - Of course not bruh

   * Docker works similarly. Each Dockerfile instruction creates or contributes to a build layer. When Docker detects that an instruction and its relevant inputs haven't changed, it can reuse the previous result.

   * Your Weather Logger build layers
     1. **FROM python:3.12-slim**
      Base Python environment

     2. **WORKDIR /app**
      Application directory

     3. **COPY requirements.txt .**
      Copy dependencies list

     4. **RUN pip install ...**
      Install dependencies

     5. **COPY . .**
      Copy application source files

     6. **CMD ...**
      Default startup command

   * Docker can reuse eligible previous build results when their inputs haven't changed.     

   * This feature is called **layer caching.**

 2. *Prepare your Weather Logger repository.*
   * Navigate to Weather Logger repository in my SSH EC2 instance:
     **cd ~/weather-logger-capstone**

   * Check the files:
     **pwd && ls -la**

   * Make sure it exists:
     **test -f Dockerfile && echo "Dockerfile found!"**
     **test -f main.py && echo "main.py found!"**
     **test -f requirements.txt && echo "requirements.txt found!"**

   * Your Dockerfile should currently look like this:
     **FROM python:3.12-slim**
     **WORKDIR /app**
     **COPY requirements.txt .**
     **RUN pip install --no-cache-dir -r requirements.txt**
     **COPY . .**
     **CMD ["python", "main.py"]**

   * Why does the order matter?
     - We copy and install dependencies before copying the rest of the application. This means changing application code won't necessarily force Docker to reinstall every dependency.     

 3. *Build a baseline image.*
   * Before experimenting, let's establish a baseline.
     **docker build --progress=plain -t weather-logger .**
     - The `--progress=plain` option makes the build output easier to inspect.
     - Read the output and notice which instructions execute and which say CACHED.
     - Since you built this image yesterday, Docker may reuse several layers already.
     - This is our starting point.

 4. *Experiment A — Change one line of application code.*
   * We want to change the source code without changing the application's behavior.

   * First, make temporary backups:
     **cp main.py /tmp/main.py.dec18.backup**
     **cp requirements.txt /tmp/requirements.txt.dec18.backup**

   * Now append a harmless Python comment to `main.py`: 
     **printf '\n# Docker cache experiment\n' >> main.py**
     - A comment doesn't change how the application operates.

   * Now rebuild:
     **docker build --progress=plain -t weather-logger .**

   * What should you observe?
   - The general expected behavior:
     **Dockerfile instruction** |	**Expected result**
     `FROM` |	Reused where possible
     `WORKDIR` |	CACHED
     `COPY requirements.txt .` |	CACHED
     `RUN pip install ...` |	CACHED
     `COPY . .` |	Rebuilt
     `CMD` |	May be reused depending on builder output

   * Your `main.py` changed, but `requirements.txt` didn't.

   * Docker could therefore reuse the dependency installation layer.

   * Only the application-copy step needed to be rebuilt because its input changed.

   * **That's the layer cache saving work!**

 5. *Experiment B — Change requirements.txt* 
   * Now let's change the dependency file instead.

   * We'll add a harmless comment, not a new package.
    - Run:
     **printf '\n# Cache experiment: dependency file changed\n' >> requirements.txt**
    - Now rebuild:
     **docker build --progress=plain -t weather-logger .**

   * What should you observe?
     **Dockerfile instruction** |	**Expected result**
     `FROM` |	Reused where possible
     `WORKDIR` |	CACHED
     `COPY requirements.txt .` |	Rebuilt
     `RUN pip install ...` |	Re-executed
     `COPY . .` |	Rebuilt  

   * Why?
    - Because the dependency file changed.
    - Docker can no longer reuse the previous `COPY requirements.txt` result. That means the following dependency installation instruction must run again.   
    - Even though we added only a comment, Docker sees a changed file. The package installer simply ignores the comment.
    - **Important:** The final `COPY . .` can also be invalidated because it copies the changed requirements file as part of the project directory.
    - This is exactly why we place `COPY requirements.txt .` before `COPY . .`.

   * **Compare the two experiments**
     **Experiment A — Changed main.py**
     `Dependency installation reused`
     Docker can reuse the requirements and pip installation layers.

     **Experiment B — Changed requirements.txt**
     `Dependency installation reruns`
     Docker must rebuild the dependency-related layers. 

     - That's the main lesson of today.

 6. *Restore the original files.*
   * We used temporary comments, so let's remove them.
     **cp /tmp/main.py.dec18.backup main.py**
     **cp /tmp/requirements.txt.dec18.backup requirements.txt**

   * Verify the changes are gone:
     **git diff -- main.py requirements.txt**
     - Ideally, there should be no output for those two files if they were originally clean.

   * Now rebuild once more:
     **docker build --progress=plain -t weather-logger .**
     - This returns the image to the original source-file contents.    

 7. *Create .dockerignore*
   * Now we're learning how to control what Docker receives as its build context.
     -  Remember:
       **COPY . .**
       - This copies files from the build context into the image.
       - But we don't necessarily want every file in the repository included.
       - For example:
         - `.git` contains Git history and repository metadata.
         - `__pycache__` contains Python bytecode cache files.
         - `*.db` matches database files.
         - `.env` may contain sensitive environment configuration.

   * Let's create a file named:
     **.dockerignore**
     - Run:
       **nano .dockerignore**
     - Add:
       `.git`
       `__pycache__/`
       `*.db`
       `.env`
     - Verify:
       **cat .dockerignore**

   * What does each entry do?
     **Pattern** |	**Excludes**
     `.git` |	Git repository metadata
     `__pycache__/` |	Python bytecode cache directories
     `*.db` |	Database files ending in .db
     `.env` |	The .env configuration file       

   * Your Weather Logger uses SQLite, so excluding `*.db` means existing database files won't be copied into the image through the build context.  

   * That's useful when database data should be managed separately from the image. Your application can still create a database at runtime if its code and permissions allow it.

   * Likewise, `.env` should not be baked into the image. Sensitive configuration should be supplied separately at runtime.

   * **Why is this important?**
     - Imagine your repository contains 500 MB of unnecessary files.
     - Sending all those files as build context wastes time and resources.
     - `.dockerignore` helps keep the build context smaller and avoids accidentally including files that shouldn't be packaged.

 8. *Build with .dockerignore*
   * Let's build again:
     **docker build --progress=plain -t weather-logger .**
     
   * Docker now applies the `.dockerignore` rules when preparing the build context. 
   
   * One thing to understand: adding `.dockerignore` does not guarantee every layer will be rebuilt. It depends on which files are actually included and whether the inputs to a particular layer changed.

 9. *Cloud engineering connection.*
   * Imagine your company has a CI/CD pipeline building a Python application every time someone pushes code.

   * Without effective caching, every build might repeatedly download and install the same dependencies.

   * With a properly ordered Dockerfile:
     - Code-only changes can reuse the dependency installation layer.
     - Dependency changes trigger the relevant installation step again.
     - `.dockerignore` reduces unnecessary build context files.
   * That means faster builds, less wasted work, and cleaner image construction.

   * This is especially valuable when pipelines build and test images frequently.

## December 19 (Run It and Tidy Up)

**Mission 12 — Run it and tidy up**
 1. *Understand the analogy.*
   * Imagine you've built a machine in a factory.

   * Building the machine doesn't prove it works. You need to turn it on, give it the necessary inputs, and check its output.

   * That's what we're doing today.
     - `Dockerfile` = machine assembly instructions.
     - `Docker image` = assembled machine.
     - `Container` = machine running.
     - `Application output` = proof that the machine is doing its job.

   * **Today's workflow**
     1. **Weather Logger Dockerfile**
     Python + requests + application code
                     |
                     v 
     2. **weather-logger image**
     Built application environment
                     |
                     v
     3. **Running container**
     `Runtime test`
     Execute main.py and inspect its output

  2. *Run Weather Logger.*
    * SSH into your EC2 instance and Navigate to your Weather Logger repository:
     **cd ~/weather-logger-capstone**

    * Check your files:
     **pwd && ls -la**
     - Make sure you have:
       `Dockerfile`
       `main.py`
       `requirements.txt`
       `.dockerignore`

    * Check your image:
     **sudo docker images weather-logger**  
     - If it isn't there, rebuild:
       **sudo docker build -t weather-logger .**

    * Now the moment we've been waiting for.
     - Run:
       **sudo docker run --rm weather-logger**

    * **What happens?**
     - Docker:
       1. Creates a container from your `weather-logger` image.
       2. Starts Python.
       3. Executes `main.py`.
       4. Displays the application's output in your terminal.
       5. Removes the container when it exits because of `--rm`.
       - Look at the output.

       - Your Weather Logger might display API responses, weather information, validation messages, or database-related activity depending on its implementation.

    * **Verify the exit status:**
     - Immediately after the container finishes, run:
       **echo $?**
       - Expected:
         **0**
         - An exit status of `0` usually indicates successful execution. A nonzero status means something needs investigating.      
       - `Milestone` You've now run your own Weather Logger application through a custom Docker image.  

    * **Important: SQLite persistence**
     - Your Weather Logger uses SQLite, so here's something important.
       - When you run:
         **sudo docker run --rm weather-logger**
         - Any database file created inside the container's writable filesystem disappears when the container is removed.

         - The image itself remains.

     - To preserve database data, you would eventually mount a persistent directory or use a Docker volume. First, identify the database path in your project:
       **grep -RInE 'sqlite3.connect|DATABASE_PATH|DB_PATH|\.db' --include='*.py' .**
       - Don't guess the mount path. We need to know where your application actually stores its database before configuring persistence.   

  3. *Optional challenge — Create a non-root user.*
   * Now we're getting into container security.

   * **Why does this matter?**
     - Imagine an application running inside a container.
     - By default, many containers run their processes as the root user.
     - Running as root can give an application more privileges than it needs.
     - A better practice is to run applications with a dedicated, unprivileged user whenever possible.
     - Think of it like this:
       - Root user = administrator.
       - App user = regular application account.
     - Our application doesn't normally need administrator privileges just to run Python.

   * **Step A — Modify the Dockerfile**
     - Open:
       **nano Dockerfile**
       - Change it to:
         **FROM python:3.12-slim**
         **WORKDIR /app**
         **COPY requirements.txt .**
         **RUN pip install --no-cache-dir -r requirements.txt**
         **COPY . .**
         **RUN useradd -m app && chown -R app:app /app**
         **USER app**
         **CMD ["python", "main.py"]**  

   * **Step B — Understand the new instructions**
     - `Create a user:`
       **RUN useradd -m app**
       - Creates a regular user called `app`, with a home directory.   
     - `Change ownership:`  
       **chown -R app:app /app**
       - Changes ownership of the application directory and its contents to the `app` user and group.  
       - This matters because your Weather Logger might need to create or update a SQLite database inside `/app`.
     - `Switch users:`
       **USER app**
       - Tells Docker to execute subsequent instructions and the container's default process as the app user.

   * **Step C — Rebuild**
     **docker build -t weather-logger .**

   * **Step D — Run it again**
     **docker run --rm weather-logger**
     - Check whether the application still works.

   * You can also verify the user:
     **docker run --rm --entrypoint id weather-logger**
     - The output should identify the `app` user rather than root.  

   * `Security milestone` You've now practiced running a Python application without using root inside the container.            

   * **Permission troubleshooting: If SQLite reports a permission error, inspect the actual database directory and its ownership. Don't solve it by blindly giving everyone write access. If the useradd command isn't available in the base image, show me the build error rather than changing the image randomly.** 

  4. *Why this matters in cloud engineering.*   
   * Imagine a company hires you to maintain a Python application running on an EC2 instance.

   * You need to ensure:
     - The application runs correctly inside its container.
     - Dependencies are available.
     - The application doesn't unnecessarily run as root.
     - Database files aren't lost when containers are replaced.
     - Other engineers know how to build and run the image.
   - These are practical deployment concerns.

   * You're moving from knowing Docker commands to thinking about how applications actually operate in infrastructure.

## December 20 (Week 2: RECIPE CARDS DOCKERFILE SUMMARY)

 * Week 2 — Progress review
   **Recipe cards: Dockerfiles*
  1. `December 14` — **First Dockerfile**
   
   Built the Log Scanner image.
  2. `December 15` — **CMD vs ENTRYPOINT**
   
   Made Log Scanner accept runtime arguments.
  3. `December 16` — **Troubleshooting**
   
   Practiced diagnosing Dockerfile errors.
  4. `December 17` — **Weather Logger Dockerfile**
   
   Added dependency installation with requirements.txt.
  5. `December 18` — **Layer cache**
   
   Investigated cache reuse and .dockerignore.
  6. `December 19` — **Run and tidy up**
   
   Tested Weather Logger, documented both projects, and explored non-root execution.
   Today's mission
  7. `December 20` — **Rest**
   
   No roadmap work. Enjoy Sunday.

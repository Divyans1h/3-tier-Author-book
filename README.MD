# Project: AWS 3-Tier Architecture with React, Node.js, RDS & Dynatrace

## 1. Project Overview

This project demonstrates deploying a full-stack application using AWS 3-tier architecture.

The application uses:

- **Frontend:** React.js
- **Backend:** Node.js and Express.js
- **Database:** Amazon RDS (MariaDB)
- **Web Server:** Nginx
- **Process Manager:** PM2
- **Monitoring:** Dynatrace
- **Cloud Platform:** AWS

Nginx works as a reverse proxy to forward API requests from the frontend to the backend. Dynatrace is used to monitor EC2 infrastructure and collect application logs.

TRAFFIC FLOW 
![FLOW](images/TRAFFIC-FLOW.png)

## 2. Project Architecture 
![project-architecture](images/projec-architecture.png)

### AWS Infrastructure

| AWS Service | Configuration |
|---|---|
| VPC | project-vpc |
| Availability Zones | 2 |
| Public Subnets | 2 |
| Private Subnets | 2 |
| NAT Gateway | Regional |
| Internet Gateway | 1 |
| EC2 Instances | 2 |
| Database | Amazon RDS MariaDB |
| Frontend Server | React + Nginx |
| Backend Server | Node.js + PM2 |
| Monitoring | Dynatrace OneAgent |

### Application Architecture

- Frontend EC2: React application and Nginx.
- Backend EC2: Node.js and Express application.
- Database: Amazon RDS MariaDB.
- Monitoring: Dynatrace OneAgent on both EC2 instances.

---

# 3. AWS VPC Creation

## Step 1: Create VPC
![VPC-RESOURCE-MAP](images/vpc-resourcemap.png)
1. Log in to the AWS Management Console.
2. Search for **VPC**.
3. Open the VPC Dashboard.
4. Click **Your VPCs**.
5. Click **Create VPC**.
6. Under Resources to create, select **VPC and more**.

### Configure VPC
![VPC-CONFIGURATION](images/vpc-congiuration1.png)
![VPC-CONFIGURATION](images/vpc-configuration2.png)
| Setting | Value |
|---|---|
| Name tag | project-vpc |
| IPv4 CIDR | 10.0.0.0/16 |
| Number of AZs | 2 |
| Public Subnets | 2 |
| Private Subnets | 2 |
| NAT Gateway | Regional |
| VPC Endpoints | None (for this lab) |

7. Review the configuration.
8. Click **Create VPC**.

AWS will automatically create the selected VPC resources.

## Step 2: Verify Subnets

Navigate to:

**VPC → Subnets**

Verify that four subnets have been created.

| Subnet | Availability Zone | Type |
|---|---|---|
| Public Subnet 1 | AZ-1 | Public |
| Public Subnet 2 | AZ-2 | Public |
| Private Subnet 1 | AZ-1 | Private |
| Private Subnet 2 | AZ-2 | Private |

The public subnets are used for internet-facing resources, while private subnets are used for backend and database resources.

## Step 3: Configure Internet Gateway

Navigate to:

**VPC → Internet Gateways**

1. Verify that an Internet Gateway was created.
2. Select the Internet Gateway.
3. Check that it is attached to `project-vpc`.

The Internet Gateway provides internet connectivity to resources in public subnets through their route tables.

## Step 4: Configure NAT Gateway

Navigate to:

**VPC → NAT Gateways**

1. Verify that the Regional NAT Gateway was created.
2. Check its state.
3. Confirm that it is available.

The NAT Gateway allows resources in private subnets to access the internet for outbound connections, such as downloading packages and installing software.

It does not allow unsolicited inbound internet connections to private EC2 instances.

## Step 5: Verify Route Tables

Navigate to:

**VPC → Route Tables**

Check the public route table.

Expected routes:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

Check the private route table.

Expected routes:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Regional NAT Gateway |

Verify that:

- The public route table is associated with both public subnets.
- The private route table is associated with both private subnets.

---

# 4. Create Amazon RDS Database
![RDS](images/rds-configuration1.png)
Navigate to:

**AWS Console → RDS → Databases → Create database**

## Database Configuration

1. Select Standard create.
2. Choose MYSQL as the database engine.
3. Select the required database version.
4. Configure the database identifier.
![RDS-CONFIG](images/RDS-configuration2.png)
| Setting | Value |
|---|---|
| Engine | MYSQL |
| DB Identifier | react-node-db |
| Master Username | admin |
| Master Password | Your secure password |
| VPC | project-vpc |
| Public Access | No |
| Port | 3306 |

## Network Configuration

1. Select `project-vpc`.
2. Create or select a DB subnet group.
3. Include private subnets from both Availability Zones.
4. Select the RDS security group.
5. Keep public accessibility disabled.

Click **Create database**.

**Security recommendation:** Allow inbound MySQL/MariaDB traffic on port 3306 only from the backend EC2 security group.

Wait until the RDS status becomes Available.

Copy the RDS endpoint for backend configuration.

---


###  Security Group 
FOR TESTING PUROPOSE WE ARE ALLOWING ALL-

| Type | Port | Source |
|---|---|---|
| all-traffic | 3306 | launch-wizard-1 |

**Important:** For temporary testing, avoid allowing All Traffic from `0.0.0.0/0`. It exposes your instances and database to unnecessary security risks.

---

# 6. Launch Two EC2 Instances

Navigate to:

**EC2 → Instances → Launch Instances**

Create two EC2 instances.

## Frontend EC2
![ec2-instance](images/frontend-create.png)
![ec2-instance](images/EC2-configuration.png)
| Setting | Value |
|---|---|
| Name | Frontend-Server |
| AMI | Amazon Linux |
| Instance Type | t3.micro |
| VPC | project-vpc |
| Subnet | Private Subnet 2 |
| Security Group | launch-wizard1 |
| Key Pair | Same project key pair |


## Backend EC2
![ec2-instance](images/EC2-configuration.png)
![ec2-instance](images/EC2-configuration3.png)
| Setting | Value |
|---|---|
| Name | Backend-Server |
| AMI | Amazon Linux |
| Instance Type | t3.micro |
| VPC | project-vpc |
| Subnet | Private Subnet 1 |
| Security Group | launch-wizard-1 |
| Key Pair | Create or select RSA key pair |

ALL SERVER RUNNING 
![RUNNIGN-SERVER](images/all-ec2-running.png)

Download the RSA private key to your laptop and keep it secure.

**Important:** Both instances are in private subnets in this configuration. Use AWS Systems Manager Session Manager, a bastion host, or another approved private access method to connect. To make the website accessible to public users, configure a public Application Load Balancer or an appropriate public entry point.

---

# 7. Create Target Group and Application Load Balancer

## Step 1: Create Target Group
![TG-CREATE](images/TG-configuration1.png)
1. Open the **AWS Management Console**.
2. Search for **EC2**.
3. In the left navigation pane, select **Target Groups** under **Load Balancing**.
4. Click **Create target group**.
5. Configure the target group:
![tg-confi](images/TG-configuration2.png)
| Setting | Value |
|---|---|
| Target type | Instances |
| Target group name | MY-TG |
| VPC | project-(opt-authentication) |

6. Select the frontend EC2 instance as the registered target.
7. Click **Include as pending below**.
8. Review the configuration and create the target group.

## Step 2: Create Application Load Balancer
![CREATE-LB](images/lb-configuration.png)
1. In the EC2 console, select **Load Balancers** under **Load Balancing**.
2. Click **Create Load Balancer**.
3. Select **Application Load Balancer**.
4. Configure the load balancer:
![lb-confi](images/ALB-configuration2.png)
| Setting | Value |
|---|---|
| Load Balancer name | my-LB |
| Scheme | Internet-facing |
| VPC | project-(opt-authentication) |
| Availability Zones | Select the required Availability Zones |
| Subnets | Select the public subnet in each selected Availability Zone |
| Target group | MY-TG |

5. Review the configuration.
6. Click **Create load balancer**.

The Application Load Balancer receives internet traffic and forwards requests to the registered frontend EC2 instance through the `MY-TG` target group.

---

# 8. Backend EC2 Configuration

Connect to the backend EC2 instance.

## Step 1: Install Git

```bash
sudo yum install git -y
```

## Step 2: Clone GitHub Repository

```bash
git clone https://github.com/Divyans1h/3-tier-Author-book.git

cd 3-tier-Author-book/backend
```

## Step 3: Install MariaDB Client

```bash
sudo dnf install mariadb105 -y
```

The RDS database is managed by AWS. A local MariaDB server is not required.

## Step 4: Configure Database Credentials

Navigate to the configuration directory:

```bash
cd configs
```

Open the database configuration:

```bash
vi db.js
```

Configure:

- RDS Endpoint
- Database Username
- Database Password
- Database Name
- Database Port

Use your actual RDS credentials.

Never upload database passwords to GitHub.

## Step 5: Import Database Schema

Navigate to the backend directory:

```bash
cd ~/3-tier-Author-book/backend
```

Import the database schema:

```bash
mysql -h <RDS_ENDPOINT> -u admin -p < db.sql
```

Enter the RDS password when prompted.

## Step 6: Verify Database

Connect to RDS:

```bash
mysql -h <RDS_ENDPOINT> -u admin -p
```

Check databases:

```sql
SHOW DATABASES;
```

Expected database:

```text
react_node_app
```

Exit:

```sql
EXIT;
```

---

# 8. Backend Application Deployment

## Step 1: Install Node.js

```bash
sudo dnf install nodejs -y
```

Verify:

```bash
node -v
npm -v
```

## Step 2: Install Dependencies

```bash
cd ~/3-tier-Author-book/backend

npm install
```

## Step 3: Install PM2

```bash
sudo npm install -g pm2
```

## Step 4: Start Backend Application

```bash
pm2 start server.js --name divyansh
```

Check status:

```bash
pm2 status
```

## Step 5: Configure PM2 Startup

```bash
pm2 startup
```

Run the additional command generated by PM2.

Save the process list:

```bash
pm2 save
```

Check:

```bash
pm2 status
```

---

# 9. Frontend EC2 Configuration

Connect to the frontend EC2 instance.

## Step 1: Install Git

```bash
sudo yum install git -y
```

## Step 2: Clone GitHub Repository

```bash
git clone https://github.com/Divyans1h/3-tier-Author-book.git

cd 3-tier-Author-book/frontend
```

## Step 3: Install Node.js

```bash
sudo dnf install nodejs -y
```

Verify:

```bash
node -v
npm -v
```

## Step 4: Configure Frontend Environment

Open `.env`:

```bash
vi .env
```

Configure the API URL:

```env
VITE_API_URL=/api
```

This allows the frontend to communicate with the backend through Nginx.

## Step 5: Install Dependencies and Build

```bash
npm install

npm run build
```

## Step 6: Install Nginx

```bash
sudo yum install nginx -y
```

Start and enable Nginx:

```bash
sudo systemctl start nginx

sudo systemctl enable nginx
```

## Step 7: Deploy Frontend Build

```bash
sudo cp -r dist/* /usr/share/nginx/html/
```

---

# 10. Nginx Reverse Proxy Configuration

Nginx handles frontend requests and forwards API requests to the backend EC2 instance.

Open the separate configuration file:

```bash
sudo vi /etc/nginx/conf.d/reverse-proxy.conf
```

Add:

```nginx
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    # Backend API Reverse Proxy
    location /api/ {
        proxy_pass http://<BACKEND_PRIVATE_IP>;

        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # React Frontend
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Replace `<BACKEND_PRIVATE_IP>` with the private IP address of the backend EC2 instance.

**Important:** Do not add a trailing slash after the backend IP in `proxy_pass`. This preserves the `/api` prefix required by the Express backend.

Check for duplicate Nginx server blocks before enabling this configuration.

Test configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Check service:

```bash
sudo systemctl status nginx
```

## Test API Connectivity

```bash
curl -i http://localhost/api/books

curl -i http://localhost/api/authors
```

Expected response:

```text
HTTP/1.1 200 OK
Content-Type: application/json
```
THIS IS WEBSITE HOME PAGE
![home-page](images/HOME-page.png)

THIS IS BOOK PAGE OF WEBSITE HERE WE CAN ADD BOOKS
![BOOKS](images/adding-book-page.png)

HERE WE ARE ADDING BOOK PAGE
![BOOK-PAGE-ADD](images/adding-book-page.png)

DISPLAY OF BOOK PAGE WE ADDED
![BOOK-PAGE-showing](images/showing%20add%20page.png)
---

# 11. Dynatrace OneAgent Installation

Dynatrace is used to monitor both frontend and backend EC2 instances.

## Step 1: Open Dynatrace Dashboard

1. Log in to the Dynatrace website.
2. Open the left-side navigation menu.

![infrastructure & operations](images/Screenshot%202026-12-09%20at%204.53.14 PM.png)
3. Select **Infrastructure & Operations**.
4. Navigate to **Hosts**.
5. Click the **Install OneAgent** button.
![insall one agesnt](images/Screenshot%202026-12-09%20at%204.55.18 PM.png)

## Step 2: Configure OneAgent Installation

In the Install OneAgent window, select:

| Setting | Value |
|---|---|
| Deployment Type | Linux |
| Monitoring Mode | Infrastructure Monitoring |

Click Next.


![token](images/Screenshot%202026-12-09%20at%204.58.21 PM.png)
Generate the required installation token.

## Step 3: Download OneAgent

Run the Dynatrace-generated download command on the backend EC2 instance.

Example command:

```bash
wget -O Dynatrace-OneAgent-Linux.sh \
"https://<YOUR_DYNATRACE_ENVIRONMENT>/api/v1/deployment/installer/agent/unix/default/version/latest?arch=x86" \
--header="Authorization: Bearer <PLATFORM-TOKEN>"
```

Use the actual download URL and token generated by your Dynatrace environment.

Repeat the process on the frontend EC2 instance.

## Step 4: Verify Installer Signature

Download the Dynatrace root certificate:

```bash
wget https://ca.dynatrace.com/dt-root.cert.pem
```

Verify the downloaded installer signature using the signature file and verification instructions supplied by Dynatrace.

For a signed installer in the multipart format:

```bash
(
echo 'Content-Type: multipart/signed; protocol="application/x-pkcs7-signature"; micalg="sha-256"; boundary="--SIGNED-INSTALLER"'
echo
echo
echo '----SIGNED-INSTALLER'
cat Dynatrace-OneAgent-Linux.sh
) | openssl cms -verify -CAfile dt-root.cert.pem > /dev/null
```

Use the matching signed installer and verification format from your Dynatrace environment.

## Step 5: Install OneAgent

Follow the installation command displayed in the Dynatrace dashboard.

Repeat on both servers:

- Backend EC2
- Frontend EC2

## Step 6: Verify Hosts

Open:

**Dynatrace → Infrastructure & Operations → Hosts**

You should be able to see both EC2 hosts after successful installation and connection.

Check the host details and monitoring status.

---

# 12. Dynatrace Log Monitoring

Dynatrace can be used to investigate application logs from both EC2 instances.
![open-logs](images/Screenshot%202026-12-09%20at%206.04.18 PM.png)
## Step 1: Open Logs

1. Log in to Dynatrace.
2. Open the left-side navigation menu.
3. Select **Logs**.
4. Open the log viewer.

## Step 2: Filter Logs by Host

Use the `host.name` attribute to identify logs from a specific EC2 instance.

Example:

```text
host.name = Backend-Server
```

You can also filter:

```text
host.name = Frontend-Server
```

This helps separate frontend and backend logs.

## Step 3: Check Log Source

Use the `log.source` attribute to identify where the logs originate.

For example, check logs generated by the Node.js application and PM2.

The log viewer will display the logs that have been collected and ingested by Dynatrace.

**Note:** OneAgent installation alone does not guarantee that every application log file is collected. Configure log monitoring for the required log paths if they are not appearing.

---

# 13. Backend PM2 Logs

PM2 stores application logs in:

```bash
~/.pm2/logs/
```

Navigate:

```bash
cd ~/.pm2/logs/
```

List logs:

```bash
ls -l
```

## View Application Output Logs

```bash
cat divyansh-out.log
```

## View Application Error Logs

```bash
cat divyansh-error.log
```

## View Live Logs

```bash
pm2 logs divyansh
```

View only errors:

```bash
pm2 logs divyansh --err
```

## Check Application Status

```bash
pm2 status
```

Stop application:

```bash
pm2 stop divyansh
```

Restart application:

```bash
pm2 restart divyansh
```

---

# 14. Troubleshooting

### Database Connection Failed

Check:

- RDS endpoint.
- Database username and password.
- Database name.
- RDS security group.
- Backend-to-RDS network connectivity.
- Database port 3306.

### Backend Application Not Running

```bash
pm2 status

pm2 logs divyansh

cat ~/.pm2/logs/divyansh-error.log
```

### Frontend API Not Working

Check `.env`:

```env
VITE_API_URL=/api
```

Rebuild:

```bash
npm install

npm run build

sudo cp -r dist/* /usr/share/nginx/html/
```

### Nginx 404 Error

Check configuration:

```bash
sudo nginx -t

sudo cat /etc/nginx/conf.d/reverse-proxy.conf
```

Check logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

Test API:

```bash
curl -i http://localhost/api/books
```

### Dynatrace Logs Not Visible

Check:

1. OneAgent installation status.
2. Host availability in Dynatrace.
3. Log monitoring configuration.
4. Correct log file paths.
5. `host.name` and `log.source` filters.
6. Log ingestion and permissions.

---

# 15. Project Outcome

Successfully deployed a full-stack application using AWS 3-tier architecture.

### Key Implementations

- Created a VPC with two Availability Zones.
- Configured two public and two private subnets.
- Configured a Regional NAT Gateway.
- Deployed frontend and backend EC2 instances.
- Created a private Amazon RDS MariaDB database.
- Connected the Node.js backend to RDS.
- Managed the backend using PM2.
- Deployed the React frontend using Nginx.
- Configured Nginx reverse proxy.
- Installed Dynatrace OneAgent on both EC2 instances.
- Monitored infrastructure and application logs.
- Troubleshot application errors using PM2 and Dynatrace.

---

## Author

**Divyansh Verma**

Cloud & DevOps Enthusiast

**Technologies:** AWS | VPC | EC2 | RDS | NAT Gateway | Linux | React | Node.js | MariaDB | Nginx | PM2 | Dynatrace

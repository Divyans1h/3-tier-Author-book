# Project 2: AWS 3-Tier Architecture with React, Node.js, RDS & Dynatrace

## Project Overview

This project demonstrates the deployment of a full-stack application using a 3-tier architecture on AWS.

The application uses React for the frontend, Node.js and Express.js for the backend, and Amazon RDS (MariaDB) for database management.

Nginx is configured as a reverse proxy to route API requests from the frontend to the backend. Dynatrace is integrated for infrastructure monitoring, application monitoring, and log analysis.

## Architecture

### AWS Infrastructure

- Amazon VPC
- 3 Subnets
- 2 EC2 Instances (Frontend and Backend)
- Amazon RDS (MariaDB)
- NAT Gateway (Zonal)
- Public and Private Route Tables
- Security Groups
- Nginx Reverse Proxy

### Application Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Database | Amazon RDS (MariaDB) |
| Web Server | Nginx |
| Process Manager | PM2 |
| Monitoring | Dynatrace |
| Cloud Platform | AWS |

---

# 1. AWS Infrastructure Setup

## Step 1: Create VPC

1. Create a new VPC.
2. Create 3 subnets.
3. Configure the required public and private subnets.
4. Create an Internet Gateway.
5. Attach the Internet Gateway to the VPC.

## Step 2: Create RDS Database

1. Open Amazon RDS.
2. Create a MariaDB database.
3. Configure the database username and password.
4. Select the VPC.
5. Configure the DB subnet group and security group.
6. Configure public accessibility according to your lab requirements.

**Security recommendation:** For production, keep RDS private and allow database access only from the backend security group.

## Step 3: Launch EC2 Instances

Create two EC2 instances:

**Backend EC2**
- AMI: Amazon Linux
- Instance type: t2.medium
- Select the project VPC.
- Select the backend subnet.
- Configure the backend security group.

**Frontend EC2**
- AMI: Amazon Linux
- Instance type: t2.medium
- Select the project VPC.
- Select the frontend subnet.
- Configure the frontend security group.

Download the RSA key pair to your laptop and keep it secure.

## Step 4: Configure NAT Gateway

1. Create a NAT Gateway.
2. Select the Zonal option.
3. Allocate an Elastic IP.
4. Create a private route table.
5. Add a route:

```text
Destination: 0.0.0.0/0
Target: NAT Gateway
```

6. Associate the private route table with the private subnet that needs outbound internet access.

The public subnet should use the Internet Gateway as its default route.

---

# 2. Backend EC2 Configuration

Connect to the backend EC2 instance using SSH.

## Step 1: Install Git

```bash
sudo yum install git -y
```

## Step 2: Clone the Project

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>

cd <PROJECT_DIRECTORY>
```

## Step 3: Install MariaDB Client

```bash
sudo yum install mariadb105-server -y
```

For an Amazon RDS database, you only need the MariaDB client to connect remotely. A local MariaDB server is not required.

## Step 4: Configure Database Credentials

Navigate to the backend configuration directory:

```bash
cd backend/configs
```

Open the database configuration file:

```bash
vi db.js
```

Update the database configuration with your actual RDS credentials:

- RDS Endpoint
- Database Username
- Database Password
- Database Name
- Database Port

Save the file.

**Important:** Never upload actual database credentials to GitHub. Use environment variables or a secrets manager for production.

## Step 5: Import Database Schema

Navigate to the backend directory:

```bash
cd ~/project/backend
```

Import the database schema into RDS:

```bash
mysql -h <RDS_ENDPOINT> -u admin -p < db.sql
```

Enter the database password when prompted.

## Step 6: Verify Database

Connect to RDS:

```bash
mysql -h <RDS_ENDPOINT> -u admin -p
```

Enter the password.

Check available databases:

```sql
SHOW DATABASES;
```

You should see:

```text
react_node_app
```

Exit MySQL:

```sql
EXIT;
```

---

# 3. Backend Application Deployment

## Step 1: Install Node.js

```bash
sudo dnf install nodejs -y
```

Verify installation:

```bash
node -v
npm -v
```

## Step 2: Install Dependencies

```bash
cd ~/project/backend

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

Check application status:

```bash
pm2 status
```

## Step 5: Configure PM2 Startup

```bash
pm2 startup
```

Run the additional command printed by PM2 with sudo.

Save the PM2 process list:

```bash
pm2 save
```

Verify:

```bash
pm2 status
```

---

# 4. Frontend EC2 Configuration

Connect to the frontend EC2 instance using SSH.

## Step 1: Install Git

```bash
sudo yum install git -y
```

## Step 2: Clone the Project

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>

cd <PROJECT_DIRECTORY>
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

Navigate to the frontend directory:

```bash
cd frontend
```

Open the environment file:

```bash
vi .env
```

Configure the API URL:

```env
VITE_API_URL=/api
```

Using `/api` allows the frontend to communicate with the backend through the Nginx reverse proxy.

## Step 5: Install Dependencies and Build

```bash
npm install

npm run build
```

## Step 6: Install Nginx

```bash
sudo yum install nginx -y
```

Start Nginx:

```bash
sudo systemctl start nginx

sudo systemctl enable nginx
```

## Step 7: Deploy Frontend Build

Copy the generated frontend files to the Nginx web directory:

```bash
sudo cp -r dist/* /usr/share/nginx/html/
```

---

# 5. Nginx Reverse Proxy Configuration

Nginx is used to serve the React frontend and forward API requests to the backend EC2 instance.

Open the separate Nginx configuration file:

```bash
sudo vi /etc/nginx/conf.d/reverse-proxy.conf
```

Add the following configuration:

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

Replace `<BACKEND_PRIVATE_IP>` with the private IP address of your backend EC2 instance.

**Important:** The backend API routes use `/api/books` and `/api/authors`. Therefore, the `proxy_pass` URL does not have a trailing slash after the backend IP. This preserves the `/api` prefix.

Nginx loads configuration files from `/etc/nginx/conf.d/` automatically.

Before using this server block, ensure there is no conflicting default server block listening on port 80 with the same server name.

## Step 8: Test Nginx Configuration

```bash
sudo nginx -t
```

If the configuration test is successful:

```bash
sudo systemctl reload nginx
```

Check Nginx status:

```bash
sudo systemctl status nginx
```

## Step 9: Test API Connectivity

Test the backend API through Nginx:

```bash
curl -i http://localhost/api/books

curl -i http://localhost/api/authors
```

Expected response:

```text
HTTP/1.1 200 OK
Content-Type: application/json
```

Open the frontend EC2 public IP in your browser to access the application.

---

# 6. Dynatrace Monitoring Setup

Dynatrace is used to monitor both EC2 instances and collect application logs.

## Step 1: Install Dynatrace OneAgent

1. Log in to the Dynatrace dashboard.
2. Navigate to the deployment or OneAgent installation section.
3. Select Linux as the operating system.
4. Generate the installation command and token.
5. Connect to the backend EC2 instance.
6. Execute the installation command.
7. Repeat the installation process on the frontend EC2 instance.

Use the installation command and verification instructions provided by your Dynatrace environment.

## Step 2: Verify EC2 Instances

Open the Dynatrace dashboard.

Verify that both EC2 instances are visible:

- Frontend EC2
- Backend EC2

Check infrastructure monitoring and host availability.

## Step 3: Monitor Application Logs

Navigate to the Dynatrace Logs section.

Check the available application logs.

You can investigate:
- Application errors
- Backend failures
- Database connection problems
- API request failures
- Application startup issues

---

# 7. Backend Application Log Monitoring

PM2 stores application logs in the `.pm2/logs` directory.

## Step 1: Navigate to PM2 Logs

```bash
cd ~/.pm2/logs/
```

List available logs:

```bash
ls -l
```

## Step 2: Check Application Output Logs

```bash
cat divyansh-out.log
```

View live logs:

```bash
pm2 logs divyansh
```

## Step 3: Check Application Error Logs

```bash
cat divyansh-error.log
```

View live error logs:

```bash
pm2 logs divyansh --err
```

## Step 4: Check PM2 Status

```bash
pm2 status
```

Stop the application if required:

```bash
pm2 stop divyansh
```

Restart the application:

```bash
pm2 restart divyansh
```

---

# 8. Troubleshooting

### Issue 1: Database Connection Failed

Possible reasons:
- Incorrect RDS endpoint.
- Incorrect database username or password.
- Incorrect database name.
- RDS security group does not allow backend EC2 access.
- Incorrect database port.

Check the database configuration and verify connectivity.

### Issue 2: Backend Application Not Running

Check PM2:

```bash
pm2 status
```

Check application logs:

```bash
pm2 logs divyansh
```

Check error logs:

```bash
cat ~/.pm2/logs/divyansh-error.log
```

### Issue 3: Frontend API Not Working

Check the frontend environment file:

```bash
cat frontend/.env
```

Expected:

```env
VITE_API_URL=/api
```

Rebuild the frontend after changing environment variables:

```bash
npm install
npm run build
sudo cp -r dist/* /usr/share/nginx/html/
```

Check Nginx:

```bash
sudo nginx -t
sudo systemctl status nginx
```

### Issue 4: Nginx 404 Error

Check the reverse proxy configuration:

```bash
sudo cat /etc/nginx/conf.d/reverse-proxy.conf
```

Check Nginx logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

Test API:

```bash
curl -i http://localhost/api/books
```

### Issue 5: Application Logs in Dynatrace

If application logs are not visible:

1. Verify OneAgent status.
2. Check log collection configuration.
3. Verify the application log file path.
4. Check Dynatrace log monitoring settings.

---

# 9. Important Deployment Commands

### Backend

```bash
cd ~/project/backend

npm install

pm2 start server.js --name divyansh

pm2 status

pm2 logs divyansh

pm2 save
```

### Frontend

```bash
cd ~/project/frontend

npm install

npm run build

sudo cp -r dist/* /usr/share/nginx/html/

sudo nginx -t

sudo systemctl reload nginx
```

---

# 10. Project Outcome

Successfully deployed a full-stack application using AWS 3-tier architecture.

Key implementation areas:

- Created AWS VPC and subnet architecture.
- Deployed separate frontend and backend EC2 instances.
- Configured Amazon RDS MariaDB.
- Connected the backend application to RDS.
- Used PM2 to manage the Node.js application.
- Deployed the React frontend using Nginx.
- Configured Nginx reverse proxy for backend API communication.
- Integrated Dynatrace for infrastructure and application monitoring.
- Investigated application errors using PM2 logs and Dynatrace.

---

## Author

**Divyansh Verma**

Cloud & DevOps Enthusiast

Technologies: AWS | Linux | Node.js | React | MariaDB | Nginx | PM2 | Dynatrace

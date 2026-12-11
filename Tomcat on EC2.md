# Tomcat on EC2 – Deploying a Web Application

## Project Overview

This project demonstrates how to install and configure Apache Tomcat on an AWS EC2 instance running Amazon Linux 2023.

The setup is performed manually using Linux commands. Java 17 is installed, Apache Tomcat is configured to run as a dedicated Linux user and managed using systemd. Finally, a sample web application is deployed and accessed through the EC2 public IP.

## Goal

- Launch an AWS EC2 instance.
- Install Java 17 and Apache Tomcat manually.
- Configure Tomcat with a dedicated Linux user.
- Run Tomcat as a systemd service.
- Deploy a sample web application.
- Access the hosted application through a web browser.

## Technologies Used

- AWS EC2
- AWS Security Groups
- Amazon Linux 2023
- Java 17 (Amazon Corretto)
- Apache Tomcat 10.1
- Linux User and Group Management
- systemd
- SSH
- HTML, CSS and JavaScript / Java WAR application

## Architecture

```text
User (Browser)
      |
      v
   Internet
      |
      v
AWS EC2 Instance
(Amazon Linux 2023)
      |
      v
 Apache Tomcat
    Port 8080
      |
      v
 Web Application
```

![Architecture](docs/architecture.png)

## 1. EC2 Instance Setup

Launch an EC2 instance with the following configuration:

| Setting       | Value                                          |
| ------------- | ---------------------------------------------- |
| AMI           | Amazon Linux 2023                              |
| Instance Type | t2.micro (check current Free Tier eligibility) |
| Key Pair      | Your own key pair                              |
| Storage       | 8 GB gp3                                       |

### Security Group Configuration

Configure the following inbound rules:

| Type       | Port | Source          | Purpose              |
| ---------- | ---: | --------------- | -------------------- |
| SSH        |   22 | My IP           | Remote server access |
| Custom TCP | 8080 | My IP (testing) | Tomcat web access    |

For public access to the website, port 8080 can be opened to `0.0.0.0/0` if required. Restrict it when public access is not necessary.

### Connect to EC2

```bash
ssh -i <your-key>.pem ec2-user@<public-ip>
```

## 2. Update Linux Packages and Install Java 17

Update the system packages:

```bash
sudo dnf update -y
```

Install Java 17 (Amazon Corretto):

```bash
sudo dnf install java-17-amazon-corretto -y
```

Verify Java installation:

```bash
java -version
```

Check the Java compiler:

```bash
javac -version
```

Find the Java installation path:

```bash
readlink -f $(which java)
ls /usr/lib/jvm/
```

## 3. Download and Install Apache Tomcat

Navigate to the temporary directory:

```bash
cd /tmp
```

Download Apache Tomcat 10.1 from the official Apache download page.

Official download page:

https://tomcat.apache.org/download-10.cgi

Download the currently available Tomcat 10.1 version. Replace the version below with the actual version selected:

```bash
wget https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.XX/bin/apache-tomcat-10.1.XX.tar.gz
```

Create the Tomcat installation directory:

```bash
sudo mkdir -p /opt/tomcat
```

Extract the downloaded archive:

```bash
sudo tar -xzf apache-tomcat-10.1.XX.tar.gz -C /opt/tomcat --strip-components=1
```

Verify the extracted files:

```bash
ls /opt/tomcat
```

## 4. Create Tomcat User and Configure Permissions

Create a dedicated Tomcat user:

```bash
sudo useradd -r -s /sbin/nologin tomcat
```

Change ownership of the Tomcat directory:

```bash
sudo chown -R tomcat:tomcat /opt/tomcat
```

Give execution permissions to Tomcat scripts:

```bash
sudo chmod +x /opt/tomcat/bin/*.sh
```

Verify ownership:

```bash
ls -ld /opt/tomcat
```

## 5. Configure Tomcat as a systemd Service

Create a systemd service file:

```bash
sudo vi /etc/systemd/system/tomcat.service
```

Add the following configuration:

```ini
[Unit]
Description=Apache Tomcat
After=network.target

[Service]
Type=forking
User=tomcat
Group=tomcat

Environment="JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto"
Environment="CATALINA_HOME=/opt/tomcat"
Environment="CATALINA_BASE=/opt/tomcat"

ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh

Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Save and exit the file.

**Note:** Verify the actual Java installation directory using `ls /usr/lib/jvm/`. Update `JAVA_HOME` if the directory differs.

### Reload systemd

```bash
sudo systemctl daemon-reload
```

### Start Tomcat

```bash
sudo systemctl start tomcat
```

### Enable Tomcat at Boot

```bash
sudo systemctl enable tomcat
```

### Check Tomcat Status

```bash
sudo systemctl status tomcat
```

Other useful service commands:

```bash
sudo systemctl stop tomcat
sudo systemctl restart tomcat
sudo systemctl is-enabled tomcat
```

## 6. Access Tomcat Through Browser

Open your browser and enter:

```text
http://<EC2-Public-IP>:8080
```

The Apache Tomcat welcome page should appear.

Verify that Tomcat is listening on port 8080:

```bash
sudo ss -tulnp | grep 8080
```

## 7. Deploy the Sample Web Application

### Option A: Deploy a Java WAR Application

Copy your WAR file from your local machine to the EC2 instance:

```bash
scp -i <your-key>.pem app/sample.war ec2-user@<public-ip>:/tmp/
```

Move the WAR file to the Tomcat webapps directory:

```bash
sudo mv /tmp/sample.war /opt/tomcat/webapps/
```

Change ownership:

```bash
sudo chown tomcat:tomcat /opt/tomcat/webapps/sample.war
```

Tomcat automatically deploys the WAR file when automatic deployment is enabled.

Access the application:

```text
http://<EC2-Public-IP>:8080/sample
```

### Option B: Deploy a Static HTML Website

If using a free HTML, CSS and JavaScript website template:

Create the ROOT application directory:

```bash
sudo mkdir -p /opt/tomcat/webapps/ROOT
```

Copy your extracted website files into the ROOT directory, preserving their folder structure.

Example:

```bash
sudo cp -r /tmp/website-template/. /opt/tomcat/webapps/ROOT/
```

Set the correct ownership:

```bash
sudo chown -R tomcat:tomcat /opt/tomcat/webapps/ROOT
```

Access your website:

```text
http://<EC2-Public-IP>:8080/
```

**Note:** Choose either WAR deployment or static website deployment depending on the application you want to host.

## 8. Verification and Testing

Verify the following:

- Java 17 is installed successfully.
- Apache Tomcat is installed and running.
- Tomcat runs under the dedicated Linux user.
- systemd service starts successfully.
- Tomcat is accessible through port 8080.
- The deployed application loads successfully in the browser.
- Tomcat starts automatically after an EC2 reboot.

Useful commands:

```bash
java -version
```

```bash
ps -ef | grep tomcat
```

```bash
sudo systemctl status tomcat
```

```bash
sudo ss -tulnp | grep 8080
```

## 9. Troubleshooting

| Issue                     | Possible Solution                                     |
| ------------------------- | ----------------------------------------------------- |
| Website not loading       | Check EC2 Security Group inbound rules and port 8080. |
| Tomcat service fails      | Check systemd logs using journalctl.                  |
| Incorrect Java version    | Verify JAVA_HOME and Java installation path.          |
| Permission denied         | Verify Tomcat directory ownership and permissions.    |
| Application not deploying | Check WAR file placement and Tomcat logs.             |

### Check systemd logs

```bash
sudo journalctl -u tomcat -xe
```

### Check Tomcat application logs

```bash
sudo tail -f /opt/tomcat/logs/catalina.out
```

## 10. What I Learned

- Launching and configuring an AWS EC2 instance.
- Managing Linux users, groups and permissions.
- Installing Java 17 using Amazon Corretto.
- Downloading and configuring Apache Tomcat manually.
- Running Tomcat as a dedicated non-root Linux user.
- Configuring and managing systemd services.
- Deploying Java WAR applications and static websites.
- Configuring AWS Security Groups for web access.
- Troubleshooting application and service issues using Linux logs.

## 11. Cleanup

To avoid unnecessary AWS charges:

- Stop or terminate the EC2 instance when it is no longer required.
- Delete unused EBS volumes and snapshots if appropriate.
- Delete unused security groups and key pairs if no longer needed.

**Important:** Terminating an EC2 instance may delete its associated storage depending on the volume's termination settings. Back up any important project files before cleanup.

## Author

**Anisha Anil Shelar**

GitHub: https://github.com/anishashelar

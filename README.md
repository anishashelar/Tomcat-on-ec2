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

````

![Architecture](docs/architecture.png)

## 1. EC2 Instance Setup

Launch an EC2 instance with the following configuration:

| Setting       | Value                                          |
| ------------- | ---------------------------------------------- |
| AMI           | Amazon Linux 2023                              |
| Instance Type | t3.micro (Free Tier ) |
| Key Pair      | mumbai-keypair                             |
| Storage       | 8 GB gp3                                       |

### Security Group Configuration

Configure the following inbound rules:

| Type       | Port | Source          | Purpose              |
| ---------- | ---: | --------------- | -------------------- |
| SSH        |   22 | My IP           | Remote server access |
| http       | 80   | My IP (testing) | Tomcat web access    |


### Connect to EC2

```bash
By using keypair and public IP
````

## 2. Update Linux Packages and Install Java 17

Update the system packages:

```bash
yum update -y
```

Install Java 17 :

```bash
yum install java-17* -y
```

Verify Java installation:

```bash
java --version
```

## 3. Create Tomcat user and group

```bash
grupadd --system tomcat
useradd -d /usr/share/tomcat -r -s /bin/false -g tomcat tomcat
```

## 4. Download and Install Apache Tomcat

````bash

Download Apache Tomcat 11 from the official Apache download page.

Official download page:

https://dlcdn.apache.org/tomcat/tomcat-11/v11.0.30/bin/apache-tomcat-11.0.30.tar.gz

Download the currently available Tomcat 11 version.

```bash
wget https://dlcdn.apache.org/tomcat/tomcat-11/v11.0.30/bin/apache-tomcat-11.0.30.tar.gz
````

Extract the downloaded archive:

```bash
 tar -xvzf apache-tomcat-11.0.30.tar.gz -C /usr/share
 rm -rvf apache-tomcat-11.0.30.tar.gz
```

Create Softlink or short link:

```bash
ln -s /usr/share/apache-tomcat-11.0.30/ /usr/share/tomcat
```

## 5. Update the directory Permissions

Change ownership of the Tomcat directory:

```bash
chown -R tomcat:tomcat /usr/share/tomcat
chown -R tomcat:tomcat /usr/share/apache-tomcat-11.0.30
```

## 6. Configure Tomcat as a systemd Service

Create a systemd service file:

```bash
 vee /etc/systemd/system/tomcat.service<<EOF
```

Add the following configuration:

````ini
[Unit]
Description=Tomcat Server
After=syslog.target network.target

[Service]
Type=forking
User=tomcat
Group=tomcat

Environment=JAVA_HOME=/usr/lib/jvm/jre
Environment= 'JAVA_OPTS=-Djava.awt.headless=true'
Environment=CATALINA_HOME=/usr/share/tomcat
Environment=CATALINA_BASE=/usr/share/tomcat
Environment=CATALINA_PID=/usr/share/tomcat/temp/tomcat.pid
Environment= 'CATALINA_opts=-Xms512M -Xmx1024M'

ExecStart=/usr/share/tomcat/bin/Catalina.sh start
ExecStop=/usr/share/tomcat/bin/Catalina.sh stop


[Install]
WantedBy=multi-user.target
EOF
### Reload systemd

```bash
systemctl daemon-reload
````

### Start Tomcat

```bash
systemctl start tomcat
```

### Enable Tomcat at Boot

```bash
systemctl enable tomcat
```

### Check Tomcat Status

```bash
systemctl status tomcat
```

Other useful service commands:

```bash
systemctl stop tomcat
systemctl restart tomcat
systemctl is-enabled tomcat
```

## 7. Access Tomcat Through Browser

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

## Author

**Anisha Anil Shelar**

GitHub: https://github.com/anishashelar

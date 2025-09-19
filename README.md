# Jenkins CI/CD Pipeline for DevOps Tooling Website

## Project Overview
This project demonstrates the implementation of a complete CI/CD pipeline using Jenkins to automate the deployment of a DevOps tooling website from GitHub to an NFS server. The solution provides automated code deployment, webhook integration, and SSH-based file transfer to ensure seamless updates across multiple web servers.

## Architecture Components

### Infrastructure Setup
- **1 Jenkins Server** (Ubuntu) - CI/CD automation server running in Docker
- **1 NFS Server** (Amazon Linux) - Centralized storage for web application files
 
- **SSH Key Authentication** - Secure communication between Jenkins and NFS server

## Implementation Steps

### 1. Jenkins Server Setup

#### Install Docker and Jenkins
Launch Ubuntu EC2 instance and install Jenkins using Docker:

![Jenkins Server Setup](screenshots/jenkins-server-Screenshot%202025-09-19%20030557.png)

#### Configure Security Group
Configure security group to allow Jenkins traffic on port 8080:

![Security Group Configuration](screenshots/security-group-8080-Screenshot%202025-09-19%20031921.png)

#### Access Jenkins Frontend
Access Jenkins web interface and complete initial setup:

![Jenkins Frontend](screenshots/jenkins-fronpage-Screenshot%202025-09-19%20032124.png)

### 2. Jenkins Plugin Installation

#### Install Required Plugins
Install essential plugins for Git integration and SSH deployment:

#### Install Publish Over SSH Plugin
Configure SSH deployment capabilities:

![Publish Over SSH Installation](screenshots/publish-over-ssh-installing-Screenshot%202025-09-19%20061657.png)

### 3. Jenkins Configuration

#### Jenkins Dashboard
Main dashboard showing available jobs and build status:

![Jenkins Dashboard](screenshots/jenkins-dashboard-Screenshot%202025-09-19%20033042.png)
#### Create Git Credentials
Configure Jenkins credentials for GitHub repository access:

![Creating Jenkins Credentials for Git](screenshots/creating-jenkin-crendentials-for-git-Screenshot%202025-09-19%20035836.png)

#### Add SSH Private Key
Configure SSH private key for NFS server authentication:

![Adding SSH Private Key](screenshots/adding%20ssh-private-key-Screenshot%202025-09-19%20063814.png)

### 4. Job Creation and Configuration

#### Create Freestyle Project
Set up new Jenkins job for automated deployment:

![Freestyle Project Creation](screenshots/freestyle-project-creation-jenkins-Screenshot%202025-09-19%20034733.png)

#### Configure Webhook Trigger
Enable GitHub webhook integration for automatic builds:

### 5. GitHub Integration

#### Create GitHub Webhook
Configure webhook in GitHub repository for Jenkins integration:

![Webhook Creation](screenshots/webhook-creation-Screenshot%202025-09-19%20034509.png)

![Webhook Build Trigger Success](screenshots/webhook-build-trigger-success-Screenshot%202025-09-19%20041641.png)


#### SSH Deployment Success
Successful deployment using SSH to NFS server:

![Deploy to NFS SSH Build Success](screenshots/deploy-to-nfs-shh-build-sucess-Screenshot%202025-09-19%20074247.png)

#### Console Output Analysis
Monitor deployment progress through Jenkins console output:

![Console Output SSH Deployment](screenshots/conssole-output-ssh-deployment-Screenshot%202025-09-19%20075212.png)


**Build Triggers:**
- GitHub hook trigger for GITScm polling

**Post-build Actions:**
- Send build artifacts over SSH
- SSH Server: NFS-Server
- Source files: `**/*`
- Remote directory: `/mnt/apps`
- Exec command: Set proper file permissions

### SSH Configuration

**SSH Server Details:**
- Name: `NFS-Server`
- Hostname: NFS server private IP
- Username: `ec2-user`
- Remote Directory: `/mnt/apps`
- Authentication: SSH private key

### Security Configuration

**Jenkins Security Group:**
- Port 8080: HTTP access from 0.0.0.0/0
- Port 22: SSH access for administration

**NFS Server Security Group:**
- Port 22: SSH access from Jenkins server
- Port 2049: NFS access from web servers

## Deployment Workflow

### Automated CI/CD Process

1. **Code Commit**: Developer pushes code to GitHub repository
2. **Webhook Trigger**: GitHub sends webhook notification to Jenkins
3. **Build Initiation**: Jenkins automatically starts new build
4. **Source Checkout**: Jenkins pulls latest code from GitHub
5. **SSH Deployment**: Files transferred to NFS server via SSH
6. **Permission Setting**: Proper file permissions applied
7. **Verification**: Deployment success confirmed
8. **Notification**: Build status updated in Jenkins dashboard

### Manual Deployment Process

1. **Manual Trigger**: Click "Build Now" in Jenkins
2. **Source Checkout**: Latest code retrieved from repository
3. **File Transfer**: Automated SSH deployment to NFS server
4. **Verification**: Console output confirms successful deployment

## Testing and Verification

### Build Verification Steps

1. **Jenkins Dashboard**: Monitor build status and history
2. **Console Output**: Review detailed deployment logs
3. **NFS Server**: Verify files deployed to `/mnt/apps/`
4. **Web Servers**: Confirm website updates across all servers
5. **GitHub Integration**: Test webhook functionality

### Troubleshooting Common Issues

**SSH Connection Problems:**
- Verify SSH key configuration
- Check security group settings
- Confirm NFS server accessibility

**Build Failures:**
- Review console output for errors
- Verify GitHub repository access
- Check Jenkins plugin configuration

**Permission Issues:**
- Ensure proper file ownership on NFS server
- Verify SSH user permissions
- Check directory access rights

## Author
Peter Anyankpele

## License
This project is for educational and demonstration purposes.
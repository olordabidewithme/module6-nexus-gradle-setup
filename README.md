
## Deployment Steps

1. Create a DigitalOcean Droplet
- Log in to your DigitalOcean control panel.
- Click "Create" -> "Droplets".
- Choose an Ubuntu image (e.g., Ubuntu 25.04 LTS).
- Select a plan (Basic Shared CPU is sufficient for a demo).
- Choose a datacenter region.
- Crucial Step: Under "Authentication", select SSH Keys and add your public key. This allows password-less, more secure login.
    -  Copy the public key by running "cat ~/.ssh/id_rsa.pub"
    -  Paste the public key
- Create a new firewall and configure inbound rule to allow access to ssh port 22 from my computer only.
- Create a new inbound rule of type "custom" and allow access to port 7071 from all IP addresses.
- Apply the newly created firewall to created droplet.
- Finalize and create the Droplet. Note its public IP address.

2. Initial Server Setup & Security Hardening
- Connect to your new Droplet as the root user (initially the only user).
    - ssh root@your_droplet_ip
    - ssh root@146.190.82.248
- Update System packages
    - apt update
- Install required dependencies:
    - apt install openjdk-21-jre-headless 
- Verify java version:
    - java --version     
- Download and install Nexus
    - cd /opt
    - wget https://download.sonatype.com/nexus/3/nexus-3.84.1-01-linux-x86_64.tar.gz
    - tar -zxvf nexus-3.84.1-01-linux-x86_64.tar.gz
- Add User
    - adduser nexus
- Change folder permission        
    - chown -R nexus:nexus nexus-3.84.1-01, p.s. contains runtimes and application of nexus 
    - chown -R nexus:nexus sonatype-work, p.s. contains own config for Nexus and data
- configure
    - vim nexus-3.84.1-01/bin/nexus.rc
    - run_as_user="nexus"
- Switch user to nexus
    - su - nexus
- Start Nexus
    - /opt/nexus-3.84.1-01/bin/nexus start    
- Confirm Nexus is running
    - ps aux | grep nexus   
- Check port of Nexus
    - netstat -lnpt
    - Nexus is running on port 8081    
- Configure firewall to add inbound rule to allow access to port 8081 from all IP addresses
- Access Nexus UI through http://146.190.82.248:8081     
- Login as admin
    - The default password is as below
    - cat /opt/sonatype-work/nexus3/admin.password
- Create new user via Nexus UI
    - Create user olordabidewithme
    - Assign role "nx-anonymous" temporarily
- Create role
    - Type: Nexus Role
    - Role-ID: nx-java, Role-Name: nx-java
    - Apply privileges (give me necessary permission)
        - maven-snapshot.*
    - Assign the created role "nx-java" to user
- Configure Java Gradle project 
    - Nexus repo url + credential
- Configure Java Maven project
    - Nexus repo url + credential







- Upload Jar file of Gradle project to existing Nexus repository
    - gradle publish
- Upload Jar file of Maven project to existing Nexus repository
    - maven deploy

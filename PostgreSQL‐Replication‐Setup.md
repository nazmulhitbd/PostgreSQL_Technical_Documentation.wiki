Welcome to the postgresql-rep-setup wiki!
VirutalBox install
CentOS7 64bit install 
OS user Creaion:
1️⃣ Basic User Creation
sudo useradd nazmul.bhuiyan
2️⃣ Set a Password
sudo passwd nazmul.bhuiyan
3️⃣ Optional: Add User to Sudoers
sudo usermod -aG wheel nazmul.bhuiyan
Verify by switching user and running:
su - nazmul.bhuiyan
sudo whoami

4️⃣ Optional: Set Home Directory (default is /home/nazmul.bhuiyan)
sudo useradd -m -d /home/nazmul.bhuiyan nazmul.bhuiyan

5️⃣ Optional: Set Default Shell
sudo chsh -s /bin/bash nazmul.bhuiyan

<img width="744" height="611" alt="image" src="https://github.com/user-attachments/assets/ed713288-af77-4ce6-a695-44983600e7bf" />



Node1- 192.168.2.118
Node2- 192.168.2.185

Master-192.168.2.118 
Slave1-192.168.2.185

Step-1

Install default package

sudo yum install cloud-utils-growpart sudo wget vim gcc jq screen bash-completion \
          ca-certificates rsync parted telnet python3 python3-psycopg2 \
          lsof gpg sysstat iotop iftop net-tools unzip zip man psmisc curl parallel \
          atop tmux jq tcpdump hping3 htop acl -y
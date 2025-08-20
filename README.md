Ubuntu Server Notes
#Created a new repository for Server set-up
#Cloned my existing VM Ubuntu to this repo

cd ~
git clone git@github.com:Ravendrm/UbuntuServer.git

#Before setting up a server it is important to make sure that everything is up-to-date

sudo apt update 
#checks and shows if something has to be updated

sudo apt upgrade -y
#upgrades everything that requires to be upgraded

#Installing and starting up a server (Apache)
sudo apt install apache2 -y

sudo systemctl enable apache2
sudo systemctl start apache2

#check if the server is active 
sudo systemctl status apache2

#On my host computer I need to ckeck if I am able to reach the server
http://172.16.56.131
#succesful connection

#SSH Setup
sudo apt update && sudo apt install openssh-server -y
#connecting to the server
ssh rvn@172.16.56.131

#creating a new user
sudo adduser Test01
#adding some information like Full Name and phone number

#Installing Firewall (UFW)
sudo apt install ufw -y
#and allowing ssh before enabling in case not to lock myself out
sudo ufw allow OpenSSH

#Stop the server
sudo systemctl stop apache2

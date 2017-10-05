[DigitalOcean](https://www.google.ca/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwiS14zP4NjWAhUHSyYKHejMB3sQFggoMAA&url=https%3A%2F%2Fwww.digitalocean.com%2F&usg=AOvVaw2Kbi_PqpnTiK49rdUPGt9G) is a simple and robust cloud computing platform, designed for developers. The goal of this page is to document the steps taken to deploy our web app using DigitalOcean's cloud servers. The reason that DigitalOcean was chosen was because GitHub offers a $50 credit if you get a [student developer pack](https://education.github.com/pack).

# Creating Droplet
Process
-------
1. Click **Create a New Droplet**
1. Choose  **One-Click Apps**
1. Select **NodeJS 6.11.2 on 16.04**
1. Choose the most **cost effective size ($5/mo size)**
1. Pick the **closest datacenter (Toronto)**
1. Add an **SSH key**
1. Choose a **name for the droplet** and click on **create**

# [Deploying VueJS App](https://medium.com/@Web_Bailey/deploy-a-vuejs-app-with-digitalocean-fd6e7af07e40)
Process
------
1. **SSH Into Droplet**  
```
$ ssh root@SERVER_IP
```  
2. **Install Nginx**  
```
$ sudo apt-get update
$ sudo apt-get install nginx -y
```
3. **Allow HTTP traffic through firewall**
```
$ sudo ufw allow 'Nginx HTTP'
```
4. **Nginx Configuration**
```
$ sudo nano /etc/nginx/sites-available/default
```
![default settings](https://cdn-images-1.medium.com/max/2000/1*3rSYRZTAn-NPE0o-7w_ZyQ.png)
5. **Test and Reload Nginx**
```
$ sudo nginx -t
$ sudo systemctl restart nginx
```
6. **Create app repo**
```
$ cd /var/www/html
$ sudo mkdir Vue
$ cd Vue
```
7. **Initialize Git Repo**
```
$ git init
```
8. **Clone the project's master branch**
```
$ git clone repository_name .
```
9. **Install app dependencies**
```
$ npm install
```
10. **Bundle Code for Production**
```
$ npm run build
```

# Setup a Host Name
Process
------
1. **Register a domain name through any registrar**
2. **Point your name servers to DigitalOcean** in your registrar's DNS settings
```
The DigitalOcean domain servers are

ns1.digitalocean.com
ns2.digitalocean.com
ns3.digitalocean.com
```
3. **Add the domain in the Networking section in DigitalOcean**
4. **Create an A Record** that directs to your server's IP address
5. **Create a CNAME** that directs www.yoursite.com to yoursite.com
![DNS Records](blob:https://imgur.com/4c1209a2-81d3-4fda-b0bf-9ba74aaeed2b)
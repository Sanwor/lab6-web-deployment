# Lab 6: Web Deployment with Apache, Nginx and Load Balancing

## 1. Architecture
The whole lab runs on one server, which will host four things at once: Apache, two Nginx jobs and the load balancer
- Apache on port 8080.
- Nginx serving the second site on port 8081.
- Nginx load balancer on port 80
### Step 1: Setups and Create the Vagrantfile
```bash
notepad Vagrantfile
```
And then paste following vagrant code
```bash
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "lab6-server"
  config.vm.network "private_network", ip: "192.168.56.31"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 1024
    vb.cpus = 1
  end
end
```
A quick read of it:
- box is the Ubuntu 22.04 image to build from, the same as in Lab 5.
- hostname is the server's name.
- private_network ... 192.168.56.31 gives the VM its own address, so your Windows browser can reach it. It's a new IP, so it won't clash with your Lab 5 servers.
- memory and cpus are the VM's size.

### Step 2: Check and start the VM
``` bash
vagrant validate
vagrant up
vagrant status
```

validate checks your Vagrantfile for mistakes, up builds and starts the VM, and status should show running. If your Lab 5 VMs are still running, you can free up memory by running vagrant halt inside the Lab-5 folder first.

### Step 3: Log in and prepare the server
``` bash
vagrant ssh
```
Your prompt should change to vagrant@lab6-server:~$, which means you're inside the VM. Now run:

``` bash
sudo apt update
sudo apt install -y git curl
git --version
curl --version
```
- apt update refreshes the list of available software.
- git is for source code, and curl is the tool we'll use to test the load balancer.

### Step 4: Check that the ports are free
```bash
sudo ss -tlnp
```

## 2. Application source code
Here we'll build two small sites, one for Apache and one for Nginx, so that later the load balancer's answers visibly differ.

### Step 1: First we create our prohect folder
``` bash
cd D:\
mkdir lab6-web-deployment
cd lab6-web-deployment
mkdir app1, app2
code .
```
### Step 2: Create the two websites

Create these 4 files in VS Code 

app1/index.html (will be served by Apache):

``` bash
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>App 1 - Apache</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="card">
    <h1>App 1</h1>
    <p>Served by <strong>Apache HTTP Server</strong></p>
    <p>Backend port: 8080</p>
  </div>
</body>
</html>
```
app1/style.css:

``` bash
body {
  font-family: Arial, sans-serif;
  background: #fde8e8;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  margin: 0;
}
.card {
  background: white;
  padding: 40px;
  border-radius: 12px;
  text-align: center;
  border-top: 8px solid #c0392b;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}
h1 { color: #c0392b; }
```
![Apache server](images/apache8080.png)

app2/index.html (will be served by Nginx):

``` bash
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>App 2 - Nginx</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="card">
    <h1>App 2</h1>
    <p>Served by <strong>Nginx</strong></p>
    <p>Backend port: 8081</p>
  </div>
</body>
</html>
```
app2/style.css:

``` bash
body {
  font-family: Arial, sans-serif;
  background: #e8f5e9;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  margin: 0;
}
.card {
  background: white;
  padding: 40px;
  border-radius: 12px;
  text-align: center;
  border-top: 8px solid #2e7d32;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}
h1 { color: #2e7d32; }
```
![Nginx server](images/nginx8081.png)

The pages say "Apache" and "Nginx" in their text. That's what makes the round-robin test easy to read later, because you can see which server answered. Double-click each index.html and open it in your browser to check it looks right (red for App 1, green for App 2).

### Step 3: Turn it into a Git repo
``` bash
git init
git branch -M main
git add .
git commit -m "Add app1 (Apache) and app2 (Nginx) static sites for DevOps lab"
git status
```
### Step 4: Prove the server can get it

Switch to the VM and download the code from GitHub, like a real server would:

``` bash
cd D:\Sanwor-Student\lab\Lab-6
vagrant ssh
bash
cd ~
git clone https://github.com/Sanwor/lab6-web-deployment.git
ls lab6-web-deployment
ls lab6-web-deployment/app1
```

You should see app1, app2, and the HTML and CSS files inside them.

## 3. Apache on port 8080 & Nginx on port 8081
Why? Apache and Nginx are both web servers, and by default both want port 80. Here we avoid that by giving each its own port: Apache gets 8080 and Nginx gets 8081
Order matters. We'll move Apache off port 80 before installing Nginx. Otherwise Nginx would start on port 80, find Apache already sitting there, and fail to start (the same port-conflict problem as Lab 5).

### Step 1: Put the config files in repo (Windows)
In VS Code, in D:\lab6-web-deployment, create a folder config with these two files:

config/apache-app1.conf

``` bash
<VirtualHost *:8080>
    ServerName lab6-server
    DocumentRoot /var/www/app1

    ErrorLog ${APACHE_LOG_DIR}/app1_error.log
    CustomLog ${APACHE_LOG_DIR}/app1_access.log combined
</VirtualHost>
```
config/nginx-app2.conf

``` bash
server {
    listen 8081;
    server_name _;

    root /var/www/app2;
    index index.html;

    access_log /var/log/nginx/app2_access.log;
    error_log  /var/log/nginx/app2_error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```
What these say:

- <VirtualHost *:8080> means Apache listens for visitors on port 8080.
- DocumentRoot is the folder holding the website's files.
- The log lines give each app its own diary, which you learned to read in Lab 5.
- The Nginx listen 8081 and root do the same job as the Apache lines. try_files ... =404 means "if the file doesn't exist, give a 404".

Save the files and push them:
``` bash
git add config
git commit -m "Add Apache and Nginx config files"
git push
```
### Step 2: Download them on the VM
``` bash
cd D:\Sanwor-Student\lab\Lab-6
vagrant ssh
```
```bash
cd ~/lab6-web-deployment
git pull
ls config
```
git pull downloads the new files you just pushed. You should see both config files listed.

### Step 3: Install Apache
```bash
sudo apt install -y apache2
sudo systemctl status apache2 --no-pager
sudo ss -tlnp | grep apache2
curl -I http://localhost
```
You should see Apache active (running) and listening on port 80. This is the "before" state: it's still on its default port.

### Step 4: Deploy app1 and move Apache to 8080

First, copy the website into Apache's folder:
```bash
sudo mkdir -p /var/www/app1
sudo cp -r ~/lab6-web-deployment/app1/* /var/www/app1/
ls -l /var/www/app1
```

Next, change the port Apache listens on. Listen in ports.conf decides which ports Apache opens:
```bash
sudo sed -i 's/^Listen 80$/Listen 8080/' /etc/apache2/ports.conf
grep -n "^Listen" /etc/apache2/ports.conf
```
![Apache Port](images/apacheport.png)
The grep should show Listen 8080. Then install your site config, switch off the default site and switch on yours:
```bash
sudo cp ~/lab6-web-deployment/config/apache-app1.conf /etc/apache2/sites-available/app1.conf
sudo a2dissite 000-default
sudo a2ensite app1
```

a2ensite and a2dissite just turn a site on or off, like toggles. Now test the config and restart. Like nginx -t in Lab 5, configtest catches typos before they break things:
```bash
sudo apache2ctl configtest
sudo systemctl restart apache2
```
![Config test](images/configtest.png)
You may see a warning like Could not reliably determine the server's fully qualified domain name. It's harmless. The important line is Syntax OK. A restart (not reload) is needed because the port changed.

### Step 5: Verify Apache
```bash
sudo systemctl status apache2 --no-pager
sudo ss -tlnp | grep apache2
curl -I http://localhost:8080
curl http://localhost:8080
```
![Apache status](images/apachestatus1.png)
![Apache status](images/apachestatus2.png)

You should see Apache listening on 8080 only, a 200 OK, and your App 1 HTML in the output. Also check that the old port is closed. This should return "connection refused":
```bash
curl -I http://localhost:80
```
![Apache connection refuse on 80](images/apacheCR.png)

### Step 6: Install Nginx and deploy app2 
Port 80 is now free, so Nginx can start safely:
```bash
sudo apt install -y nginx
sudo mkdir -p /var/www/app2
sudo cp -r ~/lab6-web-deployment/app2/* /var/www/app2/
ls -l /var/www/app2
```

Install your config and turn it on:
``` bash
sudo cp ~/lab6-web-deployment/config/nginx-app2.conf /etc/nginx/sites-available/app2
sudo ln -s /etc/nginx/sites-available/app2 /etc/nginx/sites-enabled/app2
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

- sites-available is where config files are stored, and sites-enabled holds shortcuts (ln -s) to the ones that are switched on. It's the same toggle idea as Apache's.
- Removing the default shortcut only turns off the default Nginx page on port 80. The original file stays in sites-available. This also keeps port 80 free for the load balancer in the next part.

### Step 7: Verify Nginx
```bash
sudo systemctl status nginx --no-pager
sudo ss -tlnp | grep nginx
curl -I http://localhost:8081
curl http://localhost:8081
```

You should see Nginx listening on 8081 and App 2's HTML in the output.

We can see both together:
```bash
sudo ss -tlnp | grep -E ':8080|:8081'
```
![Apache and Nginx ports](images/portsDisplay.png)

Then open both in your Windows browser:
- http://192.168.56.31:8080 should show the red App 1 page (Apache).
![Apache and Nginx ports](images/apachePortUrl.png)

- http://192.168.56.31:8081 should show the green App 2 page (Nginx).
![Apache and Nginx ports](images/nginxPortUrl.png)

If a page doesn't load, go back to your Lab 5 checklist and repeat the previous tasks: service running? port free? config valid? files readable? logs?
## 4. Nginx load balancer on port 80
Why? Real websites get too many visitors for one server. A load balancer sits in front, takes every visitor and spreads them across several servers behind it. It also keeps the site up if one server dies.

Think of a restaurant with one waiter at the door and two kitchens behind him. Visitors only know the front door (port 80), and the waiter decides which kitchen gets each order.

Round-robin is the simplest way to decide: kitchen 1, kitchen 2, kitchen 1, kitchen 2, and so on, taking turns. It's Nginx's default, so you don't need to configure it.

### Step 1: Write the load balancer config (Windows)

In D:\lab6-web-deployment\config, create nginx-loadbalancer.conf:

``` bash
upstream backend_apps {
    server 127.0.0.1:8080;
    server 127.0.0.1:8081;
}

server {
    listen 80 default_server;
    server_name _;

    location / {
        proxy_pass http://backend_apps;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        add_header X-Served-By $upstream_addr always;
    }
}
```

What it says:

- upstream backend_apps is the list of kitchens. 127.0.0.1 means "this same server", so these are your two apps.
- listen 80 makes this the front door.
- proxy_pass means "pass the visitor's request on to the list of backends".
- The proxy_set_header lines pass along the visitor's original details, which is good practice.
- add_header X-Served-By stamps each response with the backend that answered, so you can see the round-robin in action.

### Step 2: Install it on the VM
``` bash
cd D:\Sanwor-Student\lab\Lab-6
vagrant ssh
```
``` bash
cd ~/lab6-web-deployment
git pull
sudo cp config/nginx-loadbalancer.conf /etc/nginx/sites-available/loadbalancer
sudo ln -s /etc/nginx/sites-available/loadbalancer /etc/nginx/sites-enabled/loadbalancer
sudo nginx -t
sudo systemctl reload nginx
```

Same toggle idea as before: copy the file in, enable it with a shortcut, test the syntax, then reload.

### Step 3: Check that the port is open
``` bash
sudo systemctl status nginx --no-pager
sudo ss -tlnp | grep -E ':80 |:8080|:8081'
```
You should now see three listeners: Nginx on 80 and 8081, and Apache on 8080.
![Three listeners](images/3listeners.png)

### Step 4: Demonstrate round-robin with curl

Send 6 requests to port 80 and print the heading of each response:
``` bash
for i in 1 2 3 4 5 6; do curl -s http://localhost | grep "<h1>"; done
```

You should see the answers alternate:
``` bash
    <h1>App 1</h1>
    <h1>App 2</h1>
    <h1>App 1</h1>
    <h1>App 2</h1>
    <h1>App 1</h1>
    <h1>App 2</h1>
```
The starting app may differ, but the alternating pattern is what matters. This is your key
![Alternate Pattern](images/alternatePattern.png)

### Step 5: Prove which backend answered
```bash
for i in 1 2 3 4; do curl -sI http://localhost | grep -E "HTTP|X-Served-By"; done
```
You should see X-Served-By: 127.0.0.1:8080 and 127.0.0.1:8081 alternating, each with HTTP/1.1 200 OK. That's the load balancer's evidence trail.

## 5. Custom 404 page
Why? A 404 means "page not found". By default the visitor sees a plain, ugly "404 Not Found" message. A custom page looks professional and can guide people back to the site.

We'll set it up on the load balancer, since that's the front door every visitor goes through. Whichever backend says "not found", the visitor sees your page. Nginx needs proxy_intercept_errors on to do this. Without it, it passes the backend's own plain 404 straight through.

###Step 1: Create the 404 page (Windows)

In D:\lab6-web-deployment, create a folder errors with errors/404.html:
``` html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>404 - Page Not Found</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #eef2f7;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }
    .card {
      background: white;
      padding: 40px 60px;
      border-radius: 12px;
      text-align: center;
      border-top: 8px solid #34495e;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
    }
    h1 { font-size: 64px; margin: 0; color: #34495e; }
    a { color: #2980b9; }
  </style>
</head>
<body>
  <div class="card">
    <h1>404</h1>
    <p>Oops! The page you are looking for does not exist.</p>
    <p><a href="/">Go back to the home page</a></p>
  </div>
</body>
</html>
```

### Step 2: Update the load balancer config

Open config/nginx-loadbalancer.conf and replace the whole file with this. It's the old one plus three new things (proxy_intercept_errors, error_page and the /404.html block):

``` nginx
upstream backend_apps {
    server 127.0.0.1:8080;
    server 127.0.0.1:8081;
}

server {
    listen 80 default_server;
    server_name _;

    proxy_intercept_errors on;
    error_page 404 /404.html;

    location = /404.html {
        root /var/www/errors;
        internal;
    }

    location / {
        proxy_pass http://backend_apps;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        add_header X-Served-By $upstream_addr always;
    }
}
```
- proxy_intercept_errors on means "if a backend returns an error, let Nginx handle it".
- error_page 404 /404.html means "for a 404, show this page".
- internal means visitors can't open /404.html directly. Only Nginx uses it for errors.

Save and push:

``` bash
cd D:\lab6-web-deployment
git add errors config
git commit -m "Add custom 404 page and update load balancer"
git push
```

### Step 3: Deploy it on the VM
```powershell
cd D:\Sanwor-Student\lab\Lab-6
vagrant ssh
```
```bash
cd ~/lab6-web-deployment
git pull
sudo mkdir -p /var/www/errors
sudo cp errors/404.html /var/www/errors/
sudo cp config/nginx-loadbalancer.conf /etc/nginx/sites-available/loadbalancer
sudo nginx -t
sudo systemctl reload nginx
```
The old sites-enabled shortcut still points to the same file, so you only need to copy the new version over it, then test and reload.

### Step 4: Test the 404

Ask for a page that doesn't exist:
```bash
curl -i http://localhost/something
```

You should see:

HTTP/1.1 404 Not Found, so it's still a real 404 status.
Your custom HTML underneath, with "Oops! The page you are looking for does not exist."

And in the web browser as well we can see the 404 page we made:
![404 page](images/404page.png)

## 6. Verification (services, ports, configs)
Services running and enabled at boot:

```bash
systemctl is-active apache2 nginx
systemctl is-enabled apache2 nginx
sudo systemctl status apache2 nginx --no-pager
```

Listening ports:
```bash
sudo ss -tlnp | grep -E ':80 |:8080|:8081'
```
You should see Nginx on 80 and 8081, and Apache on 8080.

Configurations valid:
```bash
sudo apache2ctl configtest
sudo nginx -t
ls /etc/apache2/sites-enabled /etc/nginx/sites-enabled
```
Syntax OK for Apache, and syntax is ok plus test is successful for Nginx. The enabled lists should show app1.conf for Apache, and app2 and loadbalancer for Nginx. If default still appears for Nginx, remove it with sudo rm /etc/nginx/sites-enabled/default.

Applications reachable on every port:
```bash
for p in 80 8080 8081; do echo -n "port $p -> "; curl -s -o /dev/null -w "%{http_code}\n" http://localhost:$p/; done
```
All three should say 200.
![All OK](images/allOK.png)
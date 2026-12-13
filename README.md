# Lab 6: Web Deployment with Apache, Nginx and Load Balancing

## 1. Architecture
The whole lab runs on one server, which will host four things at once: Apache, two Nginx jobs and the load balancer
- Apache on port 8080.
- Nginx serving the second site on port 8081.
- Nginx load balancer on port 80, which is the front door.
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
## 3. Git and GitHub setup
## 4. Apache on port 8080
## 5. Nginx on port 8081
## 6. Nginx load balancer on port 80
## 7. Round-robin test with curl
## 8. Custom 404 page
## 9. Verification (services, ports, configs)
## 10. Screenshots
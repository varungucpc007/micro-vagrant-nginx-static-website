# micro-vagrant-nginx-static-website

This project explains how to deploy a static website on a Vagrant Virtual Machine using Ubuntu, Nginx, and Git.

---

# Requirements

Before starting, install the following:

- Vagrant
- VirtualBox
- Git Bash
- Google Chrome

---

# Step 1: Open Vagrantfile

Open your `Vagrantfile`.

Go to line number 41 and remove the `#` symbol to enable network configuration.

Save the file.

---

# Step 2: Start Vagrant VM

Run:

```bash
vagrant up
```

If prompted, press:

```bash
1
```

---

# Step 3: Check VM Status

```bash
vagrant global-status
```

---

# Step 4: Connect to Vagrant VM

```bash
vagrant ssh
```

Switch to root user:

```bash
sudo su
```

---

# Step 5: Update Ubuntu Packages

```bash
apt update -y
```

---

# Step 6: Install Nginx and Git

```bash
apt install nginx git -y
```

---

# Step 7: Check VM IP Address

```bash
ip a
```

Take the IP address of:

```bash
enp0s8
```

Example:

```bash
192.168.56.10
```

Paste the IP into Chrome browser.

You will see the default Nginx welcome page.

---

# Step 8: Remove Default Nginx Files

Move into web root directory:

```bash
cd /var/www/html/
```

Remove existing files:

```bash
rm *
```

---

# Step 9: Clone Website Repository

```bash
git clone https://github.com/<YOUR REPO NAME>
```

---

# Step 10: Move Website Files

Go into project folder:

```bash
cd organic-website
```

Move all files into Nginx root directory:

```bash
mv * /var/www/html/
```

---

# Step 11: Access Live Website

Open browser and refresh the VM IP address.

Your static website is now live on the Vagrant Ubuntu server.

---

# Commands Summary

| Command | Description |
|---------|-------------|
| `vagrant up` | Start VM |
| `vagrant ssh` | Connect to VM |
| `apt install nginx git -y` | Install Nginx & Git |
| `ip a` | Show IP Address |
| `git clone` | Clone website repository |
| `mv * /var/www/html/` | Deploy website files |

---

# Technologies Used

- Ubuntu
- Vagrant
- VirtualBox
- Nginx
- Git
- HTML/CSS

---

# Website Repository

Repository :

```bash
https://github.com/<YOUR REPO NAME>
```

---
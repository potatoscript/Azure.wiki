# 🏗️ **Azure Virtual Machines (VMs)** 💻



## 🧠 **1. What is an Azure Virtual Machine (VM)?**

### 📚 **Definition:**
An **Azure Virtual Machine (VM)** is a **compute resource** that provides a flexible and scalable way to run applications, host websites, or execute workloads in the cloud.  

---

### 🤔 **Imagine This:**
You are setting up a **computer lab** 🖥️ for students.  

- You need **different machines** with various operating systems.  
- Each machine can run applications independently.  
- You can create, delete, or modify machines as needed.  

✅ **Azure VMs work the same way!**  
They allow you to run multiple virtual machines in the cloud and control them remotely.  

---

### 💡 **In Simple Words:**
- **Azure VM = Virtual Computer in the Cloud** ☁️  
- You can install apps, run scripts, and configure settings just like a physical computer.  

---

## 🤔 **2. Why Use Azure VMs?**

---

### 🎯 **1. Flexibility and Scalability**
- Choose the operating system and software you need.  
- Scale resources up or down depending on demand.  

---

### 💸 **2. Cost-Effective**
- Pay only for the resources you use.  
- Reduce infrastructure costs by using cloud-based VMs.  

---

### 🛡️ **3. Security and Compliance**
- Secure your data with encryption and RBAC.  
- Comply with industry standards and certifications.  

---

### 🕹️ **4. Customization and Control**
- Configure the VM to meet your requirements.  
- Manage disk space, networking, and security policies.  

---

### 📡 **5. High Availability and Disaster Recovery**
- Ensure business continuity with automated backups.  
- Deploy VMs across multiple regions for redundancy.  

---

## 🛠️ **3. Core Components of Azure VMs**

---

### 🏗️ **1. Virtual Machine (VM)**
- The core resource where your applications run.  

✅ **Examples:**  
- Windows Server VM  
- Ubuntu Linux VM  

---

### 💾 **2. Virtual Disks**
- Provides persistent storage for your VM.  

✅ **Types of Disks:**  
- **OS Disk:** Stores the operating system.  
- **Data Disk:** Stores application data.  
- **Temporary Disk:** Stores temporary data (deleted after reboot).  

---

### 🌐 **3. Virtual Network (VNet)**
- Connects your VM to other Azure resources and the internet.  

✅ **Network Components:**  
- **Subnets:** Logical subdivisions of a network.  
- **Network Security Groups (NSGs):** Control inbound and outbound traffic.  

---

### 🔐 **4. Network Security Group (NSG)**
- Defines security rules to control traffic to and from the VM.  

✅ **Common Rules:**  
- Allow SSH (port 22) for Linux VMs.  
- Allow RDP (port 3389) for Windows VMs.  

---

### 🔄 **5. Load Balancer**
- Distributes incoming traffic across multiple VMs.  

✅ **Purpose:**  
- Improve availability and responsiveness of applications.  

---

### 🔗 **6. Public and Private IPs**
- **Public IP:** Allows access to the VM from the internet.  
- **Private IP:** Allows internal communication between Azure resources.  

---

## 📚 **4. Step-by-Step Guide to Creating and Managing Azure VMs**

---

### 🛠️ **Step 1: Sign in to Azure Portal**
➡️ Go to [**Azure Portal**](https://portal.azure.com/)  
✅ Sign in using your Microsoft account.  

---

### 🏗️ **Step 2: Create a New Virtual Machine**
1. **Search for Virtual Machines:**  
   - Click on **Create a Resource**.  
   - Select **Virtual Machines** from the list.  

2. **Click + Create** and choose **Azure Virtual Machine**.  

---

### 📦 **Step 3: Configure Basic VM Settings**
1. **Subscription:** Select your Azure subscription.  
2. **Resource Group:** Create a new resource group or choose an existing one.  
3. **Virtual Machine Name:** Name your VM (e.g., `MyFirstVM`).  
4. **Region:** Select a region close to your users (e.g., `East US`).  
5. **Availability Options:**  
   - No redundancy required (single VM).  
   - Availability Zone (multiple zones for higher availability).  

---

### 💡 **Step 4: Choose an Operating System**
1. **Image:** Choose the OS for your VM.  
   - Windows Server 2019 🪟  
   - Ubuntu 20.04 LTS 🐧  
2. **Size:** Select the VM size based on CPU, memory, and storage.  

✅ **Example:**  
- **Standard B1s:** 1 vCPU, 1 GB RAM (for testing)  
- **Standard D2s_v3:** 2 vCPU, 8 GB RAM (for production)  

---

### 🔐 **Step 5: Configure Administrator Account**
1. **Authentication Type:**  
   - Password 🔐  
   - SSH Key for Linux 💻  
2. **Username:** Enter a username for the VM.  
3. **Password/SSH Key:** Provide the credentials to connect to the VM.  

---

### 🌐 **Step 6: Configure Networking**
1. **Virtual Network (VNet):** Create a new VNet or use an existing one.  
2. **Subnet:** Assign a subnet for the VM.  
3. **Public IP:**  
   - Enable Public IP for internet access.  
   - Disable for private/internal access only.  
4. **Network Security Group (NSG):**  
   - Allow **SSH (Port 22)** for Linux.  
   - Allow **RDP (Port 3389)** for Windows.  

---

### 💾 **Step 7: Configure Disks**
1. **OS Disk Type:**  
   - Standard HDD (cheapest)  
   - Standard SSD (better performance)  
   - Premium SSD (best performance)  
2. **Data Disk:** Add additional disks if needed.  

---

### 🔄 **Step 8: Enable Monitoring and Backup**
1. **Monitoring:** Enable Azure Monitor for tracking performance.  
2. **Auto-shutdown:** Schedule VM shutdown to save costs.  
3. **Backup:** Enable Azure Backup for disaster recovery.  

---

### 🚀 **Step 9: Review and Create**
- Click **Review + Create**.  
- Validate the configuration.  
- Click **Create** to deploy the VM.  

---

### 🎉 **Step 10: Connect to Your VM**
1. **Windows VM:**  
   - Use **RDP (Remote Desktop Protocol)**.  
   - Open `mstsc` on your computer and connect to the public IP.  

2. **Linux VM:**  
   - Use **SSH (Secure Shell)**.  
   - Run:  
   ```bash
   ssh username@your-public-ip
   ```  

---

## 📦 **5. Managing Azure VMs: Advanced Configuration**

---

### 🛠️ **1. Configure Auto-Scaling**
- Enable **Auto-Scaling** to adjust the number of VMs based on CPU or memory usage.  
- Create a **Scale Set** to define scaling rules.  

---

### 🔄 **2. Create a Snapshot for Backups**
- Snapshots capture the current state of a VM’s disk.  
- Useful for creating backups and restoring VMs.  

✅ **Steps:**  
1. Go to **Disks** under your VM.  
2. Select the OS Disk and click **Create Snapshot**.  

---

### 🔗 **3. Attach and Mount Data Disks**
- Attach additional disks for data storage.  

✅ **Steps:**  
1. Open **Disks** in your VM settings.  
2. Click **+ Add Data Disk** and configure the disk.  
3. Mount the disk on Linux:  
```bash
sudo fdisk -l
sudo mkfs -t ext4 /dev/sdc
sudo mkdir /mnt/datadisk
sudo mount /dev/sdc /mnt/datadisk
```  

---

### 🛡️ **4. Configure Security and NSGs**
- Add inbound and outbound rules to control traffic.  

✅ **Example:**  
- Allow HTTP (Port 80) for web applications.  
- Allow HTTPS (Port 443) for secure connections.  

---

### 🔥 **5. Enable VM Backup with Azure Backup**
- Protect your VM with automated backup policies.  

✅ **Steps:**  
1. Open **Backup Center** in Azure.  
2. Select **+ Backup** and configure backup settings.  

---

## 🔄 **6. Scaling and Automating Azure VMs**

---

### 🎯 **1. Create a Virtual Machine Scale Set (VMSS)**
- Automatically deploy and manage a group of identical VMs.  
- Ideal for high-availability applications.  

✅ **Steps:**  
1. Open **Virtual Machine Scale Sets**.  
2. Click **+ Create** and configure scale settings.  

---

### ⚙️ **2. Use Azure Automation for Task Automation**
- Automate VM management using Azure Automation.  

✅ **Examples:**  
- Auto-shutdown VMs after working hours.  
- Schedule security patching and updates.  

---

### 📦 **3. Enable Auto-Scaling Based on Load**
- Define auto-scaling rules based on CPU, memory, or I/O usage.  

✅ **Example:**  
- Increase VM count when CPU usage exceeds 70%.  
- Scale down when traffic decreases.  

---

## 📚 **7. Advanced Configuration Examples**

---

### 📡 **Example 1: Configure Load Balancer for High Availability**
- Distribute traffic between multiple VMs using Azure Load Balancer.  
- Increase application availability and performance.  

✅ **Steps:**  
1. Create a **Load Balancer**.  
2. Add VMs to the backend pool.  
3. Define health probes and traffic rules.  

---

### 🔥 **Example 2: Configure Application Gateway for Secure Traffic**
- Secure your web applications with SSL termination and WAF (Web Application Firewall).  

✅ **Steps:**  
1. Create an **Application Gateway**.  
2. Add VMs or App Services to the backend pool.  
3. Configure SSL certificates and security policies.  

---

### 🧩 **Example 3: Host a Web Application on Azure VM**
- Deploy a website on an Ubuntu VM and configure a web server.  

```bash
# Update and install Apache
sudo apt update && sudo apt upgrade -y
sudo apt install apache2 -y

# Start Apache and enable on boot
sudo systemctl start apache2
sudo systemctl enable apache2

# Open firewall for HTTP
sudo ufw allow 80/tcp
```

✅ Access your website using the VM's public IP!  

---

### 🔄 **Example 4: Backup and Restore VMs Using Azure Backup**
- Protect VM data with regular backups and restore points.  

✅ **Steps:**  
1. Open **Backup Center**.  
2. Click **+ Backup** and configure the backup policy.  

---

### ⚙️ **Example 5: Configure Auto-Shutdown for Cost Savings**
- Reduce costs by automatically shutting down VMs when not in use.  

✅ **Steps:**  
1. Open **Virtual Machines**.  
2. Select your VM and go to **Auto-shutdown**.  
3. Configure the shutdown schedule.  


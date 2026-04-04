# Azure Load Balancer Lab

## What I Built
Deployed a load balanced Azure infrastructure using Bicep templates via Azure CLI, 
distributing HTTP traffic across two Linux web servers.

## Resources Deployed
- **Virtual Network (VNet)** — Private network with 10.1.0.0/16 address space
- **Subnet** — subnet-web (10.1.1.0/24) hosting both VMs
- **Network Security Group (NSG)** — Allow HTTP on port 80, explicitly deny RDP on port 3389
- **Public IP Address** — Static Standard SKU public IP for load balancer frontend
- **Azure Load Balancer** — Standard SKU distributing traffic across both VMs
- **Backend Pool** — Both VMs registered to receive load balanced traffic
- **Health Probe** — HTTP probe checking port 80 every 15 seconds
- **Load Balancing Rule** — Forwards TCP port 80 from frontend to backend pool
- **2 x Network Interfaces** — Each NIC connected to subnet and backend pool
- **2 x Linux Virtual Machines** — Ubuntu 22.04 LTS running nginx web server
- **Resource Tags** — environment and owner tags on all resources

## What I Learned
- How Azure Load Balancer distributes traffic across multiple VMs
- How health probes detect unhealthy VMs and remove them from rotation
- How session persistence routes same source IP to same VM
- How NICs register VMs into a load balancer backend pool
- How to install and configure nginx web servers using Azure VM Run Command
- How to diagnose and fix a failed nginx installation using Azure VM Run Command without SSH access
- How to troubleshoot failed service installations on Azure VMs
- Difference between load balancer frontend, backend pool, health probe, and rules

## Tools Used
- Azure Bicep
- Azure CLI
- Azure Cloud Shell
- Azure Portal
- nginx web server

## How to Deploy
1. Open Azure Cloud Shell
2. Upload main.bicep
3. Run:
```bash
az group create --name rg-nwf-lb-lab --location eastus

az deployment group create \
  --name nwf-lb-deploy \
  --resource-group rg-nwf-lb-lab \
  --template-file main.bicep \
  --parameters adminPassword='<your-secure-password>'
```

## Architecture
```
Internet → Public IP → Load Balancer Frontend
                            ↓
                      Load Balancing Rule (TCP 80)
                            ↓
                       Backend Pool
                      ↙          ↘
                  VM1            VM2
             (nginx)          (nginx)
             10.1.1.4        10.1.1.5
```
## Screenshots

### Resource Group
![Resource Group](lab2-resources.png)

### Load Balancer Overview
![Load Balancer](lab2-lb-overview.png)

### Backend Pool - Both VMs Registered
![Backend Pool](lab2-backend-pool.png)

### NSG Inbound Security Rules
![NSG Rules](lab2-nsg.png)

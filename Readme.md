🚀 Automated Slurm HPC Cluster Deployment on AWS with Monitoring

This project provides a fully automated solution to deploy a Slurm-based High Performance Computing (HPC) cluster on AWS using Ansible, along with a complete monitoring stack (Prometheus + Grafana).

It follows real HPC cloud architecture:

• Login Node
• Slurm Controller
• Multiple Compute Nodes

with minimal manual configuration.

🏗 Architecture Overview
User
  |
  v
Login Node (SSH Access)
  |
  v
Slurm Controller (Scheduler + Prometheus)
  |
  v
Compute Nodes (Worker Nodes + Node Exporter)

Monitoring:
Controller → Prometheus → Grafana

📁 Project Structure
RealFinal/
│
├── aws.yml
├── fix.yml
├── setup_monitoring.yml
├── slurm_playbook.yml
├── deploy.sh
├── deploy_monitoring.sh
├── cleanup.sh
├── README.md
│
├── group_vars/
│   └── all.yml
│
└── templates/
    ├── slurm.conf.j2
    └── slurmdbd.conf.j2

✅ Prerequisites
☁ AWS

• AWS Account
• IAM user with EC2 permissions
• Ubuntu AMI ID (region specific)
• EC2 Key Pair (PEM file)

💻 Local Machine (Linux / WSL / macOS recommended)
sudo apt update
sudo apt install ansible awscli -y
aws configure

🔐 PEM Key Setup (MANDATORY)
1️⃣ Download PEM from AWS

Create EC2 Key Pair → download mykey.pem

2️⃣ Move to SSH directory
mv mykey.pem ~/.ssh/

3️⃣ Fix permissions
chmod 400 ~/.ssh/mykey.pem

4️⃣ Test login
ssh -i ~/.ssh/mykey.pem ubuntu@<login-node-public-ip>


If login works → ready for automation ✅

🔧 Minimal Manual Configuration (ONLY THIS)

Edit in aws.yml or group_vars/all.yml:

ami_id: "ami-xxxxxxxx"
key_name: "mykey"
region: "ap-south-1"


Nothing else needs editing.

🚀 One-Command Deployment Workflow
1️⃣ Deploy Full HPC Cluster
bash deploy.sh


This automatically:

✔ Creates AWS infrastructure
✔ Configures login node
✔ Installs Slurm controller
✔ Adds compute nodes
✔ Sets Munge + cluster configs

2️⃣ Fix Networking for Monitoring
ansible-playbook -i hosts.ini fix.yml


Ensures Prometheus can reach all nodes correctly.

3️⃣ Deploy Monitoring Stack
bash deploy_monitoring.sh


Installs:

✔ Prometheus
✔ Node Exporter on all nodes
✔ Grafana dashboard

📊 Access Monitoring

Create SSH tunnel:

ssh -i mykey.pem -L 3000:<controller-private-ip>:3000 -L 9090:<controller-private-ip>:9090 ubuntu@<login-node-public-ip>


Open:

Grafana → http://localhost:3000

Prometheus → http://localhost:9090

Login:

admin / admin

⚙️ Slurm Usage

Login:

ssh -i mykey.pem ubuntu@<login-node-ip>


Submit job:

sbatch job.sh


Check jobs:

squeue

🧹 Cleanup All AWS Resources
bash cleanup.sh


Safely removes all EC2 + networking resources.

🌟 Key Features

✔ Fully automated cloud HPC cluster
✔ Real multi-node Slurm architecture
✔ One-command deployment
✔ Minimal manual input
✔ Production-style Ansible automation
✔ Live monitoring system

📈 Tech Stack

• AWS EC2 & VPC
• Ansible
• Slurm
• Prometheus
• Grafana
• Ubuntu Linux

🎯 Ideal For

• HPC learning labs
• Cloud automation projects
• DevOps portfolios
• Research clusters
• CDAC/HPCSA practicals

✅ Result

In minutes you get:

🚀 Fully working Slurm HPC cluster
📊 Real-time monitoring
☁ Cloud-native automation
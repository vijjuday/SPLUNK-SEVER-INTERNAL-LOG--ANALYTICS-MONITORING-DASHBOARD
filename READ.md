# Splunk Server Health Monitoring Dashboard

## 📋 Project Overview
This project monitors the health of a Splunk server running on AWS EC2.
It analyzes Splunk's own internal logs (`_internal` index) and visualizes
the log levels (INFO, WARN, ERROR) in a real-time Dashboard to quickly
identify server issues.

## 🎯 Objective
- Monitor Splunk server health using its internal logs
- Identify errors and warnings in real-time
- Visualize log distribution using Pie Chart & Dashboard

## 🛠️ Technologies Used
- Splunk Enterprise
- AWS EC2 (Ubuntu)
- SPL (Search Processing Language)
- Splunk Classic Dashboard

## 🏗️ Architecture
AWS EC2 Instance (Ubuntu) -> Splunk Enterprise Installed -> Splunk Generates Internal Logs -> Splunk Indexes Logs in `_internal` Index -> SPL Search & Dashboard

## ⚙️ Setup Steps

### 1. Launch AWS EC2 Instance
     - OS: amzon Linux 
     - Open Port: 8000 (Splunk Web) in Security Group

### 2. Install Splunk on EC2
```bash
wget -O splunk.tgz "https://download.splunk.com/products/splunk/releases/9.4.1/linux/splunk-9.4.1-...-Linux-x86_64.tgz"
tar -xvzf splunk.tgz
sudo ./splunk/bin/splunk start --accept-license --answer-yes --no-prompt --seed-passwd admin123

### 3. Access Splunk Webjavascripthttp://<EC2-Public-IP>:8000
Username: admin🔍 SPL Queries Used

1. Search All Internal Logs
       splindex=_internal sourcetype=splunkd
2. Count Logs by Log Level (Used for Dashboard)spl
       index=_internal sourcetype=splunkd | stats count by log_level📊

*** Dashboard Created
    -  Dashboard Name: uday 1st Dashboard
    -  Panel Name: Log Levels
    -  Visualization: Pie Chart
 *** Results Observed:
    - INFO: 7660 events (99% - Server Healthy)
    - WARN: Very Low
    - ERROR: Very Low
    - Conclusion: Server is 99% healthy, no critical issues found.

*** 📸 Screenshots

       Add your Dashboard screenshot here:
       ![Dashboard](dashboard.png)
*** 🚀 Future Enhancements
   - Add Timechart panel to see errors over time
   - Add Alert: Send email when ERROR count > 100
   - Monitor by Component: | stats count by component
   - Monitor by Host👤 Author


---Uday
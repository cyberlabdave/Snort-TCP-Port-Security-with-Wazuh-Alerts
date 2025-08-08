
# SSH, HTTP, FTP Security & Snort-Wazuh Detection Lab

This lab project focuses on simulating and detecting suspicious activity across top-used TCP ports using Snort (as IDS) and Wazuh (as SIEM). It includes secure configuration, attack simulation, and alert monitoring for:
- SSH (Port 22)
- HTTP (Port 80)
- FTP (Port 21)
- Nmap and TCP scans

## 🔐 SSH Hardening & Detection

**Techniques Implemented:**
- Changed default SSH port from 22 to 2222
- Disabled root login (`PermitRootLogin no`)
- Disabled password authentication (`PasswordAuthentication no`)

**Detection Evidence:**
- Snort did not allow SSH brute-force due to port reconfiguration.
- Wazuh detected failed authentication attempts:
  - `sshd: authentication failed.` (via journald log)

![SSH Failed Auth - Permission Denied](./Permission_Denied_SSH_Hardening.png)
![SSH Auth Alert in Wazuh](./ssh_authentication failed_Wazuh_Alert.png)

## 🌐 HTTP Detection via Snort

**Activity:**
- Simulated HTTP connection to port 80 from Kali

**Detection:**
- Snort Rule Triggered: `TCP Port 80 HTTP Traffic Detected`
- Wazuh captured the corresponding alert

## 🧪 FTP Detection via Snort

**Activity:**
- Kali attempted to connect to Ubuntu machine on Port 21

**Detection:**
- Snort Alert: `FTP Connection Attempt Detected`

![FTP Alert](./FTP_Connection_Detected_Snort_Rules.png)

## 🛡️ Nmap Scan Detection

**Activity:**
- Nmap SYN scan launched from Kali
- Snort custom rules added to detect SYN scans on sensitive ports

**Fix Applied:**
- Snort was modified to limit alerts only from Kali’s IP using `EXTERNAL_NET` variable.

## 🧠 Lessons Learned
- Accurate IDS alert tuning requires setting correct `EXTERNAL_NET` in Snort
- Wazuh can successfully display Snort alerts if rule IDs are distinct and not duplicated
- Proper hardening blocks brute-force SSH login while maintaining log visibility

---

## 📂 Project Structure
```
📁 SSH_Snort_Wazuh_Project
│
├── FTP_Connection_Detected_Snort_Rules.png
├── Permission_Denied_SSH_Hardening.png
├── Updated_PortNumber_SSH_Hardening.png
├── Permissin_Denied_SSH_Hardening.png
├── ssh_authentication failed_Wazuh_Alert.png
└── README.md
```

## 👤 Author
Vaibhav Dave  
🔗 [LinkedIn](https://www.linkedin.com/in/vaibhav-d-72a50847/)  
🔗 [GitHub](https://github.com/cyberlabdave)

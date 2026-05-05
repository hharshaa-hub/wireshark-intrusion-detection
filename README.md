# 🔍 Network Intrusion Detection using Wireshark

## 📌 Project Overview

This project demonstrates how network traffic can be analyzed to detect suspicious activities such as port scanning attacks. A TCP SYN scan was simulated using Nmap, and the resulting traffic was captured and analyzed using Wireshark.

---

## 🛠️ Tools & Technologies

* Kali Linux (Virtual Machine)
* Wireshark
* Nmap
* VirtualBox

---

## ⚙️ Lab Setup

* **Attacker Machine:** Kali Linux VM
* **Target Machine:** Host system (Windows)
* **Packet Capture Tool:** Wireshark (running on Kali)

---

## 🚀 Steps Performed

1. Identified the IP address of the attacker machine:

   ```
   ip a
   ```

2. Identified the target machine IP:

   ```
   ipconfig
   ```

3. Performed a TCP SYN scan:

   ```
   nmap -sS <target-ip>
   ```

4. (Optional) Performed service/version detection:

   ```
   nmap -sV <target-ip>
   ```

5. Captured live network traffic using Wireshark

6. Applied filter to detect SYN packets:

   ```
   tcp.flags.syn == 1 && tcp.flags.ack == 0
   ```

---

## 🔍 Observations

* Multiple TCP SYN packets were sent from the attacker machine to the target machine
* Different destination ports were targeted rapidly
* Common ports observed:

  * 80 (HTTP)
  * 443 (HTTPS)
  * 22 (SSH)
  * 3389 (RDP)
  * 445 (SMB)
* No complete TCP handshake was observed
* Target system did not respond to requests (filtered ports)

---

## 🚨 Analysis

The captured traffic indicates a **TCP SYN scan (stealth scan)**, which is commonly used during the reconnaissance phase of an attack.
The absence of responses suggests that the target system firewall is actively blocking incoming connection attempts.

---

## 📸 Screenshots

Screenshots of packet capture and analysis are available in the `screenshots/` folder.
<img width="1250" height="313" alt="image" src="https://github.com/user-attachments/assets/59970ff6-ced7-4344-a8a2-574971512c2b" />


---

## 📚 Learning Outcomes

* Understanding of TCP/IP and the 3-way handshake
* Hands-on experience with packet capture and analysis
* Detection of reconnaissance attacks using Wireshark
* Practical use of cybersecurity tools like Nmap and Wireshark

---

## 🔐 Note

All IP addresses and sensitive information have been anonymized for privacy and security purposes.

---

## 📄 License

This project is licensed under the MIT License.

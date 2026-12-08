
# Network Analysis – Web Shell

**Network Analysis – Web Shell** is an **Easy** level network forensics challenge focused on **PCAP traffic analysis, reconnaissance detection, and web shell exploitation**.

## Setup
Downloaded the lab archive, extracted the `.pcap` packet capture file, and opened it in **Wireshark** to begin investigating the suspicious internal network activity.

---

## Challenge Walkthrough

### 1. What is the IP responsible for conducting the port scan activity?
* **Answer:** `10.251.96.4` 
* **How I solved it:** Filtered for HTTP `GET` requests and checked packet traffic to identify a single source IP repeatedly probing the target web server.
  <img width="1415" height="759" alt="{94F98182-FDFB-423E-9031-EE98320BD381}" src="https://github.com/user-attachments/assets/95112fc3-1d6d-4a5d-b536-01a57c2ef28c" />

### 2. What is the port range scanned by the suspicious host?
* **Answer:** `1-1024` 
* **How I solved it:** Navigated to **Statistics > Conversations > TCP** in Wireshark and sorted the destination ports to identify the first and last port targeted by the scanner.

### 3. What is the type of port scan conducted?
* **Answer:** `TCP SYN`
* **How I solved it:** Inspected the TCP handshake flags in the scan traffic, which showed repeated `SYN` packets without completing the three-way handshake.

### 4. Two more tools were used to perform reconnaissance against open ports, what were they?
* **Answer:** `gobuster/3.0.1, sqlmap/1.4.7`
* **How I solved it:** Applied the filter `http.request.method == "POST"`, followed the HTTP stream on a packet, and inspected the `User-Agent` headers to spot both enumeration tools.


### 5. What is the name of the PHP file through which the attacker uploaded a web shell?
* **Answer:** `/editprofile.php`
* **How I solved it:** Filtered with `http.request.method == "POST"` to locate HTTP form submissions and spotted the upload request targeting `/editprofile.php`.
     <img width="911" height="303" alt="WhatsApp Image 2026-12-08 at 19 11 18" src="https://github.com/user-attachments/assets/a9277c22-2113-44cc-8807-ba4ee73b5c12" />


### 6. What is the name of the web shell that the attacker uploaded?
* **Answer:** `dbfunctions.php` 
* **How I solved it:** Followed the HTTP stream of the `POST` request to `/uploads.php` and checked the `filename` field inside the multipart form data.
  <img width="923" height="465" alt="WhatsApp Image 2026-12-08 at 19 11 42" src="https://github.com/user-attachments/assets/6599f434-247c-4ede-ac20-72b1c43e8aa1" />

### 7. What is the parameter used in the web shell for executing commands?
* **Answer:** `cmd`
* **How I solved it:** Filtered for HTTP `GET` requests directed at the uploaded web shell and observed the URL query parameter (`?cmd=`) used to pass OS commands.
 

### 8. What is the first command executed by the attacker?
* **Answer:** `id`
* **How I solved it:** Inspected the first HTTP request sent to the web shell parameter and saw the attacker run `id` to check user privileges.
  <img width="1415" height="122" alt="image" src="https://github.com/user-attachments/assets/f3ab9da0-820e-4a0a-8677-a54e95ebcca3" />

### 9. What is the type of shell the attacker obtains through command execution?
* **Answer:** `Reverse Shell`
* **How I solved it:** Analyzed the subsequent command payload executed via the web shell, where the target server initiated an outbound connection back to the attacker's IP.
  <img width="1368" height="386" alt="image" src="https://github.com/user-attachments/assets/78811f19-bc78-4517-8f3c-f700e6c53a61" />

### 10. What port is used for the shell connection?
* **Answer:** `4422`
* **How I solved it:** Examined the reverse shell command payload and TCP stream to identify the destination port (`4422`) listening on the attacker's machine.
  

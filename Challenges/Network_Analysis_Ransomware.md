# Network Analysis – Ransomware

*Network Analysis – Ransomware* is a *Medium* level packet analysis challenge focused on *Wireshark forensics, identifying malware downloads, analyzing ransomware artifacts, and decrypting affected files*.

## Setup

Downloaded the lab archive, extracted the `.pcap` / `.pcapng` file, and opened it in *Wireshark* to investigate the ransomware infection and network traffic.

## Challenge Walkthrough

## 1. What is the operating system of the host from which the network traffic was captured?

- *Answer:* `32bit Windows 7 Service Pack 1, build 7601`
- *How I solved it:* Went to **Statistics → Capture File Properties** in Wireshark to view the captured file metadata and copied the exact OS details.
	
<img width="446" height="368" alt="image" src="https://github.com/user-attachments/assets/b22f06f7-4362-447b-854d-7a3b61597520" />

## 2. What is the full URL from which the ransomware executable was downloaded?

- *Answer:* `http://10.0.2.15:8000/safecrypt.exe`
- *How I solved it:* Applied the display filter `http.request.uri` in Wireshark to inspect HTTP requests and identify the full download URL for the ransomware executable.
<img width="1783" height="611" alt="image" src="https://github.com/user-attachments/assets/5a58ce7c-4a50-4c52-90d1-d6a5310e7b18" />

## 3. Name the ransomware executable file?

- *Answer:* `safecrypt.exe`
- *How I solved it:* Identified the executable filename directly from the HTTP download URI in the previous step.

## 4. What is the MD5 hash of the ransomware?

- *Answer:* `4a1d88603b1007825a9c6b36d1e5de44`
- *How I solved it:* Navigated to **File → Export Objects → HTTP**, saved the malicious executable, and uploaded it to *VirusTotal* to retrieve its MD5 hash.
<img width="1178" height="950" alt="image" src="https://github.com/user-attachments/assets/13dbc807-d3c5-45a8-a1c5-c1358585da32" />

## 5. What is the name of the ransomware?

- *Answer:* `Teslacrypt`
- *How I solved it:* Checked the threat labels and family detections on *VirusTotal* from the previous step to identify the ransomware family.
<img width="1063" height="111" alt="image" src="https://github.com/user-attachments/assets/74d84ced-4342-4968-87af-5b688af2f19f" />

## 6. What is the encryption algorithm used by the ransomware, according to the ransom note?

- *Answer:* `RSA-4096`
- *How I solved it:* Opened the ransom note included with the challenge files and checked the encryption details listed under *"What happened to your files?"*.
<img width="1055" height="586" alt="image" src="https://github.com/user-attachments/assets/44e6c86b-375c-46d9-b494-3c60487468c5" />

## 7. What is the domain beginning with ‘d’ that is related to ransomware traffic?

- *Answer:* `dunyamuzelerimuzesi.com`
- *How I solved it:* Reviewed the network/HTTP traffic and VirusTotal relations associated with the ransomware payload to find the domain starting with `d`.
<img width="1055" height="586" alt="image" src="https://github.com/user-attachments/assets/67fc870f-f95e-48a8-ba19-c42900b40d86" />

## 8. Decrypt the Tender document and submit the flag

- *Answer:* `BTLO-T3nd3r-Fl@g`
- *How I solved it:* Used the TeslaCrypt decryption utility to decrypt the encrypted Tender document and recovered the flag.
<img width="1084" height="496" alt="image" src="https://github.com/user-attachments/assets/2a0f57f4-4cee-4410-a44b-ee73d3f8881e" />

## Conclusion

The host (`32bit Windows 7 Service Pack 1, build 7601`) downloaded the **TeslaCrypt** ransomware (`safecrypt.exe`, MD5: `4a1d88603b1007825a9c6b36d1e5de44`) over HTTP, with related traffic reaching `dunyamuzelerimuzesi.com`. According to the ransom note, files were encrypted using `RSA-4096`, and running the TeslaCrypt decryptor successfully recovered the Tender document and flag.

## Remediation

Block known malicious domains and file hashes at the perimeter firewall/EDR, and enforce strict web filtering to prevent drive-by or unverified executable downloads. Keep operating systems patched (decommission legacy Windows 7 hosts), restrict executable execution from temporary directories, and maintain offline, immutable backups to recover from ransomware attacks without paying a ransom.
<img width="830" height="679" alt="image" src="https://github.com/user-attachments/assets/ace93643-af61-4551-a794-0b871342ef40" />

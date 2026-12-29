# Log Analysis – Sysmon

*Log Analysis – Sysmon* is an *Easy* level log forensics challenge focused on *Sysmon event log analysis, detecting malicious execution, and tracing attacker activity*.

## Setup

Downloaded the lab archive, extracted the Sysmon log file, and opened it in *Mousepad* to begin investigating the suspicious host activity using `Ctrl + F` as a surgical filter.

## Challenge Walkthrough

## 1. What is the file that gave access to the attacker?

- *Answer:* `updater.hta`
- *How I solved it:* Started by checking `EventID: 1` (Process Creation) to trace what ran and what spawned it. Since there were too many logs, I filtered for `HostUrl=` to catch anything downloaded via a browser, which immediately revealed the downloaded payload and the attacker's URL.
<img width="1080" height="528" alt="image" src="https://github.com/user-attachments/assets/6e002dec-75ca-4171-bd54-766672616a81" />

## 2. What is the powershell cmdlet used to download the malware file and what is the port?

- *Answer:* `Invoke-WebRequest, 6969`
- *How I solved it:* Searched for `PowerShell` in the logs to locate the download command and identified both the cmdlet used and the port number.
<img width="1101" height="604" alt="image" src="https://github.com/user-attachments/assets/47f1212d-027e-4980-8f93-440fdefd3a1a" />

## 3. What is the name of the environment variable set by the attacker?

- *Answer:* `comspec=C:\windows\temp\supply.exe`
- *How I solved it:* After spotting `C:\windows\temp\supply.exe` during the PowerShell command execution, I searched for that path and found the modified `comspec` environment variable.
<img width="1068" height="583" alt="image" src="https://github.com/user-attachments/assets/7626c028-4612-40c1-a5fe-2a7069e2e4ea" />

> **Note:** `COMSPEC` normally points to `C:\Windows\System32\cmd.exe`. By changing `comspec` to `C:\windows\temp\supply.exe` and then launching `ftp.exe` (Event Record ID `1539`), the attacker abused `ftp.exe`'s shell escape command (`!`), which automatically executes whatever binary is defined in the `COMSPEC` environment variable—spawning `supply.exe`.

## 4. What is the process used as a LOLBIN to execute malicious commands?

- *Answer:* `ftp.exe`
- *How I solved it:* Searched the logs using the malware name (`supply.exe`) and traced its execution back to `ftp.exe` being abused as a Living-off-the-Land Binary (LOLBIN).
<img width="1089" height="739" alt="image" src="https://github.com/user-attachments/assets/5b9be416-7341-4fc7-899d-d1da18be9dd8" />

## 5. Malware executed multiple same commands at a time, what is the first command executed?

- *Answer:* `ipconfig`
- *How I solved it:* Reviewed the subsequent process creation logs spawned by the malware to identify the first reconnaissance command executed.
<img width="1114" height="739" alt="image" src="https://github.com/user-attachments/assets/731b5049-7e2d-40d0-bff2-4abcf88b3453" />

## 6. Looking at the dependency events around the malware, can you able to figure out the language, the malware is written?

- *Answer:* `python`
- *How I solved it:* Inspected the dependency and file creation events around the malware execution to determine the language it was built in.
<img width="1061" height="696" alt="image" src="https://github.com/user-attachments/assets/63cac171-c20a-4bb1-aace-c0e37d92d360" />

## 7. Malware then downloads a new file, find out the full url of the file download

- *Answer:* `https://github.com/ohpe/juicy-potato/releases/download/v0.1/JuicyPotato.exe`
- *How I solved it:* Checked the download/network events following the initial compromise and extracted the full URL pointing to the privilege escalation tool `JuicyPotato.exe`.
<img width="1074" height="768" alt="image" src="https://github.com/user-attachments/assets/6fe6bc3e-c01e-4639-a87b-51ca205e3191" />

## 8. What is the port the attacker attempts to get reverse shell?

- *Answer:* `9898`
- *How I solved it:* Analyzed the outbound connection/command events to identify the port used for the reverse shell attempt.
<img width="1063" height="720" alt="image" src="https://github.com/user-attachments/assets/d08a7e0f-054d-4846-876f-cc5e3e5f902c" />

## Conclusion

The attacker gained initial access through a malicious HTA payload (`updater.hta`), used PowerShell (`Invoke-WebRequest` on port `6969`) to drop a Python-based malware (`supply.exe`), and hijacked the `COMSPEC` environment variable to execute it via `ftp.exe`. From there, they ran reconnaissance (`ipconfig`), downloaded `JuicyPotato.exe` for privilege escalation, and attempted a reverse shell on port `9898`.

## Remediation

Restrict execution of high-risk LOLBINs (`ftp.exe`, `mshta.exe`) and enforce PowerShell logging and constrained language mode alongside strict egress firewall rules. Monitor Sysmon logs for unauthorized environment variable modifications (such as `COMSPEC`), suspicious `HostUrl=` downloads, and known privilege escalation binaries like `JuicyPotato.exe`.

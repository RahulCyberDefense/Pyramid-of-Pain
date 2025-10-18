# #1 Pyramid of Pain

**@Summit**

**What I’m doing**

I’m running a purple-team simulation for PicoSecure with an external penetration tester. The tester will attempt to execute malware on a simulated workstation while I configure detection and prevention controls. My goal — following the Pyramid of Pain — is to raise the adversary’s cost of operation by detecting and blocking indicators at multiple levels: hashes, IPs, domains, host artifacts, tools, and behaviors.

---

## Environment & Context

- Target: simulated internal user workstation (web server files were copied to my analysis machine).
- Tools used: malware sandbox for file analysis, company EDR / hash blocklist UI, firewall rule manager, DNS filter, and Sigma rule editor that targets Sysmon logs.
- Outcome I’m aiming for: push detections from simple indicators (hashes) up the pyramid toward behavioral detections so attackers must change TTPs (tactics, techniques, procedures).

## Attack 1: Block by Hash (Pyramid: Hashes)

![image.png](image.png)

**What I found**

- I uploaded `sample1` to a malware sandbox for analysis.
- The sandbox gave me a file hash (SHA256 / MD5 etc.) and general behavior details.

![image.png](image%201.png)

**Action I took**

1. I copied the file hash from the sandbox report.
2. I opened PicoSecure’s EDR hash management feature and added the hash to the blocklist (manual add).
3. I verified the hash entry was accepted so the EDR will detect and stop this exact file in future.

![image.png](image%202.png)

**Why this helps**

- Blocking by hash prevents that specific file from executing again. It’s fast but brittle — a modified binary gets a different hash.

## Attack 2: Block by IP (Pyramid: Infrastructure / IP addresses)

**What I found**

- Network analysis in the sandbox showed a suspicious HTTP request to an IP and sketchy URL (a C2 server).
- Destination IP observed: `154.35.10.113`.

![image.png](image%203.png)

![image.png](image%204.png)

**Action I took**

1. I reviewed the network section of the sandbox report (HTTP request / URL / IP).
2. I created a firewall rule via the firewall rule manager to deny outbound traffic from our internal network to `154.35.10.113`.
    - This blocks the malware’s ability to communicate with its C2 at that IP.

**Why this helps**

- Blocking IPs stops communications to known C2s. Attackers can change infrastructure, so it’s a medium difficulty to maintain.

## Attack 3: Block by Domain (Pyramid: Infrastructure / Domains)

**What I found**

- Sandbox DNS analysis showed the malware resolving a malicious domain.
- The domain is attacker-controlled (purchased and used for payload hosting / C2).

![image.png](image%205.png)

![image.png](image%206.png)

**Action I took**

1. I added the malicious domain to the DNS filter/blocklist so agents cannot resolve or reach it.
2. This forces attackers to buy and register a new domain or change DNS records to get connectivity — more expensive and time consuming.

**Why this helps**

- DNS blocking raises cost: attacker must update infrastructure and DNS to bypass it.

## Attack 4: Detect/Prevent Registry Tampering (Pyramid: Host Artifacts / Techniques)

**What I found**

- Sysmon / sandbox registry logs show the malware modifies Windows Defender settings to disable real-time protection.
- Example registry target (from the report): modifications to Windows Defender keys that turn real-time protection off.

![image.png](image%207.png)

![image.png](image%208.png)

**Action I took**

1. I created a Sigma rule that monitors Sysmon event logs and targets modifications to Windows Registry Modification.
2. I mapped the detection to ATT&CK technique **Defense Evasion (TA0005)** because the malware attempts to disable protective controls.

![image.png](image%209.png)

![image.png](image%2010.png)

![image.png](image%2011.png)

**Why this helps**

- Detecting registry modifications allows me to alert / block before the malware successfully disables Defender. This raises the attacker’s difficulty in achieving persistence and stealth.

## Attack 5: Detect Repeated Network Pattern (Pyramid: Tools / Behavior)

**What I found**

- Outgoing connection logs show a suspicious repeating pattern:
    - Destination IP: `51.102.10.19`
    - Occurs every ~30 minutes
    - Destination port: `443`
    - Packet size: consistently ~97 bytes

![image.png](image%2012.png)

**Action I took**

1. I decided a behavior-based Sigma rule targeting Sysmon network connection events would detect the repeating beacon pattern.
2. I authored a Sigma rule to match:
    - Destination IP `51.102.10.19` AND
    - Destination port `443` AND
    - Packet size ~97 (available in logs) OR recurring 30-minute interval (if my SIEM supports frequency/time-based patterns).

![image.png](image%2013.png)

![image.png](image%2014.png)

I validated the rule using the Sigma editor / validator. The rule flagged the malicious event — success.

**Why this helps**

- Behavioral detections (beaconing cadence, packet size) are resilient to simple TTP changes and force attackers to alter tool behavior or communication patterns.

## Attack 6: Detect File Creation (Pyramid: Host Artifacts / Data Exfiltration)

**What I found**

- Logs indicate the malware is writing collected data to a temporary file:
    - Path: `%TEMP%\exfiltr8.log`
    - The file contains `systeminfo`, `ipconfig`, and `netstat` output.

![image.png](image%2015.png)

**Action I took**

1. I created a Sigma rule targeting Sysmon file create/modify events for the `%TEMP%\exfiltr8.log` filename (or generic suspicious temp file patterns).
2. The rule focuses on file creation/modification Sysmon events and checks for creation of `exfiltr8.log` in `%TEMP%`.

![image.png](image%2016.png)

![image.png](image%2017.png)

1. I validated the Sigma rule and confirmed it detected the activity. I then added the detection to my prevention workflow (block or quarantine action for processes that create such files).

**Why this helps**

- Blocking or alerting on suspicious file creation prevents data staging for exfiltration and forces adversaries to change how they collect and exfiltrate.

## Final Reflection — Chasing the Attacker up the Pyramid

- I started with **hash blocking** (fast but weak).
- Then I blocked **IPs** and **domains** (harder to change than a hash).
- I moved to **host-level artifacts** (registry modifications, file creation) and **tool/behavioral detections** (beaconing patterns).
- Each step raised the attacker’s cost of operation (Pyramid of Pain): from trivial indicator changes to needing to alter tool behavior and TTPs.
- Outcome: I was able to detect and stop multiple simulated attacks across different indicator types, which would force the attacker to expend resources to change their campaign.
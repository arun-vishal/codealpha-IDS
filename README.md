**Intrusion Detection System (IDS) with Snort**



**Project Overview**



This project demonstrates the deployment and configuration of a signature-based Intrusion Detection System (IDS) using Snort on Windows. The IDS continuously monitors network traffic and generates alerts when suspicious or malicious activities are detected.



**Objectives**



Install and configure Snort IDS on Windows.



Develop and apply custom detection rules.



Monitor network traffic in real time.



Detect and alert on ICMP ping, ping flood, and port scan attacks.



**Tools \& Technologies**

**Snort 2.9.20**



Windows Operating System



GitHub (for version control and documentation)



**ICMP Ping Detection**



**snort**



alert icmp any any -> any any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)



**Ping Flood Detection**



**snort**



alert icmp any any -> any any (msg:"Possible Ping Flood"; detection\_filter:track by\_src, count 10, seconds 5; sid:1000002; rev:1;)



**Port Scan Detection**



**snort**



alert tcp any any -> any any (flags:S; msg:"Possible Port Scan"; detection\_filter:track by\_src, count 20, seconds 10; sid:1000003; rev:1;)



**Results**



Successfully detected ICMP ping traffic.



Identified ping flood activity with real-time alerts.



Detected potential port scanning attempts.



Alerts were generated and logged for further analysis.



**Evidence**



Screenshots of detection results are available in the Screenshots folder for validation and documentation purposes.



**Conclusion**



The IDS was successfully implemented using Snort. The configured rules effectively detected suspicious network activities and generated real-time alerts, validating the functionality of a signature-based intrusion detection system.



This version uses professional formatting, clear section headers, and concise technical language. It also emphasizes validation and documentation, which is often expected in professional project reports.



Would you like me to also create a step-by-step installation and configuration guide (like a professional deployment manual) to complement this README? That would make it even more useful for others trying to replicate your project.


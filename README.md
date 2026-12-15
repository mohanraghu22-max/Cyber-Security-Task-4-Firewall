# Cyber-Security-Task-4-Firewall
Cyber Security Internship Task 4 - Windows Firewall Configuration
# Cyber Security Internship – Task 4

## Setup and Use a Firewall on Windows

### Objective
Configure and test basic firewall rules to allow or block network traffic.

### Tools Used
- Windows 11
- Windows Defender Firewall with Advanced Security
- Windows PowerShell

### Practical Implementation
1. Opened Windows Defender Firewall.
2. Viewed existing inbound and outbound rules.
3. Created a new inbound firewall rule.
4. Selected TCP protocol and local port 23.
5. Selected Block the Connection.
6. Applied the rule to Domain, Private and Public profiles.
7. Verified the rule using PowerShell.
8. Disabled the temporary test rule.

### Firewall Verification
- Display Name: Block Telnet Port 23
- Enabled: True (during verification)
- Direction: Inbound
- Action: Block
- Profile: Any

### Result
Successfully created and verified an inbound firewall rule to block TCP traffic on port 23.

### Conclusion
Learned how to configure Windows Firewall, manage inbound and outbound rules, and verify firewall configurations using PowerShell.

# Day 7: Phishing, Pharming, Evil Twin & Social Engineering

---

## Tools

- **[isitphishing.org](https://www.isitphishing.org/):** Free online tool to check whether a website URL, link, or brand name is potentially associated with phishing.
- **[phishtank.org](https://phishtank.org/):** Free, community-driven platform to report, verify, track, and identify phishing websites.

---

## Smishing & Vishing

- **Smishing:** Phishing via SMS.
  - Example: "Your bank account blocked. Click here."
- **Vishing:** Voice phishing via phone call.
  - Example: "I am from bank fraud department. Tell me your OTP."

---

## Pharming

Victim is redirected to a **fake website** even if they type the correct website address.

- **Phishing:** User clicks a malicious link.
- **Pharming:** Redirection happens silently.

### Method 1: DNS Poisoning

Attacker compromises the DNS server **or** the local router.

- User types `www.bank.com`
- DNS returns the attacker's IP address
- User lands on the fake site

### Method 2: Hosts File Modification

Malware edits `C:\Windows\System32\drivers\etc\hosts`

- Example: `192.168.1.200   www.bank.com`
- User is now redirected locally.

### Why Pharming Is Dangerous

- No suspicious email
- No obvious link
- Looks like the real domain
- Harder for users to detect

### SOC Detection Indicators

- Sudden DNS record changes
- Suspicious DNS responses
- Internal DNS anomalies
- Multiple users resolving the same domain to an unusual IP
- Hosts file modification alerts
- Certificate mismatch errors

### Real SOC Scenario

**Alert:** Multiple users accessing `bank.com` resolving to a foreign IP.

**Investigation:**

- Check DNS logs
- Compare with known legitimate IP
- Check for DNS server compromise
- Check endpoint for hosts file tampering

---

## Evil Twin Attack

Attacker creates a **fake WiFi access point** that looks identical to a legitimate one.

- Real WiFi: `Cafe_WiFi`
- Attacker creates: `Cafe_WiFi_Free`
- Users connect unknowingly.

### How It Works

1. Attacker sets up a rogue access point
2. Victim connects
3. Attacker intercepts traffic
4. Credentials captured
5. Session hijacking possible

**Often leads to:** MITM, credential theft, cookie stealing, fake captive portal login pages.

### Why It's Dangerous

- Very easy to execute
- No technical skill required
- Common in airports, hotels, cafes, conferences

### SOC Detection Indicators

**Inside corporate environment:**

- Unauthorized access point detected
- Duplicate SSID detected
- ARP spoofing alerts
- Unusual DHCP server detected
- Network traffic interception patterns

**Enterprise SOC teams use:**

- Wireless IDS (WIDS)
- Network Access Control (NAC)
- Certificate-based WiFi auth (802.1X)

---

## Social Engineering

Psychological manipulation to trick people into:

- Revealing sensitive info
- Granting access
- Performing security-breaking actions
- Installing malware
- Transferring money

It exploits **human vulnerabilities**, not technical vulnerabilities.

### Core Psychological Attacks

| Principle | Example | Why It Works |
| --- | --- | --- |
| **Authority** | "This is IT department. Share your password for system maintenance." | Humans are conditioned to obey authority. |
| **Urgency** | "Your account will be deleted in 10 minutes." | Removes logical thinking; victim panics and clicks immediately. |
| **Fear** | "Income tax notice attached." | Fear disables rational analysis. |
| **Scarcity** | "Only 2 bonus slots remaining." | Triggers impulsive decisions. |
| **Reciprocity** | "I helped you last week, can you send me this document?" | Creates obligation. |
| **Familiarity & Trust** | Impersonate colleagues, use internal language, reference real projects. | Looks legitimate. |

---

## Types of Social Engineering Attacks

### Pretexting

Attacker creates a fake scenario (pretext) to gain trust.

- Example: "Hi, I'm from IT. We're upgrading VPN. Please confirm your credentials."
- This is planned and researched.

### Baiting

Attacker offers something tempting.

- Free movie download
- Free cracked software
- USB labeled "Salary Data"
- Curiosity + greed = compromise.

### Watering Hole Attack

Attacker compromises a website frequently visited by the target group.

- Example: Government employees frequently visit a specific portal; attacker injects malware into that site.
- Very targeted.

---

## Social Engineering Attack Lifecycle

1. **Reconnaissance:** LinkedIn, company website, social media
2. **Relationship Building:** Email conversation, phone call
3. **Exploitation:** Credentials, file execution, access granted
4. **Exit:** Delete traces, begin technical attack

---

## SOC Analyst Perspective

As SOC L1, you usually see:

- Suspicious login after phishing
- VPN login from new location
- Email forwarding rules created
- MFA reset request
- Multiple password reset attempts
- Impossible travel login

---

## Social Engineering in Indian Context

- Fake GST notices
- Fake income tax emails
- Fake courier delivery scams
- KYC verification fraud
- Bank OTP scams
- Fake job offer scams

**Many SOC alerts relate to:** credential harvesting, OTP compromise, account takeover.

### How Organizations Defend

- Security awareness training
- Phishing simulation campaigns
- Email filtering
- MFA enforcement
- Domain monitoring
- Zero trust approach

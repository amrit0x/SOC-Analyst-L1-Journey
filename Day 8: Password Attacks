# Day 8: Password Attacks

---

## Tools

- **CUPP (Common User Passwords Profiler):** Generates personalized wordlists from personal details (name, DOB, pet name, hobbies). Used to test weak, predictable passwords.
- **Crunch:** Generates custom wordlists from a specified length range (min/max) and character set. Used for brute-force or dictionary-based testing.
- **wordlists.assetnote.io:** Up-to-date wordlists that are effective against the most popular technologies.
- **Ophcrack:** Free Windows password cracker based on rainbow tables.

---

## Attack Types

### Reverse Brute Force

One password against many users (the opposite of many passwords against one user). Similar to password spraying, but usually focused on one known weak password (e.g. "Summer2025"). Used when the attacker believes the company uses a predictable pattern.

### Password Spraying

One password → many users (1000 users → `Welcome@123`).

- **Why it works:** Employees use predictable corporate patterns: `Company@2025`, `Welcome@123`, `P@ssword1`.
- **SOC indicators:** One attempt per account, spread over many usernames, attempts spaced over time, no lockout triggered.

### Hybrid

Dictionary + variations, customized to the target organization (`Company@2023`, `Company@2024`, `Company@123`).

- **SOC indicators:** Slight password variations, targeted at the company name.

### Rainbow Table

The attacker steals a database of password hashes (MD5, SHA1, etc.) and uses precomputed rainbow tables to reverse them into plaintext. The SOC may not see this directly, but the DFIR team might during investigation.

### Credential Stuffing

Uses previously leaked username/password combos from data breaches. If one site is breached, the attacker tests the same credentials on Email, Banking, VPN, and Corporate login (users reuse passwords).

- **SOC indicators:** Login attempts from multiple IPs, valid (username + password) but from an unusual location, "impossible travel" alerts, high login success after many failures.

### MFA Fatigue

The attacker gets the password and logs in repeatedly, the victim receives many MFA push notifications, and approves out of frustration.

- **SOC sees:** Multiple MFA requests followed by a successful login. Very common in Azure AD environments.

---

## Commonly Targeted

RDP (port 3389), SSH (port 22), VPN portals, web applications, database login panels.

---

## Attack Chain Example

Phishing email → Credentials stolen → Attacker attempts VPN login → MFA blocks access → Attacker performs password spraying against multiple accounts → Compromises a weakly protected service account → Uses its permissions to gain internal access.

---

## SOC L1 Investigation (Alert: "Multiple failed login attempts")

**Check:**

- Source IP
- Geo location
- Username targeted
- Success or only failures
- Time frequency
- Account lockout triggered
- Any successful login after failures
  - **If yes → escalate immediately.**

### Important Logs

- **Windows:**
  - `4625` = Failed login
  - `4624` = Successful login
  - `4776` = NTLM authentication
  - `4740` = Account lockout
- **Linux:**
  - `/var/log/auth.log` (SSH login attempts)
- **Firewall:**
  - Repeated connection attempts
  - Blocked connection spikes

---

## Prevention

- Account lockout policy
- MFA enforcement
- Rate limiting
- CAPTCHA
- Geo-blocking
- Strong password policy
- Disabling default accounts

---

## Attack Comparison

| Attack | Speed | Detection Difficulty | Common in SOC |
| --- | --- | --- | --- |
| Brute Force | High | Easy | Very Common |
| Dictionary | Medium | Medium | Common |
| Password Spraying | Low & Slow | Hard | Very Common |
| Credential Stuffing | Medium | Hard | Very Common |
| Hybrid | Medium | Medium | Common |
| Rainbow Table | Offline | Hard | Post-breach |
| MFA Fatigue | Stealthy | Hard | Increasing |

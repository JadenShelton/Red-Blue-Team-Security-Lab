# Blue Team Incident Response – Security Lab

## Objective
Investigate and respond to a simulated security incident involving reconnaissance and application-layer exploitation attempts.

---

## Environment
- Decoy Nginx web server
- PostgreSQL decoy service
- OWASP Juice Shop application
- Centralized logging for analysis

---

## Detection Summary
- Unusual HTTP request patterns
- Directory enumeration attempts
- TLS handshake probing
- Nmap NSE signature indicators

---

## Investigation Process
1. Log review across all exposed services
2. Identification of attacker source IP
3. Correlation of activity across timestamps
4. Reconstruction of attacker timeline
5. Impact assessment

---

## Impact Assessment
- No host-level compromise detected
- Application-layer exposure identified
- Authentication bypass and error handling abuse observed

---

## Recommendations
- Increase verbosity of application logging
- Enable WAF rules for enumeration patterns
- Restrict administrative endpoints
- Implement alerting for NSE-based probes
- Harden exposed services

---

## Outcome
The incident was successfully detected, analyzed, and contained with no persistent compromise.

---

## Skills Applied
- Log correlation
- Threat analysis
- Timeline construction
- Defensive security planning

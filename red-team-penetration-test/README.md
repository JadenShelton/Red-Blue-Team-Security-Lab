# Red Team Penetration Test – Security Lab

## Objective
Assess the security posture of a web application server by identifying exposed services, validating authentication weaknesses, and evaluating potential impact.

---

## Scope
- Apache Tomcat server
- Tomcat Manager interface (port 8180)
- Authorized lab environment only

---

## Methodology
1. Network reconnaissance and service enumeration
2. Web interface discovery
3. Credential validation
4. Post-authentication capability assessment
5. Impact analysis and remediation planning

---

## Key Findings
- Apache Tomcat Manager interface publicly accessible
- Default credentials (`tomcat:tomcat`) enabled administrative login
- Administrative access allowed application (WAR) upload
- Capability for remote code execution through uploaded applications

---

## Impact
- Full administrative control of the Tomcat server
- Ability to deploy malicious applications
- Potential for lateral movement and persistence

---

## Remediation Recommendations
- Disable or restrict access to Tomcat Manager
- Remove default credentials immediately
- Enforce strong authentication
- Apply network segmentation
- Keep Tomcat and dependencies fully patched

---

## Tools Used
- Nmap
- Metasploit
- Web browser-based validation

---

## Notes
This assessment intentionally avoided persistent compromise or destructive actions.

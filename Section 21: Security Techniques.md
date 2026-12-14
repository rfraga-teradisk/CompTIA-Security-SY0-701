# Security Techniques

## Objectives
- 4.1 - Given a scenario, apply common security techniques to computing resources
- Understand preventive, detective, corrective, and compensating controls
- Compare technical, operational, managerial, and physical techniques
- Connect security techniques to real protection and response activities

## Table of Contents

1. [Security Techniques](#security-techniques)
2. [Preventive Controls](#preventive-controls)
3. [Detective Controls](#detective-controls)
4. [Corrective Controls](#corrective-controls)
5. [Compensating Controls](#compensating-controls)
6. [Cryptographic Techniques](#cryptographic-techniques)
7. [Operational Techniques](#operational-techniques)
8. [Wireless Installation](#wireless-installation)
9. [Mobile Device Security](#mobile-device-security)
10. [Wireless Security](#wireless-security)
11. [Application Security](#application-security)
12. [Key Takeaways](#key-takeaways)

## Security Techniques

- **Security Technique:** A method or control used to protect systems, detect threats, reduce risk, or recover from incidents.
- Security techniques work best when layered together.

## Preventive Controls

- **Preventive Control:** Stops or reduces the chance of an incident before it happens.

Examples:
- MFA
- Firewall rule
- Least privilege
- Encryption
- Patch management
- Security awareness training
- Secure configuration baseline

## Detective Controls

- **Detective Control:** Identifies suspicious or unwanted activity.

Examples:
- SIEM alert
- IDS alert
- EDR alert
- File integrity monitoring
- Log review
- Vulnerability scan
- User behavior analytics

## Corrective Controls

- **Corrective Control:** Fixes a problem or reduces damage after an event.

Examples:
- Patch deployment
- Malware removal
- Account reset
- Backup restoration
- Configuration rollback
- Firewall block rule

## Compensating Controls

- **Compensating Control:** Alternate control used when the preferred control cannot be used immediately.

Example:
- If a patch cannot be installed yet, restrict access with firewall rules and increase monitoring.

## Cryptographic Techniques

- **Hashing:** Verifies data integrity.
- **Encryption:** Protects confidentiality.
- **Digital Signature:** Supports integrity, authentication, and non-repudiation.
- **Certificate:** Supports trust and secure communication.

## Operational Techniques

- Change management
- Access reviews
- Incident response playbooks
- Backup testing
- Tabletop exercises
- Security monitoring
- User training

## Wireless Installation

- A **site survey** identifies coverage, capacity, client capabilities, interference, building materials, and access point locations. Consider neighboring networks and adjacent floors.
- Plan antenna type/direction, transmit power, channels, and coverage overlap for roaming. Overlap alone does not guarantee seamless roaming; validate with representative clients.
- A **Wi-Fi analyzer** reports wireless networks and channel use; a **spectrum analyzer** also detects non-Wi-Fi interference.
- A **heat map** visualizes measured or predicted signal strength, signal-to-noise ratio (SNR), and coverage. Validate installation with a post-deployment survey and capacity testing.

## Mobile Device Security

| Model | Ownership and selection | Security considerations |
| --- | --- | --- |
| **BYOD** — bring your own device | Employee owns and selects the device | Balance corporate controls with personal privacy; define support and wipe scope. |
| **COPE** — corporate-owned, personally enabled | Organization owns the device and permits personal use | Separate work and personal data while enforcing corporate policy. |
| **CYOD** — choose your own device | User chooses from an approved list; ownership depends on policy | Approved choices simplify support and security. |

- **MDM (mobile device management):** Enforces enrollment, encryption, screen locks, updates, restrictions, and supported remote lock/wipe actions. Define privacy, consent, and recovery procedures; offline devices may not receive wipe commands.
- **MAM (mobile application management):** Controls work applications and data. **UEM (unified endpoint management)** extends management across endpoint types.
- **Sandboxing/containerization:** Isolates applications or separates work data from personal data. Restrict unauthorized sharing and apply least privilege.
- **Geofencing** applies rules within geographic boundaries; **geotagging** attaches location metadata to data. Location tracking requires appropriate policy and permissions.
- **Cellular:** Uses carrier infrastructure; protect sensitive application traffic with TLS and assess device and carrier risks.
- **Wi-Fi:** Verify the intended network, use strong authentication, and avoid automatically joining unknown networks.
- **Bluetooth:** Provides short-range personal area connectivity. Disable it when unnecessary, use secure pairing, and remove unneeded paired devices.
- See [secure baselines and hardening in Section 20](<Section 20: Hardening.md#baseline-configuration>).

## Wireless Security

- **WPA2:** Commonly uses AES-CCMP. Personal mode uses a pre-shared key; Enterprise mode uses 802.1X/EAP. Avoid obsolete WEP and WPA/TKIP.
- **WPA3-Personal:** Uses **SAE (Simultaneous Authentication of Equals)** for password-based authentication, improving resistance to offline password guessing. Strong passwords remain necessary.
- **WPA3-Enterprise:** Uses 802.1X/EAP. Its **192-bit security mode** uses a stronger suite including GCMP-256 and SHA-384; this suite does not apply to every WPA3 network.
- **Protected management frames (PMF):** Protect selected management frames against forgery, including deauthentication/disassociation attacks. Required for WPA3 connections; optional in WPA2. PMF does not prevent RF jamming. Transition modes may permit legacy WPA2 clients. See [Cisco's WPA3 deployment guide](https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/technical-reference/wpa3-dg.pdf).

### Enterprise Authentication and AAA

- **AAA:** Authentication verifies identity, authorization determines permitted access, and accounting records activity.
- **802.1X:** The client is the **supplicant**, the access point/controller is the **authenticator**, and a backend server commonly provides **RADIUS** authentication.
- The client exchanges **EAPOL (EAP over LAN)** with the authenticator, which relays authentication to the server. RADIUS ports and shared secrets are configured on infrastructure, not negotiated by the wireless client.
- **EAP-TLS** uses client and server certificates. **PEAP** and **EAP-TTLS** establish a TLS tunnel for inner authentication. Validate server certificates and expected identities to reduce rogue access point credential theft.
- Authentication establishes keying material for subsequent link encryption. A directory such as Active Directory can support identity lookup; it is distinct from the wireless authentication protocol.

## Application Security

- **Input validation:** Check data type, length, range, and permitted formats on the server. Prefer allowlists. Combine validation with parameterized queries and context-appropriate output encoding; validation alone does not prevent SQL injection or XSS.
- Functional validation checks business requirements; security testing also checks misuse, authorization failures, and hostile inputs.

### Secure Cookies and Sessions

- Store an opaque session identifier rather than passwords in a session cookie. Keep sensitive session data on the server; expire and rotate sessions appropriately.
- **Secure:** Restricts cookie transmission to HTTPS.
- **HttpOnly:** Prevents JavaScript from reading the cookie; browsers still send it with eligible requests. Reduces cookie theft through XSS but does not eliminate XSS.
- **SameSite:** Controls cookie transmission with cross-site requests and helps mitigate CSRF. Choose Strict, Lax, or None to match application needs; None requires Secure. Add other CSRF protections where needed.
- Limit cookie domain/path scope and lifetime. `session.use_only_cookies` is a PHP session setting, not a cookie attribute. See [MDN's cookie reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie).

### Code Signing and Security Testing

- **Code signing:** A publisher signs a code digest with a private key. Recipients verify the signature using the public key and check certificate trust and applicable validity/revocation requirements. Signing supports integrity and publisher authenticity; signed code may still contain vulnerabilities or malware.
- **SAST (static application security testing):** Examines source code, bytecode, or binaries without executing the application. Identifies potential weaknesses early; findings require review.
- **DAST (dynamic application security testing):** Tests exposed interfaces of a running application without requiring source access. May miss paths that testing does not exercise.
- Combine SAST and DAST with dependency checks and manual review. Neither proves that an application is vulnerability-free.
- Track the devices, software, and services being protected through [asset management in Section 12](<Section 12: Asset and Change Management.md#asset-lifecycle>).

## Key Takeaways

- Security techniques should support prevention, detection, response, and recovery.
- Layered controls reduce the chance that one failure causes a major incident.

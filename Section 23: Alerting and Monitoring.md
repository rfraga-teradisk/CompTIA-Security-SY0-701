# Alerting and Monitoring

## Objectives
- 4.4 - Explain security alerting and monitoring concepts and tools
- Understand important log sources
- Explain alert quality, tuning, and triage

## Table of Contents

1. [Monitoring](#monitoring)
2. [Monitoring Resources](#monitoring-resources)
3. [Log Aggregation](#log-aggregation)
4. [Alerting](#alerting)
5. [Log Sources](#log-sources)
6. [SIEM](#siem)
7. [SOAR](#soar)
8. [Data from Security Tools](#data-from-security-tools)
9. [SNMP Traps and Security](#snmp-traps-and-security)
10. [Network and Flow Analysis](#network-and-flow-analysis)
11. [Scanning](#scanning)
12. [Security Content Automation Protocol (SCAP)](#security-content-automation-protocol-scap)
13. [Alert Examples](#alert-examples)
14. [Alert Tuning](#alert-tuning)
15. [Triage](#triage)
16. [Monitoring and Response Workflow](#monitoring-and-response-workflow)
17. [Key Takeaways](#key-takeaways)

## Monitoring

- **Monitoring:** Collecting and reviewing activity from systems, networks, applications, cloud platforms, and security tools.
- Monitoring provides visibility into normal and abnormal behavior.

## Monitoring Resources

- **Systems:** Monitor CPU, memory, disk space/I/O, running services, uptime, and security events.
- **Applications:** Monitor response times, errors, authentication, availability, transactions, and suspicious use across web, email, database, collaboration, VoIP, and other services.
- **Infrastructure:** Monitor physical and virtual servers, cloud resources, containers, storage, routers, switches, wireless equipment, and network links.
- Establish baselines for normal behavior and investigate deviations in context; a performance spike alone does not prove an attack.
- Include relevant identity and user activity to support access reviews and zero trust decisions. Select coverage based on risk and organizational requirements.
- Automation improves scale and repeatability, but does not inherently make results more accurate. Incorrect rules, missing telemetry, or poor configuration can automate mistakes.
- Assess effectiveness using collection coverage, delivery tests, alert quality, and detection/response times rather than the number of tools deployed.

### Agent-Based and Agentless Monitoring

| Approach | How it works | Main considerations |
| --- | --- | --- |
| Agent-based | A dedicated collector or endpoint agent runs on the monitored system and gathers local telemetry. | Can provide detailed process, file, and security events; requires deployment, permissions, updates, and resource capacity. |
| Agentless | A remote collector uses existing services or interfaces such as APIs, SNMP, WMI, SSH, or HTTPS. | Avoids installing a dedicated monitoring agent on each target, but still needs supported interfaces, credentials, connectivity, and configuration. |

- **Agentless does not mean no software runs on the target:** SNMP uses a resident SNMP agent, and WMI uses Windows services. The distinction usually concerns whether a dedicated monitoring product agent must be installed.
- **WMI** means **Windows Management Instrumentation**, not Windows Management Interface.
- Both approaches can use polling or event delivery. Telemetry detail and latency depend on the interface and configuration; neither approach universally provides better accuracy or real-time coverage.
- SSH can support remote checks, but cloud agents are not generally required to operate within SSH sessions. For example, AWS Systems Manager Agent communicates with service endpoints over HTTPS.
- A VPN client supplies connectivity and may expose posture or connection telemetry; it is not automatically a general-purpose monitoring agent.
- Endpoint products such as Cortex XDR can block configured exploit techniques and report activity, but the transcript's successful prevention scenario is an example, not a guarantee for every exploit or a complete eDiscovery process.

Sources: [Zabbix SSH checks](https://www.zabbix.com/documentation/current/en/manual/config/items/itemtypes/ssh_checks), [Zabbix SNMP monitoring](https://www.zabbix.com/documentation/current/en/manual/config/items/itemtypes/snmp), [Microsoft WMI](https://learn.microsoft.com/en-us/windows/win32/WmiSdk/about-wmi), [AWS SSM Agent connectivity](https://docs.aws.amazon.com/en_en/systems-manager/latest/userguide/troubleshooting-ssm-agent.html), [Cortex XDR exploit prevention](https://docs-cortex.paloaltonetworks.com/r/Cortex-XDR/Cortex-XDR-3.x-Documentation/Set-up-exploit-prevention-profiles).

## Log Aggregation

- **Aggregation:** Collecting logs from multiple sources for centralized search and analysis. Agents, forwarding, APIs, or file transfers may be used; whole-file replication is only one approach.
- **Parsing:** Extracting fields such as timestamp, user, source IP, and event type.
- **Normalization:** Converting fields to consistent formats and names; this is a related processing step, not a requirement for collecting logs.
- Pipelines may filter, enrich, deduplicate, or combine multiline records such as stack traces.
- Sources include cloud services, containers, servers, applications, databases, endpoints, and network/IoT/mobile devices. Syslog carries log messages; auditd records Linux audit events; SNMP traps are device notifications that can feed monitoring.
- Sensitive fields may be redacted, masked, or replaced with tokens. **Security tokenization** replaces a sensitive value with a substitute; parsing text into tokens has a different meaning. No technique is universally the most common or effective choice.
- Protect logs in transit and storage, restrict access, synchronize source clocks, and define retention requirements.

Typical flow: **Sources → collection and processing → storage/search or SIEM → analysis, dashboards, and alerts**.

Sources: [NIST SP 800-92: Log Management](https://csrc.nist.gov/pubs/sp/800/92/final), [PCI SSC Tokenization Guidelines](https://www.pcisecuritystandards.org/documents/Tokenization_Product_Security_Guidelines.pdf).

## Alerting

- **Alert:** A notification that specific activity may require investigation.
- Alerts may come from SIEM, EDR, IDS/IPS, firewalls, cloud tools, or email security systems.

A good alert should include:
- Alert name
- Severity
- User
- Host
- IP address
- Timestamp
- Source log
- Reason it triggered
- Suggested triage steps

### Alerting Practices

- **Alerting:** Notify responders when event rules, thresholds, or anomaly detections trigger; delivery may use email, SMS, push notifications, or incident-management integrations.
- **Alert tuning:** Adjust thresholds, conditions, suppression, and routing to reduce noise and improve relevance without concealing real threats.
- Prefer actionable notifications with clear ownership, investigation steps, and escalation through a ticketing or incident-management system.
- Prioritize by severity, confidence, asset criticality, and business impact. Human reports deserve investigation, but do not automatically outrank automated detections.
- Group related alerts, remove duplicate notifications, and route them to appropriate responders. Broadcast widely when the incident communication plan calls for it.
- Automation can coordinate response; human oversight remains appropriate for consequential or uncertain actions. API gateways and serverless platforms are optional implementation choices.
- A **false positive** flags benign activity as suspicious. A **false negative** misses malicious activity. An alert that was generated but ignored or not delivered represents a response or delivery failure; it is not automatically a detector false negative.

Sources: [Prometheus Alerting Practices](https://prometheus.io/docs/practices/alerting/), [NIST False Negative Definition](https://csrc.nist.gov/glossary/term/false_negative).

## Log Sources

Important log sources:
- Authentication logs
- Firewall logs
- DNS logs
- VPN logs
- Proxy logs
- Endpoint logs
- Cloud audit logs
- Email security logs
- Web server logs

### Access-Control Visibility

- An access review shows who **can** reach a resource; audit logs show who **did** attempt or obtain access. Both are needed to find unauthorized access and privilege creep.
- Collect relevant authentication failures and successes, account and role changes, privileged actions, sensitive data access where supported, cloud sharing or policy changes, and physical access control system (PACS) events. Include remote access and third-party repositories or storage when they hold important data.
- Send selected events to a central monitoring service or security operations center (SOC). Check that logging is enabled, timestamps and identities are usable, and retention meets the organization's requirements. Tune alerts for risk rather than assuming every event must generate an alert.
- A SIEM correlates events; SOAR can coordinate or automate investigation and response. The current name of the cloud SIEM/SOAR product formerly called Azure Sentinel is [Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/overview).

## SIEM

- **SIEM:** Security Information and Event Management; combines security information management (SIM) with security event management (SEM).
- Collects, stores, searches, normalizes, and correlates events from endpoints, identities, applications, network devices, and cloud services.
- Rules, threat intelligence, and behavioral analytics can generate alerts and group related events for investigation. Detection can be real-time, near-real-time, or scheduled, depending on ingestion and analytics.
- Supports dashboards, threat hunting, investigations, auditing, and reporting. File integrity and access-audit information may come from integrated sources; not every SIEM directly implements every monitoring function.
- Parsing and normalization standardize data for analysis; they do not establish that source events are correct. Retain an appropriate evidence trail and test collection completeness.
- SIEM helps detect and investigate threats, but cannot guarantee detection before business impact or prove compliance by itself.
- Configure use cases, collection scope, retention, access controls, alert owners, ticketing, tuning, and response procedures. Review logs and hunt for threats routinely, including when no alert has fired.
- Examples include Microsoft Sentinel, Splunk Enterprise Security, and Elastic Security. The Elastic Stack provides collection, storage, search, and visualization components; it is not simply a collection of interchangeable SIEM tools, and features/licensing vary.
- Microsoft Sentinel was formerly Azure Sentinel. Cisco acquired Splunk in March 2024; the transcript's ownership statement concerns Splunk, not Red Hat Enterprise Linux.
- **Amazon Inspector is a vulnerability-management service**, not a SIEM; its findings can feed wider security workflows.

Sources: [Microsoft Sentinel overview](https://learn.microsoft.com/en-us/azure/sentinel/overview), [Elastic Security](https://www.elastic.co/docs/solutions/security), [Cisco's Splunk acquisition](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2024/m03/cisco-completes-acquisition-of-splunk.html), [Amazon Inspector overview](https://docs.aws.amazon.com/inspector/latest/user/).

## SOAR

- **SOAR:** Security Orchestration, Automation, and Response.
- **Orchestration** connects tools and coordinates workflows; **automation** executes repeatable tasks; **response** manages investigation, containment, remediation, and case handling.
- Receives alerts from SIEM, EDR, cloud services, or other sources, enriches them with context, and applies playbooks/runbooks. SOAR is a workflow and response platform, not merely an event repository.
- Example workflow: **Alert → enrich with asset/user/threat context → triage and prioritize → select playbook → act → validate and document**. Steps may loop as new evidence arrives.
- Actions can include creating tickets, gathering evidence, notifying responders, blocking indicators, or isolating endpoints. Use asset criticality, confidence, data sensitivity, business impact, and response commitments to select actions and escalation.
- Playbooks can be fully automated, require analyst approval for selected steps, or guide manual work. Automation should use tested logic, scoped permissions, action logging, and appropriate human oversight.
- SIEM and SOAR can be separate products or integrated capabilities. Their combination can improve operations, but is not universally the optimal deployment; suitability depends on needs, integrations, cost, and operational maturity.
- Security automation can also support authorized assessment and testing, but offensive or deception actions are not required features of every SOAR deployment.

Source: [Microsoft Sentinel SOAR and playbooks](https://learn.microsoft.com/en-us/azure/sentinel/automation/automation).

### Alert Context and Playbooks

- Map alerts to incident categories and choose playbooks using asset criticality, data sensitivity, alert confidence/severity, business impact, and agreed response targets. Numeric scales and colors are organization-specific, not SOAR standards.
- A service-level agreement can set response obligations; customer size alone is not a sufficient risk-prioritization rule.
- A **playbook** describes an incident-handling workflow and decision points. A **runbook** documents a specific procedure. Terminology varies across products, and either can include manual or automated steps.
- Example: a suspicious-login alert triggers user/IP enrichment and a ticket automatically; an analyst approves session revocation when the evidence supports it; the workflow validates the result and records the actions.

Sources: [Microsoft Sentinel automation](https://learn.microsoft.com/en-us/azure/sentinel/automation/automation), [AWS runbooks](https://docs.aws.amazon.com/wellarchitected/latest/framework/ops_ready_to_support_use_runbooks.html).

## Data from Security Tools

### Antivirus and Endpoint Protection

- Antivirus/antimalware aims to detect, block, quarantine, and remove malicious software such as viruses, worms, Trojans, spyware, and ransomware. It is one layer of defense, not complete protection from every exploit or advanced persistent threat (APT). Ransomware is malware; an APT describes sustained threat activity, not a synonym for ransomware.
- **Signature detection:** Matches known malicious patterns or indicators.
- **Heuristic detection:** Uses suspicious code characteristics and rules to identify potentially malicious files.
- **Behavioral detection:** Monitors process, file, and service activity for suspicious actions, including activity without a known malware signature.
- Products may combine scheduled/on-demand scans, real-time protection, reputation checks, cloud analysis, and sandbox execution. Coverage of memory, files, downloads, email, or network traffic depends on the product and configuration; antivirus does not universally inspect every incoming packet.
- **Sandboxing** executes suspicious content in an isolated analysis environment; **quarantine** restricts access to a suspected artifact. They serve different purposes.
- **PUP** means **potentially unwanted program**, not process; **PUA** means **potentially unwanted application**. Such software may be undesirable without being classified as malware.
- Endpoint suites may also include exploit prevention, host intrusion prevention (HIPS), or ransomware-specific controls. HIPS monitors and blocks suspicious host activity; it is not defined as a bridge between firewalls. Combining detection methods is useful, but “multicriteria analysis” is not a universal antivirus feature name.
- Centralize detections, file hashes/paths, affected users/hosts, process activity, quarantine/remediation status, scan results, and update/agent health. Investigate and preserve required evidence before deleting artifacts; validate remediation.

Sources: [Microsoft Defender protection features](https://learn.microsoft.com/en-us/defender-endpoint/configure-real-time-protection-microsoft-defender-antivirus), [Behavior monitoring](https://learn.microsoft.com/en-us/defender-endpoint/behavior-monitor), [Potentially unwanted applications](https://learn.microsoft.com/en-us/defender-endpoint/detect-block-potentially-unwanted-apps-microsoft-defender-antivirus), [NIST malware prevention and handling](https://csrc.nist.gov/pubs/sp/800/83/r1/final).

### Data Loss Prevention (DLP)

- **DLP:** Identifies sensitive information and applies policies to detect or reduce unauthorized disclosure, transfer, or use. Relevant data includes PII, PHI, financial records, intellectual property, and trade secrets.
- Coverage may include **data at rest** in repositories, **data in motion** over email/web/network channels, and **data in use** on endpoints, such as copying to removable media or printing. Supported controls depend on the product and deployment.
- Policies use content/classification and context such as user, destination, application, session, and action. The same data transfer may be allowed or blocked depending on authorization.
- Actions may include audit/alert, user warnings, blocking, justified overrides, or quarantining content. DLP is not limited to transfers outside the organization; unauthorized internal sharing also matters.
- DLP can support compliance efforts, but cannot guarantee regulatory compliance or prevent every leak. Encrypted traffic and unsupported applications can limit inspection unless a suitable endpoint or service integration provides visibility.
- Send policy names, matched classifications, users/devices, destinations, attempted actions, and enforcement outcomes to monitoring. Minimize unnecessary sensitive content in alerts, tune false positives, and test allowed and blocked workflows.
- Real-time activity monitoring and discovery scans of stored content are complementary; reviewing historical logs alone does not establish that stored sensitive data is protected.

Sources: [Microsoft Purview DLP overview](https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp), [Endpoint DLP](https://learn.microsoft.com/en-us/purview/endpoint-dlp-learn-about).

### Other Security Telemetry

- **NIDS/NIPS:** Supply detections, blocked traffic, and network anomalies; IDS detects and alerts, while IPS can enforce blocking when configured.
- **Firewalls:** Supply allowed/denied connections, rule and configuration changes, and administrative activity.
- **Vulnerability scanners:** Supply affected assets, vulnerabilities, severity, and remediation guidance; compare later scans to validate fixes.
- Correlating these sources with identity, endpoint, and application events can improve investigation context. A source's alert or severity is evidence to evaluate, not proof that an incident occurred.

## SNMP Traps and Security

- **SNMP:** Simple Network Management Protocol, used to read management information and, when authorized, change managed settings.
- A **manager** sends requests and receives responses/notifications. An **agent** is software on a managed device that exposes management information; it is not the device itself.
- **GET/GETNEXT/GETBULK** retrieve values; **SET** requests a change.
- A **trap** is an unsolicited notification without a protocol acknowledgment. An **inform** requests a response from the receiver; implementations can retry when no response arrives. Neither mechanism guarantees that an operator acts on the event.
- With the usual UDP transport, requests go to port **161** and notifications to port **162**. Route relevant device events, such as interface failures, into monitoring and test notification delivery.
- **Variable bindings** associate object identifiers with values. A notification's OID describes the event type, not a unique identifier for every individual occurrence.

Sources: [RFC 3416: SNMP operations](https://www.rfc-editor.org/rfc/rfc3416.html), [RFC 3417: transport mappings](https://www.rfc-editor.org/rfc/rfc3417.html).

### MIBs and OIDs

- A **MIB (Management Information Base)** describes managed objects, their types, and their meaning; a MIB module is not a database of received traps.
- An **OID (Object Identifier)** names an object or object instance in a hierarchical namespace. Object instances add identifiers such as a scalar's `.0` or a table index.
- The transcript's diagram misplaces MIB-II under `directory`; it belongs under **mgmt**.

| Branch | OID prefix |
| --- | --- |
| internet | `1.3.6.1` |
| directory | `1.3.6.1.1` |
| mgmt | `1.3.6.1.2` |
| mib-2 | `1.3.6.1.2.1` |
| private | `1.3.6.1.4` |
| enterprises | `1.3.6.1.4.1` |

Source: [RFC 1213: MIB-II](https://www.rfc-editor.org/rfc/rfc1213.html).

### SNMP Versions and Security Levels

- **SNMPv1/v2c:** Use community strings transmitted without encryption. Read-only/read-write access depends on configuration; community strings are not a strong authentication mechanism.
- **SNMPv3:** Supports security models such as USM (User-based Security Model) and access-control mechanisms. USM uses configured user credentials/keys instead of community strings; permissions can be controlled through views and groups.

| SNMPv3 security level | Authentication/integrity | Encryption/privacy |
| --- | --- | --- |
| `noAuthNoPriv` | No | No |
| `authNoPriv` | Yes | No |
| `authPriv` | Yes | Yes |

- Choose `authPriv` with supported modern algorithms, such as AES for privacy, when authentication and confidentiality are required. SNMPv3 does not automatically encrypt all messages.
- Authenticated integrity checks detect tampering; they do not prevent someone from changing bytes in transit. Encryption protects confidentiality.
- Do not assume that SNMPv3 eliminates default or weak credentials: secure provisioning and access configuration remain necessary.

Sources: [RFC 3411: security levels and architecture](https://www.rfc-editor.org/rfc/rfc3411.html), [RFC 3414: USM](https://datatracker.ietf.org/doc/html/rfc3414), [RFC 3826: AES privacy](https://www.rfc-editor.org/rfc/rfc3826.html).

## Network and Flow Analysis

- **Flow records:** Summarize traffic sharing selected characteristics, usually in one direction, with metadata such as endpoints, ports, protocol, timestamps, packet/byte counts, and interfaces.
- A common TCP/UDP **five-tuple** is source IP, destination IP, source port, destination port, and **IP protocol** (for example, TCP or UDP). FTP and HTTP are application protocols, not values of the IP protocol field. ICMP uses types/codes rather than ports.
- Flow keys depend on the exporter and configuration. Traditional Cisco NetFlow uses seven key fields: the five-tuple plus type of service and input interface; Flexible NetFlow can use other selected keys.
- Flow analysis supports bandwidth troubleshooting, unusual connection detection, and investigation of possible scanning or exfiltration. Sampling, exporter coverage, and export timing limit visibility; an unusual volume or destination alone does not prove compromise.

Sources: [Cisco NetFlow key fields](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_pi/configuration/15-s/nf-15-s-book/cfg-nflow-data-expt.html), [RFC 3954: NetFlow v9](https://www.rfc-editor.org/rfc/rfc3954.html).

### NetFlow and IPFIX

- **NetFlow** is Cisco-developed flow telemetry. Version 5 uses a fixed record format; version 9 uses templates to describe extensible record fields.
- NetFlow v9 was documented in **RFC 3954 in October 2004**, not first released in 2021. Avoid an unsupported claim that v9 is universally the most common format.
- **IPFIX (IP Flow Information Export)** is an IETF standard derived from NetFlow v9, with protocol version number **10**. It is related to NetFlow, but not simply another name for NetFlow v9.
- Typical architecture: **Exporter → collector → storage and analyzer → dashboards, alerts, or SIEM/SOAR integration**. Roles may be combined; cloud analysis and relational databases are optional choices.
- Templates and configured fields determine what is exported. IP geolocation may enrich records, but does not reliably establish the physical location or identity of an attacker.

Sources: [RFC 3954](https://www.rfc-editor.org/rfc/rfc3954.html), [RFC 7011: IPFIX](https://www.rfc-editor.org/rfc/rfc7011.html).

### Packet Capture and Related Tools

- **Packet capture (PCAP):** Records packets rather than only flow summaries. Payload visibility depends on capture length and encryption; captured TLS packets generally retain encrypted application content.
- **Flow analysis:** Usually stores metadata rather than full packet payloads, reducing storage needs but limiting content inspection. Available fields depend on export configuration.
- **Zeek** (formerly Bro) is a network security monitor that analyzes traffic and creates structured connection and application-protocol logs. It can analyze live traffic or saved PCAP; it is not simply a NetFlow exporter or a guarantee that full packets are retained.
- **MRTG (Multi Router Traffic Grapher)** commonly polls SNMP interface counters to graph traffic rates. Those interface graphs are not per-connection NetFlow records.
- Investigate suspicious patterns by correlating flow, DNS, authentication, endpoint, and application logs; use packet capture when further detail is needed and available.

Sources: [Zeek connection logs](https://docs.zeek.org/en/master/reference/logs/conn.html), [MRTG overview](https://oss.oetiker.ch/mrtg/).

## Scanning

- **Discovery scanners:** Identify reachable hosts on IPv4/IPv6 networks. Wireless surveys can also identify access points and wireless configuration issues.
- **Port scanners:** Identify TCP/UDP port states and exposed services. ICMP uses message types and codes, not ports; it can support host discovery or report errors during scans.
- **Vulnerability scanners:** Tools such as Nessus identify known vulnerabilities and misconfigurations; findings require validation and prioritization.
- **Compliance/configuration scanners:** Compare technical settings against policies or benchmarks, such as CIS Benchmarks. A scan provides assessment evidence; it cannot by itself establish compliance with a law or an entire standard such as GDPR, SOX, or ISO/IEC 27001.
- **Code scanning:** Examine application source code for security weaknesses and coding errors.
- Kali Linux and Parrot Security are Linux distributions containing security tools, not exploit kits.

Sources: [Nmap Port Scanning](https://nmap.org/book/man-port-scanning-techniques.html), [Kali Linux Overview](https://www.kali.org/docs/introduction/what-is-kali-linux/), [Parrot Security Documentation](https://docs.parrotsec.org/).

## Security Content Automation Protocol (SCAP)

- **SCAP:** A suite of interoperable specifications for expressing, exchanging, and processing security configuration and vulnerability information in machine-readable form. NIST coordinates SCAP using specifications developed by several organizations and communities.
- Supports repeatable vulnerability assessment, configuration checks, software inventory, and reporting against selected policies or benchmarks. This contributes to security hygiene and information sharing between compatible tools.
- SCAP can support deployment workflows through baseline and patch checks, but is not itself a software deployment tool. Passing a benchmark does not prove complete regulatory compliance or guarantee a secure system.
- Interoperability depends on compatible SCAP versions, supported specifications, valid content, and applicable checks.

### Specifications and Roles

The following reference uses **SCAP 1.3**; composition and component versions depend on the SCAP release.

| Specification | Role |
| --- | --- |
| Asset Identification | Identifies individual assets so information from different sources can be correlated. |
| ARF — Asset Reporting Format | Packages asset information, assessment reports, and relationships between assets and reports. |
| CPE — Common Platform Enumeration | Names product classes, such as operating systems, applications, and hardware; not an individual asset inventory identifier or an SNMP MIB object. |
| OVAL — Open Vulnerability and Assessment Language | Describes machine-state checks, collected system characteristics, and assessment results for vulnerabilities, configuration, patches, and inventory. |
| OCIL — Open Checklist Interactive Language | Represents questions and interprets answers for checks requiring human input. |
| XCCDF — Extensible Configuration Checklist Description Format | Organizes security checklist rules, benchmarks, profiles, and assessment results; checks can reference OVAL or OCIL content. |
| TMSAD — Trust Model for Security Automation Data | Defines how signatures, hashes, keys, and identities support trust in security automation documents. |
| SWID — Software Identification tags | Supplies structured software identity and lifecycle information for inventory and software management. Incorporated into SCAP 1.3. |
| CCE — Common Configuration Enumeration | Gives identifiers to configuration issues for consistent referencing across tools and documents. |
| CVE — Common Vulnerabilities and Exposures | Gives identifiers to publicly disclosed vulnerabilities, such as `CVE-2017-0144`. |
| CVSS — Common Vulnerability Scoring System | Scores vulnerability severity from 0 to 10; severity alone does not establish organizational risk or remediation priority. |
| CCSS — Common Configuration Scoring System | Scores security configuration issues. |

Sources: [NIST SCAP 1.3 component list](https://csrc.nist.gov/Projects/security-content-automation-protocol/SCAP-Releases/scap-1-3), [Asset Identification](https://csrc.nist.gov/Projects/security-content-automation-protocol/Specifications/aid), [ARF](https://csrc.nist.gov/Projects/security-content-automation-protocol/Specifications/arf), [OVAL](https://oval.mitre.org/), [XCCDF](https://csrc.nist.gov/Projects/security-content-automation-protocol/Specifications/xccdf), [TMSAD](https://csrc.nist.gov/Projects/security-content-automation-protocol/Specifications/tmsad), [SWID](https://csrc.nist.gov/Projects/Software-Identification-SWID).

### Benchmarks and Assessment

- A benchmark expresses a security baseline for a target product. XCCDF organizes the rules and profiles; OVAL can automate machine checks, while OCIL can capture answers to manual checks.
- Typical flow: **Select and tailor benchmark → assess applicable systems → review results → remediate → reassess**.
- Benchmarks may target products such as Red Hat Enterprise Linux or Microsoft Windows. Check the benchmark's product version and whether machine-readable SCAP content is available; a prose checklist is not automatically a SCAP data stream.
- ARF can carry results linked to assets. Findings can support monitoring and remediation workflows.
- In CVSS v3.1, Base scores describe intrinsic severity, while Temporal and Environmental metrics can account for factors such as remediation availability and local controls. Avoid claiming that all CVSS scores ignore mitigations.
- For Security+ study, focus on what SCAP accomplishes and recognize the main component roles. Treat the transcript's claim that specific specifications will not appear on the exam as study advice, not a guarantee about exam questions.

Sources: [NIST SCAP overview](https://csrc.nist.gov/projects/security-content-automation-protocol), [NIST SP 800-126 Rev. 3](https://csrc.nist.gov/pubs/sp/800/126/r3/final), [FIRST CVSS v3.1 specification](https://www.first.org/cvss/v3.1/specification-document).

## Alert Examples

- Multiple failed logons
- Successful login after repeated failures
- Impossible travel
- Malware detection
- Suspicious PowerShell command
- New administrator account
- Public cloud storage change
- Large outbound data transfer

## Alert Tuning

- **Tuning:** Adjusting alert logic to improve accuracy and reduce noise.

Tuning may include:
- Thresholds
- Allow lists
- Suppression windows
- Asset criticality
- User context
- Correlation with related alerts

## Triage

Basic triage questions:
- What triggered the alert?
- Is this expected activity?
- What user and system are involved?
- What happened before and after?
- Is containment needed?

## Monitoring and Response Workflow

This is a practical, iterative workflow, not a mandatory universal lifecycle:

1. **Plan:** Define scan scope, authorization, baselines, collection sources, alert owners, and response procedures.
2. **Implement:** Configure collectors, scans, detection rules, and notification routes.
3. **Test and tune:** Validate findings and test alert delivery. Reduce false positives while checking that tuning does not hide real threats.
4. **Respond:** Triage, investigate, prioritize, and escalate. SOAR (**Security Orchestration, Automation, and Response**) can execute automated or analyst-approved playbooks/runbooks.
5. **Contain and remediate:** Quarantine files or isolate affected systems to limit spread; patch, reconfigure, remove malicious artifacts, or rebuild as appropriate. Preserve required evidence before deleting artifacts.
6. **Validate and recover:** Rescan or retest, confirm the issue is resolved, restore operations, and monitor for recurrence.
7. **Report, archive, and improve:** Record findings and actions, retain protected records according to policy, and feed lessons back into detection and response.

Source: [NIST SP 800-61 Rev. 3: Incident Response](https://csrc.nist.gov/pubs/sp/800/61/r3/final).

## Key Takeaways

- Monitoring provides visibility.
- Alerting turns important activity into investigation work.
- Tuning helps reduce false positives and analyst fatigue.
- SIEM correlates events; SOAR coordinates response workflows.
- Antivirus and DLP supply detections and enforcement outcomes for monitoring.
- SNMP traps notify without acknowledgment; informs request a response.
- SNMPv3 confidentiality requires the appropriate security level.
- NetFlow/IPFIX summarize flows; packet capture supplies packet-level evidence.

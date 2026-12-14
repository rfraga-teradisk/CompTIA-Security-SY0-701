# Automation and Orchestration

## Objectives
- 4.7 - Explain the importance of automation and orchestration related to secure operations
- Understand automation and orchestration concepts
- Explain common security automation use cases
- Identify benefits and risks of automated response

## Table of Contents

1. [Automation](#automation)
2. [Orchestration](#orchestration)
3. [SOAR](#soar)
4. [Automation Use Cases](#automation-use-cases)
5. [Benefits](#benefits)
6. [Risks](#risks)
7. [Key Takeaways](#key-takeaways)

## Automation

- **Automation:** Using technology to perform repeatable tasks with minimal manual work.
- Automation is useful for tasks that are common, predictable, and well-defined. Repetition or duration alone does not establish suitability; consider reliability, consequences, and maintenance.

Examples:
- Parse logs
- Generate report
- Create ticket
- Run scan
- Send notification

## Orchestration

- **Orchestration:** Coordinating multiple automated tasks across tools, systems, and teams.

Example:
- A SIEM alert triggers enrichment.
- The IP is checked against threat intelligence.
- A ticket is created.
- An analyst is notified.
- A firewall block is prepared for approval.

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

## Automation Use Cases

Common security automation uses:
- Enrich IP addresses and domains
- Disable compromised accounts
- Block malicious indicators
- Run vulnerability scans
- Create incident tickets
- Collect endpoint evidence
- Send incident notifications
- Generate compliance reports
- Deploy patches

## Benefits

- Faster response
- Fewer manual errors
- Consistent process
- Better evidence collection
- Reduced analyst workload
- Easier reporting

## Risks

- Wrong logic can cause wrong actions.
- Over-permissioned automation can create more damage.
- High-impact actions may need human approval.
- Automated actions should be logged, tested, and reviewed.

## Key Takeaways

- Automation is best for repeatable tasks.
- Orchestration connects multiple tools into a workflow.
- Automated response should be controlled and monitored.

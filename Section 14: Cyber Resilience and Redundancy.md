# Cyber Resilience and Redundancy

## Objectives
- Understand how resilience supports availability
- Explain redundancy, backups, and recovery planning
- Know common recovery terms such as RTO and RPO

## Table of Contents

1. [Cyber Resilience](#cyber-resilience)
2. [Availability and Durability](#availability-and-durability)
3. [Redundancy](#redundancy)
4. [Backups](#backups)
5. [Recovery Terms](#recovery-terms)
6. [Site Types](#site-types)
7. [Business Continuity and Disaster Recovery](#business-continuity-and-disaster-recovery)
8. [Testing and Validation](#testing-and-validation)
9. [Key Takeaways](#key-takeaways)

## Cyber Resilience

- **Cyber Resilience:** The ability to continue operating, respond to disruption, recover services, and improve after an incident.
- Resilience is closely connected to availability in the CIA triad.
- The goal is to reduce downtime and keep critical business services running.

## Availability and Durability

- **Availability** is the share of a defined measurement period that a service performs its agreed function when needed: available time / total time. Under a strict measure, planned and unplanned interruptions both reduce availability; an SLA may exclude defined maintenance windows. **99.99%** is *four nines*, about 52.6 minutes of unavailable time in a 365-day year if all downtime counts. See [AWS Well-Architected availability](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/availability.html).
- **Reliability** is the ability to perform the intended function consistently over time. It is not simply an uptime percentage that excludes planned maintenance; failure frequency and repair time affect availability.
- **Durability** is the likelihood that stored data remains intact over time. A durable object may temporarily be inaccessible; an available service may still lose or corrupt data. Redundancy helps both, but backups and versioning also protect against deletion and corruption.
- **Example, not a universal cloud guarantee:** [Amazon S3 Standard](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html) is designed for 99.999999999% (11 nines) durability and 99.99% availability. [Google Cloud Storage](https://docs.cloud.google.com/storage/docs/availability-durability) is designed for at least 11 nines annual durability, while its [monthly availability SLA](https://cloud.google.com/storage/sla) varies by storage class and location.

## Redundancy

- **Redundancy:** Duplicate systems, components, or paths used to avoid a single point of failure.

Examples:
- Multiple power supplies
- UPS and generator
- RAID storage
- Load balancer
- Failover server
- Multiple network links
- Secondary DNS
- Replicated database
- Cloud availability zones

## Backups

- **Backup:** A copy of data that can be restored after deletion, corruption, ransomware, hardware failure, or disaster.

Backup best practices:
- Encrypt backups
- Protect backup credentials
- Monitor backup jobs
- Test restoration
- Keep offline or immutable copies where possible
- Store backups separately from production systems

Backup types:
- **Full Backup:** Copies all selected data.
- **Incremental Backup:** Copies changes since the last backup.
- **Differential Backup:** Copies changes since the last full backup.

## Recovery Terms

- **RTO (Recovery Time Objective):** Target time to restore a service or system resource after disruption. Set it short enough to meet the business process's MTD, allowing time for any work needed after the system is restored.
- **RPO (Recovery Point Objective):** Point in time to which data must be recovered; it expresses the maximum tolerable data loss in time (for example, a four-hour RPO may require a recovery point no more than four hours before the outage).
- **MTD (Maximum Tolerable Downtime):** Longest time a business process can be disrupted without unacceptable harm. RTO normally needs to be shorter than MTD.
- **MTTR (Mean Time to Repair):** Average time to repair a failed, repairable system or component.
- **MTBF (Mean Time Between Failures):** Average operating time between failures of a repairable item: total operating time divided by the number of failures. This is a duration, not a failure rate.

See [NIST's contingency planning guidance](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) for RTO, RPO, and MTD, and [IBM's MTBF explanation](https://www.ibm.com/think/topics/mtbf) for the MTBF calculation.

## Site Types

- **Hot Site:** Fully ready recovery site with systems and data available quickly.
- **Warm Site:** Partially ready site that needs some setup.
- **Cold Site:** Basic facility with little or no active equipment.

## Business Continuity and Disaster Recovery

- **Business continuity plan (BCP):** Documents how business processes will continue during and after a significant disruption, including people, facilities, communications, and technology.
- **Continuity of operations plan (COOP):** Focuses on sustaining an organization's mission-essential functions. COOP and BCP are related terms, but their scope is not always identical.
- **Disaster recovery plan (DRP):** Describes how to recover information systems after a major disruption. It supports the broader continuity effort.
- **Business impact analysis (BIA):** Identifies critical processes and system dependencies, estimates the impact of disruption, and sets recovery priorities and objectives such as MTD, RTO, and RPO.

Example:
- Business continuity may define how payroll continues.
- Disaster recovery may define how payroll servers are restored.

[NIST SP 800-34 Rev. 1](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) describes seven information-system contingency planning steps: establish a policy, conduct a BIA, identify preventive controls, create contingency strategies, develop the plan, test and train, and maintain the plan. An after-action report can feed lessons learned into plan maintenance; it is not a separate seventh step. Backup and restore procedures are part of the recovery strategy and should be tested against the RTO and RPO.

## Testing and Validation

- Plans must be tested before a real incident.
- Backup restore tests confirm that recovery is actually possible.
- Tabletop exercises help teams practice decisions and communication.

## Key Takeaways

- Redundancy helps prevent downtime.
- Backups help recover after failure or compromise.
- Recovery plans must be tested, not only documented.
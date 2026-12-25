# Botium Toys: Internal Security Audit

> Practice project based on a fictional company, completed as part of a
> cybersecurity certificate on Coursera.

## Scenario
Botium Toys is a company that sells toys online and in its storefront. All its facilities are in the same physical location. The company is growing significantly and struggling to manage that growth. The IT manager started implementing the NIST CSF by establishing the scope and goals and completing a risk assessment.

## Scope and goals
I audited the current state of the company's controls, compliance and assets. The goal is to improve its security posture, reduce risk and support its growth.

## Frameworks and regulations
NIST CSF, PCI DSS, GDPR, SOC 1 / SOC 2

## Controls assessment
| Control | In place? | Evidence | Priority |
|---|---|---|---|
| Least Privilege | No | All employees can access stored data, possibly including cardholder data. | High |
| Disaster recovery plans | No | No recovery plan exists, so operations may not be restored quickly after an incident. | High |
| Password policies | No | There's a password policy but minimal, it's easy to an attacker to access data via employee work. | High |
| Separation of duties | No | Needs to be implemented to reduce access to crucial data. | High |
| Firewall | Yes | The existing firewall blocks traffic based on an appropriately defined set of security rules. | low |
| Intrusion detection system (IDS) | No | Needs to be implemented to identify and detect potential threats. | High |
| Backups | No | The IT departement need to have backups to prevent breach attack or any sort of an attack in order to keep business continuity.  | High |
| Antivirus software | Yes | Antivirus software is installed and monitored regularly by the IT department.  | Low |
| Manual monitoring, maintenance, and intervention for legacy systems | No | These systems are monitored and maintained, but there is not a regular schedule in place | Medium |
| Encryption | No | Encryption need to be implemented for data confidentiality. | High |
| Password management system | No | Implementing this control would improve IT department/other employee productivity in the case of password issues. | Medium |
| Locks (offices, storefront, warehouse) | Yes | The place has sufficient locks. | Low |
| Closed-circuit television (CCTV) surveillance | Yes | CCTV is installed/functioning at the store’s physical location. | Low |
| Fire detection/prevention (fire alarm, sprinkler system, etc.) | Yes | Botium Toys’ physical location has a functioning fire detection and prevention system. | Low |

## Compliance assessment
| Standard | Best practice | Met? | Evidence |
|---|---|---|---|
| PCI DSS | Only authorized users have access to customers credit card information.  | No | All employees has access to sensative data. |
| PCI DSS | Credit card information is accepted, processed, transmitted, and stored internally, in a secure environment.  | No | The credit cards informations are not encrypted and all employees have access to customers’ credit card information. |
| PCI DSS | Implement data encryption procedures to better secure credit card transaction touchpoints and data.  | No | The company does not use encryption. |
| PCI DSS | Adopt secure password management policies.  | No | There's no password management and the passwords policies are minimal. |
| GDPR |E.U. customers’ data is kept private/secured.  | No | The company does not currently use encryption. |
| GDPR |There is a plan in place to notify E.U. customers within 72 hours if their data is compromised/there is a breach.  | Yes | There is a plan to notify E.U. customers within 72 hours of a data breach. |
| GDPR |Ensure data is properly classified and inventoried.  | No | Current assets have been listed, but not classified. |
| GDPR |Enforce privacy policies, procedures, and processes to properly document and maintain data.  | Yes | Privacy policies, procedures, and processes have been developed and enforced among IT team members and other employees. |
| SOC1/SOC2 |User access policies are established.  | No | Controls of Least Privilege and separation of duties are not currently in place. |
| SOC1/SOC2 |Sensitive data (PII/SPII) is confidential/private.  | No | Encyption is not currently used. |
| SOC1/SOC2 |Data integrity ensures the data is consistent, complete, accurate, and has been validated.  | Yes | Data integrity is in place. |
| SOC1/SOC2 |Data is available to individuals authorized to access it.  | No | Data is available to all employees, it needs to be limited for users that needs it for their job. |

## Recommendations
1. Encrypt cardholder, PII and SPII, and limit access using least privilege and separation of duties.
2. Implement IDS to identify and detect pontential threat.
3. Establish backups and recovery plans backups to keep the continuity of the business.
4. strengthen password policies 


## What I learned
- A control can exist and still be too weak.
- How to prioritize risks.
- How PCI DSS, GDPR and SOC apply to payment data, E.U. customers' data and user access.

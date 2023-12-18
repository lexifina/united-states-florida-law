# Chapter 60GG-2 — STATE OF FLORIDA CYBERSECURITY STANDARDS

CHAPTER 60GG-2

STATE OF FLORIDA CYBERSECURITY STANDARDS

60GG-2.001 Purpose and Applicability; Definitions; Agency Requirements

60GG-2.002 Identify

60GG-2.003 Protect

60GG-2.004 Detect

60GG-2.005 Respond

60GG-2.006 Recover

60GG-2.0075 Unmanned Aerial Systems (UAS) Minimum Security Requirements

60GG-2.008 Prohibited Applications

60GG-2.001 Purpose and Applicability; Definitions; Agency Requirements

(1) Purpose and Applicability.

(a) Rules 60GG-2.001 through 60GG-2.006, F.A.C., will be known as the State of Florida Cybersecurity Standards (SFCS).

(b) These rules establish cybersecurity standards for information technology (IT) resources. Agencies must comply with these standards in the management and operation of state IT resources. This rule is modeled after the National Institute of Standards and Technology (NIST) Framework for Improving Critical Infrastructure Cybersecurity, Version 1.1, and the Federal Information Security Management Act of 2002 (44 U.S.C. §3541, et seq.). For the convenience of the reader cross-references to these documents and Special Publications issued by the NIST are provided throughout the SFCS as they may be helpful to Agencies when drafting their cybersecurity procedures. For procurement of IT commodities and services, the commodity or service must comply with the NIST Framework for Improving Critical Infrastructure Cybersecurity, Version 1.1 (April 2018). The SFCS:

1. Establish minimum standards to be used by Agencies to secure IT resources. The SFCS consists of five high-level functions: Identify, Protect, Detect, Respond, and Recover. These functions support lifecycle management of IT risk. The functions identify underlying key categories and subcategories for each function. Subcategories contain specific IT controls. The SFCS are visually represented as follows:

Function Unique Identifier | Function | Category Unique Identifier | Category
ID | Identify | ID.AM | Asset Management
ID.BE | Business Environment
ID.GV | Governance
ID.RA | Risk Assessment
ID.RM | Risk Management Strategy
ID.SC | Supply Chain Risk Management
PR | Protect | PR.AC | Identity Management and Access Control
PR.AT | Awareness & Training
PR.DS | Data Security
PR.IP | Information Protection Processes & Procedures
PR.MA | Maintenance
PR.PT | Protective Technology
DE | Detect | DE.AE | Anomalies & Events
DE.CM | Security Continuous Monitoring
DE.DP | Detection Processes
RS | Respond | RS.RP | Response Planning
RS.CO | Communications
RS.AN | Analysis
RS.MI | Mitigation
RS.IM | Improvements
RC | Recover | RC.RP | Recovery Planning
RC.IM | Improvements
RC.CO | Communications
Category Unique Identifier subcategory references are detailed in Rules 60GG-2.002 ‒ 60GG-2.006, F.A.C., and are used throughout the SFCS as applicable.

2. Define minimum management, operational, and technical security controls to be used by Agencies to secure IT resources.

3. Allow authorizing officials to employ compensating security controls or deviate from minimum standards when the Agency is unable to implement a security standard, or the standard is not cost-effective due to the specific nature of a system or its environment. The Agency shall document the reasons why the minimum standards cannot be satisfied and the Compensating Controls to be employed. After the Agency analyzes the issue and related risk, a compensating security control or deviation may be employed if the Agency documents the analysis and risk steering workgroup, as outlined in subsection 60GG-2.002(5), F.A.C., accepts the associated risk. This documentation is exempt from Section 119.07(1), F.S., pursuant to Sections 282.318(4)(d), and (4)(e), F.S., and upon acceptance by the risk steering workgroup, shall be securely submitted to the Florida Digital Service (FL[DS]).

(c) The NIST Framework for Improving Critical Infrastructure Cybersecurity, Version 1.1 (April 2018), maintained at: https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.04162018.pdf, is hereby incorporated by reference into this rule: http://www.flrules.org/Gateway/reference.asp?No=Ref-14659.

(2) Definitions.

(a) This rule defines the following terms used in rule Chapter 60GG-2, F.A.C.:

1. Agency – shall have the same meaning as state agency, as provided in Section 282.0041, F.S., except that, per Section 282.318(2), F.S., the term also includes the Department of Legal Affairs, the Department of Agriculture and Consumer Services, and the Department of Financial Services.

2. Agency-owned (also Agency-managed) – any device, service, or technology owned, leased, or managed by the Agency for which an Agency through ownership, configuration management, or contract has established the right to manage security configurations, including provisioning, access control, and data management.

3. Authentication – A process of determining the validity of one or more credentials used to claim as digital identity.

4. Authentication protocol – a defined sequence of messages between a claimant and the relying parties (RP) or credential service provider (CSP) that demonstrate that the claimant has control of a valid token to establish his or her identity.

5. Breach – means unauthorized access of data in electronic form containing personal information. Good faith access of personal information by an employee or agent of the entity which acquires, maintains, stores, or uses the data does not constitute a breach of security, provided that the information is not used for a purpose unrelated to the business or subject to further unauthorized use.

6. Buyer – refers to the downstream people or organizations that consume a given product or service from an organization, including both for-profit and not-for-profit organizations.

7. Compensating Controls – a management, operational, and/or technical control (i.e., safeguard or countermeasure) employed by an organization in lieu of a recommended security control in the low, moderate, or high baselines that provides equivalent or comparable protection for an information system.

8. Complex Password – a password sufficiently difficult to correctly guess, which enhances protection of data from unauthorized access. Complexity requires at least eight characters that are a combination of at least three of the following character types: uppercase letters, lowercase letters, numbers, and special characters (@, #, $, %, etc.).

9. Continuity of Operations Plan (COOP) – disaster-preparedness plan created pursuant to Section 252.365(3), F.S.

10. Critical Infrastructure – systems and assets, whether physical or virtual so vital to the U.S. that the incapacity or destruction of such systems and assets would have a debilitating impact on security, national economic security, national public health or safety, or any combination of those matters.

11. Critical Process – a process that is susceptible to fraud, cyberattack, unauthorized activity, or disruption seriously impacting an Agency’s mission.

12. Customer – an entity in receipt of services or information rendered by an Agency. This term does not include state agencies with regard to information sharing activities.

13. Cybersecurity Event – a cybersecurity change that may have an impact on Agency operations (including mission, capabilities, or reputation).

14. Data-at-rest – stationary data which is stored physically in any digital form.

15. External Partners – non-agency entities doing business with an Agency, including other governmental entities, third parties, contractors, vendors, Suppliers, and partners. External Partners do not include customers.

16. Incident – means a violation or imminent Threat of violation, whether such a violation is accidental or deliberate, of information technology resources, security, policies, or practices. An imminent Threat of violation refers to a situation in which the state agency has a factual basis for believing that a specific incident is about to occur.

17. Industry Sector(s) – the following major program areas of state government: Health and Human Services, Education, Government Operations, Criminal and Civil Justice, Agriculture and Natural Resources, and Transportation and Economic Development.

18. Information Security Manager (ISM) – the person designated pursuant to Section 282.318(4)(a), F.S.

19. Information System Owner – the Agency official responsible for the overall procurement, development, integration, modification, or operation and maintenance of the information system.

20. Information Technology Resources (IT Resources) – data processing hardware and software and services, communications, supplies, personnel, facility resources, maintenance, and training.

21. Legacy Applications – programs or applications inherited from languages, platforms, and techniques earlier than current technology. These applications may be at or near the end of their useful life but are still required to meet mission objectives or fulfill program area requirements.

22. Malware – means a computer program that is covertly or maliciously placed onto a computer or electronic device with the intent to compromise the confidentiality, integrity, or availability of data applications or operating systems.

23. Mobile Device – any computing device that can be conveniently relocated from one network to another.

24. Privileged User – a User that is authorized (and, therefore trusted) to perform security-relevant functions that ordinary Users are not authorized to perform.

25. Privileged Accounts – an information system account with authorizations of a Privileged User.

26. Remote Access – access by Users (or information systems) communicating externally to an information security perimeter.

27. Risk Assessment – the process of identifying security risks, determining their magnitude, and identifying areas needing safeguards.

28. Separation of Duties – an internal control concept of having more than one person required to complete a Critical Process. This is an internal control intended to prevent fraud, abuse, and errors.

29. Stakeholder – a person, group, organization, or Agency involved in or affected by a course of action related to Agency-owned IT resources.

30. Supplier (commonly referred to as “Vendor”) – encompasses upstream product and service providers used for an organization’s internal purposes (e.g., IT infrastructure) or integrated into the products or services provided to the Buyer. These terms are applicable for both technology-based and non-technology-based products and services.

31. Threat – any circumstance or event that has the potential to adversely impact an Agency’s operations or assets through an information system via unauthorized access, destruction, disclosure, or modification of information or denial of service.

32. Token Control – the process of ensuring, through the use of a secure authentication protocol, that the token has remained in control of and is being presented by the identity that the token was issued to and has not been modified.

33. User – a Worker or non-worker who has been provided access to a system or data.

34. Workforce – employees, contractors, volunteers, trainees, and other persons whose conduct, in the performance of work for the Agency, is under the direct control of the Agency, whether or not they are paid by the Agency (see User; Worker).

35. Worker – a member of the Workforce. A Worker may or may not use IT Resources. This includes employees, contractors, volunteers, trainees, and other persons whose conduct, in the performance of work for the Agency, is under the direct control of the Agency, whether or not they are paid by the Agency.

(3) In accordance with Section 282.318, F.S., each Agency must:

(a) Notify FL[DS] of all confirmed Threats, Incidents, or Breaches of state IT Resources.

(b) Ensure that the written specifications for cybersecurity requirements in solicitations, contracts, and service-level agreements for IT Resources and information technology services meet or exceed the applicable standards, guidelines, and best practices outlined in the National Institute of Standards and Technology Cybersecurity Framework.

(c) Submit the Agency’s strategic and operational cybersecurity plans to FL[DS] by July 31 each year. The Agency’s strategic and operational cybersecurity plans must be based on the statewide cybersecurity strategic plan created by FL[DS]. The Agency’s strategic and operational cybersecurity plans must:

1. Cover a 3-year period.

2. Define security goals, intermediate objectives, and projected Agency costs for the strategic issues of Agency information security policy, risk management, security training, security Incident response, and disaster recovery.

3. Include performance metrics that can be objectively measured to reflect the status of the Agency’s progress in meeting security goals and objectives identified in the Agency’s strategic information security plan.

4. Include a progress report and a project plan.

a. The progress report must measure the Agency’s progress made towards the Agency’s prior strategic and operational cybersecurity plan.

b. The project plan must include activities, timelines, and deliverables for security objectives that the Agency will implement during the current fiscal year.

5. Include an assessment that documents the gaps between requirements of this rule and current Agency controls.

(d) Conduct a comprehensive Risk Assessment every 3 years and in accordance with subsection 60GG-2.002(4), F.A.C.

Rulemaking Authority 282.318(11) FS. Law Implemented 282.0041, 282.318(3) FS. History-New 3-10-16, Amended 1-2-19, Formerly 74-2.001, Amended 9-18-22.

60GG-2.002 Identify.

The identify function of the FCS is visually represented as such:

Function | Category | Subcategory
Identify (ID) | Asset Management (AM) | ID.AM-1: Inventory Agency physical devices and systems
ID.AM-2: Inventory Agency software platforms and applications
ID.AM-3: Map Agency communication and data flows
ID.AM-4: Catalog interdependent external information systems
ID.AM-5: Prioritize IT Resources based on classification, criticality, and business value
ID.AM-6: Establish cybersecurity roles and responsibilities for the entire Workforce and third-party Stakeholders
 | Business Environment
(BE) | ID.BE-1: Identify and communicate the Agency’s role in the business mission/processes
ID.BE-2: Identify and communicate the Agency’s place in Critical Infrastructure and its Industry Sector to Workers
ID.BE-3: Establish and communicate priorities for Agency mission, objectives, and activities
ID.BE-4: Identify dependencies and critical functions for delivery of critical services
ID.BE-5: Implement resiliency requirements to support the delivery of critical services for all operating states (e.g., normal operations, under duress, during recovery)
 | Governance
(GV) | ID.GV-1: Establish and communicate an organizational cyber security policy
ID.GV-2: Coordinate and align cybersecurity roles and responsibilities with internal roles and External Partners
ID.GV-3: Understand and manage legal and regulatory requirements regarding cybersecurity, including privacy and civil liberties obligations
ID.GV-4: Ensure that governance and risk management processes address cybersecurity risks
 | Risk Assessment
(RA) | ID.RA-1: Identify and document asset vulnerabilities
ID.RA-2: Receive cyber Threat intelligence from information sharing forums and sources
ID.RA-3: Identify and document Threats, both internal and external
ID.RA-4: Identify potential business impacts and likelihoods
ID.RA-5: Use Threats, vulnerabilities, likelihoods, and impacts to determine risk
ID.RA-6: Identify and prioritize risk responses
 | Risk Management

Strategy

(RM) | ID.RM-1: Establish, manage, and ensure organizational Stakeholders understand the approach to be employed via the risk management processes
ID.RM-2: Determine and clearly express organizational risk tolerance
ID.RM-3: Ensure that the organization’s determination of risk tolerance is informed by its role in Critical Infrastructure and sector specific risk analysis
 | Supply Chain Risk Management (SC) | ID.SC-1: Establish management processes to identify, establish, assess, and manage cyber supply chain risk which are agreed to by organizational Stakeholders
ID.SC-2: Identify, prioritize, and assess Suppliers and third-party providers of information systems, components, and services using a cyber supply chain risk assessment process
ID.SC-3: Require Suppliers and third-party providers (by contractual requirement when necessary) to implement appropriate measures designed to meet the objectives of the organization’s information security program or cyber supply chain risk management plan
ID.SC-4: Routinely assess Suppliers and third-party providers to confirm that they are meeting their contractual obligations by conducting reviews of audits, summaries of test results, or other equivalent evaluations of Suppliers/providers
ID.SC-5: Conduct response and recovery planning and testing with Suppliers and third-party providers
(1) Asset Management. Each agency shall ensure that IT Resources are identified and managed. Identification and management shall be consistent with the IT Resource’s relative importance to agency objectives and the organization’s risk strategy. Specifically, each agency shall:

(a) Ensure that physical devices and systems within the organization are inventoried and managed (ID.AM-1).

(b) Ensure that software platforms and applications within the organization are inventoried and managed (ID.AM-2).

(c) Ensure that organizational communication and data flows are mapped and systems are designed or configured to regulate information flow based on data classification (ID.AM-3). Each Agency shall:

1. Establish procedures that ensure only Agency-owned or approved IT Resources are connected to the Agency internal network and resources.

2. Design and document its information security architecture using a defense-in-breadth approach. Design and documentation shall be assessed and updated periodically based on an Agency-defined, risk-driven frequency that considers potential Threat vectors (i.e., paths or tools that a Threat actor may use to attack a target).

3. Consider diverse Suppliers when designing the information security architecture.

(d) Each Agency shall ensure that interdependent external information systems are catalogued (ID.AM-4). Agencies shall:

1. Verify or enforce required security controls on interconnected external IT Resources in accordance with the information security policy or security plan.

2. Implement service level agreements for non-Agency provided technology services to ensure appropriate security controls are established and maintained.

3. For non-interdependent external IT Resources, execute information sharing or processing agreements with the entity receiving the shared information or hosting the external system in receipt of shared information.

4. Restrict or prohibit portable storage devices either by policy or a technology that enforces security controls for such devices.

5. Authorize and document inter-agency system connections.

6. Require that (e.g., contractually) external service providers adhere to Agency security policies.

7. Document Agency oversight expectations, and periodically monitor provider compliance.

(e) Each Agency shall ensure that IT Resources (hardware, data, personnel, devices and software) are categorized, prioritized, and documented based on their classification, criticality, and business value (ID.AM-5). Agencies shall:

1. Perform a criticality analysis for each categorized IT Resource and document the findings of the analysis conducted.

2. Designate an authorizing official for each categorized IT Resource and document the authorizing official’s approval of the security categorization.

3. Create a contingency plan for each categorized IT Resource. The contingency plan shall be based on resource classification and identify related cybersecurity roles and responsibilities.

4. Identify and maintain a reference list of exempt, and confidential and exempt Agency information or software and the associated applicable state and federal statutes and rules.

(f) Establish cybersecurity roles and responsibilities for the entire Workforce and third-party Stakeholders (ID.AM-6). Each Agency is responsible for:

1. Informing Workers that they are responsible for safeguarding their passwords and other Authentication methods.

2. Informing Workers that they shall not share their Agency accounts, passwords, personal identification numbers, security tokens, smart cards, identification badges, or other devices used for identification and Authentication purposes.

3. Informing Workers that use, or oversee or manage Workers that use, IT equipment that they shall report suspected unauthorized activity, in accordance with Agency-established Incident reporting procedures.

4. Informing Users that they shall take precautions that are appropriate to protect IT Resources in their possession from loss, theft, tampering, unauthorized access, and damage. Consideration will be given to the impact that may result if the IT Resource is lost, and safety issues relevant to protections identified in this subsection.

5. Informing Users of the extent that they will be held accountable for their activities.

6. Informing Workers that they have no reasonable expectation of privacy with respect to Agency-owned or Agency-managed IT Resources.

7. Ensuring that monitoring, network sniffing, and related security activities are only to be performed by Workers who have been assigned security-related responsibilities either via their approved position descriptions or tasks assigned to them.

8. Appointing an Information Security Manager (ISM). Agency responsibilities related to the ISM include:

a. Notifying FL[DS] of ISM designations and redesignations.

b. Specifying ISM responsibilities in the ISM position description.

c. Establishing an information security program that includes information security policies, procedures, standards, and guidelines; an information security awareness program; an information security risk management process, including the comprehensive Risk Assessment required by Section 282.318, F.S.; a Cybersecurity Incident Response Team; and a disaster recovery program that aligns with the Agency’s COOP Plan.

d. Each Agency ISM shall be responsible for the information security program plan.

9. Performing background checks and ensuring that a background investigation is performed on all individuals hired as IT Workers with access to information processing facilities, or who have system, database, developer, network, or other administrative capabilities for systems, applications, or servers with risk categorization of moderate-impact or higher. These positions often, if not always, have privileged access. As such, in addition to Agency-required background screening, background checks conducted by Agencies shall include a federal criminal history check that screens for felony convictions that concern or involve the following:

a. Computer related or IT crimes;

b. Identity theft crimes;

c. Financially-related crimes, such as: fraudulent practices, false pretenses and frauds, credit card crimes;

d. Forgery and counterfeiting;

e. Violations involving checks and drafts;

f. Misuse of medical or personnel records; and,

g. Theft.

Each Agency shall establish appointment selection disqualifying criteria for individuals hired as IT Workers that will have access to information processing facilities, or who have system, database, developer, network, or other administrative capabilities for systems, applications, or servers with risk categorization of moderate-impact or higher.

(2) Business Environment. Each Agency’s cybersecurity roles, responsibilities, and IT risk management decisions shall align with the Agency’s mission, objectives, and activities. To accomplish this, Agencies shall:

(a) Identify and communicate the Agency’s role in the business mission of the state (ID.BE-1).

(b) Identify and communicate the Agency’s place in Critical Infrastructure and its Industry Sector to inform internal Stakeholders of IT strategy and direction (ID.BE-2).

(c) Establish and communicate priorities for Agency mission, objectives, and activities (ID.BE-3).

(d) Identify system dependencies and critical functions for delivery of critical services (ID.BE-4).

(e) Implement information resilience requirements to support the delivery of critical services for all operating states (ID.BE-5).

(3) Governance. Each Agency shall establish policies, procedures, and processes to manage and monitor the Agency’s operational IT requirements based on the Agency’s assessment of risk. Procedures shall address providing timely notification to management of cybersecurity risks. Agencies shall also:

(a) Establish and communicate a comprehensive cybersecurity policy (ID.GV-1).

(b) Coordinate and align cybersecurity roles and responsibilities with internal roles and External Partners (ID.GV-2).

(c) Document and manage legal and regulatory requirements regarding cybersecurity, including privacy and civil liberties obligations (ID.GV-3).

(d) Ensure governance and risk management processes address cybersecurity risks (ID.GV-4).

(4) Risk Assessment.

(a) Approach. Each Agency shall identify and manage the cybersecurity risk to Agency operations (including mission, functions, image, or reputation), Agency assets, and individuals using the following approach derived from the NIST Risk Management Framework (RMF). The Risk Assessment steps provided in the table below must be followed; however, Agencies may identify and, based on the risk to be managed, consider other Risk Assessment security control requirements and frequency of activities necessary to manage the risk at issue.

Risk Assessments
Categorize: | Categorize information systems and the information processed, stored, and transmitted by that system based on a security impact analysis.
Select: | Select baseline security for information systems based on the security categorization; tailoring and supplementing the security baseline as needed based on organization assessment of risk and local conditions.
Implement: | Implement the selected baseline security and document how the controls are deployed within information systems and environment of operation.
Assess: | Assess the baseline security using appropriate procedures to determine the extent to which the controls are implemented correctly, operating as intended, and producing the desired outcome with respect to meeting the security requirements for systems.
Authorize: | Authorize information system operation based upon a determination of the risk to organizational operations and assets, individuals, other organizations and the state resulting from the operation of the information system and the decision that this risk is acceptable.
Monitor: | Monitor and assess selected baseline security in information systems on an ongoing basis including assessing control effectiveness, documenting changes to the system or environment of operation, conducting security impact analyses of the associated changes, and reporting the security state of systems to appropriate Agency officials.
Agencies are required to consider the following security objectives when assessing risk and determining what kind of assessment is required and when or how often an assessment is to occur: confidentiality, integrity, and availability. When determining the potential impact to these security objectives Agencies will use the following table.
POTENTIAL IMPACT
Security Objectives: | LOW | MODERATE | HIGH
Confidentiality
Preserving authorized restrictions on information access and disclosure, including means for protecting personal privacy and proprietary information. | The unauthorized disclosure of information could be expected to have a limited adverse effect on organizational operations, organizational assets, or individuals. | The unauthorized disclosure of information could be expected to have a serious adverse effect on organizational operations, organizational assets, or individuals. | The unauthorized disclosure of information could be expected to have a severe or catastrophic adverse effect on organizational operations, organizational assets, or individuals.
Integrity
Guarding against improper information modification or destruction, and includes ensuring information non-repudiation and authenticity. | The unauthorized modification or destruction of information could be expected to have a limited adverse effect on organizational operations, organizational assets, or individuals. | The unauthorized modification or destruction of information could be expected to have a serious adverse effect on organizational operations, organizational assets, or individuals. | The unauthorized modification or destruction of information could be expected to have a severe or catastrophic adverse effect on organizational operations, organizational assets, or individuals.
Availability
Ensuring timely and reliable access to and use of information. | The disruption of access to or use of information or an information system could be expected to have a limited adverse effect on organizational operations, organizational assets, or individuals. | The disruption of access to or use of information or an information system could be expected to have a serious adverse effect on organizational operations, organizational assets, or individuals. | The disruption of access to or use of information or an information system could be expected to have a severe or catastrophic adverse effect on organizational operations, organizational assets, or individuals.
In accordance with Section 282.318(4)(d), F.S., each Agency shall complete and submit to FL[DS] no later than July 31, 2017, and every three years thereafter, a comprehensive Risk Assessment. In completing the Risk Assessment, Agencies shall follow the six-step process (“Conducting the Risk Assessment”) outlined in Section 3.2 of NIST Special Publication 800-30, utilizing the exemplary tables provided therein as applicable to address that particular Agency’s Threat situation. NIST Special Publication 800-30, Guide for Conducting Risk Assessments, Revision 1 (September 2012) is hereby incorporated by reference and may be found at: http://www.flrules.org/Gateway/reference.asp?No=Ref-06499. When establishing risk management processes, it may be helpful for Agencies to review NIST Risk Management Framework Special Publications – they can be downloaded from the following website: http://csrc.nist.gov/publications/PubsSPs.html. When assessing risk, Agencies shall estimate the magnitude of harm resulting from unauthorized access, unauthorized modification or destruction, or loss of availability of a resource. Estimates shall be documented as low-impact, moderate-impact, or high-impact relative to the security objectives of confidentiality, integrity, and availability.

(b) Other Agency risk management activities that Agencies shall perform:

1. Identify and document asset vulnerabilities (ID.RA-1), business processes and protection requirements. Establish procedures to analyze systems and applications to ensure security controls are effective and appropriate.

2. Receive and manage cyber Threat intelligence from information sharing forums and sources that contain information relevant to the risks or Threats (ID.RA-2).

3. Identify and document internal and external Threats (ID.RA-3).

4. Identify potential business impacts and likelihoods (ID.RA-4).

5. Use Threats, vulnerabilities, likelihoods, and impacts to determine risk (ID.RA-5).

6. Identify and prioritize risk responses, implement risk mitigation plans, and monitor and document plan implementation (ID.RA-6).

(5) Risk Management. Each Agency shall ensure that the organization’s priorities, constraints, risk tolerances, and assumptions are established and used to support operational risk decisions. Each Agency shall:

(a) Establish risk management processes that are managed and agreed to by Agency Stakeholders and the Agency head (ID.RM-1).

1. Establish a risk steering workgroup that ensures risk management processes are authorized by Agency Stakeholders. The risk steering workgroup must include a member of the Agency IT unit and shall determine the appropriate meeting frequency and Agency Stakeholders.

(b) Identify and clearly document organizational risk tolerance based on the confidential and exempt nature of the data created, received, maintained, or transmitted by the Agency; by the Agency’s role in Critical Infrastructure and sector specific analysis (ID.RM-2).

(c) Determine risk tolerance as necessary, based upon analysis of sector specific risks, the Agency’s Industry Sector; Agency-specific risks (e.g., Health Information Portability Accountability Act of 1996 compliance for Agencies that maintain this information), and the Agency’s role in the state’s mission (ID.RM-3).

(d) Establish parameters for IT staff participation in procurement activities.

(e) Identify the IT issues IT staff must address during procurement activities (e.g., system hardening, logging, performance, service availability, incident notification, and recovery expectations).

(f) Implement appropriate security controls for software applications obtained, purchased, leased, or developed to minimize risks to the confidentiality, integrity, and availability of the application, its data, and other IT Resources.

(g) Prior to introducing new IT Resources or modifying current IT Resources, perform an impact analysis. The purpose of this analysis is to assess the effects of the technology or modifications on the existing environment. Validate that IT Resources conform to Agency standard configurations prior to implementation into the production environment.

(6) Supply Chain Risk Management. Each Agency shall establish priorities, constraints, risk tolerances, and assumptions to support risk decisions associated with managing supply chain risk. Each Agency shall:

(a) Establish management processes to identify, establish, assess, and manage cyber supply chain risks which are agreed to by organizational Stakeholders (ID.SC-1).

(b) Identify, prioritize, and assess Suppliers and third-party providers of information systems, components, and services using a cyber supply chain risk assessment process (ID.SC-2).

(c) Require Suppliers and third-party providers (by contractual agreement when necessary) to implement appropriate measures designed to meet the objectives of the organization’s information security program or cyber supply chain risk management plan (ID.SC-3).

(d) Routinely assess Suppliers and third-party providers to confirm that they are meeting their contractual obligations by conducting reviews of audits, summaries of test results, or other equivalent evaluations of Suppliers/providers (ID.SC-4).

(e) Conduct response and recovery planning and testing with suppliers and third-party providers (ID.SC-5).

Rulemaking Authority 282.318(11) FS. Law Implemented 282.318(3) FS. History‒New 3-16-16, Amended 2-5-19, Formerly 74-2.002, Amended 9-18-22.

60GG-2.003 Protect.

The protect function of the SFCS is visually represented as such:

Function | Category | Subcategory
Protect (PR) | Identity Management, Authentication, and Access Control (AC) | PR.AC-1: Issue, manage, verify, revoke, and audit identities and credentials for authorized devices, processes, and Users
PR.AC-2: Manage and protect physical access to assets
PR.AC-3: Manage Remote Access
PR.AC-4: Manage access permissions and authorizations, incorporate the principles of least privilege and Separation of Duties
PR.AC-5: Protect network integrity, by incorporating network segregation and segmentation where appropriate
PR.AC-6: Proof and bond identities to credentials, asserting in interactions when appropriate (see Token Control definition)
PR.AC-7: Authenticate credentials assigned to Users, devices, and other assets commensurate with the risk of the transaction.
 | Awareness and Training (AT) | PR.AT-1: Inform and train all Users
PR.AT-2: Ensure that Privileged Users understand roles and responsibilities
PR.AT-3: Ensure that third-party Stakeholders understand roles and responsibilities
PR.AT-4: Ensure that senior executives understand roles and responsibilities
PR.AT-5: Ensure that physical and cybersecurity personnel understand their roles and responsibilities
 | Data Security
(DS) | PR.DS-1: Protect Data-at-rest
PR.DS-2: Protect data-in-transit
PR.DS-3: Formally manage assets managed throughout removal, transfers, and disposition
PR.DS-4: Ensure that adequate capacity is maintained to support availability needs
PR.DS-5: Implement data leak protection measures
PR.DS-6: Use integrity checking mechanisms to verify software, firmware, and information integrity
PR.DS-7: Logically or physically separate the development and testing environment(s) from the production environment
PR.DS-8: Use integrity checking mechanisms to verify hardware integrity
 | Information Protection Processes and Procedures | PR.IP-1: Create and maintain a baseline configuration that incorporates all security principles for information technology/industrial control systems
PR.IP-2: Implement a System Development Life Cycle (SDLC) to manage systems
PR.IP-3: Establish configuration change control processes
PR.IP-4: Conduct, maintain, and test backups of information
PR.IP-5: Meet policy and regulatory requirements that are relevant to the physical operating environment for organizational assets
PR.IP-6: Destroy data according to policy
PR.IP-7: Continuously improve protection processes
PR.IP-8: Share effectiveness of protection technologies with Stakeholders that should or must receive this information
PR.IP-9: Establish and manage response plans (Incident Response and Business Continuity) and recovery plans (Incident Recovery and Disaster Recovery)
PR.IP-10: Test response and recovery plans
PR.IP-11: Include cybersecurity in human resources practices (e.g., deprovisioning, personnel screening)
PR.IP-12: Develop and implement a vulnerability management plan
 | Maintenance (MA) | PR.MA-1: Perform and log maintenance and repair of organizational assets, with approved and controlled tools
PR.MA-2: Approve, log, and perform remote maintenance of Agency assets in a manner that prevents unauthorized access
 | Protective Technology (PT) | PR.PT-1: Determine, document, implement, and review audit/log records in accordance with policy
PR.PT-2: Protect and restrict Removable Media usage according to policy
PR.PT-3: Incorporate the principle of least functionality by configuring systems to provide only essential capabilities
PR.PT-4: Protect communications and control networks
PR.PT-5: Implement mechanisms (e.g., failsafe, load balancing, hot swap) to achieve resilience requirements in normal and adverse situations
(1) Access Control. Each Agency shall ensure that access to IT Resources is limited to authorized Users, processes, or devices, and to authorized activities and transactions. Specifically:

(a) Each Agency shall manage identities and credentials for authorized devices and Users (PR.AC-1). Control measures shall, at a minimum include authentication token(s) unique to the individual.

Agencies shall:

1. Require that all Agency-owned or approved computing devices, including Mobile Devices, use unique User Authentication.

2. Require Users to log off or lock their workstations prior to leaving the work area.

3. Require inactivity timeouts that log-off or lock workstations or sessions.

4. Locked workstations or sessions must be locked in a way that requires User Authentication with an authentication token(s) unique to the individual User to disengage.

5. When passwords are used as the sole authentication token, require Users to use Complex Passwords.

6. Address responsibilities of information stewards that include administering access to systems and data based on the documented authorizations and facilitate periodic review of access rights with information owners. Frequency of reviews shall be based on system categorization or assessed risk.

7. Establish access disablement and notification timeframes for Worker separations. The Agency will identify the appropriate person in the IT unit to receive notification. Notification timeframes shall consider risks associated with system access post-separation.

8. Ensure IT access is removed when the IT Resource is no longer required.

9. Require multi-factor authentication (MFA) for access to networks or applications that have a categorization of moderate, high, or contain exempt, or confidential and exempt, information. This excludes externally hosted systems designed to deliver services to Agency Customers where the Agency documents the analysis and the risk steering workgroup accepts the associated risk.

10. Require MFA for access to Privileged Accounts.

(b) Each Agency shall manage and protect physical access to assets (PR.AC-2). In doing so, Agency security procedures or controls shall:

1. Address protection of IT Resources from environmental hazards (e.g., temperature, humidity, air movement, dust, and faulty power) in accordance with manufacturer specifications.

2. Implement procedures to manage physical access to IT facilities and/or equipment.

3. Identify physical controls that are appropriate for the size and criticality of the IT Resources.

4. Specify physical access to information resource facilities and/or equipment that is restricted to authorized personnel.

5. Detail visitor access protocols, including recordation procedures, and in locations housing systems categorized as moderate-impact or high-impact, require that visitors be supervised by authorized personnel.

6. Address how the Agency will protect network integrity by incorporating network segregation.

(c) Each Agency shall manage Remote Access (PR.AC-3). In doing so, Agencies shall:

1. Address how the Agency will securely manage and document remote Access.

2. Specify that only secure, Agency-managed, Remote Access methods may be used to remotely connect computing devices to the Agency internal network.

3. For systems containing exempt, or confidential and exempt data, ensure written agreements and procedures are in place to ensure security for sharing, handling or storing confidential data with entities outside the Agency.

(d) Each Agency shall ensure that access permissions and authorizations, are managed, incorporating the principles of least privilege and Separation of Duties (PR.AC-4). In doing so, Agencies shall:

1. Execute interconnection security agreements to authorize, document, and support continual management of inter-agency connected systems.

2. Manage access permissions by incorporating the principles of “least privilege” and “Separation of Duties.”

3. Specify that all Workers be granted access to Agency IT Resources based on the principles of “least privilege” and “need to know determination.”

4. Specify that system administrators restrict and tightly control the use of system development utility programs that may be capable of overriding system and application controls.

(e) Each Agency shall ensure that network integrity is protected, incorporating network segregation and segmentation where appropriate (PR.AC-5).

(f) Proof and bond identities to credentials and assert in interactions when appropriate (PR.AC-6).

(g) Authenticate Users, devices, and other assets commensurate with the risk of the transaction (PR.AC-7).

(2) Awareness and Training. Agencies shall provide all their Workers cybersecurity awareness education and training so as to ensure they perform their cybersecurity related duties and responsibilities consistent with Agency policies and procedures. In doing so, each Agency shall:

(a) Inform and train all Workers (PR.AT-1).

(b) Ensure that Privileged Users understand their roles and responsibilities (PR.AT-2).

(c) Ensure that third-party Stakeholders understand their roles and responsibilities (PR.AT-3).

(d) Ensure that senior executives understand their roles and responsibilities (PR.AT-4).

(e) Ensure that physical and cybersecurity personnel understand their roles and responsibilities (PR.AT-5).

(3) For each of the above subsections the following shall also be addressed:

(a) Appoint a Worker to coordinate the Agency information security awareness program. If an IT security Worker does not coordinate the security awareness program, they shall be consulted for content development purposes. Agencies will ensure that all Workers (including volunteer workers) are clearly notified of applicable obligations, established via Agency policies, to maintain compliance with such controls.

(b) Establish a program that includes, at a minimum, annual security awareness training and on-going education and reinforcement of security practices.

(c) Provide training to Workers within 30 days of start date.

(d) Include security policy adherence expectations for the following, at a minimum: disciplinary procedures and implications, acceptable use restrictions, data handling (procedures for handling exempt and confidential and exempt information), telework and Cybersecurity Incident reporting procedures. Incident reporting procedures shall:

1. Establish requirements for Workers to immediately report loss of Mobile Devices, security tokens, smart cards, identification badges, or other devices used for identification and Authentication purposes according to Agency reporting procedures.

(e) Where technology permits, provide training prior to system access. For specialized Agency Workers (e.g., law enforcement officers) who are required to receive extended off-site training prior to reporting to their permanent duty stations, initial security awareness training shall be provided within 30 days of the date they report to their permanent duty station.

(f) Require, prior to access, Workers verify in writing that they will comply with Agency IT security policies and procedures.

(g) Document parameters that govern personal use of Agency IT Resources and define what constitutes personal use. Personal use, if allowed by the Agency, shall not interfere with the normal performance of any Worker’s duties, or consume significant or unreasonable amounts of state IT Resources (e.g., bandwidth, storage).

(h) Inform Workers of what constitutes inappropriate use of IT Resources. Inappropriate use shall include, but may not be limited to, the following:

1. Distribution of Malware.

2. Disablement or circumvention of security controls.

3. Forging headers.

4. Political campaigning or unauthorized fundraising.

5. Use for personal profit, benefit or gain.

6. Offensive, indecent, or obscene access or activities, unless required by job duties.

7. Harassing, threatening, or abusive activity.

8. Any activity that leads to performance degradation.

9. Auto-forwarding to external email addresses.

10. Unauthorized, non-work-related access to: chat rooms, political groups, singles clubs or dating services; peer-to-peer file sharing; material relating to gambling, weapons, illegal drugs, illegal drug paraphernalia, hate-speech, or violence; hacker web-site/software; and pornography and sites containing obscene materials.

(4) Data Security. Each Agency shall manage and protect records and data, including Data-at-rest, consistent with the organization’s risk strategy to protect the confidentiality, integrity, and availability of information. Agencies shall establish procedures, and develop and maintain Agency cryptographic implementations. Key management processes and procedures for cryptographic keys used for encryption of data will be fully documented and will cover key generation, distribution, storage, periodic changes, compromised key processes, and prevention of unauthorized substitution. Also, key management processes must be in place and verified prior to encrypting data at rest, to prevent data loss and support availability. In protecting data security, Agencies shall:

(a) Protect Data-at-rest by establishing (PR.DS-1):

1. Procedures that ensure only Agency-owned or approved IT resources are used to store confidential or exempt information.

2. Procedures that ensure Agency-owned or approved portable IT Resources containing confidential or mission critical data are encrypted.

3. Procedures that ensure Agency-owned or approved portable IT Resources that connect to the Agency internal network use Agency-managed security software.

4. Inform Users not to store unique copies of Agency data on workstations or Mobile Devices.

(b) Protect data-in-transit (PR.DS-2). Each Agency shall:

1. Encrypt confidential and exempt information during transmission, except when the transport medium is owned or managed by the Agency and controls are in place to protect the data during transit.

2. Ensure that wireless transmissions of Agency data employ cryptography for Authentication and transmission.

3. Make passwords unreadable during transmission and storage.

4. Encrypt mobile IT Resources that store, process, or transmit exempt, or confidential and exempt Agency data.

(c) Formally manage assets throughout removal, transfer, and disposition (PR.DS-3).

1. Ensure any records stored on storage media to be disposed of or released for reuse, are sanitized or destroyed in accordance with organization-developed procedures and the State of Florida General Records Schedule GS1-SL for State and Local Government Agencies.

2. Destruction of confidential or exempt information shall be conducted such that the information is rendered unusable, unreadable, and indecipherable and not subject to retrieval or reconstruction.

3. Document procedures for sanitization of Agency-owned IT Resources prior to reassignment or disposal.

4. Equipment sanitization shall be performed such that confidential or exempt information is rendered unusable, unreadable, and indecipherable and not subject to retrieval or reconstruction. File deletion and media formatting are not acceptable methods of sanitization. Acceptable methods of sanitization include using software to overwrite data on computer media, degaussing, or physically destroying media.

(d) Maintain adequate capacity to ensure system availability and data integrity (PR.DS-4).

1. Ensure adequate audit/log capacity.

2. Protect against or limit the effects of denial of service attacks.

(e) Implement protections against data leaks or unauthorized data disclosures by establishing policies and procedures that address (PR.DS-5):

1. Appropriate handling and protection of exempt, and confidential and exempt, information. Policies shall be reviewed and acknowledged by all Workers.

2. Retention and destruction of confidential and exempt information in accordance with the records retention requirements as provided in the State of Florida General Records Schedule GS1-SL for State and Local Government Agencies.

3. Access agreements for Agency information systems.

4. Boundary protection.

5. Transmission confidentiality and integrity.

(f) Employ integrity checking mechanisms to verify software, firmware, and information integrity (PR.DS-6).

1. Application controls shall be established to ensure the accuracy and completeness of data, including validation and integrity checks, to detect data corruption that may occur through processing errors or deliberate actions.

(g) Physically or logically separate development and testing environment(s) from the production environment and ensure that production exempt, or confidential and exempt data is not used for development where technology permits. Production exempt, or confidential and exempt data may be used for testing if the data owner authorizes the use and regulatory prohibitions do not exist; the test environment limits access and access is audited; and production exempt, and confidential and exempt data is removed from the system when testing is completed. Data owner authorization shall be managed via technical means, to the extent practical (PR.DS-7).

(h) Use integrity checking mechanisms to verify hardware integrity (PR.DS-8). In doing so, Agencies shall establish processes to protect against and/or detect unauthorized changes to hardware used to support systems with a categorization of high-impact.

(5) Information Protection Processes and Procedures. Each Agency shall ensure that security policies, processes and procedures are maintained and used to manage protection of information systems and assets. Such policies, processes and procedures shall:

(a) Include a current baseline configuration of information systems which incorporate security principles (PR.IP-1). Baselines shall:

1. Specify standard hardware and secure standard configurations.

2. Include documented firewall and router configuration standards, and include a current network diagram.

3. Require that vendor default settings, posing security risks, are changed or disabled for Agency-owned or managed IT Resources, including encryption keys, accounts, passwords, and SNMP (Simple Network Management Protocol) community strings, and ensure device security settings are enabled where appropriate.

4. Allow only Agency-approved software to be installed on Agency-owned IT Resources.

(b) Establish a System Development Life Cycle (SDLC) to manage system implementation and maintenance (PR.IP-2). In doing so, Agencies shall:

1. Develop and implement processes that include reviews of security requirements and controls to ascertain effectiveness and appropriateness relative to new technologies and applicable state and federal regulations.

2. Ensure security reviews are approved by the ISM and Chief Information Officer (or designee) before new or modified applications or technologies are moved into production. For IT Resources housed in a state data center, the security review shall also be approved by the data center before the new or modified applications or technologies are moved into production.

3. The application development team at each Agency shall implement appropriate security controls to minimize risks to Agency IT Resources and meet the security requirements of the application owner. Agencies will identify in their policies, processes and procedures the security coding guidelines the Agency will follow when obtaining, purchasing, leasing or developing software.

4. Where technology permits, the Agency shall ensure anti-Malware software is maintained on Agency IT Resources.

(c) Establish a configuration change control process to manage upgrades and modifications to existing IT Resources (PR.IP-3). In doing so, Agencies shall:

1. Determine types of changes that are configuration-controlled (e.g. emergency patches, releases, and other out-of-band security packages).

2. Develop a process to review and approve or disapprove proposed changes based on a security impact analysis (e.g., implementation is commensurate with the risk associated with the weakness or vulnerability).

3. Develop a process to document change decisions.

4. Develop a process to implement approved changes and review implemented changes.

5. Develop an oversight capability for change control activities.

6. Develop procedures to ensure security requirements are incorporated into the change control process.

(d) Ensure backups of information are conducted, maintained, and tested (PR.IP-4).

(e) Establish policy and regulatory expectations for protection of the physical operating environment for Agency-owned or managed IT Resources (PR.IP-5).

(f) Manage and dispose of records/data in accordance with the records retention requirements as provided in the State of Florida General Records Schedule GS1-SL for State and Local Government Agencies (PR.IP-6).

(g) Establish a policy and procedure review process that facilitates continuous improvement to protection processes (PR.IP-7). Each Agency shall:

1. Ensure system security control selection occurs during the beginning of the SDLC and is documented in final design documentation.

2. Ensure system security plans shall document controls necessary to protect production data in the production environment and copies of production data used in non-production environments.

3. Ensure system security plans are confidential per Section 282.318, F.S., and shall be available to the Agency ISM.

4. Require that each Agency application or system with a categorization of moderate-impact or higher have a documented system security plan (SSP). For existing production systems that lack a SSP, a Risk Assessment shall be performed to determine prioritization of subsequent documentation efforts. The SSP shall include provisions that:

(I) Align the system with the Agency’s enterprise architecture.

(II) Define the authorization boundary for the system.

(III) Describe the mission-related business purpose.

(IV) Provide the security categorization, including security requirements and rationale (compliance, availability, etc.).

(V) Describe the operational environment, including relationships, interfaces, or dependencies on external services.

(VI) Provide an overview of system security requirements.

(VII) Identify authorizing official or designee, who reviews and approves prior to implementation.

5. Require Information System Owners (ISOs) to define application security-related business requirements using role-based access controls and rule-based security policies where technology permits.

6. Require ISOs to establish and authorize the types of privileges and access rights appropriate to system Users, both internal and external.

7. Create procedures to address inspection of content stored, processed or transmitted on Agency-owned or managed IT Resources, including attached removable Media. Inspection shall be performed where authorization has been provided by Stakeholders that should or must receive this information.

8. Establish parameters for Agency-managed devices that prohibit installation (without Worker consent) of clients that allow the Agency to inspect private partitions or personal data.

9. Require ISOs ensure segregation of duties when establishing system authorizations.

10. Establish controls that prohibit a single individual from having the ability to complete all steps in a transaction or control all stages of a Critical Process.

11. Require Agency information owners to identify exempt, and confidential and exempt information in their systems.

(h) Ensure that effectiveness of protection technologies is shared with Stakeholders that should or must receive this information (PR.IP-8).

(i) Develop, implement and manage response plans (e.g., Incident Response and Business Continuity) and recovery plans (e.g., Incident Recovery and Disaster Recovery) (PR.IP-9).

(j) Establish a procedure that ensures that Agency response and recovery plans are regularly tested (PR.IP-10).

(k) Include cybersecurity in human resources practices (e.g., deprovisioning, personnel screening) (PR.IP-11).

(l) Each Agency shall develop and implement a vulnerability management plan (PR.IP-12).

(6) Maintenance. Each Agency shall perform maintenance and repairs of information systems and components consistent with Agency-developed policies and procedures. Each Agency shall:

(a) Perform and log maintenance and repair of IT Resources, with tools that have been approved and are administered by the Agency to be used for such activities (PR.MA-1).

(b) Approve, encrypt, log and perform remote maintenance of IT Resources in a manner that prevents unauthorized access (PR.MA-2).

(c) Not engage in new development of custom authenticators. Agencies assess the feasibility of replacing Agency-developed authenticators in Legacy Applications.

(7) Protective Technology. Each Agency shall ensure that technical security solutions are managed to ensure the security and resilience of systems and assets, consistent with related policies, procedures, and agreements. Specifically, each Agency shall:

(a) Determine and document required audit/log records, implement logging of audit records, and protect and review logs in accordance with Agency-developed policy. Agency-developed policy shall be based on resource criticality. Where possible, ensure that electronic audit records allow actions of Users to be uniquely traced to those Users so they can be held accountable for their actions. Maintain logs identifying where access to exempt, or confidential and exempt data was permitted. The logs shall support unique identification of individuals and permit an audit of the logs to trace activities through the system, including the capability to determine the exact confidential or exempt data accessed, acquired, viewed or transmitted by the individual (PR.PT-1).

(b) Protect and restrict Removable Media in accordance with Agency-developed information security policy (PR.PT-2).

(c) Incorporate the principle of least functionality by configuring systems to only provide essential capabilities (PR.PT-3).

(d) Protect communications and control networks by establishing perimeter security measures to prevent unauthorized connections to Agency IT Resources (PR.PT-4). Agencies shall:

1. Place databases containing mission critical, exempt, or confidential and exempt data in an internal network zone, segregated from the demilitarized zone (DMZ).

2. Agencies shall require host-based (e.g., a system controlled by a central or main computer) boundary protection on mobile computing devices where technology permits (i.e., detection agent).

(e) Implement mechanisms (e.g., failsafe, load balancing across duplicated systems, hot swap) to achieve resilience requirements in normal and adverse situations (PR.PT-5).

Rulemaking Authority 282.318(11) FS. Law Implemented 282.318(3) FS. History-New 3-10-16, Amended 1-2-19, Formerly 74-2.003, Amended 9-18-22.

60GG-2.004 Detect.

The detect function of the SFCS is visually represented as such:

Function | Category | Subcategory
Detect (DE) | Anomalies and Events (AE) | DE.AE-1: Establish and manage a baseline of network operations and expected data flows for Users and systems
DE.AE-2: Analyze detected Cybersecurity Events to understand attack targets and methods
DE.AE-3: Collect and correlate Cybersecurity Event data from multiple sources and sensors
DE.AE-4: Determine the impact of Cybersecurity Events
DE.AE-5: Establish Incident alert thresholds
 | Security Continuous Monitoring (CM) | DE.CM-1: Monitor the network to detect potential Cybersecurity Events
DE.CM-2: Monitor the physical environment to detect potential Cybersecurity Events
DE.CM-3: Monitor personnel activity to detect potential Cybersecurity Events
DE.CM-4: Detect malicious code
DE.CM-5: Detect unauthorized mobile code
DE.CM-6: Monitor external service provider activity to detect potential Cybersecurity Events
DE.CM-7: Monitor for unauthorized personnel, connections, devices, and software
DE.CM-8: Perform vulnerability scans
 | Detection Processes (DP) | DE.DP-1: Define roles and responsibilities for detection to ensure accountability
DE.DP-2: Ensure that detection activities comply with all applicable requirements
DE.DP-3: Test detection processes
DE.DP-4: Communicate event detection information to stakeholders that should or must receive this information
DE.DP-5: Continuously improve detection processes
(1) Anomalies and Events. Each Agency shall develop policies and procedures that will facilitate detection of anomalous activity and that allow the Agency to understand the potential impact of events.

Such policies and procedures shall:

(a) Establish and manage a baseline of network operations and expected data flows for Users and systems (DE.AE-1).

(b) Detect and analyze anomalous Cybersecurity Events to determine attack targets and methods (DE.AE-2).

1. Monitor for unauthorized wireless access points connected to the Agency internal network, and immediately remove them upon detection.

2. Implement procedures to establish accountability for accessing and modifying exempt, or confidential and exempt, data stores to ensure inappropriate access or modification is detectable.

(c) Collect and correlate Cybersecurity Event data from multiple sources and sensors (DE.AE-3).

(d) Determine the impact of Cybersecurity Events (DE.AE-4).

(e) Establish incident alert thresholds (DE.AE-5).

(2) Security Continuous Monitoring. Each Agency shall determine the appropriate level of monitoring that will occur regarding IT Resources necessary to identify Cybersecurity Events and verify the effectiveness of protective measures. Such activities shall include:

(a) Monitoring the network to detect potential Cybersecurity Events (DE.CM-1).

(b) Monitoring for unauthorized IT Resource connections to the internal Agency network.

(c) Monitoring the physical environment to detect potential Cybersecurity Events (DE.CM-2).

(d) Monitoring user activity to detect potential Cybersecurity Events (DE.CM-3).

(e) Monitoring for malicious code (DE.CM-4).

(f) Monitoring for unauthorized mobile code (DE.CM-5).

(g) Monitoring external service provider activity to detect potential Cybersecurity Events (DE.CM-6).

(h) Monitoring for unauthorized personnel, connections, devices, and software (DE.CM-7).

(i) Performing vulnerability scans (DE.CM-8). These shall be a part of the System Development Life Cycle (SDLC).

(3) Detection Processes. Each Agency shall maintain and test detection processes and procedures to ensure awareness of anomalous events. These procedures shall be based on assigned risk and include the following:

(a) Defining roles and responsibilities for detection to ensure accountability (DE.DP-1).

(b) Ensuring that detection activities comply with all applicable requirements (DE.DP-2).

(c) Testing detection processes (DE.DP-3).

(d) Communicating event detection information to Stakeholders that should or must receive this information (DE.DP-4).

(e) Continuously improving detection processes (DE.DP-5).

Rulemaking Authority 282.318(11) FS. Law Implemented 282.318(3) FS. History-New 3-10-16, Amended 1-2-19, Formerly 74-2.004, Amended 9-18-22.

60GG-2.005 Respond.

The respond function of the SFCS is visually represented as such:

Function | Category | Subcategory
Respond (RS) | Response Planning (RP) | RS.RP-1: Execute response plan during or after an Incident
 | Communications (CO) | RS.CO-1: Ensure that personnel know their roles and order of operations when a response is needed
RS.CO-2: Report Incidents consistent with established criteria
RS.CO-3: Share information consistent with response plans
RS.CO-4: Coordinate with Stakeholders consistent with response plans
RS.CO-5: Engage in voluntary information sharing with external Stakeholders to achieve broader cybersecurity situational awareness
 | Analysis (AN) | RS.AN-1: Investigate notifications from detection systems
RS.AN-2: Understand the impact of Incidents
RS.AN-3: Perform forensic analysis
RS.AN-4: Categorize Incidents consistent with response plans
RS.AN-5: Establish processes to receive, analyze, and respond to vulnerabilities disclosed to the Agency from internal and external sources
 | Mitigation (MI) | RS.MI-1: Contain Incidents
RS.MI-2: Mitigate Incidents
RS.MI-3: Mitigate newly identified vulnerabilities or document accepted risks
 | Improvements (IM) | RS.IM-1: Incorporate lessons learned in response plans
RS.IM-2: Periodically update response strategies
(1) Response Planning. Each Agency shall establish and maintain response processes and procedures and validate execution capability to ensure Agency response for detected Cybersecurity Incidents. Each Agency shall execute a response plan during or after an Incident (RS.RP-1).

(a) Agencies shall establish a cybersecurity Incident Response Team (CSIRT) to respond to Cybersecurity Incidents. CSIRT members shall convene immediately, upon notice of Cybersecurity Incidents. Responsibilities of CSIRT members include:

1. Convening a simple majority of CSIRT members at least quarterly to review, at a minimum, established processes and escalation protocols.

2. Receiving incident response training annually. Training shall be coordinated as a part of the information security program.

3. CSIRT membership shall include, at a minimum, a member from the cybersecurity team, the CIO (or designee), and a member from the Inspector General’s Office who shall act in an advisory capacity. The CSIRT team shall report findings to Agency management.

4. The CSIRT shall determine the appropriate response required for each Cybersecurity Incident.

5. The Agency Cybersecurity Incident reporting process must include notification procedures, established pursuant to section 501.171, F.S., Section 282.318, F.S., and as specified in executed agreements with external parties. For reporting Incidents to FL[DS] and the Cybercrime Office (as established within the Florida Department of Law Enforcement and in accordance with Section 943.0415, F.S.), Agencies shall report observed Incident indicators to FL[DS]. Such indicators may include any known attacker IP addresses, malicious uniform resource locator (URL) addresses, malicious code file names and/or associated file hash values.

(2) Communications. Each Agency shall coordinate response activities with internal and external Stakeholders, as appropriate, to include external support from law enforcement Agencies. Each Agency shall:

(a) Inform Workers of their roles and order of operations when a response is needed (RS.CO-1).

(b) Require that Incidents be reported consistent with established criteria and in accordance with Agency Incident reporting procedures. Criteria shall require immediate reporting, including instances of lost identification and Authentication resources (RS.CO-2).

(c) Share information, consistent with response plans (RS.CO-3).

(d) Coordinate with Stakeholders, consistent with response plans (RS.CO-4).

(e) Establish communications with external Stakeholders to share and receive information to achieve broader cybersecurity situational awareness (RS.CO-5). Where technology permits, enable automated security alerts. Establish processes to receive, assess, and act upon security advisories.

(3) Analysis. Each Agency shall conduct analysis to adequately respond and support recovery activities. Related activities include:

(a) Each Agency shall establish notification thresholds and investigate notifications from detection systems (RS.AN-1).

(b) Each Agency shall assess and identify the impact of Incidents (RS.AN-2).

(c) Each Agency shall perform forensics, where deemed appropriate (RS.AN-3).

(d) Each Agency shall categorize incidents, consistent with response plans (RS.AN-4). Each Incident report and analysis, including findings and corrective actions, shall be documented.

(e) Establish processes to receive, analyze and respond to vulnerabilities disclosed to the organization from internal and external sources (RS.AN-5).

(4) Mitigation. Each Agency shall perform Incident mitigation activities. The objective of Incident mitigation activities shall be to attempt to contain and prevent recurrence of Incidents (RS.MI-1); mitigate Incident effects and resolve the Incident (RS.MI-2); and address vulnerabilities or document as accepted risks.

(5) Improvements. Each Agency shall improve organizational response activities by incorporating lessons learned from current and previous detection/response activities into response plans (RS.IM-1). Agencies shall update response strategies in accordance with Agency-established policy (RS.IM-2).

Rulemaking Authority 282.318(11) FS. Law Implemented 282.318(3) FS. History-New 3-10-16, Amended 1-2-19, Formerly 74-2.005, Amended 9-18-22.

60GG-2.006 Recover.

The recover function of the SFCS is visually represented as such:

Function | Category | Subcategory
Recover (RC) | Recovery Planning (RP) | RC.RP-1: Execute recovery plan during or after a Cybersecurity Incident
 | Improvements (IM) | RC.IM-1: Incorporate lessons learned in recovery plans
RC.IM-2: Periodically update recovery strategies
 | Communications (CO) | RC.CO-1: Manage public relations
RC.CO-2: Repair reputation after an event
RC.CO-3: Communicate recovery activities to internal Stakeholders and executive and management teams
(1) Recovery Planning. Each Agency shall execute and maintain recovery processes and procedures to ensure restoration of systems or assets affected by Cybersecurity Incidents. Each Agency shall:

(a) Execute a recovery plan during or after an Incident (RC.RP-1).

(b) Mirror data and software, essential to the continued operation of critical Agency functions, to an off-site location or regularly back up a current copy and store at an off-site location.

(c) Develop procedures to prevent loss of data, and ensure that Agency data, including unique copies, are backed up.

(d) Document disaster recovery plans that address protection of critical IT Resources and provide for the continuation of critical Agency functions in the event of a disaster. Plans shall address shared resource systems, which require special consideration, when interdependencies may affect continuity of critical Agency functions.

(e) IT disaster recovery plans shall be tested at least annually; results of the annual exercise shall document plan procedures that were successful and specify any modifications required to improve the plan.

(2) Improvements. Each Agency shall improve recovery planning and processes by incorporating lessons learned into future activities. Such activities shall include:

(a) Incorporating lessons learned in recovery plans (RC.IM-1).

(b) Updating recovery strategies (RC.IM-2).

(3) Communications. Each agency shall coordinate restoration activities with internal and external parties, such as coordinating centers, Internet Service Providers, owners of attacking systems, victims, other CSIRTs, and vendors. Such activities shall include:

(a) Managing public relations (RC.CO-1).

(b) Attempts to repair reputation after an event, if applicable (RC.CO-2).

(c) Communicating recovery activities to Stakeholders, internal and external where appropriate (RC.CO-3).

Rulemaking Authority 282.318(11) FS. Law Implemented 282.318(3) FS. History-New 3-10-16, Amended 1-2-19, Formerly 74-2.006, Amended 9-18-22.

60GG-2.0075 Unmanned Aerial Systems (UAS) Minimum Security Requirements.

(1) Definitions.

(a) “Critical Component” means a Drone component related to: flight controllers, radio, data transmission devices, cameras, gimbals, ground control systems, operating software (including cell phone or tablet applications, but not cell phone or tablet operating systems), network connectivity, or data storage. Critical Components do not include, for example, passive electronics such as resistors, and non-data transmitting motors, batteries, and wiring.

(b) “Data” means any electronic information of a Governmental Agency that is a public record, as defined in Section 119.011(12), F.S.

(c) “Drone” has the same meaning as provided in Section 934.50(2)(a), F.S.

(d) “Florida College System Institution” has the same meaning as provided in Section 1000.21(3), F.S.

(e) “Foreign Country of Concern” has the same meaning as provided in Section 286.101(1)(b), F.S.

(f) “Governmental Agency” has the same meaning as provided in Section 934.50(7)(a)2., F.S.

(g) “Instructional Technology” means an interactive device used by a School that assists in instructing a class or a group of students and includes the necessary hardware and software to operate the interactive device. The term also includes support systems in which an interactive device may mount and is not required to be affixed to the facilities.

(h) “Open Data” means Data that is structured in a way that enables the Data to be fully discoverable and usable by the public. The term does not include Data that are restricted from public disclosure based on federal or state laws and regulations, including, but not limited to, those related to privacy, confidentiality, security, personal health, business or trade secret information, and exemptions from state public records laws; or Data for which a Governmental Agency is statutorily authorized to assess a fee for its distribution.

(i) “Research and Accountability Purposes” means Drone use by a Florida College System Institution or a State University in direct support of research on Drone hardware, operating systems, software, communications systems and protocols, components, and data practices for the purpose of understanding the existence and extent of potential threats and vulnerabilities, and mitigations thereto. This research must be conducted at the direction of a state of Florida agency or a federal agency, or a party contracted by a state of Florida agency or a federal agency to conduct the research.

(j) “School” has the same meaning as provided in Section 1003.01(2), F.S.

(k) “State University” has the same meaning as provided in Section 1000.21(6), F.S.

(2) Approved Manufacturers. A Governmental Agency may only use a Drone from a manufacturer that meets the minimum security requirements specified in this rule. A manufacturer that meets such requirements is deemed an approved manufacturer for the given tier as specified in subsection (3). Notwithstanding a manufacturer’s designation as an approved manufacturer, the Governmental Agency is still required to ensure that the Drone it intends to use complies with all applicable provisions of this rule.

(3) Tiers.

Tiers and Exceptions | Description | Applicable Minimum Security Requirements
Tier One | A Drone that does not collect, transmit, or receive Data during flight. Examples of such Drones include Drones that navigate along pre-programmed waypoints and tethered Drones. A Drone used by a School exclusively as Instructional Technology shall be classified as Tier One Drone use. | Subsection (4), Foreign Countries of Concern; subsection (5), Standard Precautions.
Tier Two | A Drone that may collect, transmit, or receive only flight control Data, excluding visual and auditory Data. | Subsection (4), Foreign Countries of Concern; subsection (5), Standard Precautions; subsection (6), Tier Two.
Tier Three | A Drone that may collect, transmit, or receive any Data, including visual and auditory Data. | Subsection (4), Foreign Countries of Concern; subsection (5), Standard Precautions; subsection (6), Tier Two; subsection (7), Tier Three.
Research and Accountability Purposes Exception | Drones used for Research and Accountability Purposes are exempt from the requirements in subsection (4), (6), and (7). If using otherwise prohibited Drones for Research and Accountability Purposes, the Governmental Agency should weigh the goals of the research against the risk to networks and Data.

A Governmental Agency using otherwise prohibited Drones under this exception must provide written notice to the Department of such use via email to drones@dms.fl.gov no later than 30 days prior to utilizing the exception. Such notice must state the intended purpose, participants, and ultimate beneficiaries of the research.

To the extent allowable by law and existing agreement between the parties to the research, the State University or Florida College System Institution conducting research under this exception must, upon request of the Department, provide access to the research findings. | Subsection (5), Standard Precautions.
(4) Foreign Countries of Concern. A Governmental Agency may not purchase, acquire, or otherwise use a Drone or any related services or equipment produced by a manufacturer domiciled in, or produced by a manufacturer the Governmental Agency reasonably believes to be owned or controlled (in whole or in part) by, a Foreign Country of Concern.

(5) Standard Precautions. A Drone or its software in use by a Governmental Agency:

(a) Shall only connect to the internet for purposes of command and control, coordination, or other communication to ground control stations or systems related to the mission of the Drone. If connecting to the internet under this paragraph, a Governmental Agency shall:

1. Require the command and control, coordination, or other ground control stations or systems to be secured and monitored; or

2. Require the command and control, coordination, or other ground control stations or systems to be isolated from networks where the Data of a Governmental Agency is held (e.g., air-gapping).

(b) Shall only connect to a computer or the network of a Governmental Agency if:

1. A Drone or its software is isolated in a way that prevents access to the internet and any network where the Data of a Governmental Agency is held;

2. A Drone or its software uses removable memory to connect to a computer or network that is isolated in a way that prevents access to any network where the Data of a Governmental Agency is held; and

3. Any transfer of Data between an isolated network described in subparagraphs 1. and 2. and a network where the Data of a Governmental Agency is held requires:

a. an initial scan using antivirus or anti-malware software for malicious code on the computer that connected directly or indirectly to the Drone;

b. the use of antivirus and anti-malware software during Data transfer; and

c. a scan of the destination of the transferred Data using antivirus or anti-malware software for malicious code.

(c) Shall not connect with a telephone, tablet, or other mobile device issued by a Governmental Agency or that connects to a Governmental Agency network. Governmental Agency devices that are solely used for the command and control, coordination, or other communication to ground control stations or systems related to the mission of the of Drones that do not connect to the Governmental Agency’s network may be used.

(d) Shall be used in compliance with all other applicable Data standards as required by law and the Governmental Agency’s own policy and procedure.

(6) Tier Two. A Drone or any related services or equipment used in accordance with Tier Two must, in addition to the requirements in subsections (4) and (5), meet the following minimum security requirements:

(a) Regardless of whether the Governmental Agency is an “agency” as defined in Rule 60GG-2.001, F.A.C., the Governmental Agency must comply with the portions of Rules 60GG-2.002, 60GG-2.003, and 60GG-2.004, F.A.C., that would by their nature be applicable to Drone use, its software, or any related services or interacting with any Data originating from the Drone or its use.

(b) All communication to and from a Drone shall utilize a Federal Information Process Standard (FIPS) 140-2 compliant encryption algorithm.

(c) Critical Components may not be produced by a manufacturer domiciled in, or produced by a manufacturer the Governmental Agency reasonably believes to be owned, controlled by, or otherwise connected to, a Foreign Country of Concern.

(7) Tier Three. A Drone or any related services or equipment used in accordance with Tier Three must, in addition to the requirements in subsections (4), (5), and (6), meet the following minimum security requirements:

(a) Data storage must be restricted to the geographic location of the continental United States. Remote access to Data storage, other than Open Data, from outside the continental United States, is prohibited unless approved in writing by the Governmental Agency head or designee.

Rulemaking Authority 934.50 FS. Law Implemented 934.50 FS. History-New 4-5-23.

60GG-2.008 Prohibited Applications.

(1) Definitions. Capitalized terms used herein will have the meanings ascribed in section 112.22, F.S. “Form” will mean the Form FL[DS]-02, Prohibited Application Waiver Request Form, eff. 12/23, and available at http://www.flrules.org/Gateway/reference.asp?No=Ref-16158, which is hereby incorporated by reference herein.

(2) Prohibited Applications List. Pursuant to section 112.22, F.S., the Department is required to compile and maintain a list of Prohibited Applications, publish the list on its website, and update the list quarterly. In order to provide notice of the initial list and any list updates to Public Employers, the Department will publish a notice in the “Miscellaneous” section of the Florida Administrative Register that specifies the link at which the initial and updated list can be found on the Department’s website. Pursuant to section 112.22, F.S., unless a waiver is granted or the exception in section 112.22(2)(b)1., F.S., is met, a Public Employer is required to remove, delete, or uninstall any Prohibited Applications from Government-Issued Devices within fifteen (15) calendar days of issuance or updates to the published list.

(3) Waiver Process.

(a) Submission of Waiver Request. A Public Employer that desires a waiver to permit downloading or accessing a Prohibited Application on a Government-Issued Device must submit the waiver request to the Department on the Form. If the Public Employer requires a decision on the waiver within fifteen (15) calendar days of issuance or updates to the published list, then the Public Employer shall submit the Form to the Department no later than five (5) calendar days following publication of the notice in the Florida Administrative Register.

(b) Waiver Determination.

1. Forms Submitted within 5 Calendar Days. If the Department receives the Form from the Public Employer within five (5) calendar days of publication of the notice in the Florida Administrative Register, then the Department will provide notice to the Public Employer of its decision to either grant or deny the waiver request by e-mail to the e-mail address provided on the Form within ten (10) calendar days of receipt of the waiver request. The Department may contact the Public Employer Employee listed on the Form to request any clarification on the information submitted in the Form that is necessary for the Department to make its determination. The Public Employer must provide such clarification within one (1) business day, which is deemed to be Monday through Friday, inclusive, excluding state holidays observed in accordance with section 110.117, F.S. Failure to provide such requested clarification may result in denial of the waiver request.

2. Forms submitted at Other Times. If the Department receives the Form from the Public Employer at any other time, the Department will provide notice to the Public Employer of its decision to either grant or deny the waiver request by e-mail to the e-mail address provided on the Form within thirty (30) calendar days of receipt of the waiver request. The Department may contact the Public Employer Employee listed on the Form to request any clarification on the information submitted in the Form that is necessary for the Department to make its determination. The Public Employer must provide such clarification within five (5) business days, which are deemed to be Monday through Friday, inclusive, excluding state holidays observed in accordance with section 110.117, F.S. Failure to provide such requested clarification may result in denial of the waiver request.

(c) Waiver Criteria. The Department will make its waiver decision in accordance with the following criteria:

1. Evaluation of the completed Form.

2. As represented on the Form, the waiver is necessary for:

a. Public safety, law enforcement, or other investigatory purposes, including investigations relating to licensure or disciplinary actions, where the purpose does not meet the exception for law enforcement officers in section 112.22(2)(b)1., F.S.;

b. Research on hardware, operating systems, software, communications systems and protocols, components, and data practices for the purpose of understanding the existence and extent of potential threats, vulnerabilities, and mitigations thereto; or

c. A recognized state interest, including the Public Employer’s performance of its essential functions.

3. Risk mitigation is appropriate for the Prohibited Application and purpose of the waiver.

4. The employee submitting the request on behalf of the Public Employer has indicated that he/she has authority to do so.

(d) Waiver Extensions. Pursuant to section 112.22(3)(b)3., F.S., any waivers granted must be limited to a timeframe of no more than 1 year unless the Department approves an extension. Unless a rule waiver is submitted to the Department in accordance with section 120.542, F.S., a Public Employer that desires an extension of a previously approved waiver must submit the extension request to the Department no later than sixty (60) days prior to expiration of the waiver. The Public Employer must submit the request on the Form.

Rulemaking Authority 112.22 FS. Law Implemented 112.22 FS. History-New 12-18-23.

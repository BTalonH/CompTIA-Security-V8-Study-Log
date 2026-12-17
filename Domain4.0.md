# 4.0 Security Operations

## 4.1 Given a scenario, apply mitigating controls, techniques, and solutions to secure the environment.
### Segmentation
  - Dividing a network into smaller, isolated zone
### Access controls
### Hardening
  - Locking down a system by removing unnecessary software, closing unused ports, and changing default passwords.
### Sandboxing
  - Running suspicious files or untrusted code inside a sealed, isolated virtual container away from your real operating system.
### Deception and disruption technology
  - Honeypot
    - fake site to lure hackers a marked site
  - Honeynet
    - network of honeypots
  - Honeyfile
    -  a marked file
  - Honeytoken
    -  like a marked bill
  - Canary account
    - if the account ever has any activity its known immediately its a hacker.
### Monitoring/alerting
### Mobile device management (MDM)
### Application control
  - Allow lists
  - Block lists
### Intrusion detection/prevention systems
  - Network-based intrusion detection system (NIDS)/Network-based intrusion prevention system (NIPS)
    - on network
  - Host-based intrusion detection system (HIDS)/Host-based Intrusion prevention system (HIPS)
    - on device
  - Wireless intrusion prevention system (WIPS)
    - Airwave radar. Hunting down fake Wi-Fi hotspots
### Firewalls
  - Rate-limiting requests
  - Web application firewall (WAF)
    - firewall for web forms and attacks, like sql injection
  - Rule-based
    -  normal firewall
  - Unified threat management (UTM)
    - combining a firewall, antivirus, intrusion prevention, and content filtering into one box
  - Layer 4/Layer 7
    - Layer 4 firewalls filter basic network ports and IP addresses;
    - Layer 7 (Next-Gen) firewalls inspect the actual application data inside the traffic.
### Content filter
  - Data loss prevention (DLP)
    -  Tools that scan outgoing traffic and block sensitive data
  - Agent-based
    - Security software installed directly onto each employee's laptop to enforce filtering
  - Centralized proxy
    -  A central server that sits between users and the internet, filtering web traffic, hiding internal IPs, and caching sites.
### Endpoint security
  - Endpoint detection and response (EDR)
    - Advanced endpoint software that continuously records system behavior to detect, investigate, and isolate threats on a single device.
  - Extended detection and response (XDR)
    - Connects telemetry from endpoints, networks, email, and cloud apps into one unified platform to spot multi-stage attacks.
  - Antivirus
    - scans files against a database of known malware signatures and behavior patterns.
### Network access control
  - Captive portals
    - A web login page that intercepts new Wi-Fi users
  - 802.1X
    - digital certificate required to access internet
  - Endpoint posture/compliance
    Checking a devices security health before allowing on the network
### Repositories
  - Secrets scanning
    - Automated tools that scan code repositories (like GitHub) to catch accidentally uploaded passwords, API keys, or tokens.
### Application security
  - Input validation
    - Checking and sanitizing everything a user types 
  - Secure cookies
    - Secure and HttpOnly ; only travel over HTTPS and cannot be stolen by malicious JavaScript
  - Static code analysis
    - Scanning an application's raw source code for bugs and security flaws before the program is ever compiled or run.
  - Code signing
    - Using a digital certificate to cryptographically sign software so users know who built it and that nobody tampered with it.
### Email security
  - Domain-based Message Authentication, Reporting, and Conformance (DMARC)
  - Sender Policy Framework (SPF)
  - DomainKeys Identified Mail (DKIM)
  - Brand Indicators for Message Identification (BIMI)
### Operating systems security
  - Group Policy
  - Security-enhanced Linux (SELinux)

## 4.2 Explain the security implications of proper hardware, software, and data asset management.
### Asset management life cycle
### Planning/scoping
### Acquisition/procurement process
### Assignment/accounting
### Monitoring/asset tracking
### Disposal/decommissioning

## 4.3 Given a scenario, perform tasks associated with vulnerability management.
### Identification methods
  - Scanning
  - Internet Protocol Address Management (IPAM)
  - Cloud security posture management (CSPM)
  - Source code review
### Prioritization
  - Severity assessment
  - Penetration test report review
### Remediation
### Verification
### Reporting
  - Internal
  - External
    - Bounty program
    - Responsible disclosure policies

## 4.4 Explain security alerting and monitoring concepts and tools.
### Monitoring computing resources
  - Systems
  - Application
  - Infrastructure
### Activities
  - Log aggregation
  - Alerting
  - Scanning
  - Archiving
  - Reporting
  - Alert tuning
### Tools
  - Benchmarks
  - Agents/agentless
  - Security information and event management (SIEM)
  - Antivirus
  - DLP
  - Vulnerability scanners
  - Orchestration
  - Packet analyzer
### Protocols
  - NetFlow
  - Simple Network Management Protocol (SNMP)
  - syslog
  - Security Content Automation Protocol (SCAP)
### Automated alerts
### Port mirroring
### Dashboards
### Network management systems

## 4.5 Given a scenario, apply concepts related to identity and access management.
### Provisioning/deprovisioning user accounts
### Permissions assignments and implications
### Identity proofing
### Federation
### Single sign-on (SSO)
  - Security Assertions Markup Language (SAML)
  - Lightweight Directory Access Protocol (LDAP)
  - Open authorization (OAuth)
### Account types
  - User
  - Privileged
    - Global
    - Local
  - Service
  - Third-party
  - Emergency access
### MFA
  - Hard token
  - Soft token
  - Biometrics
  - One-time password (OTP)
  - Backup code
### Access control models
  - Rule-based
  - Role-based
  - Time-based
  - Mandatory
  - Discretionary
  - Just-in-time
### Access management
  - Authentication
  - Policies
    - Logical/technical
    - Administrative/business
### Access review
### Password concepts
  - Passkey
  - Password managers
  - Passwordless
  - Password best practices
    - Length
    - Complexity
    - Reuse
    - Expiration
    - Age
    - Compromised credential monitoring
    - Account auditing
    - Policy report

## 4.6 Given a scenario, apply automation and orchestration solutions to secure operations.
### Use cases of automation and scripting
  - User provisioning
  - Resource provisioning
  - Desired state management
  - Anomaly detection
  - Ticket management
### Considerations
  - Guardrails
  - Automation logic
  - Process engineering
  - Complexity
  - Financial
  - Process risks
  - Deployment
### AI
  - Capabilities
    - Agentic
    - Chatbot
    - Predictive analysis
    - AI-augmented baselines
### Intended outcomes
  - Efficiency/time saving
  - Enforcing baselines
  - Continuous improvements
  - Productivity improvements
  - Reduced downtime
  - Increased proactivity
### SecOps
  - Continuous integration and continuous deployment (CI/CD)
### Workflows
  - Automation
  - Integrations

## 4.7 Summarize concepts associated with incident response activities.
### Preparation
  - Training
  - Testing
  - Tabletop exercises
  - Playbooks
  - Simulation
  - Roles
### Identification
  - Detection
  - Internal advisory
  - External advisory
  - Threat hunting
### Investigation
  - Digital forensics
  - Chain of custody
  - E-discovery
  - Preservation
### Containment
  - Quarantine/isolation
### Negotiation
### Eradication/recovery
### Notification/external reporting
  - Stakeholders
  - Customers
  - Law enforcement
  - Mandatory
### Post-incident
  - Lessons learned
  - Root cause analysis
  - Post-incident reporting (PIR)

## 4.8 Given a scenario, use data, artifacts and sources to support a security investigation.
### Log and trace data types
  - Access and accounting
    - Logical
    - Physical
  - Device
  - Server
  - Application
  - Authentication
  - Communication
  - Audit
  - Endpoint
  - Network
  - Metadata
### Data sources
  - Vulnerability scans
  - Automated reports
  - NetFlow/Internet Protocol Flow Information Export (IPFIX)
  - Surveillance footage
  - Security tools
  - Dashboards
  - Packet captures
### File/log integrity
### System image
  - Memory dump
  - Bit-level copy
  - Snapshot
### Stakeholders
  - Human Resources (HR)
  - Accounts
  - Legal
### Log-parsing techniques

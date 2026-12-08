# 3.0 Security Architecture 19%

## 3.1 Compare and contrast security implications of different architecture models.
### Architecture and infrastructure concepts
  - Cloud
    - Serverless
      - Renting the function, not the machine
    - Multicloud
      - AWS and Google Cloud) at the same time.
    - Deployment models
      - Hybrid
        - keeping super-secret customer databases on your own office servers while running your public website in the cloud.
      - Private
      - Public
      - Community
        - A gated neighborhood. Several hospitals or government agencies sharing one specialized cloud built specifically for their strict rules.
    - Infrastructure as Code (IaC)
      - Managing servers using machine-readable configuration files instead of manual clicking.
  - OT (Operational Technology):
    - Computers running physical machines.
  - On-premises infrastructure
    - its just Private
  - Air-gapped network
    - its just no outside network
  - Microservices
    - Breaking one massive software application into dozens of tiny, independent services that talk to each other over APIs.
  - Logical segmentation
    - its just digital walls
  - Physical segmentation
    - its just physical walls
### Technical considerations
  - Availability
  - Resilience
    - e.g., Surviving a sudden server crash
  - Proprietary vs. open source
  - Usability
  - Responsibility
  - Compute
  - Power requirements
  - Ease of recovery
    - Bouncing back fast
### Business considerations
  - Data sovereignty
    - laws for data taken in country to stay in that country
  - Data classification
    - sorting data into tiers
  - Cost
  - Ownership
  - Environmental requirements
    - Climate control
  - Scalability
  - Risk

## 3.2 Given a scenario, manage the security architecture to best protect the infrastructure.
### Infrastructure considerations
  - Device placement
    - proper positioning of software e.g., firewalls
  - Security zones
  - Attack surface
    - how many points have you left yourself vulnerable. ports. side doors. etc
  - Diversity
    - Don't reuse the same defense at every gate, one zero day hack and your done-zo
### Zero Trust architecture
  - User authentication
    - mfa
  - Device management
    - Health
      - Blocking an employee's laptop from accessing company email if their antivirus is turned off.
    - Inventory
      - If a device isn't on the official inventory list, it gets blocked automatically.
  - Application access control
    - Granting users access only to the specific apps they need
### Secure communication/access
  - Virtual private network (VPN)
  - Remote access
  - Tunneling
    - Hiding private internal traffic inside standard internet traffic so outsiders can't read it.
  - User management
    - Managing the roste
  - User access
    - Least privilege
  - End-to-end encrypted messaging
  - Out-of-band management
    - external severs for when internal servers fail
  - File transfer
  - Security Service Edge (SSE)
    - Routing remote workers through cloud security checks before they touch company apps or the web
### Identity management
  - Group Managed Service Accounts (gMSAs)
    - Special Windows domain accounts used to run background services where Windows automatically rotates complex passwords for you.
  - Least privilege access accounts
  - Privilege creep
    - Moving from Sales to Accounting to IT and keeping all your old access keys from every past department.
### Failure modes
  - Fail-open (lets all traffic through)
  - Fail-closed (blocks all traffic).
## 3.3 Summarize concepts and strategies used to protect data.
### Data types
  - Structured
    - like SQL databases or Excel spreadsheets.
  - Unstructured
    - A messy junk drawer
### Data states
  - Data at rest
    - Inactive data stored physically on hard drives
  - Data in use
    - Active data currently loaded into a computer
  - Data in transit
### Data classifications
  - Sensitive
    - personal 
  - Secret
    - gov/military secrets
  - Critical
    - company information, if lost would halt the company dead
  - Confidential
    - company sensitives like salaries
  - Public
  - Top secret
    - gov
  - Restricted
    - need to know
### Methods used to secure data
  - Masking
    - masking tape over the digits: XXXX-XXXX-1234
  - Hashing
    - A one way blender algorithm. you can check if 2 hashes match
  - Filtering
    -  Blocking or stripping out unauthorized data, keywords, or file types before they leave or enter a network.
  - Tokenization
    - Swapping sensitive data (like a credit card number) with a random, meaningless placeholder token while storing the real data in a secure vault.
  - Encryption
    - A locked safe. Nobody can read the message unless they hold the exact decryption key.
  - Data transpose
    -  Shuffling or rearranging the order of characters or rows in a dataset to hide original patterns without destroying structure.
  - Deidentification
    - Stripping away personal identifiers (names, addresses, SSNs) from a dataset so records cannot be traced back to real people.
  - Obfuscation
    -  Writing in riddles
### Data protection roles
  - Data owner
    - owner ; takes legal responsibility
  - Data custodian
    - IT STAFF 
  - Data steward
    - QA Staff
  - Data operator
    - Daily Worker
  - Data controller
    -  decides why and how personal user data is collected and used 
  - Data subprocessor
    - subcontractor
### Data handling
  - Endpoints
    - User devices like laptops, phones, and workstations where data is created, downloaded, or accessed.
  - Marking and labeling
  - Geofencing
    - block or allow data access based on physical location.
  - Data location
    - physical location
  - Data placement
    - Strategically choosing where to store data based on performance, cost, security, and legal rules.
### Data management life cycle
  - Creation
    - Generating, collecting, or importing new data and assigning its initial security classification.
  - Management
    -  Storing, organizing, backing up, and controlling user permissions for active data.
  - Distribution
    - haring, sending, or transferring data safely to authorized coworkers, partners, or customers.
  - Retention
    - Holding onto receipts | legal amount of time before they can be deleted
  - Disposal
    - wiping, shredding, or degaussing
### Data compliance
  - Standards
  - Health data
  - Personal information
  - Financial
  - Child/minor data
  - Intellectual property
  - Legal data

## 3.4 Explain the importance of resilience and recovery in security architecture.
### Site considerations
  - Hot
  - Cold
  - Warm
  - Environmental
### Platform diversity
  - Vendor platform
  - Hardware
  - Virtualization
### Redundancy strategies and solutions
  - Load balancing
  - Clustering
  - Autoscaling
  - High availability
  - Multicloud systems
  - Power
    - Uninterruptible power supply (UPS)
    - Redundant power supply (RPS)
    - Power generator
    - Surge protector
### Storage
### Backups
  - Retention
  - Immutability
  - Scope
  - Restoration testing
### Testing
  - Failover
  - Simulation
  - Parallel processing
### Disaster recovery
### Business continuity
### Capacity planning
### Recovery metrics
  - Recovery time objective (RTO)
  - Recovery point objective (RPO)
  - Mean time to repair (MTTR)
  - Mean time between failures (MTBF)

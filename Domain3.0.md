# 3.0 Security Architecture 19%

## 3.1 Compare and contrast security implications of different architecture models.
### Architecture and infrastructure concepts
  - Cloud
    - Serverless
    - Multicloud
    - Deployment models
      - Hybrid
      - Private
      - Public
      - Community
    - Infrastructure as Code (IaC)
  - OT
  - On-premises infrastructure
  - Air-gapped network
  - Microservices
  - Logical segmentation
  - Physical segmentation
### Technical considerations
  - Availability
  - Resilience
  - Proprietary vs. open source
  - Usability
  - Responsibility
  - Compute
  - Power requirements
  - Ease of recovery
### Business considerations
  - Data sovereignty
  - Data classification
  - Cost
  - Ownership
  - Environmental requirements
  - Scalability
  - Risk

## 3.2 Given a scenario, manage the security architecture to best protect the infrastructure.
### Infrastructure considerations
  - Device placement
  - Security zones
  - Attack surface
  - Diversity
### Zero Trust architecture
  - User authentication
  - Device management
    - Health
    - Inventory
  - Application access control
### Secure communication/access
  - Virtual private network (VPN)
  - Remote access
  - Tunneling
  - User management
  - User access
    - Least privilege
  - End-to-end encrypted messaging
  - Out-of-band management
  - File transfer
  - Security Service Edge (SSE)
### Identity management
  - Group Managed Service Accounts (gMSAs)
  - Least privilege access accounts
  - Privilege creep
### Failure modes

## 3.3 Summarize concepts and strategies used to protect data.
### Data types
  - Structured
  - Unstructured
### Data states
  - Data at rest
  - Data in use
  - Data in transit
### Data classifications
  - Sensitive
  - Secret
  - Critical
  - Confidential
  - Public
  - Top secret
  - Restricted
### Methods used to secure data
  - Masking
  - Hashing
  - Filtering
  - Tokenization
  - Encryption
  - Data transpose
  - Deidentification
  - Obfuscation
### Data protection roles
  - Data owner
  - Data custodian
  - Data steward
  - Data operator
  - Data controller
  - Data subprocessor
### Data handling
  - Endpoints
  - Marking and labeling
  - Geofencing
  - Data location
  - Data placement
### Data management life cycle
  - Creation
  - Management
  - Distribution
  - Retention
  - Disposal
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

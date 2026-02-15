# Requirements Document: CivicBridge (Jan-Sahayak)

## Introduction

CivicBridge is India's first voice-native civic operating system designed to help vulnerable citizens navigate Indian bureaucracy and access government benefits. The system combines Large Language Models (LLMs) with Knowledge Graphs to provide proactive benefit discovery, bureaucracy navigation, and failure prediction. It operates in multiple Indian languages and supports both cloud-based and offline deployment models to ensure accessibility across urban and rural India.

## Glossary

- **CivicBridge**: The overall voice-native civic operating system
- **Jan-Kundali**: The Benefit Wallet engine that discovers unclaimed government benefits
- **Jan-Sahayak**: The Bureaucracy Navigator engine that maps dependency chains
- **Ripple_Effect_Simulator**: The predictive engine that forecasts application failures
- **Safar_Card**: A downloadable visual roadmap showing the step-by-step process to access a benefit
- **State_Shield**: Data isolation mechanism preventing cross-state data contamination
- **Knowledge_Graph**: Graph database storing government schemes, eligibility rules, and dependencies
- **NLU_Engine**: Natural Language Understanding component powered by LLM
- **Voice_Interface**: Speech-to-text and text-to-speech system for local languages
- **Document_Verifier**: OCR system for extracting and verifying document information
- **User_Profile**: Citizen's demographic, economic, and document status information
- **Dependency_Chain**: Sequence of prerequisite documents/steps required to access a benefit
- **Silent_Rejection**: Application failure that occurs without explicit notification to the citizen
- **GovCloud_Mode**: Cloud-based deployment using AWS services
- **Village_Mode**: Offline deployment using open-source alternatives
- **PII**: Personally Identifiable Information requiring protection under DPDP Act

## Requirements

### Requirement 1: Voice-Native User Interface

**User Story:** As a citizen with limited literacy, I want to interact with the system using voice in my local language, so that I can access government benefits without needing to read or type.

#### Acceptance Criteria

1. WHEN a user speaks in Hindi, Bhojpuri, Tamil, or other supported Indian languages, THE Voice_Interface SHALL transcribe the speech to text with accuracy sufficient for intent recognition
2. WHEN the NLU_Engine processes user input, THE System SHALL identify the user's intent and extract relevant entities (name, location, occupation, etc.)
3. WHEN the System generates a response, THE Voice_Interface SHALL convert text to speech in the user's chosen language
4. WHEN a user switches languages mid-conversation, THE System SHALL detect the language change and continue the conversation in the new language
5. WHEN voice transcription confidence is below threshold, THE System SHALL ask clarifying questions to confirm understanding

### Requirement 2: Jan-Kundali (Benefit Wallet) - Proactive Benefit Discovery

**User Story:** As a citizen, I want the system to automatically identify government schemes I'm eligible for, so that I don't miss out on benefits I didn't know existed.

#### Acceptance Criteria

1. WHEN a User_Profile is created or updated, THE Jan-Kundali SHALL query the Knowledge_Graph for all schemes matching the user's eligibility criteria
2. WHEN multiple schemes are found, THE Jan-Kundali SHALL rank them by relevance, benefit amount, and ease of access
3. WHEN presenting benefits, THE Jan-Kundali SHALL display the benefit name, description, estimated value, and application complexity
4. WHEN a user's profile changes (new document obtained, age milestone, income change), THE Jan-Kundali SHALL automatically rescan for newly accessible benefits
5. WHEN a scheme has application deadlines, THE Jan-Kundali SHALL prioritize time-sensitive schemes and alert the user

### Requirement 3: Jan-Sahayak (Bureaucracy Navigator) - Dependency Chain Mapping

**User Story:** As a citizen trying to access a government scheme, I want to see all the prerequisite documents and steps required, so that I can plan my journey and avoid wasted trips.

#### Acceptance Criteria

1. WHEN a user selects a target benefit, THE Jan-Sahayak SHALL traverse the Knowledge_Graph to identify all prerequisite documents and dependencies
2. WHEN dependencies form a chain, THE Jan-Sahayak SHALL order them topologically to show the correct sequence
3. WHEN a user already possesses some prerequisite documents, THE Jan-Sahayak SHALL mark those steps as complete and skip them in the roadmap
4. WHEN multiple paths exist to obtain a prerequisite, THE Jan-Sahayak SHALL present the shortest or easiest path based on the user's profile
5. WHEN displaying the dependency chain, THE Jan-Sahayak SHALL include estimated time, cost, and required visits for each step

### Requirement 4: Ripple Effect Simulator - Failure Prediction

**User Story:** As a citizen, I want the system to warn me about potential failures before I start the application process, so that I can fix issues early and avoid months of wasted effort.

#### Acceptance Criteria

1. WHEN a dependency chain is generated, THE Ripple_Effect_Simulator SHALL analyze each step for potential failure points
2. WHEN a missing or invalid document is detected, THE Ripple_Effect_Simulator SHALL predict which downstream steps will fail as a result
3. WHEN a failure is predicted, THE Ripple_Effect_Simulator SHALL calculate the ripple distance (how many steps ahead the failure will manifest)
4. WHEN presenting predictions, THE System SHALL explain the causal chain (e.g., "Missing PAN Card → Bank account rejection → Udyog Aadhaar blocked")
5. WHEN a high-risk failure is detected, THE System SHALL recommend preventive actions before the user begins the process

### Requirement 5: Safar Card (Visual Roadmap) Generation

**User Story:** As a citizen who may lose internet connectivity, I want to download a visual step-by-step guide, so that I can follow the process offline.

#### Acceptance Criteria

1. WHEN a user confirms a benefit application plan, THE System SHALL generate a Safar_Card containing all steps, documents, and office locations
2. WHEN generating the Safar_Card, THE System SHALL include visual icons, simple language, and color-coded status indicators
3. WHEN the Safar_Card is created, THE System SHALL provide it in downloadable PDF and image formats
4. WHEN a user's progress changes, THE System SHALL allow updating the Safar_Card to reflect completed steps
5. WHEN offline, THE Safar_Card SHALL remain readable and usable without requiring internet connectivity

### Requirement 6: Knowledge Graph - Government Scheme Repository

**User Story:** As a system administrator, I want to maintain an accurate graph of all government schemes, eligibility rules, and dependencies, so that the system provides correct guidance to citizens.

#### Acceptance Criteria

1. WHEN a new government scheme is announced, THE System SHALL allow administrators to add it to the Knowledge_Graph with eligibility rules and dependencies
2. WHEN scheme rules change, THE System SHALL update the Knowledge_Graph and invalidate cached recommendations
3. WHEN querying eligibility, THE Knowledge_Graph SHALL enforce strict rule matching without hallucination
4. WHEN multiple schemes have overlapping eligibility, THE Knowledge_Graph SHALL identify and flag potential conflicts
5. WHEN a scheme is discontinued, THE Knowledge_Graph SHALL mark it as inactive and stop recommending it

### Requirement 7: State Shield - Data Isolation

**User Story:** As a system architect, I want to physically isolate data by state, so that the system never confuses schemes from different states or provides incorrect cross-state information.

#### Acceptance Criteria

1. WHEN a user's state is identified, THE State_Shield SHALL route all queries to the state-specific Knowledge_Graph partition
2. WHEN processing a request, THE System SHALL never access or reference data from other states
3. WHEN a user moves to a different state, THE System SHALL explicitly ask for confirmation before switching state contexts
4. WHEN generating responses, THE NLU_Engine SHALL be constrained to only use information from the active state partition
5. WHEN state-specific schemes are discussed, THE System SHALL explicitly mention the state name to avoid confusion

### Requirement 8: Document Verification and OCR

**User Story:** As a citizen, I want to upload photos of my documents to verify my eligibility, so that the system can accurately assess which schemes I qualify for.

#### Acceptance Criteria

1. WHEN a user uploads a document image, THE Document_Verifier SHALL extract text using OCR
2. WHEN text is extracted, THE System SHALL identify the document type (Aadhaar, PAN, Ration Card, etc.)
3. WHEN a document is identified, THE System SHALL extract key fields (name, ID number, date of birth, address)
4. WHEN extracted data conflicts with the User_Profile, THE System SHALL ask the user to resolve the discrepancy
5. WHEN a document is verified, THE System SHALL update the User_Profile and mark the document as available for dependency checking

### Requirement 9: User Profile Management

**User Story:** As a citizen, I want the system to remember my information across sessions, so that I don't have to repeat myself every time I use the system.

#### Acceptance Criteria

1. WHEN a user first interacts with the system, THE System SHALL collect demographic information (age, gender, location, occupation, income)
2. WHEN a user provides information, THE System SHALL store it in the User_Profile with appropriate PII protection
3. WHEN a user returns to the system, THE System SHALL retrieve the User_Profile and resume from the previous context
4. WHEN a user updates their information, THE System SHALL validate the changes and update the User_Profile
5. WHEN a user requests data deletion, THE System SHALL permanently remove all PII in compliance with DPDP Act

### Requirement 10: GovCloud Mode - Serverless Cloud Deployment

**User Story:** As a government IT administrator, I want to deploy the system on AWS cloud infrastructure, so that it can scale to serve millions of citizens nationwide.

#### Acceptance Criteria

1. WHEN deploying in GovCloud_Mode, THE System SHALL use Amazon Bedrock (Claude 3.5) for the NLU_Engine
2. WHEN deploying in GovCloud_Mode, THE System SHALL use Amazon Neptune for the Knowledge_Graph
3. WHEN deploying in GovCloud_Mode, THE System SHALL use AWS Transcribe for the Voice_Interface
4. WHEN deploying in GovCloud_Mode, THE System SHALL use AWS Textract for the Document_Verifier
5. WHEN load increases, THE System SHALL automatically scale compute resources to maintain response times

### Requirement 11: Village Mode - Offline Deployment

**User Story:** As a Panchayat office administrator in a rural area with unreliable internet, I want to run the system locally, so that citizens can access services even without connectivity.

#### Acceptance Criteria

1. WHEN deploying in Village_Mode, THE System SHALL use Ollama with open-source LLMs for the NLU_Engine
2. WHEN deploying in Village_Mode, THE System SHALL use Neo4j for the Knowledge_Graph
3. WHEN deploying in Village_Mode, THE System SHALL run entirely on local hardware without requiring internet connectivity
4. WHEN internet becomes available, THE Village_Mode deployment SHALL optionally sync updated scheme data from central repository
5. WHEN running offline, THE System SHALL clearly indicate which features require connectivity (if any)

### Requirement 12: Compliance and Privacy (DPDP Act)

**User Story:** As a privacy officer, I want the system to comply with India's Digital Personal Data Protection Act, so that citizen data is protected and the system meets legal requirements.

#### Acceptance Criteria

1. WHEN collecting PII, THE System SHALL obtain explicit consent from the user
2. WHEN storing PII, THE System SHALL encrypt data at rest and in transit
3. WHEN processing requests, THE System SHALL redact PII from logs and monitoring systems
4. WHEN a user requests their data, THE System SHALL provide a complete export within the legally required timeframe
5. WHEN a user withdraws consent, THE System SHALL delete all associated PII and confirm deletion to the user

### Requirement 13: Multi-Language Support and Bhashini Integration

**User Story:** As a citizen who speaks a regional language, I want the system to understand and respond in my language, so that I can access services in the language I'm most comfortable with.

#### Acceptance Criteria

1. WHEN the system launches, THE System SHALL support Hindi, Bhojpuri, Tamil, and English at minimum
2. WHEN Bhashini API is available, THE System SHALL integrate with it for National Language Translation Mission compliance
3. WHEN a user speaks in a supported language, THE System SHALL maintain conversation context across language switches
4. WHEN translating scheme names and official terms, THE System SHALL preserve the original term and provide a translation
5. WHEN a language is not supported, THE System SHALL inform the user and offer alternatives

### Requirement 14: Progress Tracking and Status Updates

**User Story:** As a citizen in the middle of applying for a benefit, I want to track my progress and see what steps remain, so that I stay motivated and know what to do next.

#### Acceptance Criteria

1. WHEN a user completes a step in the dependency chain, THE System SHALL mark it as complete in the User_Profile
2. WHEN a user returns to the system, THE System SHALL show progress percentage and remaining steps
3. WHEN a step is completed, THE System SHALL celebrate the milestone and encourage the user to continue
4. WHEN a step fails, THE System SHALL record the failure reason and suggest corrective actions
5. WHEN all steps are complete, THE System SHALL guide the user through the final application submission

### Requirement 15: Error Handling and Graceful Degradation

**User Story:** As a system architect, I want the system to handle errors gracefully, so that temporary failures don't prevent citizens from accessing critical information.

#### Acceptance Criteria

1. WHEN the NLU_Engine is unavailable, THE System SHALL fall back to keyword-based intent matching
2. WHEN the Knowledge_Graph is unavailable, THE System SHALL serve cached scheme information with a staleness warning
3. WHEN voice transcription fails, THE System SHALL offer text input as an alternative
4. WHEN document OCR fails, THE System SHALL allow manual data entry
5. WHEN any component fails, THE System SHALL log the error, notify administrators, and provide a user-friendly error message

### Requirement 16: Analytics and Monitoring

**User Story:** As a program manager, I want to see which schemes are most requested and where citizens face obstacles, so that I can improve government services and system performance.

#### Acceptance Criteria

1. WHEN users interact with the system, THE System SHALL collect anonymized usage metrics (schemes searched, steps completed, failure points)
2. WHEN failures occur, THE System SHALL aggregate failure patterns by scheme, step, and region
3. WHEN generating reports, THE System SHALL provide dashboards showing scheme popularity, completion rates, and bottlenecks
4. WHEN PII is included in analytics, THE System SHALL anonymize or aggregate it to prevent individual identification
5. WHEN administrators request reports, THE System SHALL generate them in standard formats (CSV, PDF, JSON)

### Requirement 17: Scheme Recommendation Engine

**User Story:** As a citizen who doesn't know what benefits exist, I want the system to recommend schemes based on my situation, so that I can discover opportunities I wouldn't have found otherwise.

#### Acceptance Criteria

1. WHEN a user describes their situation in natural language, THE System SHALL extract relevant attributes (occupation, income, family size, etc.)
2. WHEN attributes are extracted, THE System SHALL query the Knowledge_Graph for matching schemes
3. WHEN multiple schemes match, THE System SHALL rank them by expected benefit value and accessibility
4. WHEN presenting recommendations, THE System SHALL explain why each scheme was recommended
5. WHEN a user rejects a recommendation, THE System SHALL learn the preference and adjust future recommendations

### Requirement 18: Integration with Government APIs

**User Story:** As a system integrator, I want to connect with existing government APIs for real-time eligibility verification, so that the system provides accurate and up-to-date information.

#### Acceptance Criteria

1. WHEN government APIs are available, THE System SHALL integrate with them for real-time document verification
2. WHEN verifying Aadhaar, THE System SHALL use UIDAI APIs with proper authentication and consent
3. WHEN checking application status, THE System SHALL query relevant department APIs and present unified status
4. WHEN APIs are unavailable, THE System SHALL fall back to Knowledge_Graph-based guidance
5. WHEN API responses conflict with Knowledge_Graph data, THE System SHALL flag the discrepancy for administrator review

### Requirement 19: Feedback and Continuous Improvement

**User Story:** As a citizen who successfully accessed a benefit, I want to provide feedback on the process, so that the system can improve for future users.

#### Acceptance Criteria

1. WHEN a user completes a benefit application, THE System SHALL request feedback on accuracy, helpfulness, and ease of use
2. WHEN feedback is provided, THE System SHALL store it with the associated scheme and dependency chain
3. WHEN negative feedback is received, THE System SHALL flag the scheme for administrator review
4. WHEN patterns emerge in feedback, THE System SHALL suggest Knowledge_Graph updates to administrators
5. WHEN a user reports incorrect information, THE System SHALL prioritize verification and correction

### Requirement 20: Security and Access Control

**User Story:** As a security administrator, I want to ensure only authorized personnel can modify scheme data, so that the system remains trustworthy and accurate.

#### Acceptance Criteria

1. WHEN accessing administrative functions, THE System SHALL require authentication and authorization
2. WHEN modifying the Knowledge_Graph, THE System SHALL log all changes with user identity and timestamp
3. WHEN suspicious activity is detected, THE System SHALL alert administrators and optionally lock the account
4. WHEN deploying in GovCloud_Mode, THE System SHALL use AWS IAM for access control
5. WHEN deploying in Village_Mode, THE System SHALL use role-based access control with local authentication

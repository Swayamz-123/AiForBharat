# Design Document: CivicBridge (Jan-Sahayak)

## Overview

CivicBridge is a voice-native civic operating system that combines Large Language Models with Knowledge Graphs to help Indian citizens navigate bureaucracy and access government benefits. The system architecture prioritizes voice interaction, offline capability, data isolation, and predictive failure prevention.

### Design Principles

1. **Voice-First**: All interactions designed for voice input/output, with text as fallback
2. **Offline-Capable**: Core functionality works without internet connectivity
3. **State Isolation**: Physical data separation prevents cross-state contamination
4. **Predictive**: Anticipate failures before they occur
5. **Accessible**: Support for multiple Indian languages and low-literacy users
6. **Compliant**: DPDP Act compliance built into architecture

### Key Innovation

The Ripple Effect Simulator predicts cascading failures in bureaucratic processes by analyzing dependency chains in the Knowledge Graph. This prevents "silent rejections" where citizens waste months on applications that were doomed to fail due to missing prerequisites.

## Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Voice Interface Layer                   │
│  (AWS Transcribe / Bhashini / Local STT-TTS)                │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                   NLU Engine (LLM Layer)                    │
│         (Amazon Bedrock Claude 3.5 / Ollama)                │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                  Application Logic Layer                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │ Jan-Kundali  │  │ Jan-Sahayak  │  │   Ripple     │       │
│  │   (Benefit   │  │ (Navigator)  │  │   Effect     │       │
│  │   Wallet)    │  │              │  │  Simulator   │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│              Knowledge Graph Layer (State Shield)           │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐         │
│  │ State 1 │  │ State 2 │  │ State 3 │  │ State N │         │
│  │  Graph  │  │  Graph  │  │  Graph  │  │  Graph  │         │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘         │
│         (Amazon Neptune / Neo4j)                            │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                    Data Storage Layer                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │ User Profile │  │  Documents   │  │   Analytics  │       │
│  │   Storage    │  │   Storage    │  │    Storage   │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
```

### Deployment Models


**GovCloud Mode (AWS Serverless)**
- NLU: Amazon Bedrock (Claude 3.5 Sonnet)
- Knowledge Graph: Amazon Neptune (Gremlin/SPARQL)
- Voice: AWS Transcribe + Polly
- OCR: AWS Textract
- Storage: S3 + DynamoDB
- Compute: Lambda functions
- Scale: National deployment, millions of users

**Village Mode (Open Source)**
- NLU: Ollama (Llama 3 or Mistral)
- Knowledge Graph: Neo4j Community Edition
- Voice: Whisper (local) + Coqui TTS
- OCR: Tesseract OCR
- Storage: SQLite + local filesystem
- Compute: Single server or edge device
- Scale: Panchayat office, hundreds of users

## Components and Interfaces

### 1. Voice Interface Component

**Purpose**: Convert speech to text and text to speech in multiple Indian languages

**Interfaces**:
```python
class VoiceInterface:
    def transcribe(audio_stream: AudioStream, language: str) -> TranscriptionResult:
        """Convert speech to text with confidence scores"""
        
    def synthesize(text: str, language: str, voice_profile: str) -> AudioStream:
        """Convert text to speech in specified language"""
        
    def detect_language(audio_stream: AudioStream) -> LanguageDetection:
        """Identify spoken language from audio"""
        
    def get_supported_languages() -> List[Language]:
        """Return list of supported languages"""
```

**Implementation Notes**:
- GovCloud: AWS Transcribe supports Hindi, Tamil, Telugu; Bhashini for others
- Village Mode: Whisper model fine-tuned on Indian languages
- Confidence threshold: 0.75 for automatic acceptance, below triggers clarification
- Audio format: 16kHz, 16-bit PCM for optimal recognition

### 2. NLU Engine Component

**Purpose**: Understand user intent, extract entities, and generate contextual responses

**Interfaces**:
```python
class NLUEngine:
    def understand(text: str, context: ConversationContext) -> Intent:
        """Extract intent and entities from user input"""
        
    def generate_response(intent: Intent, data: Dict, context: ConversationContext) -> str:
        """Generate natural language response"""
        
    def constrain_to_state(state_id: str) -> None:
        """Limit LLM knowledge to specific state data"""
        
    def validate_against_graph(response: str, graph_facts: List[Fact]) -> ValidationResult:
        """Ensure LLM response matches Knowledge Graph facts"""
```

**Implementation Notes**:
- GovCloud: Bedrock Claude 3.5 with RAG from Neptune
- Village Mode: Ollama with Llama 3 8B quantized
- Prompt engineering: System prompt enforces state boundaries
- Hallucination prevention: All factual claims verified against Knowledge Graph
- Context window: Maintain last 10 conversation turns

### 3. Jan-Kundali (Benefit Wallet) Component

**Purpose**: Proactively discover and rank government schemes user is eligible for

**Interfaces**:
```python
class JanKundali:
    def scan_benefits(user_profile: UserProfile) -> List[Benefit]:
        """Find all schemes matching user eligibility"""
        
    def rank_benefits(benefits: List[Benefit], user_profile: UserProfile) -> List[RankedBenefit]:
        """Sort by relevance, value, and accessibility"""
        
    def check_new_eligibility(user_profile: UserProfile, changes: ProfileChanges) -> List[Benefit]:
        """Identify newly accessible schemes after profile update"""
        
    def estimate_benefit_value(benefit: Benefit, user_profile: UserProfile) -> MonetaryValue:
        """Calculate expected financial benefit"""
```

**Algorithm**:

1. Query Knowledge Graph with user attributes (age, gender, location, occupation, income, caste, disability status)
2. Filter schemes by hard eligibility rules (must match ALL criteria)
3. Calculate accessibility score: (documents_possessed / documents_required) * (1 / estimated_steps)
4. Calculate benefit score: monetary_value + (time_saved * hourly_wage_estimate)
5. Rank by: urgency (deadline proximity) > benefit_score > accessibility_score
6. Return top N schemes with explanations

**Graph Query Pattern**:
```cypher
MATCH (u:User)-[:HAS_ATTRIBUTE]->(attr:Attribute)
MATCH (s:Scheme)-[:REQUIRES]->(req:Requirement)
WHERE all(r IN collect(req) WHERE exists((u)-[:SATISFIES]->(r)))
RETURN s, collect(req) as requirements
```

### 4. Jan-Sahayak (Bureaucracy Navigator) Component

**Purpose**: Map dependency chains and generate step-by-step roadmaps

**Interfaces**:
```python
class JanSahayak:
    def map_dependencies(target_benefit: Benefit, user_profile: UserProfile) -> DependencyChain:
        """Build complete prerequisite tree"""
        
    def find_shortest_path(target_document: Document, user_profile: UserProfile) -> List[Step]:
        """Find optimal path to obtain a document"""
        
    def estimate_effort(chain: DependencyChain) -> EffortEstimate:
        """Calculate time, cost, and visits required"""
        
    def mark_completed_steps(chain: DependencyChain, user_profile: UserProfile) -> DependencyChain:
        """Skip steps for documents user already has"""
```

**Algorithm**:
1. Start with target benefit node in Knowledge Graph
2. Traverse REQUIRES edges to find all prerequisite documents
3. For each prerequisite, recursively find its prerequisites (depth-first)
4. Detect cycles and break them (e.g., PAN requires Aadhaar, Aadhaar requires PAN → offer alternatives)
5. Topologically sort dependencies to create linear sequence
6. For each step, query graph for: office location, required documents, fees, processing time
7. Filter out steps for documents user already possesses
8. Return ordered list with effort estimates

**Graph Query Pattern**:
```cypher
MATCH path = (target:Benefit)-[:REQUIRES*]->(doc:Document)
WHERE NOT exists((u:User {id: $user_id})-[:POSSESSES]->(doc))
WITH nodes(path) as dependency_chain
UNWIND dependency_chain as node
MATCH (node)-[:OBTAINED_AT]->(office:Office)
MATCH (node)-[:COSTS]->(fee:Fee)
MATCH (node)-[:TAKES]->(time:ProcessingTime)
RETURN node, office, fee, time
ORDER BY length(path) DESC
```

### 5. Ripple Effect Simulator Component

**Purpose**: Predict cascading failures in application processes

**Interfaces**:
```python
class RippleEffectSimulator:
    def predict_failures(chain: DependencyChain, user_profile: UserProfile) -> List[FailurePrediction]:
        """Identify potential failure points and their ripple effects"""
        
    def calculate_ripple_distance(failure_point: Step, chain: DependencyChain) -> int:
        """Determine how many steps ahead failure will manifest"""
        
    def suggest_preventive_actions(predictions: List[FailurePrediction]) -> List[Action]:
        """Recommend steps to prevent predicted failures"""
        
    def simulate_what_if(chain: DependencyChain, hypothetical_change: Change) -> SimulationResult:
        """Test impact of obtaining a document or fixing an issue"""
```

**Algorithm**:
1. For each step in dependency chain, check user's current status
2. Identify missing documents, expired documents, mismatched information
3. For each issue, traverse forward in chain to find dependent steps
4. Calculate ripple distance: number of edges from issue to first failure
5. Classify severity: immediate (distance 0), near (1-2), far (3+)
6. Generate causal explanation: "Missing X → Step Y fails → Step Z blocked"
7. Suggest preventive actions: "Obtain X before starting Step Y"
8. Return ranked list of predictions by severity and impact

**Example**:
```
User wants: Udyog Aadhaar (MSME Registration)
Chain: Udyog Aadhaar → Bank Account → PAN Card → Aadhaar Card

Issue Detected: User's Aadhaar has old address
Ripple Analysis:
  - Step 1 (Aadhaar): Will succeed but with wrong address
  - Step 2 (PAN): Address mismatch → Rejection (ripple distance: 1)
  - Step 3 (Bank Account): Cannot proceed without PAN (ripple distance: 2)
  - Step 4 (Udyog Aadhaar): Cannot proceed without bank account (ripple distance: 3)

Prediction: "Address mismatch will cause PAN rejection in Step 2, blocking all subsequent steps"
Preventive Action: "Update Aadhaar address before applying for PAN"
```

### 6. Knowledge Graph Schema

**Node Types**:

- **Scheme**: Government benefit program (PM-KISAN, Ayushman Bharat, etc.)
- **Document**: Required document (Aadhaar, PAN, Ration Card, etc.)
- **Office**: Government office where documents/schemes are processed
- **Requirement**: Eligibility criterion (age range, income limit, caste, etc.)
- **User**: Citizen profile with attributes and possessed documents
- **State**: Indian state (for State Shield isolation)
- **Step**: Atomic action in a process (visit office, submit form, pay fee)

**Edge Types**:
- **REQUIRES**: Scheme/Document → Document (prerequisite relationship)
- **SATISFIES**: User → Requirement (eligibility match)
- **POSSESSES**: User → Document (user has this document)
- **OBTAINED_AT**: Document → Office (where to get document)
- **BELONGS_TO**: Scheme/Document → State (state-specific data)
- **COSTS**: Document/Scheme → Fee (monetary cost)
- **TAKES**: Document/Scheme → ProcessingTime (duration)
- **DEPENDS_ON**: Step → Step (sequential dependency)
- **FAILS_IF_MISSING**: Step → Document (failure condition)

**Properties**:
- Scheme: name, description, benefit_amount, deadline, category
- Document: name, validity_period, issuing_authority, format
- Requirement: attribute_name, operator (=, >, <, IN), value
- Office: name, address, phone, working_hours, district
- User: age, gender, income, occupation, caste, disability, documents[]
- Fee: amount, currency, payment_methods[]
- ProcessingTime: min_days, max_days, typical_days

**State Shield Implementation**:
- Each state has a separate graph partition (Neptune: separate graph, Neo4j: separate database)
- User's state_id determines which partition is queried
- Cross-state queries are explicitly forbidden at the query layer
- LLM prompts include: "You are assisting a citizen in [STATE]. Only reference schemes from [STATE]."

### 7. Safar Card Generator Component

**Purpose**: Create downloadable visual roadmaps for offline use

**Interfaces**:
```python
class SafarCardGenerator:
    def generate_card(chain: DependencyChain, user_profile: UserProfile) -> SafarCard:
        """Create visual roadmap from dependency chain"""
        
    def render_pdf(card: SafarCard) -> bytes:
        """Generate PDF version"""
        
    def render_image(card: SafarCard) -> bytes:
        """Generate image version (PNG/JPEG)"""
        
    def update_progress(card: SafarCard, completed_steps: List[Step]) -> SafarCard:
        """Mark steps as complete and update visual"""
```

**Visual Design**:
- Timeline layout: vertical flow from top (start) to bottom (goal)
- Color coding: Green (complete), Yellow (in progress), Red (blocked), Gray (not started)
- Icons: Document types, office buildings, checkmarks, warning symbols
- Text: Simple Hindi/local language, large fonts for low-literacy users
- QR code: Link back to system for updates (if internet available)
- Estimated completion date prominently displayed

**Content**:
1. Header: User name, target benefit, total steps, estimated time
2. Current status: Progress bar, steps completed / total steps
3. Step list: For each step:
   - Step number and name
   - Required documents (with checkboxes)
   - Office name and address
   - Estimated cost and time
   - Status indicator
4. Footer: Contact information, helpline number, QR code

### 8. Document Verifier Component

**Purpose**: Extract and verify information from document images

**Interfaces**:
```python
class DocumentVerifier:
    def extract_text(image: bytes) -> OCRResult:
        """Extract text from document image"""
        
    def identify_document_type(ocr_result: OCRResult) -> DocumentType:
        """Classify document (Aadhaar, PAN, etc.)"""
        
    def extract_fields(ocr_result: OCRResult, doc_type: DocumentType) -> Dict[str, str]:
        """Extract structured data (name, ID, DOB, etc.)"""
        
    def verify_authenticity(doc_type: DocumentType, fields: Dict) -> VerificationResult:
        """Check document validity (optional, requires API integration)"""
```

**Implementation**:
- GovCloud: AWS Textract with custom queries for Indian documents
- Village Mode: Tesseract OCR with Hindi/Tamil language packs
- Document templates: Pre-defined field locations for common documents
- Confidence thresholds: >0.9 for automatic acceptance, <0.9 requires manual review
- Privacy: OCR processing happens locally, images not stored unless user consents

**Supported Documents**:
- Aadhaar Card: Extract name, Aadhaar number, DOB, address, gender
- PAN Card: Extract name, PAN number, DOB, father's name
- Ration Card: Extract card number, family members, card type (APL/BPL)
- Bank Passbook: Extract account number, IFSC, account holder name
- Income Certificate: Extract income amount, issuing authority, validity
- Caste Certificate: Extract caste category, issuing authority, validity

### 9. User Profile Manager Component

**Purpose**: Store and manage citizen information with privacy protection

**Interfaces**:
```python
class UserProfileManager:
    def create_profile(demographic_data: Dict) -> UserProfile:
        """Initialize new user profile"""
        
    def update_profile(user_id: str, changes: Dict) -> UserProfile:
        """Update existing profile"""
        
    def add_document(user_id: str, document: Document) -> None:
        """Record that user possesses a document"""
        
    def get_profile(user_id: str) -> UserProfile:
        """Retrieve user profile"""
        
    def delete_profile(user_id: str) -> None:
        """Permanently delete user data (DPDP compliance)"""
        
    def export_data(user_id: str) -> Dict:
        """Export all user data (DPDP compliance)"""
```

**Data Model**:

```python
class UserProfile:
    user_id: str  # UUID
    state_id: str  # State for State Shield
    created_at: datetime
    last_updated: datetime
    
    # Demographics
    name: str  # Encrypted
    age: int
    gender: str
    phone: str  # Encrypted
    
    # Economic
    occupation: str
    monthly_income: int
    family_size: int
    
    # Location
    district: str
    block: str
    village: str
    pincode: str
    
    # Identity
    caste_category: str  # General/OBC/SC/ST
    disability_status: bool
    bpl_status: bool  # Below Poverty Line
    
    # Documents
    possessed_documents: List[DocumentRecord]
    
    # Progress
    active_applications: List[ApplicationProgress]
    completed_benefits: List[Benefit]
    
    # Preferences
    preferred_language: str
    consent_given: bool
    data_sharing_consent: bool
```

**Storage**:
- GovCloud: DynamoDB with encryption at rest, S3 for documents
- Village Mode: SQLite with SQLCipher encryption
- PII fields (name, phone) encrypted with AES-256
- User ID used as partition key for fast lookups
- TTL: Inactive profiles deleted after 2 years (configurable)

### 10. State Shield Implementation

**Purpose**: Prevent cross-state data contamination and hallucination

**Architecture**:
```
User Request → State Detection → Route to State Partition → Process → Response

State Detection:
1. Check user profile for state_id
2. If new user, ask: "Which state are you in?"
3. Validate state_id against allowed states
4. Set context: current_state = state_id

Routing:
- GovCloud: Neptune graph name = "schemes_{state_id}"
- Village Mode: Neo4j database = "state_{state_id}"
- LLM prompt injection: "Context: User is in {state_name}. Only reference {state_name} schemes."

Enforcement:
- All graph queries include: WHERE node.state_id = $current_state
- LLM responses validated: if mentions other state → reject and regenerate
- API layer: state_id required in all requests, validated against user profile
```

**State Switching**:
```python
def switch_state(user_id: str, new_state_id: str) -> bool:
    """Allow user to change state (e.g., after migration)"""
    # Require explicit confirmation
    confirm = ask_user(f"Are you sure you want to switch from {old_state} to {new_state}?")
    if confirm:
        user_profile.state_id = new_state_id
        clear_cached_recommendations(user_id)
        return True
    return False
```

## Data Models

### Benefit (Scheme)
```python
class Benefit:
    scheme_id: str
    state_id: str
    name: str
    name_local: str  # In state's primary language
    description: str
    category: str  # Agriculture, Health, Education, etc.
    benefit_type: str  # Cash, Subsidy, Service
    benefit_amount: Optional[int]  # In INR, if applicable
    eligibility_requirements: List[Requirement]
    required_documents: List[str]  # Document IDs
    application_process: List[Step]
    deadline: Optional[datetime]
    department: str
    helpline: str
    website: str
```

### DependencyChain
```python
class DependencyChain:
    target_benefit: Benefit
    steps: List[Step]
    total_estimated_days: int
    total_estimated_cost: int
    total_office_visits: int
    failure_predictions: List[FailurePrediction]
    
class Step:
    step_number: int
    action: str  # "Obtain Aadhaar Card"
    required_documents: List[str]
    office: Office
    estimated_days: int
    estimated_cost: int
    status: str  # not_started, in_progress, completed, failed
    dependencies: List[int]  # Step numbers that must complete first
```

### FailurePrediction
```python
class FailurePrediction:
    issue: str  # "Missing PAN Card"
    affected_step: int  # Step number where failure occurs
    ripple_distance: int  # Steps from current position to failure
    severity: str  # immediate, near, far
    causal_chain: List[str]  # ["Missing PAN", "Bank account rejected", "Udyog Aadhaar blocked"]
    preventive_actions: List[str]  # ["Obtain PAN before applying for bank account"]
    estimated_delay: int  # Days lost if not prevented
```

### SafarCard
```python
class SafarCard:
    card_id: str
    user_id: str
    target_benefit: Benefit
    dependency_chain: DependencyChain
    generated_at: datetime
    progress_percentage: float
    qr_code: str  # URL to system
    visual_layout: CardLayout
    
class CardLayout:
    header: HeaderSection
    progress_bar: ProgressBar
    steps: List[StepVisual]
    footer: FooterSection
```

### ConversationContext
```python
class ConversationContext:
    user_id: str
    state_id: str
    language: str
    conversation_history: List[Turn]
    current_intent: Optional[Intent]
    active_benefit: Optional[Benefit]
    active_chain: Optional[DependencyChain]
    
class Turn:
    timestamp: datetime
    user_input: str
    system_response: str
    intent: Intent
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Voice Interface Properties

**Property 1: Multi-language transcription accuracy**
*For any* audio input in a supported language (Hindi, Bhojpuri, Tamil, English), the Voice_Interface should transcribe it with sufficient accuracy for intent recognition, or request clarification if confidence is below threshold.
**Validates: Requirements 1.1, 1.5**

**Property 2: Language switching continuity**
*For any* conversation where the user switches languages, the system should detect the change and continue the conversation in the new language while preserving context.
**Validates: Requirements 1.4**

**Property 3: Text-to-speech generation**
*For any* text and supported language pair, the Voice_Interface should generate audio output in the specified language.
**Validates: Requirements 1.3**

### NLU and Entity Extraction Properties

**Property 4: Intent and entity extraction**
*For any* user input describing their situation or request, the NLU_Engine should correctly identify the intent and extract relevant entities (name, location, occupation, income, etc.).
**Validates: Requirements 1.2, 17.1**

### Jan-Kundali (Benefit Discovery) Properties

**Property 5: Complete benefit discovery**
*For any* user profile, Jan-Kundali should return all schemes from the Knowledge_Graph where the user satisfies all eligibility requirements.
**Validates: Requirements 2.1**

**Property 6: Benefit ranking correctness**
*For any* set of eligible schemes, Jan-Kundali should rank them by relevance, benefit amount, and ease of access, with deadline-approaching schemes prioritized higher.
**Validates: Requirements 2.2, 2.5, 17.3**

**Property 7: Benefit presentation completeness**
*For any* benefit presented to the user, the output should contain the benefit name, description, estimated value, and application complexity.
**Validates: Requirements 2.3**

**Property 8: Profile change triggers rescan**
*For any* user profile update (new document, age milestone, income change), Jan-Kundali should automatically rescan and identify newly accessible benefits.
**Validates: Requirements 2.4**

### Jan-Sahayak (Dependency Navigation) Properties

**Property 9: Complete dependency discovery**
*For any* target benefit, Jan-Sahayak should traverse the Knowledge_Graph and identify all prerequisite documents and dependencies.
**Validates: Requirements 3.1**

**Property 10: Topological ordering of dependencies**
*For any* dependency chain, Jan-Sahayak should order the steps topologically such that all prerequisites of a step appear before that step in the sequence.
**Validates: Requirements 3.2**

**Property 11: Possessed documents are filtered**
*For any* dependency chain and user profile, steps for documents the user already possesses should be marked as complete and skipped in the roadmap.
**Validates: Requirements 3.3**

**Property 12: Optimal path selection**
*For any* prerequisite with multiple acquisition paths, Jan-Sahayak should select the shortest or easiest path based on the user's profile.
**Validates: Requirements 3.4**

**Property 13: Dependency chain completeness**
*For any* dependency chain displayed to the user, each step should include estimated time, cost, and required office visits.
**Validates: Requirements 3.5**

### Ripple Effect Simulator Properties

**Property 14: Failure point detection**
*For any* dependency chain with missing or invalid documents, the Ripple_Effect_Simulator should identify all potential failure points.
**Validates: Requirements 4.1**

**Property 15: Cascading failure prediction**
*For any* detected issue (missing/invalid document), the Ripple_Effect_Simulator should predict which downstream steps will fail as a result.
**Validates: Requirements 4.2**

**Property 16: Ripple distance calculation**
*For any* predicted failure, the system should correctly calculate the ripple distance (number of steps from current position to failure manifestation).
**Validates: Requirements 4.3**

**Property 17: Causal chain explanation**
*For any* failure prediction, the system should generate a causal chain explaining how the issue leads to downstream failures.
**Validates: Requirements 4.4**

**Property 18: Preventive action recommendation**
*For any* high-risk failure prediction, the system should recommend specific preventive actions before the user begins the process.
**Validates: Requirements 4.5**

### Safar Card Properties

**Property 19: Safar Card completeness**
*For any* confirmed benefit application plan, the generated Safar_Card should contain all steps, required documents, office locations, and effort estimates.
**Validates: Requirements 5.1**

**Property 20: Safar Card visual elements**
*For any* generated Safar_Card, it should include visual icons, simple language, and color-coded status indicators.
**Validates: Requirements 5.2**

**Property 21: Safar Card format availability**
*For any* Safar_Card generation request, the system should provide both PDF and image format outputs.
**Validates: Requirements 5.3**

**Property 22: Safar Card progress updates**
*For any* user progress change, updating the Safar_Card should reflect the completed steps with updated status indicators.
**Validates: Requirements 5.4**

### Knowledge Graph Properties

**Property 23: Scheme addition and queryability**
*For any* new scheme added to the Knowledge_Graph by an administrator, it should be immediately queryable and appear in eligibility searches.
**Validates: Requirements 6.1**

**Property 24: Cache invalidation on updates**
*For any* scheme rule change in the Knowledge_Graph, all cached recommendations referencing that scheme should be invalidated.
**Validates: Requirements 6.2**

**Property 25: Strict eligibility matching**
*For any* eligibility query, the Knowledge_Graph should return only schemes where the user satisfies all requirements, without hallucinating additional schemes.
**Validates: Requirements 6.3**

**Property 26: Overlapping scheme detection**
*For any* pair of schemes with overlapping eligibility criteria, the Knowledge_Graph should identify and flag the potential conflict.
**Validates: Requirements 6.4**

**Property 27: Inactive scheme exclusion**
*For any* scheme marked as discontinued/inactive, it should not appear in benefit recommendations or searches.
**Validates: Requirements 6.5**

### State Shield Properties

**Property 28: State isolation enforcement**
*For any* user request, the system should only access and reference data from the user's active state partition, never from other states.
**Validates: Requirements 7.1, 7.2, 7.4**

**Property 29: State switching confirmation**
*For any* attempt to change the user's state, the system should require explicit confirmation before switching state contexts.
**Validates: Requirements 7.3**

**Property 30: Explicit state naming**
*For any* response discussing state-specific schemes, the system should explicitly mention the state name to avoid confusion.
**Validates: Requirements 7.5**

### Document Verification Properties

**Property 31: OCR text extraction**
*For any* document image upload, the Document_Verifier should extract text using OCR and return the extracted content.
**Validates: Requirements 8.1**

**Property 32: Document type identification**
*For any* OCR result, the system should correctly identify the document type (Aadhaar, PAN, Ration Card, etc.).
**Validates: Requirements 8.2**

**Property 33: Field extraction completeness**
*For any* identified document, the system should extract all key fields relevant to that document type (name, ID number, DOB, address, etc.).
**Validates: Requirements 8.3**

**Property 34: Data conflict resolution**
*For any* extracted data that conflicts with existing User_Profile data, the system should prompt the user to resolve the discrepancy.
**Validates: Requirements 8.4**

**Property 35: Profile update after verification**
*For any* successfully verified document, the system should update the User_Profile and mark the document as possessed.
**Validates: Requirements 8.5**

### User Profile Properties

**Property 36: PII encryption**
*For any* PII stored in the User_Profile (name, phone, etc.), it should be encrypted at rest and in transit.
**Validates: Requirements 9.2, 12.2**

**Property 37: Profile retrieval and context restoration**
*For any* returning user, the system should retrieve their User_Profile and resume from the previous conversation context.
**Validates: Requirements 9.3**

**Property 38: Profile update validation**
*For any* user-initiated profile update, the system should validate the changes before storing them in the User_Profile.
**Validates: Requirements 9.4**

**Property 39: Complete data deletion**
*For any* user data deletion request, the system should permanently remove all PII such that no PII remains in any storage or logs.
**Validates: Requirements 9.5, 12.5**

### Offline and Deployment Properties

**Property 40: Village Mode offline functionality**
*For any* Village_Mode deployment, the system should function entirely without internet connectivity for core features.
**Validates: Requirements 11.3**

**Property 41: Data synchronization on connectivity**
*For any* Village_Mode deployment, when internet becomes available, the system should optionally sync updated scheme data from the central repository.
**Validates: Requirements 11.4**

**Property 42: Offline feature indication**
*For any* offline operation, the system should clearly indicate which features require connectivity (if any).
**Validates: Requirements 11.5**

### Privacy and Compliance Properties

**Property 43: Consent collection before PII**
*For any* PII collection, the system should obtain explicit consent from the user before storing the data.
**Validates: Requirements 12.1**

**Property 44: PII redaction in logs**
*For any* log entry or monitoring data, PII should be redacted to prevent exposure in operational systems.
**Validates: Requirements 12.3**

**Property 45: Data export completeness**
*For any* user data export request, the system should provide a complete export of all user data within the legally required timeframe.
**Validates: Requirements 12.4**

### Language Support Properties

**Property 46: Context preservation across language switches**
*For any* conversation where the user switches languages, the system should maintain conversation context and continue seamlessly.
**Validates: Requirements 13.3**

**Property 47: Bilingual term presentation**
*For any* scheme name or official term translation, the system should preserve the original term and provide the translation alongside it.
**Validates: Requirements 13.4**

**Property 48: Unsupported language handling**
*For any* unsupported language input, the system should inform the user and offer supported language alternatives.
**Validates: Requirements 13.5**

**Property 49: Bhashini integration**
*For any* translation request when Bhashini API is available, the system should use it for National Language Translation Mission compliance.
**Validates: Requirements 13.2**

### Progress Tracking Properties

**Property 50: Step completion recording**
*For any* completed step in a dependency chain, the system should mark it as complete in the User_Profile.
**Validates: Requirements 14.1**

**Property 51: Progress display**
*For any* returning user with active applications, the system should display progress percentage and remaining steps.
**Validates: Requirements 14.2**

**Property 52: Completion celebration**
*For any* completed step, the system should generate a celebratory message encouraging the user to continue.
**Validates: Requirements 14.3**

**Property 53: Failure recording with reasons**
*For any* failed step, the system should record the failure reason and suggest corrective actions.
**Validates: Requirements 14.4**

### Error Handling and Graceful Degradation Properties

**Property 54: NLU fallback to keyword matching**
*For any* request when the NLU_Engine is unavailable, the system should fall back to keyword-based intent matching.
**Validates: Requirements 15.1**

**Property 55: Knowledge Graph cache fallback**
*For any* request when the Knowledge_Graph is unavailable, the system should serve cached scheme information with a staleness warning.
**Validates: Requirements 15.2**

**Property 56: Voice input fallback**
*For any* failed voice transcription, the system should offer text input as an alternative.
**Validates: Requirements 15.3**

**Property 57: OCR fallback to manual entry**
*For any* failed document OCR, the system should allow manual data entry.
**Validates: Requirements 15.4**

**Property 58: Comprehensive error handling**
*For any* component failure, the system should log the error, notify administrators, and provide a user-friendly error message.
**Validates: Requirements 15.5**

### Analytics and Monitoring Properties

**Property 59: Anonymized metrics collection**
*For any* user interaction, the system should collect usage metrics (schemes searched, steps completed, failure points) in anonymized form.
**Validates: Requirements 16.1**

**Property 60: Failure pattern aggregation**
*For any* failure occurrence, the system should aggregate failure patterns by scheme, step, and region.
**Validates: Requirements 16.2**

**Property 61: Dashboard report generation**
*For any* report generation request, the system should provide dashboards showing scheme popularity, completion rates, and bottlenecks.
**Validates: Requirements 16.3**

**Property 62: Analytics PII anonymization**
*For any* analytics data containing PII, the system should anonymize or aggregate it to prevent individual identification.
**Validates: Requirements 16.4**

**Property 63: Standard format report generation**
*For any* administrator report request, the system should generate reports in standard formats (CSV, PDF, JSON).
**Validates: Requirements 16.5**

### Recommendation Engine Properties

**Property 64: Scheme matching from attributes**
*For any* extracted user attributes, the system should query the Knowledge_Graph and return all matching schemes.
**Validates: Requirements 17.2**

**Property 65: Recommendation explanations**
*For any* scheme recommendation, the system should explain why the scheme was recommended based on the user's profile.
**Validates: Requirements 17.4**

**Property 66: Learning from rejections**
*For any* user rejection of a recommendation, the system should adjust future recommendations to reflect the learned preference.
**Validates: Requirements 17.5**

### Government API Integration Properties

**Property 67: Real-time API verification**
*For any* document verification request when government APIs are available, the system should integrate with them for real-time verification.
**Validates: Requirements 18.1**

**Property 68: UIDAI API usage**
*For any* Aadhaar verification, the system should use UIDAI APIs with proper authentication and user consent.
**Validates: Requirements 18.2**

**Property 69: Unified status presentation**
*For any* application status check, the system should query relevant department APIs and present a unified status to the user.
**Validates: Requirements 18.3**

**Property 70: API fallback to Knowledge Graph**
*For any* request when government APIs are unavailable, the system should fall back to Knowledge_Graph-based guidance.
**Validates: Requirements 18.4**

**Property 71: API-Graph conflict detection**
*For any* API response that conflicts with Knowledge_Graph data, the system should flag the discrepancy for administrator review.
**Validates: Requirements 18.5**

### Feedback and Improvement Properties

**Property 72: Feedback collection on completion**
*For any* completed benefit application, the system should request feedback on accuracy, helpfulness, and ease of use.
**Validates: Requirements 19.1**

**Property 73: Feedback storage with context**
*For any* provided feedback, the system should store it with the associated scheme and dependency chain for future analysis.
**Validates: Requirements 19.2**

**Property 74: Negative feedback flagging**
*For any* negative feedback received, the system should flag the associated scheme for administrator review.
**Validates: Requirements 19.3**

**Property 75: Pattern-based update suggestions**
*For any* emerging pattern in feedback, the system should suggest Knowledge_Graph updates to administrators.
**Validates: Requirements 19.4**

**Property 76: Error report prioritization**
*For any* user report of incorrect information, the system should prioritize verification and correction.
**Validates: Requirements 19.5**

### Security and Access Control Properties

**Property 77: Authentication for admin functions**
*For any* administrative function access attempt, the system should require authentication and authorization.
**Validates: Requirements 20.1**

**Property 78: Audit logging of graph changes**
*For any* Knowledge_Graph modification, the system should log the change with user identity and timestamp.
**Validates: Requirements 20.2**

**Property 79: Suspicious activity alerting**
*For any* detected suspicious activity, the system should alert administrators and optionally lock the account.
**Validates: Requirements 20.3**


## Error Handling

### Error Categories

**1. User Input Errors**
- Invalid voice input (too noisy, unclear)
- Unsupported language
- Incomplete information
- Contradictory data

**Handling Strategy**:
- Request clarification with specific questions
- Offer alternatives (text input if voice fails)
- Guide user to provide missing information
- Never fail silently - always explain what's needed

**2. System Component Failures**
- NLU Engine unavailable
- Knowledge Graph unreachable
- Voice services down
- OCR processing failure

**Handling Strategy**:
- Graceful degradation with fallbacks (keyword matching, cached data, manual entry)
- Clear user notification of degraded functionality
- Automatic retry with exponential backoff
- Administrator alerting for persistent failures

**3. Data Inconsistencies**
- Document data conflicts with profile
- API response conflicts with Knowledge Graph
- Scheme eligibility ambiguity
- Missing dependency information

**Handling Strategy**:
- Present conflict to user for resolution
- Flag for administrator review
- Use most recent/authoritative source
- Log discrepancy for analysis

**4. External Service Failures**
- Government API timeout
- Bhashini API unavailable
- Network connectivity loss
- Third-party service errors

**Handling Strategy**:
- Timeout after reasonable wait (5-10 seconds)
- Fall back to offline/cached data
- Queue requests for retry when service recovers
- Inform user of degraded functionality

### Error Response Format

All errors should follow a consistent structure:

```python
class ErrorResponse:
    error_code: str  # Machine-readable code
    user_message: str  # Friendly explanation in user's language
    suggested_action: str  # What user can do
    technical_details: Optional[str]  # For logging/debugging
    retry_possible: bool
    fallback_available: bool
```

### Logging and Monitoring

- All errors logged with context (user_id redacted, state, component, timestamp)
- Critical errors trigger immediate administrator alerts
- Error rates monitored per component
- Anomaly detection for unusual error patterns
- Weekly error reports for continuous improvement

## Testing Strategy

### Dual Testing Approach

CivicBridge requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Verify specific examples, edge cases, and error conditions
- Specific user scenarios (e.g., farmer in Punjab applying for PM-KISAN)
- Edge cases (expired documents, boundary ages, income thresholds)
- Integration points between components
- Error handling paths

**Property Tests**: Verify universal properties across all inputs
- Universal correctness properties (all 79 properties defined above)
- Randomized input generation for comprehensive coverage
- Minimum 100 iterations per property test
- Each test tagged with feature and property number

### Property-Based Testing Configuration

**Library Selection**:
- Python: Hypothesis
- TypeScript/JavaScript: fast-check
- Java: jqwik
- Go: gopter

**Test Configuration**:
```python
# Example using Hypothesis
@given(user_profile=user_profiles(), target_benefit=benefits())
@settings(max_examples=100)
def test_property_9_complete_dependency_discovery(user_profile, target_benefit):
    """
    Feature: civic-bridge, Property 9: Complete dependency discovery
    For any target benefit, Jan-Sahayak should identify all prerequisites
    """
    chain = jan_sahayak.map_dependencies(target_benefit, user_profile)
    all_prerequisites = knowledge_graph.get_all_prerequisites(target_benefit)
    
    # Verify all prerequisites are in the chain
    chain_documents = {step.document_id for step in chain.steps}
    assert all_prerequisites.issubset(chain_documents)
```

**Test Tagging Format**:
```
Feature: civic-bridge, Property {N}: {Property Title}
```

### Test Data Generation

**Generators Needed**:
- User profiles with varied demographics (age, income, location, caste, disability)
- Government schemes with different eligibility rules
- Document sets (complete, partial, expired, invalid)
- Dependency chains (simple, complex, cyclic)
- Audio samples in multiple languages
- Document images (clear, blurry, partial)

**State-Specific Testing**:
- Each state partition tested independently
- Cross-state contamination tests (should fail)
- State switching scenarios

### Integration Testing

**End-to-End Scenarios**:
1. New user onboarding → benefit discovery → roadmap generation → progress tracking
2. Document upload → OCR → profile update → new benefits unlocked
3. Ripple effect detection → preventive action → successful application
4. Language switching → context preservation → completion
5. Offline mode → sync on reconnect → data consistency

**Component Integration**:
- Voice Interface ↔ NLU Engine
- NLU Engine ↔ Knowledge Graph
- Jan-Kundali ↔ Jan-Sahayak ↔ Ripple Effect Simulator
- Document Verifier ↔ User Profile Manager
- All components ↔ State Shield

### Performance Testing

**Load Testing**:
- GovCloud Mode: 10,000 concurrent users
- Village Mode: 100 concurrent users
- Response time targets: <2s for queries, <5s for complex dependency chains

**Stress Testing**:
- Knowledge Graph with 10,000+ schemes
- User profiles with 50+ documents
- Dependency chains with 20+ steps
- Sustained load over 24 hours

### Security Testing

**Penetration Testing**:
- Attempt cross-state data access
- SQL/Cypher injection in graph queries
- PII extraction from logs
- Unauthorized admin function access

**Privacy Testing**:
- Verify PII encryption at rest
- Verify PII encryption in transit
- Verify PII redaction in logs
- Verify complete data deletion

### Compliance Testing

**DPDP Act Compliance**:
- Consent collection before PII storage
- Data export within required timeframe
- Complete deletion on request
- PII anonymization in analytics

**Bhashini Integration**:
- API integration functional
- Fallback when unavailable
- Language coverage meets requirements

### Deployment Testing

**GovCloud Mode**:
- AWS service integration (Bedrock, Neptune, Transcribe, Textract)
- Auto-scaling under load
- Multi-region deployment
- Disaster recovery

**Village Mode**:
- Offline functionality complete
- Sync on reconnect
- Resource constraints (limited CPU/memory)
- Local authentication

### Continuous Testing

**Automated Test Suite**:
- Run on every commit
- Property tests: 100 iterations minimum
- Unit tests: all edge cases
- Integration tests: critical paths
- Performance regression tests

**Test Coverage Targets**:
- Code coverage: >80%
- Property coverage: 100% (all 79 properties)
- Requirement coverage: 100% (all 20 requirements)
- Edge case coverage: documented and tested

### Test Prioritization

**Critical Path Tests** (must pass):
1. State Shield isolation (Properties 28-30)
2. Benefit discovery completeness (Property 5)
3. Dependency chain correctness (Properties 9-13)
4. Ripple effect prediction (Properties 14-18)
5. PII protection (Properties 36, 39, 43-45)

**High Priority Tests**:
- Voice interface functionality
- Document verification
- Error handling and fallbacks
- Progress tracking

**Medium Priority Tests**:
- Analytics and reporting
- Feedback collection
- API integrations
- Performance optimization

### Testing in Production

**Canary Deployments**:
- Deploy to 1% of users first
- Monitor error rates and user feedback
- Gradual rollout to 10%, 50%, 100%

**A/B Testing**:
- Ranking algorithms (benefit prioritization)
- Recommendation explanations
- UI/UX variations (Safar Card layouts)

**Monitoring and Alerting**:
- Real-time error rate monitoring
- Property violation detection
- Performance degradation alerts
- User feedback sentiment analysis


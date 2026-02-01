# Design Document: Secure Learning Browser with AI Learning Mode Switcher

## Overview

The Secure Learning Browser with AI Learning Mode Switcher is a desktop application that combines browser security restrictions with intelligent, context-aware AI learning assistance. The system consists of three primary layers:

1. **Frontend Layer**: An Electron-based secure browser with embedded AI assistant panel
2. **Security Layer**: Browser restriction enforcement (tab control, clipboard blocking, URL whitelisting)
3. **Backend Layer**: Mode-aware prompt engineering and AI service integration

The architecture follows a client-server model where the Electron frontend communicates with a backend API service that orchestrates AI requests. The backend applies mode-specific prompt engineering rules before forwarding requests to AWS AI Services (LLM APIs).

### Key Design Decisions

- **Electron Framework**: Chosen for cross-platform desktop support and fine-grained control over browser behavior
- **Embedded AI Panel**: Integrated within the browser rather than external to maintain the secure environment
- **Prompt Engineering Approach**: Mode-specific rules applied at the backend rather than client-side to prevent tampering
- **Stateless Backend**: Each AI request is independent, simplifying scaling and reducing complexity
- **Whitelist-Based Security**: Positive security model (allow known-good) rather than blacklist (block known-bad)

## Architecture

### System Components

```mermaid
graph TB
    subgraph "Frontend Layer (Electron)"
        UI[User Interface]
        Browser[Secure Browser Core]
        AIPanel[AI Assistant Panel]
        Security[Security Controller]
    end
    
    subgraph "Backend Layer (Node.js/Python)"
        API[REST API Gateway]
        ModeEngine[Mode-Aware Prompt Engine]
        Validator[Response Validator]
    end
    
    subgraph "AI Layer (AWS)"
        Lambda[AWS Lambda]
        LLM[AWS AI Services - LLM]
    end
    
    subgraph "Storage"
        Config[Whitelist Config]
        Logs[Request Logs]
    end
    
    UI --> Browser
    UI --> AIPanel
    Browser --> Security
    AIPanel --> API
    API --> ModeEngine
    ModeEngine --> Lambda
    Lambda --> LLM
    LLM --> Lambda
    Lambda --> ModeEngine
    ModeEngine --> Validator
    Validator --> API
    API --> AIPanel
    Security --> Config
    ModeEngine --> Logs
```

### Component Interactions

1. **Learner Interaction Flow**:
   - Learner enters topic and selects learning mode in AI Assistant Panel
   - Frontend sends request to Backend API with topic and mode
   - Backend applies mode-specific prompt rules
   - Backend forwards engineered prompt to AWS AI Services
   - AI service generates explanation
   - Backend validates response for ethical compliance
   - Frontend displays explanation in AI Assistant Panel

2. **Security Enforcement Flow**:
   - Learner attempts navigation or action
   - Security Controller intercepts the action
   - Controller checks against whitelist/restriction rules
   - Action is allowed or blocked based on rules
   - No feedback provided for blocked actions to maintain flow

3. **Configuration Flow**:
   - Application launches
   - Security Controller loads whitelist from local storage
   - Default whitelist applied if none exists
   - Whitelist changes persisted immediately to storage

## Components and Interfaces

### Frontend Components

#### 1. Secure Browser Core (Electron BrowserWindow)

**Responsibilities**:
- Render web content in a controlled environment
- Enforce single-tab restriction
- Manage navigation and URL validation

**Key Methods**:
```typescript
interface SecureBrowserCore {
  // Initialize browser with security settings
  initialize(config: BrowserConfig): void
  
  // Navigate to URL after whitelist validation
  navigateTo(url: string): Promise<NavigationResult>
  
  // Get current page URL
  getCurrentUrl(): string
  
  // Block new tab creation
  preventNewTab(): void
}
```

**Configuration**:
```typescript
interface BrowserConfig {
  whitelistedDomains: string[]
  enableDevTools: boolean  // Always false in production
  enableContextMenu: boolean  // Always false
}
```

#### 2. Security Controller

**Responsibilities**:
- Intercept keyboard shortcuts and browser events
- Validate URLs against whitelist
- Block copy-paste operations
- Prevent developer tools access

**Key Methods**:
```typescript
interface SecurityController {
  // Initialize security restrictions
  initializeRestrictions(): void
  
  // Validate URL against whitelist
  isUrlAllowed(url: string): boolean
  
  // Block keyboard shortcut
  blockShortcut(shortcut: string): void
  
  // Disable clipboard operations
  disableClipboard(): void
  
  // Load whitelist from storage
  loadWhitelist(): Promise<string[]>
  
  // Save whitelist to storage
  saveWhitelist(domains: string[]): Promise<void>
}
```

#### 3. AI Assistant Panel (React Component)

**Responsibilities**:
- Display topic input field
- Render learning mode selector
- Show AI-generated explanations
- Communicate with backend API

**Component Structure**:
```typescript
interface AIAssistantPanel {
  // Component state
  state: {
    topic: string
    selectedMode: LearningMode | null
    explanation: string
    isLoading: boolean
    error: string | null
  }
  
  // Handle topic input change
  onTopicChange(topic: string): void
  
  // Handle mode selection
  onModeSelect(mode: LearningMode): void
  
  // Submit request to backend
  submitRequest(): Promise<void>
  
  // Display explanation
  renderExplanation(explanation: string): JSX.Element
}
```

#### 4. Learning Mode Switcher (React Component)

**Responsibilities**:
- Display four learning mode options
- Handle mode selection
- Provide visual feedback for selected mode

**Component Structure**:
```typescript
interface LearningModeSwitcher {
  // Available modes
  modes: LearningMode[]
  
  // Currently selected mode
  selectedMode: LearningMode | null
  
  // Selection handler
  onModeSelect: (mode: LearningMode) => void
  
  // Render mode option
  renderModeOption(mode: LearningMode): JSX.Element
}
```

### Backend Components

#### 1. REST API Gateway

**Responsibilities**:
- Receive explanation requests from frontend
- Route requests to Mode-Aware Prompt Engine
- Return responses to frontend
- Handle errors and timeouts

**API Endpoints**:
```typescript
interface APIEndpoints {
  // Generate explanation
  POST /api/explain
  Request: {
    topic: string
    mode: LearningMode
  }
  Response: {
    explanation: string
    mode: LearningMode
    timestamp: string
  }
  
  // Health check
  GET /api/health
  Response: {
    status: "healthy" | "degraded"
    aiServiceAvailable: boolean
  }
}
```

#### 2. Mode-Aware Prompt Engine

**Responsibilities**:
- Apply mode-specific prompt engineering rules
- Construct prompts for AI service
- Ensure ethical constraints are embedded in prompts

**Key Methods**:
```typescript
interface ModeAwarePromptEngine {
  // Generate mode-specific prompt
  generatePrompt(topic: string, mode: LearningMode): string
  
  // Get prompt template for mode
  getPromptTemplate(mode: LearningMode): PromptTemplate
  
  // Apply ethical constraints
  applyEthicalConstraints(prompt: string): string
}
```

**Prompt Templates**:
```typescript
interface PromptTemplate {
  mode: LearningMode
  systemPrompt: string
  userPromptFormat: string
  constraints: string[]
}

// Example templates
const EXAM_MODE_TEMPLATE: PromptTemplate = {
  mode: "Exam",
  systemPrompt: "You are a tutor helping a student prepare for an exam. Provide structured, definition-focused explanations.",
  userPromptFormat: "Explain {topic} in a way that helps with exam preparation. Include: 1) Clear definition, 2) Key points to remember, 3) How it might appear in exam questions.",
  constraints: [
    "Do not provide direct exam answers",
    "Focus on conceptual understanding",
    "Use structured format"
  ]
}

const INTERVIEW_MODE_TEMPLATE: PromptTemplate = {
  mode: "Interview",
  systemPrompt: "You are a mentor helping someone prepare for technical interviews. Provide simple explanations with 'why' questions.",
  userPromptFormat: "Explain {topic} as if preparing for an interview. Include: 1) Simple explanation, 2) Why it matters, 3) Common interview questions about it.",
  constraints: [
    "Do not provide memorized answers",
    "Encourage understanding of 'why'",
    "Include practical examples"
  ]
}

const PRACTICAL_MODE_TEMPLATE: PromptTemplate = {
  mode: "Practical",
  systemPrompt: "You are a senior developer teaching practical application. Provide real-world use cases and code examples.",
  userPromptFormat: "Explain {topic} with practical focus. Include: 1) Real-world use cases, 2) Code examples that illustrate the concept, 3) Common mistakes to avoid.",
  constraints: [
    "Do not solve specific homework problems",
    "Provide educational code examples only",
    "Focus on practical understanding"
  ]
}

const TEACHING_MODE_TEMPLATE: PromptTemplate = {
  mode: "Teaching",
  systemPrompt: "You are helping someone learn a concept so they can teach it to others. Use analogies and simple language.",
  userPromptFormat: "Explain {topic} in a way that helps someone teach it to others. Include: 1) Simple analogy, 2) Step-by-step logic, 3) How to explain it to a beginner.",
  constraints: [
    "Use simple, accessible language",
    "Provide clear analogies",
    "Focus on teaching methodology"
  ]
}
```

#### 3. Response Validator

**Responsibilities**:
- Validate AI responses for ethical compliance
- Detect direct answer patterns
- Trigger regeneration if needed

**Key Methods**:
```typescript
interface ResponseValidator {
  // Validate response meets ethical standards
  validateResponse(response: string, mode: LearningMode): ValidationResult
  
  // Check for direct answer patterns
  containsDirectAnswers(response: string): boolean
  
  // Check for solution code patterns
  containsSolutionCode(response: string): boolean
}

interface ValidationResult {
  isValid: boolean
  reason?: string
  shouldRegenerate: boolean
}
```

#### 4. AI Service Client

**Responsibilities**:
- Communicate with AWS AI Services via AWS Lambda
- Handle API authentication
- Manage timeouts and retries

**Key Methods**:
```typescript
interface AIServiceClient {
  // Send prompt to AI service
  generateExplanation(prompt: string): Promise<string>
  
  // Handle timeout
  withTimeout(promise: Promise<string>, timeoutMs: number): Promise<string>
  
  // Retry on failure
  retryOnFailure(fn: () => Promise<string>, maxRetries: number): Promise<string>
}
```

## Data Models

### Frontend Data Models

#### LearningMode
```typescript
type LearningMode = "Exam" | "Interview" | "Practical" | "Teaching"
```

#### ExplanationRequest
```typescript
interface ExplanationRequest {
  topic: string
  mode: LearningMode
  timestamp: number
}
```

#### ExplanationResponse
```typescript
interface ExplanationResponse {
  explanation: string
  mode: LearningMode
  timestamp: string
  requestId: string
}
```

#### WhitelistConfig
```typescript
interface WhitelistConfig {
  version: string
  domains: WhitelistDomain[]
  lastModified: string
}

interface WhitelistDomain {
  domain: string
  category: "LMS" | "Documentation" | "IDE" | "Other"
  enabled: boolean
}
```

#### NavigationResult
```typescript
interface NavigationResult {
  success: boolean
  url: string
  blocked: boolean
  reason?: string
}
```

### Backend Data Models

#### PromptRequest
```typescript
interface PromptRequest {
  topic: string
  mode: LearningMode
  userId?: string  // Optional for logging
}
```

#### PromptResponse
```typescript
interface PromptResponse {
  explanation: string
  mode: LearningMode
  promptUsed: string  // For debugging
  validationPassed: boolean
  generationTime: number
}
```

#### LogEntry
```typescript
interface LogEntry {
  requestId: string
  timestamp: string
  topic: string
  mode: LearningMode
  promptUsed: string
  responseGenerated: string
  validationResult: ValidationResult
  userId?: string
}
```

### Storage Models

#### Whitelist Storage (JSON)
```json
{
  "version": "1.0",
  "lastModified": "2024-01-15T10:30:00Z",
  "domains": [
    {
      "domain": "*.coursera.org",
      "category": "LMS",
      "enabled": true
    },
    {
      "domain": "developer.mozilla.org",
      "category": "Documentation",
      "enabled": true
    },
    {
      "domain": "replit.com",
      "category": "IDE",
      "enabled": true
    }
  ]
}
```

#### User Preferences (JSON)
```json
{
  "lastSelectedMode": "Exam",
  "theme": "light",
  "panelPosition": "right"
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, I identified the following redundancies and consolidations:

- **Tab Restriction Properties (1.1, 1.2)**: These both test single-tab enforcement. Combined into one comprehensive property.
- **URL Validation Properties (1.5, 2.4)**: Both test whitelist validation during navigation. Combined into one property.
- **Mode-Specific Content Properties (5.1-5.4)**: Each tests that a mode produces specific content patterns. These are distinct and cannot be combined as each mode has unique requirements.
- **Keyboard Shortcut Blocking (7.1-7.4)**: These are specific examples of blocked shortcuts, kept as examples rather than properties.
- **Whitelist Persistence (2.5, 9.3)**: Both test persistence round-trips but for different data (whitelist vs preferences). Kept separate as they test different subsystems.

### Browser Security Properties

**Property 1: Single Tab Enforcement**

*For any* sequence of tab creation attempts, the Secure Learning Browser should maintain exactly one active tab at all times.

**Validates: Requirements 1.1, 1.2**

**Property 2: Clipboard Operations Blocked**

*For any* content selection and copy attempt within the browser, the clipboard should remain unchanged and the operation should fail silently.

**Validates: Requirements 1.3**

**Property 3: Context Menu Disabled**

*For any* location within the browser interface, right-click events should not produce a context menu.

**Validates: Requirements 1.4**

**Property 4: URL Whitelist Validation**

*For any* navigation attempt, the browser should allow navigation if and only if the target URL's domain matches an entry in the whitelist.

**Validates: Requirements 1.5, 1.6, 2.4**

**Property 5: Whitelist Persistence Round-Trip**

*For any* whitelist configuration, saving then loading the whitelist should produce an equivalent configuration.

**Validates: Requirements 2.5**

### AI Assistant Properties

**Property 6: Request Transmission**

*For any* valid topic and selected learning mode, submitting a request should result in a request being sent to the Mode-Aware AI Engine containing both the topic and mode.

**Validates: Requirements 3.4**

**Property 7: Response Display**

*For any* explanation returned by the Mode-Aware AI Engine, the AI Assistant Panel should display the explanation to the learner.

**Validates: Requirements 3.5**

**Property 8: Panel Persistence Across Navigation**

*For any* whitelisted URL navigation, the AI Assistant Panel should remain accessible and functional after navigation completes.

**Validates: Requirements 3.6**

### Learning Mode Properties

**Property 9: Single Mode Selection**

*For any* sequence of mode selections, exactly one learning mode should be selected at any given time.

**Validates: Requirements 4.2**

**Property 10: Mode Change Flexibility**

*For any* current mode and any target mode, changing from the current mode to the target mode should always succeed.

**Validates: Requirements 4.5**

### Mode-Aware Explanation Properties

**Property 11: Exam Mode Content Pattern**

*For any* topic requested in Exam mode, the generated explanation should contain identifiable definitions, key points, and structured answer format elements.

**Validates: Requirements 5.1**

**Property 12: Interview Mode Content Pattern**

*For any* topic requested in Interview mode, the generated explanation should contain simple explanations, "why" questions, and practical examples.

**Validates: Requirements 5.2**

**Property 13: Practical Mode Content Pattern**

*For any* topic requested in Practical mode, the generated explanation should contain real-world use cases, code examples, and common mistakes.

**Validates: Requirements 5.3**

**Property 14: Teaching Mode Content Pattern**

*For any* topic requested in Teaching mode, the generated explanation should contain analogies, step-by-step logic, and simple language patterns.

**Validates: Requirements 5.4**

**Property 15: Mode-Specific Prompt Transformation**

*For any* topic, generating prompts for different learning modes should produce distinct prompts that reflect mode-specific rules.

**Validates: Requirements 5.5**

**Property 16: Direct Answer Rejection**

*For any* AI response that contains direct answer patterns (as defined by validation rules), the response should be rejected and not displayed to the learner.

**Validates: Requirements 5.6, 10.1**

### AI Service Integration Properties

**Property 17: Request Completeness**

*For any* explanation request sent to AWS AI Services, the request should include both the mode-specific prompt and the learner's topic.

**Validates: Requirements 6.2**

**Property 18: Response Parsing**

*For any* valid response from AWS AI Services, the Mode-Aware AI Engine should successfully parse and extract the conceptual explanation.

**Validates: Requirements 6.3**

**Property 19: Error Handling Gracefully**

*For any* error response from AWS AI Services, the Mode-Aware AI Engine should handle it gracefully and return an informative error message without crashing.

**Validates: Requirements 6.4**

### Persistence Properties

**Property 20: User Preferences Round-Trip**

*For any* selected learning mode, persisting the preference then restarting the application should restore the same selected mode.

**Validates: Requirements 9.3**

**Property 21: Request Logging**

*For any* explanation request processed by the Mode-Aware AI Engine, a log entry should be created containing the topic, mode, prompt, response, and validation result.

**Validates: Requirements 10.4**

## Error Handling

### Frontend Error Scenarios

1. **Network Failure During AI Request**
   - **Detection**: API request timeout or network error
   - **Handling**: Display user-friendly error message in AI Assistant Panel
   - **Recovery**: Allow user to retry request
   - **User Message**: "Unable to connect to AI service. Please check your connection and try again."

2. **Invalid URL Navigation Attempt**
   - **Detection**: URL not in whitelist
   - **Handling**: Block navigation, display informative message
   - **Recovery**: User can navigate to different URL
   - **User Message**: "This website is not in your approved learning resources list."

3. **Whitelist Configuration Load Failure**
   - **Detection**: File not found or parse error during startup
   - **Handling**: Load default whitelist, log warning
   - **Recovery**: Application continues with defaults
   - **User Message**: "Using default learning resources list."

4. **No Learning Mode Selected**
   - **Detection**: Submit button clicked without mode selection
   - **Handling**: Prevent submission, highlight mode selector
   - **Recovery**: User selects mode and resubmits
   - **User Message**: "Please select a learning mode before submitting."

### Backend Error Scenarios

1. **AI Service Timeout**
   - **Detection**: Request exceeds 30-second timeout
   - **Handling**: Cancel request, return timeout error
   - **Recovery**: Frontend allows retry
   - **Response**: `{ "error": "Request timed out", "retryable": true }`

2. **AI Service Rate Limit**
   - **Detection**: 429 status code from AWS AI Services
   - **Handling**: Implement exponential backoff, retry
   - **Recovery**: Automatic retry up to 3 times
   - **Response**: `{ "error": "Service temporarily busy", "retryable": true }`

3. **Invalid Prompt Generation**
   - **Detection**: Topic or mode missing from request
   - **Handling**: Return 400 Bad Request
   - **Recovery**: Frontend validation should prevent this
   - **Response**: `{ "error": "Invalid request: missing topic or mode", "retryable": false }`

4. **Response Validation Failure**
   - **Detection**: AI response contains direct answer patterns
   - **Handling**: Regenerate with stricter constraints (up to 2 attempts)
   - **Recovery**: If regeneration fails, return generic educational guidance
   - **Response**: `{ "explanation": "I can help you understand this concept...", "regenerated": true }`

5. **AWS Service Unavailable**
   - **Detection**: 503 status code or connection failure
   - **Handling**: Return service unavailable error
   - **Recovery**: Frontend displays error, user can retry later
   - **Response**: `{ "error": "AI service temporarily unavailable", "retryable": true }`

### Error Logging

All errors should be logged with the following information:
- Timestamp
- Error type and message
- Request context (topic, mode, user ID if available)
- Stack trace (for unexpected errors)
- Recovery action taken

### Graceful Degradation

1. **AI Service Unavailable**: Browser security features continue to work, AI assistant shows "service unavailable" message
2. **Whitelist Load Failure**: Use hardcoded default whitelist with common educational domains
3. **Preference Load Failure**: Use default preferences (Exam mode, light theme)

## Testing Strategy

### Dual Testing Approach

This system requires both unit testing and property-based testing for comprehensive coverage:

- **Unit Tests**: Verify specific examples, edge cases, and error conditions
- **Property Tests**: Verify universal properties across all inputs

Both approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide range of inputs.

### Property-Based Testing Configuration

**Library Selection**:
- **Frontend (TypeScript)**: Use `fast-check` library for property-based testing
- **Backend (Node.js/Python)**: Use `fast-check` (Node.js) or `hypothesis` (Python)

**Test Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must include a comment tag referencing the design document property
- Tag format: `// Feature: secure-learning-browser, Property {number}: {property_text}`

**Example Property Test Structure** (TypeScript with fast-check):
```typescript
import fc from 'fast-check';

// Feature: secure-learning-browser, Property 1: Single Tab Enforcement
test('Single tab enforcement across all tab creation attempts', () => {
  fc.assert(
    fc.property(
      fc.array(fc.constant('createTab'), { minLength: 1, maxLength: 20 }),
      (tabCreationAttempts) => {
        const browser = new SecureBrowserCore();
        browser.initialize(testConfig);
        
        // Attempt to create multiple tabs
        tabCreationAttempts.forEach(() => {
          browser.attemptNewTab();
        });
        
        // Verify only one tab exists
        expect(browser.getTabCount()).toBe(1);
      }
    ),
    { numRuns: 100 }
  );
});
```

### Unit Testing Focus Areas

Unit tests should focus on:

1. **Specific Examples**:
   - Startup with valid whitelist configuration
   - Startup with missing whitelist (default behavior)
   - Specific keyboard shortcuts (Ctrl+T, Ctrl+C, F12)
   - Each learning mode with a known topic

2. **Edge Cases**:
   - Empty topic submission
   - Extremely long topic strings
   - Special characters in topics
   - Whitelist with wildcard domains
   - Concurrent AI requests

3. **Error Conditions**:
   - Network timeout during AI request
   - Malformed AI service response
   - Invalid JSON in whitelist file
   - Missing required configuration

4. **Integration Points**:
   - Frontend-to-backend API communication
   - Backend-to-AWS AI Services communication
   - Whitelist persistence to file system
   - User preferences persistence

### Property Testing Focus Areas

Property tests should verify:

1. **Invariants**:
   - Single tab always maintained
   - Exactly one mode selected at a time
   - Whitelist validation always occurs before navigation

2. **Round-Trip Properties**:
   - Whitelist save/load preserves configuration
   - User preferences save/load preserves settings
   - Mode selection persists across restarts

3. **Transformation Properties**:
   - Same topic + different modes = different prompts
   - Valid responses always parse successfully
   - All requests include required fields

4. **Error Handling Properties**:
   - All error responses handled gracefully
   - No crashes on invalid input
   - Informative messages for all error types

### Test Coverage Goals

- **Frontend Components**: 80% code coverage minimum
- **Backend API**: 90% code coverage minimum
- **Security Controller**: 95% code coverage minimum (critical security component)
- **Mode-Aware Prompt Engine**: 90% code coverage minimum

### Integration Testing

Integration tests should verify:
1. End-to-end flow: Topic submission → AI request → Response display
2. Security enforcement during real navigation
3. Whitelist changes reflected in navigation behavior
4. Mode changes reflected in AI responses
5. Error scenarios with real backend/AI service mocking

### Manual Testing Checklist

Some aspects require manual verification:
- [ ] UI visual design matches specifications
- [ ] Color scheme is calm and non-distracting
- [ ] Typography is readable
- [ ] Mode selector provides clear visual feedback
- [ ] Error messages are user-friendly
- [ ] No visual feedback for blocked actions
- [ ] AI Assistant Panel positioning is ergonomic


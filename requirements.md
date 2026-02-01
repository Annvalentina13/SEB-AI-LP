# Requirements Document

## Introduction

The Secure Learning Browser with AI Learning Mode Switcher is a system designed to provide students and learners with a distraction-free learning environment combined with goal-aware AI explanations. The system addresses two core problems: lack of focus during learning sessions due to browser distractions, and misaligned AI assistance that doesn't adapt to specific learning contexts. The solution combines a secure browser environment (inspired by Safe Exam Browser) with an intelligent AI assistant that adapts its explanation style based on the learner's current goal (exam preparation, interview preparation, practical application, or teaching others).

## Glossary

- **Secure_Learning_Browser**: The restricted browser environment that enforces single-tab browsing, disables copy-paste, and implements website whitelisting
- **AI_Learning_Mode_Switcher**: The user interface component that allows learners to select their current learning goal
- **Mode_Aware_AI_Engine**: The backend system that processes learning requests and applies mode-specific prompt engineering rules
- **Learning_Mode**: One of four contexts (Exam, Interview, Practical, Teaching) that determines the style of AI explanations
- **Whitelist**: A configurable list of approved websites (LMS, documentation, online IDEs) accessible within the secure browser
- **AI_Assistant_Panel**: The embedded interface within the secure browser where AI explanations are displayed
- **Learner**: The end user of the system (student or individual seeking to learn)
- **Topic**: The subject matter or concept the learner wants to understand
- **Conceptual_Explanation**: Educational content that teaches understanding without providing direct answers or enabling cheating

## Requirements

### Requirement 1: Secure Browser Environment

**User Story:** As a learner, I want a distraction-free browser environment, so that I can focus on learning without interruptions from social media, multiple tabs, or other distractions.

#### Acceptance Criteria

1. THE Secure_Learning_Browser SHALL restrict the learner to a single active tab at any time
2. WHEN a learner attempts to open a new tab, THEN THE Secure_Learning_Browser SHALL prevent the action and maintain the current tab
3. THE Secure_Learning_Browser SHALL disable copy-paste functionality for all content within the browser
4. THE Secure_Learning_Browser SHALL disable right-click context menus throughout the browser interface
5. WHEN a learner attempts to navigate to a URL, THEN THE Secure_Learning_Browser SHALL validate the URL against the Whitelist before allowing navigation
6. IF a learner attempts to access a non-whitelisted URL, THEN THE Secure_Learning_Browser SHALL block the navigation and display an informative message

### Requirement 2: Website Whitelisting Management

**User Story:** As a learner, I want to access approved educational resources, so that I can use legitimate learning materials while maintaining a secure environment.

#### Acceptance Criteria

1. THE Secure_Learning_Browser SHALL maintain a configurable Whitelist of approved website domains
2. THE Whitelist SHALL include categories for LMS platforms, documentation sites, and online IDE environments
3. WHEN the Secure_Learning_Browser starts, THEN THE system SHALL load the Whitelist configuration from persistent storage
4. THE Secure_Learning_Browser SHALL allow navigation only to URLs whose domains match entries in the Whitelist
5. WHEN a Whitelist entry is added or removed, THEN THE Secure_Learning_Browser SHALL persist the updated Whitelist to storage immediately

### Requirement 3: AI Assistant Integration

**User Story:** As a learner, I want an embedded AI assistant within my secure browser, so that I can get learning support without leaving the controlled environment.

#### Acceptance Criteria

1. THE Secure_Learning_Browser SHALL display an AI_Assistant_Panel as an integrated component of the browser interface
2. THE AI_Assistant_Panel SHALL provide an input field for the learner to enter a Topic
3. THE AI_Assistant_Panel SHALL display the AI_Learning_Mode_Switcher with all four Learning_Mode options
4. WHEN a learner submits a Topic and selected Learning_Mode, THEN THE AI_Assistant_Panel SHALL send the request to the Mode_Aware_AI_Engine
5. WHEN the Mode_Aware_AI_Engine returns an explanation, THEN THE AI_Assistant_Panel SHALL display the Conceptual_Explanation to the learner
6. THE AI_Assistant_Panel SHALL remain accessible while the learner navigates whitelisted websites

### Requirement 4: Learning Mode Selection

**User Story:** As a learner, I want to select my current learning goal, so that the AI assistant provides explanations tailored to my specific context.

#### Acceptance Criteria

1. THE AI_Learning_Mode_Switcher SHALL provide exactly four Learning_Mode options: Exam, Interview, Practical, and Teaching
2. THE AI_Learning_Mode_Switcher SHALL allow the learner to select exactly one Learning_Mode before submitting a Topic
3. WHEN no Learning_Mode is selected, THEN THE AI_Assistant_Panel SHALL prevent submission and prompt the learner to select a mode
4. THE AI_Learning_Mode_Switcher SHALL visually indicate the currently selected Learning_Mode
5. THE AI_Learning_Mode_Switcher SHALL allow the learner to change the selected Learning_Mode at any time

### Requirement 5: Mode-Aware Explanation Generation

**User Story:** As a learner, I want AI explanations that match my learning goal, so that I receive the most appropriate type of support for my current context.

#### Acceptance Criteria

1. WHEN the Mode_Aware_AI_Engine receives a request with Learning_Mode set to Exam, THEN THE system SHALL generate explanations containing definitions, key points, and structured answer formats
2. WHEN the Mode_Aware_AI_Engine receives a request with Learning_Mode set to Interview, THEN THE system SHALL generate explanations containing simple explanations, "why" questions, and practical examples
3. WHEN the Mode_Aware_AI_Engine receives a request with Learning_Mode set to Practical, THEN THE system SHALL generate explanations containing real-world use cases, code examples, and common mistakes
4. WHEN the Mode_Aware_AI_Engine receives a request with Learning_Mode set to Teaching, THEN THE system SHALL generate explanations containing analogies, step-by-step logic, and simple language
5. THE Mode_Aware_AI_Engine SHALL apply mode-specific prompt engineering rules before sending requests to the AI service
6. THE Mode_Aware_AI_Engine SHALL validate that generated explanations are conceptual and do not provide direct answers that enable cheating

### Requirement 6: AI Service Integration

**User Story:** As a system administrator, I want the backend to integrate with AWS AI Services, so that the system can generate high-quality explanations using large language models.

#### Acceptance Criteria

1. THE Mode_Aware_AI_Engine SHALL communicate with AWS AI Services through AWS API Gateway
2. WHEN sending a request to AWS AI Services, THEN THE Mode_Aware_AI_Engine SHALL include the mode-specific prompt and the learner's Topic
3. WHEN AWS AI Services returns a response, THEN THE Mode_Aware_AI_Engine SHALL parse the response and extract the Conceptual_Explanation
4. IF AWS AI Services returns an error, THEN THE Mode_Aware_AI_Engine SHALL handle the error gracefully and return an informative message to the learner
5. THE Mode_Aware_AI_Engine SHALL implement timeout handling for AI service requests with a maximum wait time of 30 seconds

### Requirement 7: Security and Restriction Enforcement

**User Story:** As a learner, I want the browser to prevent distraction-enabling actions, so that I maintain focus on my learning objectives.

#### Acceptance Criteria

1. THE Secure_Learning_Browser SHALL intercept and block keyboard shortcuts for opening new tabs (Ctrl+T, Cmd+T)
2. THE Secure_Learning_Browser SHALL intercept and block keyboard shortcuts for copy operations (Ctrl+C, Cmd+C)
3. THE Secure_Learning_Browser SHALL intercept and block keyboard shortcuts for paste operations (Ctrl+V, Cmd+V)
4. THE Secure_Learning_Browser SHALL prevent access to browser developer tools (F12, Ctrl+Shift+I, Cmd+Option+I)
5. WHEN a learner attempts a blocked action, THEN THE Secure_Learning_Browser SHALL provide no visual feedback to avoid disrupting the learning flow

### Requirement 8: User Interface Design

**User Story:** As a learner, I want a minimal and intuitive interface, so that I can focus on learning without cognitive overload from complex UI elements.

#### Acceptance Criteria

1. THE Secure_Learning_Browser SHALL display only essential UI components: address bar, AI_Assistant_Panel, and content viewport
2. THE AI_Assistant_Panel SHALL use clear visual hierarchy to distinguish the Topic input, Learning_Mode selector, and explanation display areas
3. THE Secure_Learning_Browser SHALL use a calm color scheme that minimizes visual distraction
4. THE AI_Learning_Mode_Switcher SHALL use descriptive labels and icons for each Learning_Mode option
5. WHEN displaying explanations, THEN THE AI_Assistant_Panel SHALL use readable typography with appropriate font size and line spacing

### Requirement 9: System Initialization and Configuration

**User Story:** As a learner, I want the system to start quickly with my preferred settings, so that I can begin learning without configuration delays.

#### Acceptance Criteria

1. WHEN the Secure_Learning_Browser launches, THEN THE system SHALL load the Whitelist configuration within 2 seconds
2. WHEN the Secure_Learning_Browser launches, THEN THE system SHALL initialize the AI_Assistant_Panel and display it in a ready state
3. THE Secure_Learning_Browser SHALL persist the learner's last selected Learning_Mode and restore it on next launch
4. THE Secure_Learning_Browser SHALL provide a default Whitelist containing common educational domains if no custom configuration exists
5. WHEN initialization fails, THEN THE Secure_Learning_Browser SHALL display a clear error message and prevent browser usage until the issue is resolved

### Requirement 10: Explanation Quality and Ethics

**User Story:** As an educator, I want the AI assistant to provide conceptual learning support only, so that students develop genuine understanding rather than finding shortcuts to answers.

#### Acceptance Criteria

1. THE Mode_Aware_AI_Engine SHALL include validation rules that detect and reject direct answer patterns in AI responses
2. THE Mode_Aware_AI_Engine SHALL ensure all Conceptual_Explanations focus on teaching understanding rather than providing solutions
3. WHEN the Mode_Aware_AI_Engine detects a response that appears to provide direct answers, THEN THE system SHALL regenerate the explanation with stricter prompt constraints
4. THE Mode_Aware_AI_Engine SHALL log all explanation requests and responses for quality review and improvement
5. THE system SHALL not provide code solutions that directly solve homework or exam problems, but may provide educational code examples that illustrate concepts


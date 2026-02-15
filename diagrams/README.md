# Home Platform Diagrams

This folder contains comprehensive diagrams for the OneShort Adaptive Learning Platform, created for the AWS AI for Bharat Hackathon.

## Diagrams Overview

### 1. Detailed Architecture Diagram (`architecture.png`)
**Purpose:** Comprehensive AWS architecture showing all system components and their interactions.

**Key Components:**
- **Student Interface:** Progressive Web App (PWA) for web and mobile access
- **Content Delivery:** AWS CloudFront for edge caching and low-bandwidth optimization
- **API Layer:** AWS API Gateway with Cognito authentication
- **Serverless Compute:** Lambda functions for Question, Hint, Progress, and Report services
- **AI/ML Services:** 
  - AWS Bedrock (Claude 3 Sonnet) for Socratic hint generation
  - AWS SageMaker (XGBoost) for adaptive difficulty prediction
  - AWS Translate for multilingual support (6 Indian languages)
- **Data Layer:**
  - DynamoDB for knowledge graph and user progress
  - S3 for performance reports and translated content
  - ElastiCache for session caching
- **Security:** KMS encryption, CloudWatch monitoring, GuardDuty threat detection

**Use Case:** Show judges the complete AWS-native serverless architecture optimized for Indian infrastructure.

---

### 2. High-Level Architecture Diagram (`high_level_architecture.png`)
**Purpose:** Presentation-ready architecture with clear layer separation and innovation highlights.

**Key Features:**
- **Clean Layer Visualization:** Users → Frontend → API → Services → AI/ML → Data → Security
- **AWS Service Highlighting:** Each AWS service clearly labeled with its purpose
- **Innovation Callout Box:** Core differentiators prominently displayed
- **Color-Coded Components:** Easy visual distinction between layers
- **Cost Metrics:** <$0.10 per user/month prominently shown

**Use Case:** Ideal for presentation slides and judge reviews - shows complete architecture at a glance.

---

### 3. Presentation Architecture Diagram (`presentation_architecture.png`)
**Purpose:** High-resolution, presentation-optimized architecture for slides and documentation.

**Key Features:**
- **Large, Readable Text:** Optimized for projection and printing
- **Grouped AI/ML Services:** Bedrock, SageMaker, Translate shown side-by-side
- **Grouped Data Services:** DynamoDB, S3, ElastiCache shown side-by-side
- **Platform Metrics Box:** Key performance indicators displayed
- **Color-Coded Flow:** Visual data flow from students through all layers

**Use Case:** Perfect for PowerPoint presentations, poster displays, and printed documentation.

---

### 4. User Learning Flow (`user_flow.png`)
**Purpose:** End-to-end user journey from login to mastery evaluation.

**Flow Stages:**
1. **Onboarding:** Authentication, language selection, diagnostic assessment, knowledge graph initialization
2. **Dashboard View:** Progress visualization, knowledge graph display, streak tracking
3. **Learning Session:** Adaptive question delivery, Socratic hint system, answer submission
4. **Evaluation & Update:** Answer validation, mastery score calculation, point awarding, difficulty adjustment
5. **Progress Tracking:** Knowledge graph updates, streak management, achievement triggers, report generation

**Use Case:** Demonstrate the complete learning experience and how adaptive intelligence works in practice.

---

### 5. Knowledge Graph System (`knowledge_graph_system.png`)
**Purpose:** Detailed view of the knowledge graph structure, mastery calculation, and prerequisite unlocking logic.

**Key Features:**
- **Knowledge Graph Structure:** Shows concept dependencies (e.g., Kinematics → Dynamics → Momentum)
- **Mastery Calculation Engine:** 
  - Recent Accuracy (40% weight)
  - Consistency Factor (30% weight)
  - Difficulty Weighted Score (20% weight)
  - Time Efficiency (10% weight)
- **Adaptive Difficulty System:** SageMaker XGBoost model predicting optimal difficulty (1-5)
- **Prerequisite Unlocking Logic:**
  - All prerequisites ≥80%: Unlock concept
  - Prerequisites 60-79%: Show as challenging
  - Prerequisites <60%: Keep locked

**Use Case:** Highlight the core innovation of mastery-based progression with prerequisite-aware learning paths.

---

### 6. Socratic Hint System (`socratic_hint_system.png`)
**Purpose:** Detailed flow of the progressive hint system that guides students without providing direct answers.

**Hint Levels:**
- **Level 1 (Conceptual Nudge):** Reminds relevant concepts without solution methods (-15% points)
  - Example: "Think about force and acceleration. What law connects them?"
- **Level 2 (Method Suggestion):** Suggests problem-solving approach without revealing steps (-30% points)
  - Example: "Try drawing a free-body diagram. Which forces act?"
- **Level 3 (Step-by-Step Guidance):** Provides step hints but requires student calculations (-45% points)
  - Example: "Step 1: Identify forces. Step 2: Apply F=ma. Step 3: Solve for a"

**Answer Prevention System:**
- Post-processing filter checks for numerical answers
- Detects solution-revealing phrases
- Regenerates hints with stricter constraints if violations detected

**Use Case:** Demonstrate the unique Socratic approach that builds problem-solving skills rather than memorization.

---

## Competitive Differentiation Highlighted in Diagrams

1. **Knowledge Graph-Based Mastery:** Unlike generic AI tutors that only track quiz scores, Home visualizes concept dependencies and prerequisite relationships.

2. **Adaptive Intelligence:** Real-time difficulty adjustment using AWS SageMaker ML models trained on Indian student performance patterns.

3. **Socratic Guidance:** Progressive hint system with answer-prevention mechanisms ensures students learn to think, not just memorize.

4. **Bharat Optimization:** 
   - Multilingual support (AWS Translate)
   - Low-bandwidth mode (CloudFront edge caching)
   - Cost-efficient serverless architecture (<$0.10 per user/month)

5. **AWS-Native Architecture:** Deep integration with Bedrock, SageMaker, Lambda, DynamoDB demonstrates scalable, cost-optimized design.

---

## Technical Details

**Diagram Format:** DOT (Graphviz)
**Generated Using:** Graphviz 14.1.2
**Output Format:** PNG (high resolution)

**Source Files:**
- `architecture.dot` - Detailed AWS architecture diagram source
- `high_level_architecture.dot` - High-level architecture with innovation highlights
- `presentation_architecture.dot` - Presentation-optimized architecture source
- `user_flow.dot` - User learning flow diagram source
- `knowledge_graph_system.dot` - Knowledge graph system diagram source
- `socratic_hint_system.dot` - Socratic hint system diagram source

---

## Why These Diagrams Matter for Judges

1. **Visual Clarity:** Complex system architecture explained in easy-to-understand visual format
2. **AWS Integration:** Clear mapping of AWS services to functionality demonstrates deep platform knowledge
3. **Innovation Showcase:** Diagrams highlight unique features (knowledge graph, Socratic hints, adaptive engine)
4. **Bharat Relevance:** Visual representation of multilingual support and low-bandwidth optimization
5. **Scalability Evidence:** Serverless architecture shows ability to scale from thousands to millions of users

---

## Regenerating Diagrams

To regenerate PNG images from DOT source files:

```bash
# Architecture diagram
dot -Tpng architecture.dot -o architecture.png

# User flow diagram
dot -Tpng user_flow.dot -o user_flow.png

# Knowledge graph system
dot -Tpng knowledge_graph_system.dot -o knowledge_graph_system.png

# Socratic hint system
dot -Tpng socratic_hint_system.dot -o socratic_hint_system.png
```

Or use the full path on Windows:
```powershell
& "C:\Program Files\Graphviz\bin\dot.exe" -Tpng <input.dot> -o <output.png>
```

---

## Integration with Hackathon Submission

These diagrams should be included in:
1. **Idea Submission Document:** Use `presentation_architecture.png` for main architecture overview
2. **Presentation Slides:** Use `high_level_architecture.png` for technical architecture slide
3. **Detailed Documentation:** Use `architecture.png` for comprehensive system view
4. **User Experience Section:** Use `user_flow.png` to demonstrate user experience
5. **Technical Innovation Section:** Use `knowledge_graph_system.png` and `socratic_hint_system.png` to explain core innovations
6. **README.md:** Embed diagrams to provide visual overview of the platform

**Recommended Usage by Context:**
- **Executive Summary / Overview:** `presentation_architecture.png`
- **Technical Deep Dive:** `architecture.png`
- **Innovation Showcase:** `knowledge_graph_system.png` + `socratic_hint_system.png`
- **User Journey:** `user_flow.png`
- **Presentation Slides:** `high_level_architecture.png`

---

**Created for:** AWS AI for Bharat Hackathon (Student Track – AI for Learning & Developer Productivity)
**Project:** Home - Adaptive Learning Intelligence Platform
**Date:** February 2026

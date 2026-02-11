# 🏗️ Lekha.ai - Technical Design Document
## AI for Bharat Hackathon - System Architecture & Design Proposal

---

> **� CRITICAL NOTICE 🚨**  
> **THIS IS ONLY A DESIGN PROPOSAL** - Not an implemented system  
> **NO CODE EXISTS** - This is purely conceptual documentation  
> **NOTHING HAS BEEN BUILT** - All diagrams show planned architecture only  
> **WE ARE PROPOSING** - How we would build this IF approved  
> 
> Every component, API, and feature described here is **PLANNED**, not **IMPLEMENTED**.

---

## 📋 Table of Contents
1. [Design Overview](#design-overview)
2. [System Architecture](#system-architecture)
3. [Detailed Component Design](#detailed-component-design)
4. [Data Flow Diagrams](#data-flow-diagrams)
5. [API Design](#api-design)
6. [Database Design](#database-design)
7. [AI/ML Architecture](#aiml-architecture)
8. [Security Architecture](#security-architecture)
9. [Deployment Strategy](#deployment-strategy)
10. [Scalability Plan](#scalability-plan)

---

## 🎨 Design Overview

### 1.1 Project Information

**Project**: Lekha.ai - AI-Powered Document Analyzer  
**Stage**: **IDEA/CONCEPT ONLY** - No Implementation Exists  
**Purpose**: Demonstrate how we WOULD build this system IF approved  
**Status**: **PURELY THEORETICAL** - Seeking hackathon approval to actually build this  
**Reality Check**: ❌ No servers running, ❌ No code written, ❌ No users, ❌ No product

### 1.2 Proposed Design Philosophy (How We PLAN To Build)

Our design **WILL** follow these core principles (IF we get approval to build):

1. **Simplicity First**: WILL BE easy to use, no technical knowledge required
2. **Privacy by Design**: WILL HAVE user data protection built into architecture
3. **Speed Matters**: TARGET sub-10-second analysis for 95% of documents
4. **Fail Gracefully**: WILL BE designed so system works even when components fail
5. **Scale Ready**: WILL DESIGN architecture to handle millions of users
6. **Cost Conscious**: WILL optimize for low operational costs

### 1.3 Proposed Key Design Decisions (What We PLAN To Use)

| Decision | Planned Choice | Rationale |
|----------|--------|-----------|
| Frontend Framework | **WILL USE** React.js | Fast, modern, large ecosystem |
| Backend Framework | **WILL USE** Python Flask | Lightweight, AI-friendly, easy deployment |
| AI Engine | **WILL USE** Google Gemini 2.5 Flash | Latest model, fast, cost-effective |
| Hosting | **WILL USE** Vercel + Heroku | Free tiers, easy scaling |
| Database | **WILL USE** PostgreSQL (optional) | Reliable, free tier available |
| Authentication | **WILL USE** Firebase Auth | Secure, scalable, quick setup |

**⚠️ NOTE**: These are PLANNED technologies. Nothing has been set up or configured yet.

---

## 🏛️ Proposed System Architecture (NOT YET BUILT)

### 2.1 Proposed High-Level Architecture Diagram (How We PLAN To Build It)

**⚠️ IMPORTANT**: This diagram shows our PLANNED architecture. None of these components exist yet.

```
┌─────────────────────────────────────────────────────────────────────┐
│                          USER DEVICES                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │   Desktop    │  │    Mobile    │  │    Tablet    │              │
│  │   Browser    │  │   Browser    │  │   Browser    │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              │ HTTPS (Secure Connection)
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      FRONTEND LAYER (Vercel)                         │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    React.js Application                        │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │  │
│  │  │   Upload    │  │  Analysis   │  │   Results   │          │  │
│  │  │  Component  │  │  Progress   │  │   Display   │          │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘          │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │  │
│  │  │    Auth     │  │   History   │  │   Profile   │          │  │
│  │  │  Component  │  │  Component  │  │  Component  │          │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘          │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              │ REST API Calls
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    BACKEND LAYER (Heroku/Railway)                    │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                    Flask API Server                            │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │              API Gateway & Router                        │  │  │
│  │  │  /api/analyze  │  /api/health  │  /api/auth            │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │  │
│  │  │    File     │  │    Text     │  │    Auth     │          │  │
│  │  │  Processor  │  │  Extractor  │  │   Service   │          │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘          │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │              Analysis Engine                             │  │  │
│  │  │  ┌──────────────┐  ┌──────────────┐                    │  │  │
│  │  │  │ Rule-Based   │  │  AI Analysis │                    │  │  │
│  │  │  │   Scanner    │  │    Engine    │                    │  │  │
│  │  │  └──────────────┘  └──────────────┘                    │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              │ API Calls
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        AI/ML LAYER (Google Cloud)                    │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │              Google Gemini 2.5 Flash API                       │  │
│  │  ┌─────────────────────────────────────────────────────────┐  │  │
│  │  │  • Natural Language Understanding                        │  │  │
│  │  │  • Legal Document Analysis                              │  │  │
│  │  │  • Risk Assessment                                      │  │  │
│  │  │  • Plain Language Generation                           │  │  │
│  │  │  • Indian Legal Context Awareness                      │  │  │
│  │  └─────────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              │ (Optional - Phase 2)
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    DATA LAYER (PostgreSQL/Heroku)                    │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │                      Database                                  │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐          │  │
│  │  │    Users    │  │  Analysis   │  │   Usage     │          │  │
│  │  │    Table    │  │   History   │  │   Stats     │          │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘          │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              │ (Optional - Phase 2)
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                  EXTERNAL SERVICES (Firebase, etc.)                  │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  Firebase Auth  │  Email Service  │  Analytics  │  Monitoring │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 Proposed Architecture Layers Explained (PLANNED - Not Implemented)

**Layer 1: User Devices** (PLANNED)
- WILL work on any device with a web browser
- WILL NOT require app download
- WILL HAVE responsive design that adapts to screen size
- WILL work on 2G/3G/4G/WiFi

**Layer 2: Frontend (React.js on Vercel)** (PLANNED)
- WILL BE Single Page Application (SPA)
- WILL HAVE fast, interactive user interface
- WILL USE client-side routing
- WILL HAVE Progressive Web App capabilities
- WILL BE hosted on Vercel's global CDN

**Layer 3: Backend (Flask on Heroku)** (PLANNED)
- WILL BE RESTful API server
- WILL handle file uploads
- WILL process documents
- WILL manage analysis workflow
- WILL return results to frontend

**Layer 4: AI/ML (Google Gemini)** (PLANNED)
- WILL USE cloud-based AI processing
- WILL NOT require local GPU
- WILL BE scalable and reliable
- WILL USE pay-per-use pricing

**Layer 5: Data (PostgreSQL - Optional)** (PLANNED FOR PHASE 2)
- WILL store user accounts (Phase 2)
- WILL store analysis history (Phase 2)
- WILL track usage statistics
- NOT required for MVP

---

## 🔧 Proposed Detailed Component Design (NOT YET IMPLEMENTED)

### 3.1 Proposed Frontend Components (What We PLAN To Build)

**⚠️ CLARIFICATION**: These are PLANNED components. No React code has been written yet.

#### Proposed Component Tree Structure
```
App (Root)
├── Router
│   ├── HomePage
│   │   ├── Hero
│   │   ├── Features
│   │   ├── HowItWorks
│   │   └── Testimonials
│   │
│   ├── AnalyzerPage (Main Feature)
│   │   ├── DocumentUpload
│   │   │   ├── DragDropZone
│   │   │   ├── FileInput
│   │   │   ├── TextInput
│   │   │   └── StateSelector
│   │   │
│   │   ├── AnalysisProgress
│   │   │   ├── ProgressBar
│   │   │   ├── StatusMessages
│   │   │   └── LoadingAnimation
│   │   │
│   │   └── ResultsDisplay
│   │       ├── RiskScoreCard
│   │       ├── SummarySection
│   │       ├── RedFlagsSection
│   │       ├── FairClausesSection
│   │       └── RecommendationsSection
│   │
│   ├── AuthPage (Phase 2)
│   │   ├── LoginForm
│   │   ├── RegisterForm
│   │   └── DemoButton
│   │
│   └── ProfilePage (Phase 2)
│       ├── UserInfo
│       ├── AnalysisHistory
│       └── Settings
│
└── SharedComponents
    ├── Header
    ├── Footer
    ├── Modal
    └── Toast (Notifications)
```

#### Proposed Key Component: DocumentUpload (PSEUDOCODE - Not Real Code)

**⚠️ THIS IS PSEUDOCODE**: This shows how we PLAN to structure the component. No actual code exists.

```javascript
// PSEUDOCODE ONLY - NOT IMPLEMENTED
// This is how we PLAN to build the DocumentUpload Component
function DocumentUpload() {
  const [file, setFile] = useState(null);
  const [text, setText] = useState('');
  const [uploadMethod, setUploadMethod] = useState('file');
  const [state, setState] = useState('');
  
  const handleFileUpload = (uploadedFile) => {
    // Validate file type and size
    if (!isValidFile(uploadedFile)) {
      showError("Invalid file type or size");
      return;
    }
    setFile(uploadedFile);
  };
  
  const handleAnalyze = async () => {
    // Create FormData
    const formData = new FormData();
    if (file) formData.append('file', file);
    if (text) formData.append('text', text);
    if (state) formData.append('state', state);
    
    // Call API
    const result = await analyzeDocument(formData);
    
    // Display results
    showResults(result);
  };
  
  return (
    <div>
      <UploadMethodSelector />
      {uploadMethod === 'file' ? <FileUpload /> : <TextInput />}
      <StateSelector />
      <AnalyzeButton onClick={handleAnalyze} />
    </div>
  );
}
```

### 3.2 Proposed Backend Components (NOT YET BUILT)

**⚠️ NO CODE EXISTS**: These are PLANNED backend components showing how we would build them.

#### Proposed API Server Structure (PSEUDOCODE ONLY)
```python
# PSEUDOCODE ONLY - NOT IMPLEMENTED
# This is how we PLAN to build the Flask API Server
from flask import Flask, request, jsonify
from flask_cors import CORS

app = Flask(__name__)
CORS(app)  # Enable cross-origin requests

# Main analysis endpoint
@app.route('/api/analyze', methods=['POST'])
def analyze_document():
    # 1. Extract file or text from request
    file = request.files.get('file')
    text = request.form.get('text')
    state = request.form.get('state')
    
    # 2. Extract text from document
    if file:
        extracted_text = extract_text_from_file(file)
    else:
        extracted_text = text
    
    # 3. Perform two-stage analysis
    rule_based_result = rule_based_analysis(extracted_text)
    ai_result = gemini_analysis(extracted_text, state)
    
    # 4. Combine results
    final_result = combine_results(rule_based_result, ai_result)
    
    # 5. Return JSON response
    return jsonify(final_result)

# Health check endpoint
@app.route('/api/health', methods=['GET'])
def health_check():
    return jsonify({"status": "ok", "timestamp": datetime.now()})

if __name__ == '__main__':
    app.run()
```

#### Proposed Analysis Engine Design (PSEUDOCODE - Not Implemented)

**⚠️ THIS IS CONCEPTUAL**: Shows how we PLAN to design the analysis engine. No code written yet.

```python
# PSEUDOCODE ONLY - NOT IMPLEMENTED
# This is how we PLAN to build the Analysis Engine

class AnalysisEngine:
    def __init__(self):
        self.gemini_client = initialize_gemini()
        self.risk_keywords = load_risk_keywords()
    
    def analyze(self, text, state=None):
        # Stage 1: Rule-based analysis (instant)
        rule_result = self.rule_based_scan(text)
        
        # Stage 2: AI analysis (3-10 seconds)
        ai_result = self.ai_analysis(text, state)
        
        # Combine and return
        return self.merge_results(rule_result, ai_result)
    
    def rule_based_scan(self, text):
        # Scan for known risk keywords
        found_risks = []
        risk_score = 100  # Start with perfect score
        
        for keyword, severity in self.risk_keywords.items():
            if keyword.lower() in text.lower():
                found_risks.append({
                    "keyword": keyword,
                    "severity": severity
                })
                risk_score -= severity * 0.15
        
        return {
            "preliminary_score": max(0, risk_score),
            "found_risks": found_risks
        }
    
    def ai_analysis(self, text, state):
        # Create context-aware prompt
        prompt = self.create_prompt(text, state)
        
        # Call Gemini API
        response = self.gemini_client.generate(prompt)
        
        # Parse JSON response
        result = parse_gemini_response(response)
        
        return result
    
    def create_prompt(self, text, state):
        location = f"Location: {state}, India" if state else "Location: General"
        
        prompt = f"""
        You are a legal document analyzer for India.
        {location}
        
        Analyze this document and return JSON with:
        - overallScore (0-100)
        - riskCategory (CRITICAL/DANGEROUS/RISKY/CAUTION/STABLE)
        - summary (15-20 lines in simple language)
        - redFlags (array of concerning clauses)
        - fairClauses (array of positive aspects)
        - recommendations (array of actionable advice)
        
        Document:
        {text}
        """
        
        return prompt
```

---

## 📊 Proposed Data Flow Diagrams (HOW IT WOULD WORK - Not How It Works)

### 4.1 Proposed Complete User Journey Flow (PLANNED BEHAVIOR - Not Current)

**⚠️ THIS IS THEORETICAL**: This shows how we PLAN the system to work. Nothing is functional yet.

```
┌─────────────────────────────────────────────────────────────────┐
│ STEP 1: User Arrives at Lekha.ai                                │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ • Lands on homepage                                          │ │
│ │ • Sees value proposition                                     │ │
│ │ • Clicks "Analyze Document" or "Try Demo"                   │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 2: Document Upload                                          │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ User chooses upload method:                                  │ │
│ │ ├── Option A: Drag & drop file                              │ │
│ │ ├── Option B: Browse and select file                        │ │
│ │ ├── Option C: Paste text directly                           │ │
│ │ └── Option D: Take photo (mobile)                           │ │
│ │                                                              │ │
│ │ Optional: Select state for local laws                       │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 3: Frontend Validation                                      │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ ✓ Check file type (PDF, DOC, image, etc.)                  │ │
│ │ ✓ Check file size (<10MB)                                   │ │
│ │ ✓ Check text length (if pasted)                            │ │
│ │ ✓ Show error if invalid                                     │ │
│ │ ✓ Show success if valid                                     │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 4: Send to Backend                                          │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ • Create FormData object                                     │ │
│ │ • Add file/text + state + metadata                          │ │
│ │ • POST to /api/analyze                                       │ │
│ │ • Show progress indicator                                    │ │
│ │ • Display fun facts while waiting                           │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 5: Backend Processing                                       │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ A. Text Extraction (1-2 seconds)                            │ │
│ │    ├── PDF → Extract text with PyPDF2                       │ │
│ │    ├── DOC → Extract text with python-docx                  │ │
│ │    ├── Image → OCR with Tesseract                           │ │
│ │    └── Text → Use directly                                  │ │
│ │                                                              │ │
│ │ B. Rule-Based Analysis (Instant)                            │ │
│ │    ├── Scan for 50+ risk keywords                           │ │
│ │    ├── Pattern matching                                      │ │
│ │    ├── Calculate preliminary score                          │ │
│ │    └── Identify obvious red flags                           │ │
│ │                                                              │ │
│ │ C. AI Analysis (3-10 seconds)                               │ │
│ │    ├── Create context-aware prompt                          │ │
│ │    ├── Call Gemini API                                       │ │
│ │    ├── Parse JSON response                                   │ │
│ │    └── Handle errors/fallbacks                              │ │
│ │                                                              │ │
│ │ D. Results Generation (1 second)                            │ │
│ │    ├── Combine rule-based + AI results                      │ │
│ │    ├── Calculate final risk score                           │ │
│ │    ├── Format for display                                    │ │
│ │    └── Create JSON response                                  │ │
│ └─────────────────────────────────────────────────────────────┘ │
│ Total Time: 5-13 seconds                                         │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 6: Return Results to Frontend                               │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ • Receive JSON response                                      │ │
│ │ • Parse and validate data                                    │ │
│ │ • Update UI state                                            │ │
│ │ • Trigger results display                                    │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 7: Display Results                                          │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ 1. Risk Score Card (prominent display)                      │ │
│ │    • 75/100 with color coding                               │ │
│ │    • CAUTION (Yellow)                                        │ │
│ │    • Visual progress bar                                     │ │
│ │                                                              │ │
│ │ 2. Summary Section                                           │ │
│ │    • 15-20 line plain language summary                      │ │
│ │    • Key findings highlighted                               │ │
│ │                                                              │ │
│ │ 3. Red Flags Section (expandable)                           │ │
│ │    • List of 5+ concerning clauses                          │ │
│ │    • Each with title + explanation                          │ │
│ │                                                              │ │
│ │ 4. Fair Clauses Section (expandable)                        │ │
│ │    • List of 4+ positive aspects                            │ │
│ │    • Each with title + explanation                          │ │
│ │                                                              │ │
│ │ 5. Recommendations Section                                   │ │
│ │    • 8+ actionable recommendations                           │ │
│ │    • What to negotiate, clarify, accept                     │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ STEP 8: User Actions                                             │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ User can:                                                    │ │
│ │ ├── Analyze another document                                │ │
│ │ ├── Download PDF report (Phase 2)                           │ │
│ │ ├── Share results (Phase 2)                                 │ │
│ │ ├── Save to history (Phase 2)                               │ │
│ │ ├── Contact lawyer (Phase 3)                                │ │
│ │ └── Provide feedback                                         │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2 Proposed Error Handling Flow (PLANNED - Not Implemented)

```
Error Occurs
    ↓
Identify Error Type
    ├── File Upload Error
    │   ├── Invalid file type → Show supported formats
    │   ├── File too large → Suggest compression
    │   └── Upload failed → Retry button
    │
    ├── Text Extraction Error
    │   ├── Corrupted PDF → Try different format
    │   ├── OCR failed → Manual text entry
    │   └── Encoding issue → Auto-detect and retry
    │
    ├── AI API Error
    │   ├── Timeout → Retry once
    │   ├── API key invalid → Alert admin
    │   ├── Rate limit → Queue request
    │   └── Service down → Use rule-based only
    │
    └── Unknown Error
        ├── Log error details
        ├── Show generic message
        └── Offer retry option
```

---

## 🔌 Proposed API Design (NOT YET IMPLEMENTED)

**⚠️ NO API EXISTS**: These are PLANNED endpoints. No server is running, no API is accessible.

### 5.1 Proposed API Endpoints (What We PLAN To Build)

#### Proposed Endpoint 1: Analyze Document (NOT YET CREATED)
```
POST /api/analyze

Purpose: Analyze uploaded document or text

Request:
  Content-Type: multipart/form-data
  
  Body:
    file: [binary file] (optional)
    text: [string] (optional)
    state: [string] (optional - Indian state)
    email: [string] (optional - for logged-in users)

Response (Success - 200):
  {
    "success": true,
    "analysis": {
      "overallScore": 75,
      "riskCategory": "CAUTION",
      "colorLabel": "YELLOW",
      "summary": "This document shows moderate risk...",
      "redFlags": [
        {
          "title": "Automatic Renewal",
          "issue": "Service auto-renews without notification",
          "severity": "medium"
        }
      ],
      "fairClauses": [
        {
          "title": "Clear Payment Terms",
          "description": "Payment schedule is clearly defined"
        }
      ],
      "recommendations": [
        "Review cancellation policy carefully",
        "Set reminder before renewal date"
      ],
      "processingTime": 4.2,
      "documentType": "terms_and_conditions",
      "timestamp": "2026-02-11T10:30:00Z"
    }
  }

Response (Error - 400):
  {
    "success": false,
    "error": {
      "code": "INVALID_FILE_TYPE",
      "message": "Please upload a PDF, DOC, or image file",
      "details": "Supported formats: PDF, DOC, DOCX, TXT, JPG, PNG"
    }
  }

Response (Error - 500):
  {
    "success": false,
    "error": {
      "code": "ANALYSIS_FAILED",
      "message": "Unable to analyze document. Please try again.",
      "details": "AI service temporarily unavailable"
    }
  }
```

#### Proposed Endpoint 2: Health Check (NOT YET CREATED)
```
GET /api/health

Purpose: Check if API server is running

Response (200):
  {
    "status": "ok",
    "timestamp": "2026-02-11T10:30:00Z",
    "version": "1.0.0",
    "uptime": 86400
  }
```

#### Proposed Endpoint 3: Get Analysis History (PLANNED FOR PHASE 2 - Not Built)
```
GET /api/history

Purpose: Get user's past analyses

Headers:
  Authorization: Bearer <token>

Response (200):
  {
    "success": true,
    "analyses": [
      {
        "id": "abc123",
        "documentName": "lease_agreement.pdf",
        "riskScore": 75,
        "riskCategory": "CAUTION",
        "analyzedAt": "2026-02-10T15:30:00Z"
      }
    ],
    "total": 5,
    "page": 1
  }
```

---

## 🗄️ Proposed Database Design (NOT YET CREATED)

**⚠️ NO DATABASE EXISTS**: These are PLANNED schemas for Phase 2. No database has been set up.

### 6.1 Proposed Database Schema (PLANNED FOR PHASE 2 - Not Implemented)

#### Proposed Users Table (NOT YET CREATED)
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255),
    name VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
    subscription_tier VARCHAR(50) DEFAULT 'free',
    INDEX idx_email (email)
);
```

#### Proposed Analysis_History Table (NOT YET CREATED)
```sql
CREATE TABLE analysis_history (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE CASCADE,
    document_name VARCHAR(255),
    document_type VARCHAR(100),
    risk_score INTEGER,
    risk_category VARCHAR(50),
    state VARCHAR(100),
    full_result JSONB,
    analyzed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_user_id (user_id),
    INDEX idx_analyzed_at (analyzed_at)
);
```

#### Proposed Usage_Stats Table (NOT YET CREATED)
```sql
CREATE TABLE usage_stats (
    id SERIAL PRIMARY KEY,
    date DATE NOT NULL,
    total_analyses INTEGER DEFAULT 0,
    unique_users INTEGER DEFAULT 0,
    avg_processing_time FLOAT,
    error_count INTEGER DEFAULT 0,
    INDEX idx_date (date)
);
```

### 6.2 Proposed Data Relationships (PLANNED - Not Implemented)

```
users (1) ──────── (many) analysis_history
  │
  └── One user can have many analyses
      Each analysis belongs to one user
```

---

## 🤖 Proposed AI/ML Architecture (NOT YET BUILT)

**⚠️ NO AI SYSTEM EXISTS**: This describes how we PLAN to implement AI analysis. Nothing is functional yet.

### 7.1 Proposed Two-Stage Analysis Approach (PLANNED DESIGN)

**Why We PLAN Two Stages:**
- Stage 1 (Rule-Based): Instant feedback, works offline, no API costs
- Stage 2 (AI): Deep understanding, context-aware, handles edge cases
- Combined: Best of both worlds - fast + accurate

#### Proposed Stage 1: Rule-Based Analysis (PSEUDOCODE - Not Implemented)

**⚠️ THIS IS PSEUDOCODE**: Shows how we PLAN to implement rule-based analysis. No code exists.

```python
# PSEUDOCODE ONLY - NOT IMPLEMENTED
# Risk Keyword Dictionary (50+ keywords) - PLANNED
RISK_KEYWORDS = {
    # High Risk (90-98 severity)
    "waive your rights": 95,
    "non-refundable": 88,
    "cannot be cancelled": 92,
    "unlimited liability": 95,
    "sell your data": 94,
    
    # Medium Risk (60-75 severity)
    "automatic renewal": 70,
    "at our discretion": 60,
    "binding arbitration": 65,
    "class action waiver": 70,
    
    # Low Risk (20-40 severity)
    "no pets": 20,
    "prior consent required": 15,
    "age restriction": 20
}

def rule_based_analysis(text):
    found_risks = []
    score = 100
    
    for keyword, severity in RISK_KEYWORDS.items():
        if keyword in text.lower():
            found_risks.append({
                "keyword": keyword,
                "severity": severity,
                "position": text.lower().find(keyword)
            })
            score -= (severity * 0.15)
    
    return {
        "preliminary_score": max(0, min(100, score)),
        "found_keywords": found_risks,
        "processing_time": 0.1  # Instant
    }
```

#### Proposed Stage 2: AI Analysis with Gemini (PSEUDOCODE - Not Implemented)

**⚠️ THIS IS PSEUDOCODE**: Shows how we PLAN to integrate Gemini. No integration exists yet.

```python
# PSEUDOCODE ONLY - NOT IMPLEMENTED
# Gemini API Configuration - PLANNED
GEMINI_CONFIG = {
    "model": "gemini-2.5-flash",
    "temperature": 0.7,
    "top_p": 0.95,
    "top_k": 40,
    "max_output_tokens": 2048,
    "response_mime_type": "application/json"
}

# Prompt Template
PROMPT_TEMPLATE = """
You are Kiro, a legal document analyzer specializing in Indian law.

Context:
- Document Type: {document_type}
- Location: {state}, India
- User Level: Non-legal expert

Task: Analyze this document for fairness, risks, and compliance.

Focus Areas:
1. Unfair or one-sided terms
2. Hidden fees or charges
3. Liability limitations
4. Data privacy concerns
5. Cancellation/termination terms
6. Missing legal protections
7. Ambiguous language
8. Compliance with Indian laws

Output Format (JSON):
{{
  "overallScore": 75,
  "riskCategory": "CAUTION",
  "summary": "15-20 line plain language summary...",
  "redFlags": [
    {{"title": "Issue Name", "issue": "Explanation", "severity": "high/medium/low"}}
  ],
  "fairClauses": [
    {{"title": "Positive Aspect", "description": "Explanation"}}
  ],
  "recommendations": [
    "Actionable advice 1",
    "Actionable advice 2"
  ]
}}

Document Text:
{document_text}
"""

def ai_analysis(text, state="General"):
    # Create prompt
    prompt = PROMPT_TEMPLATE.format(
        document_type=detect_document_type(text),
        state=state,
        document_text=text
    )
    
    # Call Gemini API
    response = gemini_client.generate_content(
        prompt,
        generation_config=GEMINI_CONFIG
    )
    
    # Parse JSON response
    result = json.loads(response.text)
    
    return result
```

### 7.2 Proposed Result Combination Logic (PSEUDOCODE - Not Implemented)

**⚠️ THIS IS PSEUDOCODE**: Shows how we PLAN to combine results. No code written yet.

```python
# PSEUDOCODE ONLY - NOT IMPLEMENTED
def combine_results(rule_result, ai_result):
    # Weighted average of scores
    final_score = (rule_result['preliminary_score'] * 0.3) + \
                  (ai_result['overallScore'] * 0.7)
    
    # Merge red flags (remove duplicates)
    all_red_flags = merge_unique(
        rule_result['found_keywords'],
        ai_result['redFlags']
    )
    
    # Determine final risk category
    risk_category = calculate_risk_category(final_score)
    
    return {
        "overallScore": round(final_score),
        "riskCategory": risk_category,
        "colorLabel": get_color_label(risk_category),
        "summary": ai_result['summary'],
        "redFlags": all_red_flags,
        "fairClauses": ai_result['fairClauses'],
        "recommendations": ai_result['recommendations'],
        "processingTime": rule_result['processing_time'] + ai_result['processing_time']
    }
```

---

## 🔒 Proposed Security Architecture (PLANNED - Not Implemented)

**⚠️ NO SECURITY IS IMPLEMENTED**: These are PLANNED security measures. No system exists to secure.

### 8.1 Proposed Security Layers (What We PLAN To Implement)

```
┌─────────────────────────────────────────────────────────────┐
│ Layer 1: Network Security                                    │
│ • HTTPS only (TLS 1.3)                                       │
│ • CORS configuration                                         │
│ • DDoS protection (Cloudflare)                              │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│ Layer 2: API Security                                        │
│ • Rate limiting (10 requests/minute for free tier)          │
│ • API key authentication (for premium)                      │
│ • Input validation and sanitization                         │
│ • File type whitelist                                        │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│ Layer 3: Application Security                                │
│ • No code injection vulnerabilities                          │
│ • Secure file handling                                       │
│ • Error messages don't leak info                            │
│ • Logging without sensitive data                            │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│ Layer 4: Data Security                                       │
│ • Documents processed in memory only                         │
│ • No permanent storage without consent                       │
│ • Automatic deletion after analysis                          │
│ • Database encryption at rest (Phase 2)                     │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 Proposed Privacy Protection (PLANNED APPROACH)

**Proposed Privacy-First Design Principles** (What We PLAN To Implement):
1. **Minimal Data Collection**: Only collect what's necessary
2. **No Tracking**: No cookies, no analytics in free tier
3. **Transparent**: Clear privacy policy, no hidden practices
4. **User Control**: Users decide what to save
5. **Secure**: Industry-standard encryption

**Proposed Data Flow for Privacy** (PLANNED - Not Implemented):
```
Document Upload
    ↓
Stored in RAM (temporary)
    ↓
Analyzed
    ↓
Results generated
    ↓
Document deleted from RAM
    ↓
Only results returned to user
    ↓
User chooses to save or not (Phase 2)
```

---

## 🚀 Proposed Deployment Strategy (NOT YET DEPLOYED)

**⚠️ NOTHING IS DEPLOYED**: These are PLANNED deployment approaches. No servers are running.

### 9.1 Proposed Deployment Architecture (How We PLAN To Deploy)

```
┌─────────────────────────────────────────────────────────────┐
│ Development Environment (Local)                              │
│ • Developer machines                                         │
│ • Local testing                                              │
│ • Git version control                                        │
└─────────────────────────────────────────────────────────────┘
                          ↓
                    Git Push to GitHub
                          ↓
┌─────────────────────────────────────────────────────────────┐
│ CI/CD Pipeline (GitHub Actions)                              │
│ • Run tests                                                  │
│ • Build frontend                                             │
│ • Check code quality                                         │
│ • Deploy if tests pass                                       │
└─────────────────────────────────────────────────────────────┘
                          ↓
        ┌─────────────────┴─────────────────┐
        ↓                                     ↓
┌──────────────────┐              ┌──────────────────┐
│ Frontend Deploy  │              │ Backend Deploy   │
│ (Vercel)         │              │ (Heroku/Railway) │
│ • Auto-deploy    │              │ • Auto-deploy    │
│ • Global CDN     │              │ • Auto-scaling   │
│ • SSL included   │              │ • Health checks  │
└──────────────────┘              └──────────────────┘
```

### 9.2 Proposed Environment Configuration (PLANNED - Not Set Up)

**Proposed Development Environment** (NOT YET CONFIGURED):
```bash
FLASK_ENV=development
DEBUG=True
GEMINI_API_KEY=dev_key
FRONTEND_URL=http://localhost:3000
```

**Proposed Production Environment** (NOT YET CONFIGURED):
```bash
FLASK_ENV=production
DEBUG=False
GEMINI_API_KEY=prod_key
FRONTEND_URL=https://lekha.ai
DATABASE_URL=postgres://...
```

---

## 📈 Proposed Scalability Plan (FUTURE PLANNING - Not Current)

**⚠️ NO USERS EXIST**: These are PLANNED scaling strategies for when/if we build the system.

### 10.1 Proposed Scaling Strategy (How We PLAN To Scale)

**Proposed Phase 1: MVP (0-10K users)** (IF WE BUILD IT)
- Single backend server
- Vercel CDN for frontend
- Gemini API (pay-per-use)
- No database required

**Proposed Phase 2: Growth (10K-100K users)** (FUTURE PLAN)
- Multiple backend instances
- Load balancer
- Database with connection pooling
- Caching layer (Redis)

**Proposed Phase 3: Scale (100K-1M users)** (FUTURE PLAN)
- Microservices architecture
- Queue system (Celery + RabbitMQ)
- Database replication
- CDN for all assets

**Proposed Phase 4: Massive Scale (1M+ users)** (ASPIRATIONAL PLAN)
- Kubernetes orchestration
- Auto-scaling groups
- Multi-region deployment
- Advanced caching strategies

### 10.2 Estimated Cost Projections (THEORETICAL - Not Actual Costs)

**⚠️ THESE ARE ESTIMATES**: Based on research, not actual operational data. No system is running.

| Users/Month | Analyses/Month | AI API Cost (EST) | Hosting Cost (EST) | Total Cost (EST) |
|-------------|----------------|-------------|--------------|------------|
| 1,000 | 5,000 | ₹5,000 | ₹2,000 | ₹7,000 |
| 10,000 | 50,000 | ₹25,000 | ₹10,000 | ₹35,000 |
| 100,000 | 500,000 | ₹1,50,000 | ₹50,000 | ₹2,00,000 |
| 1,000,000 | 5,000,000 | ₹10,00,000 | ₹3,00,000 | ₹13,00,000 |

---

## 🎯 Conclusion

### What We've Designed (NOT What We've Built)

**⚠️ FINAL REMINDER**: This is a DESIGN PROPOSAL ONLY. No implementation exists.

This document presents a **comprehensive technical design PROPOSAL** for Lekha.ai that **WOULD BE**:

📋 **Technically Feasible**: WOULD use proven, reliable technologies  
📋 **Cost-Effective**: WOULD start with free tiers, scale affordably  
📋 **User-Friendly**: WOULD have simple interface, fast results  
📋 **Privacy-Focused**: WOULD have no data storage, transparent practices  
📋 **Scalable**: COULD grow from 1K to 1M+ users  
📋 **Maintainable**: WOULD have clean architecture, good documentation

### Proposed Next Steps (IF Approved By Hackathon)

1. **Week 1-2**: WILL set up development environment, finalize tech stack
2. **Week 3-6**: WILL build core features (upload, analysis, results)
3. **Week 7-8**: WILL do UI/UX polish, mobile optimization
4. **Week 9-10**: WILL conduct testing with real users, bug fixes
5. **Week 11-12**: WILL do final polish, documentation, launch prep

### Why This Design WOULD Work (If We Build It)

- 🎯 **Clear Architecture**: Every component HAS a defined purpose (in the plan)
- 🔧 **Proven Technologies**: No experimental or risky choices (in our proposal)
- 📊 **Measurable**: CAN track performance and success metrics (once built)
- 💰 **Affordable**: Low initial costs, scales with revenue (estimated)
- 🚀 **Fast to Build**: CAN have MVP in 3 months (if approved and funded)

---

## 📄 Document Information

**Document Type**: Hackathon Idea Submission - Technical Design  
**Version**: 1.0  
**Date**: February 11, 2026  
**Hackathon**: AI for Bharat  
**Status**: **DESIGN PROPOSAL** - Not Yet Implemented  
**Purpose**: Demonstrate technical feasibility and implementation approach

---

## ⚠️ CRITICAL FINAL DISCLAIMER

**THIS IS ONLY A DESIGN PROPOSAL - NOT A REAL SYSTEM**

### What Does NOT Exist:
- ❌ No code has been written (not a single line)
- ❌ No servers are running (nothing is deployed)
- ❌ No users can access this (no website exists)
- ❌ No API is functional (no endpoints work)
- ❌ No database is set up (no data storage)
- ❌ No AI integration is complete (no Gemini connection)
- ❌ No testing has been done (no users have tried it)
- ❌ No product exists in any form

### What DOES Exist:
- ✅ This design document (showing how we WOULD build it)
- ✅ Our idea and vision (what we WANT to create)
- ✅ Technical feasibility analysis (proving it CAN be built)
- ✅ Implementation plan (how we WILL build it IF approved)

### What We Are Asking For:
- 🙏 Hackathon approval to actually build this
- 🙏 Support and mentorship during development
- 🙏 Resources to turn this design into reality
- 🙏 Opportunity to make this vision real

---

**We are excited about the opportunity to turn this DESIGN into REALITY through the AI for Bharat Hackathon!** 🇮🇳

**Current Status**: IDEA STAGE ONLY - Awaiting approval to begin development

---

*"Designing the future of legal document understanding, one proposal at a time."* - Lekha.ai Team  
*"We have the plan. We need the opportunity to build it."*
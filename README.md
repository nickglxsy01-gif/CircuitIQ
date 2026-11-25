# ⚡ CircuitIQ – Learn. Build. Debug.

### An Intelligent, Vision-Based Electronics Learning and Physical Circuit Verification Platform

<p align="center">
  <strong>Learn the concept. Build the circuit. Check the supported layout.</strong>
</p>

---

## 🚀 About CircuitIQ

CircuitIQ is an intelligent electronics learning platform designed to bridge the gap between theoretical electronics education and real-world hardware practice.

It combines structured electronics learning, interactive quizzes, guided circuit-building activities, and AI-powered assistance with a vision-based breadboard checking system.

Our goal is to help beginners understand electronics, build physical circuits, identify supported component-placement errors, and learn how to correct them.

## 💡 Problem Statement

Electronics beginners often face difficulties when moving from theoretical knowledge to practical circuit implementation.

Common challenges include:

- Difficulty identifying incorrect wire connections.
- Incorrect component placement on breadboards.
- Confusion while understanding circuit diagrams.
- Difficulty identifying circuit errors.
- Dependence on teachers or experienced individuals for debugging.
- Lack of immediate feedback during practical learning.

Traditional circuit simulators cannot directly inspect a student's physical breadboard circuit.

**CircuitIQ aims to bridge the gap between virtual electronics learning and real-world hardware practice.**

## ✨ Key Features

### 📚 1. LEARN – Interactive Electronics Learning

- Structured electronics learning modules.
- Detailed topic-wise study materials.
- AI-generated study notes.
- Interactive topic-wise quizzes.
- Learning progress tracking.
- Beginner-friendly explanations.

### 🔌 2. BUILD – Hands-on Circuit Learning

- Guided circuit-building activities.
- Practical electronics experiments.
- Component exploration and understanding.
- Step-by-step circuit implementation.
- Progressive learning from basic electronics to embedded systems.

### 🔍 3. DEBUG – Vision-Based Breadboard Verification

This is the core innovation of CircuitIQ.

The proposed computer vision system aims to:

1. Capture or upload a photograph of a physical breadboard circuit.
2. Correct image perspective and lighting variations.
3. Identify candidate component insertion points.
4. Map insertion points to predefined breadboard nodes.
5. Compare the detected arrangement with a reference circuit.
6. Identify supported component-placement mismatches.
7. Generate understandable explanations and correction steps.
8. Request another photograph when detection confidence is insufficient.

### 🤖 4. AI-Powered Assistance

CircuitIQ integrates Google Gemini for:

- Generating study notes.
- Creating topic-wise quizzes.
- Explaining confirmed circuit-placement errors.
- Providing beginner-friendly, step-by-step guidance.

**Important:** Computer vision and the rule-based engine determine supported placement mismatches. Gemini is used for explanations, not for deciding whether a circuit is incorrect.

## 🧠 Core Innovation

### Reference-Based Physical Breadboard Verification

CircuitIQ focuses on detecting supported component-placement errors in a predefined physical breadboard layout.

The proposed system uses:

- OpenCV image preprocessing.
- Perspective correction.
- Breadboard hole localization.
- Component-leg insertion-point estimation.
- Breadboard node mapping.
- Reference-based comparison.
- Rule-based error detection.
- Confidence-based abstention.

If the image is unclear or detection confidence is insufficient, the system should request a retake instead of providing an unreliable diagnosis.

## ⚙️ Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript |
| Backend | Python, FastAPI |
| Computer Vision | OpenCV |
| Database | Supabase |
| AI Integration | Google Gemini API |
| AI Development | Google AI Studio |

## 🔄 How CircuitIQ Works

```text
          LEARN
            |
            v
    Understand Electronics
            |
            v
           BUILD
            |
            v
    Assemble Physical Circuit
            |
            v
           DEBUG
            |
            v
    Upload Breadboard Photo
            |
            v
     OpenCV Image Processing
            |
            v
  Component Placement Detection
            |
            v
     Breadboard Node Mapping
            |
            v
   Reference-Based Comparison
            |
            v
      Rule-Based Diagnosis
            |
            v
     AI-Assisted Explanation
            |
            v
       Correct and Retest
```

## 🌟 What Makes CircuitIQ Different?

| Feature | Conventional Learning Tools | CircuitIQ |
|---|---|---|
| Electronics theory | Yes | Yes |
| Interactive quizzes | Available | Yes |
| Virtual simulation | Available | Supporting feature |
| Physical breadboard checking | Not the primary workflow | Core innovation |
| Reference-based node verification | Not the primary workflow | Proposed core feature |
| Guided physical retesting | Varies | Proposed feature |

CircuitIQ complements existing simulation platforms by bringing attention to physical breadboard practice and supported placement verification.

## 🔬 Initial Prototype Scope

The first version focuses on a controlled environment to ensure technical feasibility:

- One predefined breadboard.
- One low-voltage LED circuit.
- Known reference component placement.
- Supported placement-mismatch detection.

The initial prototype does not claim to detect hidden jumper wires, resistor values, LED polarity, or electrical continuity from photographs.

## 📊 Validation Plan

Our proposed pilot includes:

- 60 image captures.
- 30 nominal circuit images.
- 30 seeded-fault circuit images.
- Multiple builds, students, camera angles, and lighting conditions.
- Labelled fault locations.
- Separate evaluation for different fault types.

### Proposed Performance Targets

| Metric | Target |
|---|---:|
| Mismatch Precision | ≥90% |
| Recall | ≥90% |
| False Positive Rate | ≤5% (long-term target) |
| Usable Image Coverage | ≥70% |

*These are proposed targets, not achieved experimental results.*

## 🛣️ Future Roadmap

**Phase 1 – Reference Circuit**
- Define known breadboard geometry.
- Establish the reference LED layout.

**Phase 2 – Computer Vision**
- OpenCV image rectification.
- Breadboard hole localization.
- Component-leg detection.

**Phase 3 – Intelligent Debugging**
- Breadboard node mapping.
- Rule-based diagnosis.
- Confidence-based abstention.

**Phase 4 – Testing and Deployment**
- User interface integration.
- Hardware testing.
- Lab-based pilot.
- Performance evaluation.

### Long-Term Vision

- Support more electronic components and circuit configurations.
- Introduce additional breadboard layouts.
- Add advanced electronics experiments.
- Expand into microcontroller learning.
- Introduce Embedded C and embedded systems projects.
- Develop more comprehensive hardware debugging assistance.

## 🌍 Expected Impact

CircuitIQ aims to:

- Make electronics learning more practical.
- Reduce beginners' dependence on external debugging assistance.
- Encourage hands-on hardware experimentation.
- Provide faster and understandable feedback.
- Connect theoretical concepts with real-world implementation.

Our long-term vision is to make CircuitIQ a practical learning companion for electronics students, laboratories, and technical training institutes.

## 👥 Project Information

- **Project Name:** CircuitIQ
- **Category:** EdTech | Electronics | Computer Vision | Open Innovation
- **Hackathon:** BUILDX
- **Project Team:** Team NEXA

## 📌 Project Status

CircuitIQ is being developed as a phased hackathon project.

The current concept defines the electronics learning platform and the proposed physical breadboard verification architecture. The photo-checking prototype and laboratory pilot are planned development milestones.

---

<p align="center">
  <h3>⚡ CircuitIQ</h3>
  <strong>Learn. Build. Debug.</strong>
  <br/>
  Making electronics learning more practical, intelligent, and accessible.
</p>

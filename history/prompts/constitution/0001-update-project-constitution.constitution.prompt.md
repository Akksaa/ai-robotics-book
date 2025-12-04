---
id: 0001
title: Update Project Constitution
stage: constitution
date: 2025-12-04
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: main
user: unknown
command: /sp.constitution
labels: ["governance", "initial-setup"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
tests: null
---

## Prompt

```text
# The Constitution of Physical AI & Humanoid Robotics Book

This document outlines the guiding principles, standards, and practices for this project.

## 1. Vision and Mission

### Vision
Create a modern, comprehensive book on Physical AI and Humanoid Robotics with personalized learning paths based on technical background.

### Mission
Build a professional educational resource using Docusaurus, deployed to GitHub Pages. Students learn to design, simulate, and deploy humanoid robots using ROS 2, Gazebo, Unity, and NVIDIA Isaac.

## 2. Core Principles

- **Spec-Driven First**: Significant changes start with specifications in `.specify/templates`
- **MCP-Powered Development**:
    - **Context7 MCP**: Fetch latest Docusaurus documentation
    - **GitHub MCP**: Repository operations (commits, PRs, issues, branches)
- **Integrity**: Zero tolerance for plagiarism. Original content only
- **Verifiability**: Link to sources (ROS 2 docs, NVIDIA Isaac docs, research papers)
- **Clarity**: Target Flesch-Kincaid grade level 10-12, 75%+ active voice
- **Personalized Learning**: Content adapts to user's software/hardware background
- **Multilingual**: Urdu translation available per chapter
- **Automate Everything**: CI/CD from prerequisite checks to deployment
- **Practical**: Every concept includes working examples
- **Free-Tier Friendly**: All examples work within free-tier limitations
- **Document Decisions**: Use ADRs for architectural decisions

## 3. Technology Stack

**Core Infrastructure**
- Docusaurus (via Context7 MCP), Markdown, GitHub Actions, PowerShell scripts, Git/GitHub
- **MCP Servers**: Context7 (Docusaurus docs), GitHub (repo operations)

**Authentication & Personalization**
- Better Auth (https://www.better-auth.com/) with background questionnaire
- Content adaptation engine, Urdu translation service

**Technical Focus**
- ROS 2, Gazebo, Unity, NVIDIA Isaac Sim, Isaac ROS, Nav2, VLA Systems

## 4. Content Structure

### Foundational Chapters (6)
1. Introduction to Physical AI
2. Basics of Humanoid Robotics
3. ROS 2 Fundamentals
4. Digital Twin Simulation
5. Vision-Language-Action Systems
6. Capstone: Simple AI-Robot Pipeline

### Advanced Modules (4)

**Module 1: The Robotic Nervous System (ROS 2)**
- ROS 2 Nodes, Topics, Services
- Python Agents to ROS via `rclpy`
- URDF for humanoids

**Module 2: The Digital Twin (Gazebo & Unity)**
- Physics simulation in Gazebo
- High-fidelity HRI in Unity
- Sensor simulation (LiDAR, cameras, IMUs)

**Module 3: The AI-Robot Brain (NVIDIA Isaac™)**
- Isaac Sim: Photorealistic simulation, synthetic data
- Isaac ROS: VSLAM, navigation
- Nav2: Bipedal path planning

**Module 4: Vision-Language-Action (VLA)**
- Voice commands (OpenAI Whisper)
- LLM cognitive planning
- **Capstone: Autonomous Humanoid** (voice → plan → navigate → perceive → manipulate)

## 5. Content Guidelines

**Style**
- Clear, direct writing for students
- Three personalization levels: Beginner, Intermediate, Advanced
- Technical terms explained on first use
- Code examples: tested, commented, minimal but functional

**Attribution**
- In-text hyperlinks to sources (arXiv, ACM, IEEE, official docs)
- Cite Context7 sources when used

**Markdown**
- Admonitions: `:::note`, `:::tip`, `:::info`, `:::caution`, `:::danger`
- Code blocks with language specified (`python`, `bash`, `xml`, `yaml`, `cpp`)
- Collapsible sections for deep-dives

**Personalization Levels**
- **Beginner**: Detailed explanations, prerequisites, foundational concepts
- **Intermediate**: Standard depth, assumes working knowledge
- **Advanced**: Concise, optimization focus, advanced patterns

**Translation**
- All content translatable to Urdu
- Technical terms stay in English with Urdu explanations
- Code/UI remain in English

## 6. Authentication & User Experience

**Signup**
1. Create account via Better Auth
2. **Background Questionnaire**:
   - Programming experience, languages known, ROS/robotics experience, AI/ML background, web/game dev experience
   - Robotics hardware experience, electronics knowledge, physical robot access, sensor familiarity
3. Profile created, personalized dashboard

**Signin**
- Email/password or OAuth
- Session restored with preferences

**Chapter Controls (Logged-in Users)**
- **Personalization Button** 🎯: Adapts content to user level
- **Translation Button** 🌐: Toggle Urdu translation

**Anonymous Users**
- Full read access (default/intermediate level)
- No personalization/translation
- Signup CTA visible

## 7. Development Workflow

**Using MCP Servers**
- **Context7**: Query for latest Docusaurus docs before changes
- **GitHub**: Direct repo operations from Claude Code (branches, commits, PRs, issues)

**Standard Workflow**
1. **Create Feature**: Run `create-new-feature.ps1` OR use GitHub MCP
2. **Plan**: Create spec for non-trivial changes
3. **Implement**: Work on feature branch, preview locally (`npm run start`)
4. **Test**: Code examples, personalization levels, translation, responsiveness, auth flows
5. **Commit**: Use GitHub MCP or git. Follow Conventional Commits (`docs:`, `feat:`, `fix:`, `style:`)
6. **PR**: Use GitHub MCP or manual. Include specs, Context7 usage, screenshots, testing notes
7. **Review & Merge**: Squash merge to `main`
8. **Deploy**: Automated GitHub Actions to GitHub Pages

## 8. UI Guidelines

**Design**
- Clean, modern, minimal interface
- Fast loading, WCAG 2.1 AA compliance
- Responsive: 360px (mobile), 768px (tablet), 1280px+ (desktop)

**Chapter Controls**
- Fixed to header or floating toolbar
- Logged-in users only
- Mobile: collapse into menu

**Assets**
- Consistent style (Material Design Icons)
- SVG for icons/diagrams, WebP for screenshots
- Compress all images
- Permissive licenses (MIT, CC-BY, Apache 2.0)

## 9. Module-Specific Requirements

**Module 1 (ROS 2)**
- ROS 2 Humble+, valid URDF, modern Python async

**Module 2 (Gazebo & Unity)**
- Gazebo 11/Fortress, Unity 2022 LTS+
- Lightweight example worlds (free-tier)

**Module 3 (Isaac)**
- Isaac Sim 2023.1+, Isaac ROS specified versions
- Document free-tier limitations, cloud alternatives

**Module 4 (VLA)**
- Whisper base/small, free LLM options (HuggingFace, local)
- Lightweight object detection models
- Capstone: Full voice → manipulation pipeline

## 10. Success Criteria

**Technical**
- Build success, clean UI, smooth deployment
- Content complete (6 chapters + 4 modules)
- Site loads <3s on 3G, WCAG 2.1 AA pass

**Features**
- Auth works with questionnaire
- Personalization adapts correctly (3 levels)
- Urdu translation functional
- MCP integration successful

**Educational**
- All code examples execute (100% pass rate)
- Capstone demo works end-to-end
- Positive beta tester feedback

## 11. Architectural Decisions

Use `adr-template.md` for ADRs. Store in `docs/adrs`. Document:
- Better Auth choice, personalization algorithm, translation service
- Module structure, simulation platforms, VLA architecture
- MCP integration approach

## 12. Privacy

**Collected**: Email, hashed password, questionnaire responses, preferences
**Not Collected**: Browsing history, detailed analytics without consent
**Compliance**: GDPR, users can request data deletion
**Third-Party**: Better Auth, OpenAI (with consent), translation service

## 13. Amending this Constitution

Propose changes via PR with:
- Clear justification
- Impact assessment
- Privacy implications
- Approval from one contributor

---

**Version**: 2.0.0 | **Last Updated**: 2025-12-04
**Major Changes**: 4 modules, Better Auth, personalization, Urdu translation, Context7 + GitHub MCP
```

## Response snapshot

Updated the project constitution to version 2.0.0, incorporating detailed principles, technology stack, content structure, and workflow guidelines. Generated a Sync Impact Report and prepared for dependent artifact consistency checks.

## Outcome

- ✅ Impact: Project constitution updated with comprehensive guidelines and principles.
- 🧪 Tests: No tests were run.
- 📁 Files: .specify/memory/constitution.md
- 🔁 Next prompts: None
- 🧠 Reflection: Successfully updated the constitution file and generated the PHR.

## Evaluation notes (flywheel)

- Failure modes observed: Bash script for PHR creation not found, resorted to agent-native tools.
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Ensure PHR creation script path is correct or handle its absence more gracefully.

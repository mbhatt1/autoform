# Book Brief: Building Machine-Learning Systems That Work

Working title: **Building Machine-Learning Systems That Work: From Prototype to Responsible Production**
Audience: software engineers, data scientists, technical leads, product managers, and students who build or operate systems that include machine-learning components.
Tone: clear, practical, direct, warm. Teach by scenario. Explain trade-offs honestly. No hype, no marketing.

## Ground rules for every chapter

1. **Original prose only.** Write every sentence yourself. Do not copy, paraphrase closely, or imitate the structure of any existing book's text. The outline below is a topic map, not a source text.
2. **No quotations from real people.** Do not put quotation marks around words attributed to anyone.
3. **No invented facts.** Do not invent statistics, study results, company names with figures, or URLs. When you need numbers for an example, say they are illustrative, e.g. "Suppose, for illustration, that...".
4. **Scenarios are fictional.** Use the scenario named in the outline, invented in your own words. Do not name real companies as if they were part of the scenario.
5. **Further Readings** lists 3 to 6 works you are highly confident really exist, with author(s), title, and year only. Real examples you may use if they fit: Sculley et al., "Hidden Technical Debt in Machine Learning Systems" (2015); Amershi et al., "Software Engineering for Machine Learning: A Case Study" (2019); Breck et al., "The ML Test Score: A Rubric for ML Production Readiness" (2017); Mitchell et al., "Model Cards for Model Reporting" (2019); Gebru et al., "Datasheets for Datasets" (2018); Barocas, Hardt, and Narayanan, "Fairness and Machine Learning" (2019); Molnar, "Interpretable Machine Learning" (2019 onward); Kleppmann, "Designing Data-Intensive Applications" (2017); Beyer et al., "Site Reliability Engineering" (2016); Brooks, "No Silver Bullet" (1986); Forsgren, Humble, and Kim, "Accelerate" (2018); Kästner, "Machine Learning in Production: From Models to Products" (2025). If unsure of a work, leave it out.
6. Do not mention which model or AI system wrote the text. Do not add meta commentary such as "In this chapter we will..." more than once per chapter.
7. Avoid em-dash overuse. Use plain punctuation. Use ASCII quotes.

## Length and structure

- Each chapter: **at least 4,000 words** (target 4,300 to 4,700). Chapter 8 and Chapter 14 may run closer to 4,500 to 5,000.
- Appendix A: about 1,800 words. Appendix B (glossary): about 2,800 words, 90 to 120 terms.
- Use the section headings **exactly** as given in the outline, with their numbers.
- Within sections, use `###` subheadings freely. Use prose-first writing; bullet lists and tables only where they genuinely help (checklists, comparisons). Short code blocks (Python, YAML, SQL, plain pseudo-code) are welcome where they clarify an idea. Keep each code block under 25 lines.
- Each chapter opens with an introductory paragraph (no heading beyond the chapter title) and ends with `## N.x Summary` (bulleted key takeaways, 5 to 8 bullets) and `## N.y Further Readings`.
- Include at least one worked scenario or running example per section where it fits.

## Markdown format (must follow exactly)

- First line of a chapter file: `# Chapter N: Title` (H1). Example: `# Chapter 4: A Working Vocabulary`
- Numbered sections: `## N.x Section Title` (H2). Example: `## 4.2 Parameters, Hyperparameters, and Model Storage`
- Subsections: `### Subsection Title` (H3). Do not use H4 or deeper.
- No HTML, no images, no front matter, no YAML headers, no horizontal rules.
- Tables: standard pipe tables only.
- Lists: `-` bullets; `1.` numbered.

## Outline

### Part I: Foundations

**Chapter 1: Why Machine Learning Is a Software Problem**
- 1.1 A Motivating Example: A Receipt-Scanning Start-up (scenario: a small team builds a service that turns photographed receipts into bookkeeping entries)
- 1.2 What Changes When the Program Learns from Data
- 1.3 Where Projects Usually Go Wrong
- 1.4 A Roadmap for This Book
- 1.5 Summary
- 1.6 Further Readings

**Chapter 2: Data Scientists and Software Engineers**
- 2.1 Two Crafts with Different Instincts
- 2.2 What Each Side Brings to a Project
- 2.3 Common Misunderstandings Across the Divide
- 2.4 Building a Shared Language
- 2.5 Summary
- 2.6 Further Readings

**Chapter 3: From Models to Systems**
- 3.1 Machine-Learning and Non-ML Components in a System
- 3.2 Beyond the Model
- 3.3 Interfaces Between Components
- 3.4 Designing for Replacement
- 3.5 Summary
- 3.6 Further Readings

**Chapter 4: A Working Vocabulary**
- 4.1 Machine Learning, Models, and Predictions
- 4.2 Parameters, Hyperparameters, and Model Storage
- 4.3 Machine-Learning Pipelines
- 4.4 Foundation Models and Prompting
- 4.5 Terminology Traps
- 4.6 Summary
- 4.7 Further Readings

### Part II: Building the Right Thing

**Chapter 5: When Machine Learning Is the Right Tool**
- 5.1 Problems That Benefit from Learning
- 5.2 Tolerating Mistakes and Managing ML Risk
- 5.3 Continuous Learning and Its Costs
- 5.4 Costs and Benefits
- 5.5 The Business Case: Predictions as Decisions
- 5.6 Summary
- 5.7 Further Readings

**Chapter 6: Setting and Measuring Goals**
- 6.1 Scenario: A Math Tutoring Assistant
- 6.2 Setting Goals That Can Be Checked
- 6.3 Measurement in a Nutshell
- 6.4 Leading and Lagging Indicators
- 6.5 Summary
- 6.6 Further Readings

**Chapter 7: Gathering Requirements**
- 7.1 Scenario: Drowsiness Alerts for a Trucking Fleet
- 7.2 Untangling Requirements
- 7.3 Eliciting Requirements from Stakeholders
- 7.4 How Much Requirements Engineering, and When
- 7.5 Summary
- 7.6 Further Readings

**Chapter 8: Planning for Mistakes**
- 8.1 Mistakes Will Happen
- 8.2 Designing for Failure
- 8.3 Hazard Analysis and Risk Analysis
- 8.4 Summary
- 8.5 Further Readings

### Part III: Building the System

**Chapter 9: Thinking Like a Software Architect**
- 9.1 Quality Requirements Drive Architecture
- 9.2 The Role of Abstraction
- 9.3 Common Architectural Challenges for ML-Enabled Systems
- 9.4 Codifying Design Knowledge
- 9.5 Summary
- 9.6 Further Readings

**Chapter 10: Quality Attributes of ML Components**
- 10.1 Scenario: Screening Parcels at a Customs Hub
- 10.2 From System Quality to Model and Pipeline Quality
- 10.3 Common Quality Attributes
- 10.4 Constraints and Trade-offs
- 10.5 Summary
- 10.6 Further Readings

**Chapter 11: Serving Models**
- 11.1 Scenario: A Voice Assistant for Warehouse Pickers
- 11.2 The Model Inference Function
- 11.3 Feature Encoding
- 11.4 Model Serving Infrastructure
- 11.5 Deployment Architecture Trade-offs
- 11.6 Model Inference Within a System
- 11.7 Documenting Model-Inference Interfaces
- 11.8 Summary
- 11.9 Further Readings

**Chapter 12: Automating the Pipeline**
- 12.1 Scenario: Delivery-Time Estimates for a Grocery Service
- 12.2 Designing for Evolution and Experimentation
- 12.3 Pipeline Thinking
- 12.4 Stages of a Machine-Learning Pipeline
- 12.5 Automation and Infrastructure Design
- 12.6 Summary
- 12.7 Further Readings

**Chapter 13: Scaling the System**
- 13.1 Scenario: Music Streaming with Search at Large Scale
- 13.2 Scaling by Distributing Work
- 13.3 Data Storage at Scale
- 13.4 Distributed Data Processing
- 13.5 Distributed Machine-Learning Algorithms
- 13.6 Performance Planning and Monitoring
- 13.7 Summary
- 13.8 Further Readings

**Chapter 14: Planning for Operations**
- 14.1 Scenario: A Marketplace with a Listing Screener
- 14.2 Service-Level Objectives
- 14.3 Observability
- 14.4 Automating Deployments
- 14.5 Infrastructure as Code and Virtualization
- 14.6 Orchestrating and Scaling Deployments
- 14.7 Incident Response Planning
- 14.8 DevOps and MLOps: Principles and Tooling
- 14.9 Summary
- 14.10 Further Readings

**Chapter 15: Harness Engineering**
- 15.1 Scenario: A Coding Agent for a Payments Monorepo
- 15.2 What a Harness Is
- 15.3 The Agent Loop and Tool Design
- 15.4 Context Engineering and Memory
- 15.5 Guides and Sensors
- 15.6 Sandboxing, Permissions, and Untrusted Input
- 15.7 Long-Running and Multi-Agent Harnesses
- 15.8 Evaluation Harnesses
- 15.9 Operating and Evolving a Harness
- 15.10 Summary
- 15.11 Further Readings

### Part IV: Proving It Works

**Chapter 16: Quality Assurance Foundations**
- 16.1 Testing
- 16.2 Code Review
- 16.3 Static Analysis
- 16.4 Other Quality-Assurance Approaches
- 16.5 Planning and Process Integration
- 16.6 Summary
- 16.7 Further Readings

**Chapter 17: Model Quality**
- 17.1 Scenario: Screening Retinal Images for Eye Disease
- 17.2 Defining Correctness and Fit
- 17.3 Measuring Prediction Accuracy
- 17.4 Model Evaluation Beyond Accuracy
- 17.5 Test-Data Adequacy
- 17.6 Model Inspection
- 17.7 Summary
- 17.8 Further Readings

**Chapter 18: Data Quality**
- 18.1 Scenario: Rebalancing a Bike-Share Network
- 18.2 Data-Quality Challenges
- 18.3 Data-Quality Checks
- 18.4 Drift and Data-Quality Monitoring
- 18.5 Data Quality Is a System-Wide Concern
- 18.6 Summary
- 18.7 Further Readings

**Chapter 19: Pipeline and System Quality**
- 19.1 Silent Mistakes in ML Pipelines
- 19.2 Code Review for Pipelines
- 19.3 Testing Pipeline Components
- 19.4 Static Analysis of Pipelines
- 19.5 Limits of Modular Reasoning
- 19.6 System Testing and Component Interactions
- 19.7 Testing Operations: Deployment and Monitoring
- 19.8 Summary
- 19.9 Further Readings

**Chapter 20: Testing and Experimenting in Production**
- 20.1 A Brief History of Testing in Production
- 20.2 Scenario: Suggested Replies in a Support Console
- 20.3 Measuring System Success in Production
- 20.4 Measuring Model Quality in Production
- 20.5 Designing Quality Measures with Telemetry
- 20.6 Experimenting in Production
- 20.7 Summary
- 20.8 Further Readings

### Part V: Running It Well

**Chapter 21: Process Models for Data Science and Software Engineering**
- 21.1 The Data-Science Process
- 21.2 The Software-Engineering Process
- 21.3 Tensions Between the Two Processes
- 21.4 Integrated Processes for AI-Enabled Systems
- 21.5 Summary
- 21.6 Further Readings

**Chapter 22: Interdisciplinary Teams**
- 22.1 Scenario: A Public-Health Team Forecasting Clinic Demand
- 22.2 Why One Unicorn Is Not Enough
- 22.3 Conflicts Within and Between Teams
- 22.4 Coordination Costs
- 22.5 Conflicting Goals and T-Shaped People
- 22.6 Groupthink and How to Avoid It
- 22.7 Team Structure and Allocating Experts
- 22.8 Learning from DevOps and MLOps Culture
- 22.9 Summary
- 22.10 Further Readings

**Chapter 23: Technical Debt**
- 23.1 Scenario: Crop-Monitoring Drones
- 23.2 Deliberate and Prudent Technical Debt
- 23.3 Technical Debt in Machine-Learning Projects
- 23.4 Managing Technical Debt
- 23.5 Summary
- 23.6 Further Readings

### Part VI: Building It Responsibly

**Chapter 24: Responsible Engineering**
- 24.1 Legal and Ethical Responsibilities
- 24.2 Why Responsible Engineering Matters for ML-Enabled Systems
- 24.3 Facets of Responsible ML Engineering
- 24.4 Regulation Is Coming
- 24.5 Summary
- 24.6 Further Readings

**Chapter 25: Versioning, Provenance, and Reproducibility**
- 25.1 Scenario: Debugging an Insurance Quote
- 25.2 Versioning
- 25.3 Data Provenance and Lineage
- 25.4 Reproducibility
- 25.5 Putting the Pieces Together
- 25.6 Summary
- 25.7 Further Readings

**Chapter 26: Explainability**
- 26.1 Scenario: A Vendor Model for Hospital Readmission Risk
- 26.2 Defining Explainability
- 26.3 Explaining a Model
- 26.4 Explaining a Prediction
- 26.5 Explaining Data and Training
- 26.6 The Dark Side of Explanations
- 26.7 Summary
- 26.8 Further Readings

**Chapter 27: Fairness**
- 27.1 Scenario: Tenant Screening for Rental Housing
- 27.2 Fairness Concepts
- 27.3 Measuring and Improving Fairness at the Model Level
- 27.4 Fairness Is a System-Wide Concern
- 27.5 Summary
- 27.6 Further Readings

**Chapter 28: Safety and Security**
- 28.1 Scenario: Phishing Detection for a Mail Gateway
- 28.2 Safety and Reliability
- 28.3 Improving Model Reliability
- 28.4 Building Safer Systems
- 28.5 The Alignment Problem
- 28.6 Security Requirements
- 28.7 Attacks and Defenses
- 28.8 ML-Specific Attacks
- 28.9 Threat Modeling and Designing for Security
- 28.10 Data Privacy
- 28.11 Summary
- 28.12 Further Readings

**Chapter 29: Transparency and Accountability**
- 29.1 Transparency of the Model's Existence
- 29.2 Transparency of How the Model Works
- 29.3 Human Oversight and Appeals
- 29.4 Accountability and Culpability
- 29.5 Summary
- 29.6 Further Readings

### Appendices
- **Appendix A: Practical Checklists**: about 1,800 words. Short checklists for requirements, data, model evaluation, deployment, monitoring, and responsible-engineering review. Use `- [ ]` style bullets.
- **Appendix C: Reference Architectures**: six architectures (training platform, online inference, RAG, LLM serving, agent harness, evaluation loop), each with a diagram. File `appC.md`.
- **Appendix B: Glossary**: about 2,800 words. Alphabetical. Each entry: `**Term.** One to three sentence definition.` Use the letter headings `## A`, `## B`, etc. (These are the only chapter-less H2s; the file starts with `# Appendix A: Practical Checklists` and Appendix B is in its own file, starting with `# Appendix B: Glossary`.)

## Quality bar

- Prose must read like a finished professional book: varied sentence length, concrete examples, honest trade-offs, no filler, no repeated stock phrases across chapters.
- Every chapter must teach something actionable (a decision rule, a checklist, a design pattern, an evaluation method).
- Keep the scenarios consistent with the outline titles. Each scenario is introduced in its section and referred to later where it helps.

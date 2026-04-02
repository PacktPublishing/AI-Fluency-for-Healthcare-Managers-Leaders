# Module 3: Evaluating AI Vendors and Solutions - Content Outline

## Lecture 1: The Vendor Evaluation Framework
**Focus**: Closing the information asymmetry and mastering technical literacy.
**Slides**: 1-9

### Slide 1: Module Title Slide
- **Headline**: Evaluating AI Vendors and Solutions
- **Sub-headline**: Vendors are experts at selling AI. This module makes you an expert at evaluating it.
- **Visual**: Cyber-Modern title layout with Module 3 branding (Deep Purple/Cyber Blue).

### Slide 2: The Asymmetry Leaders Face
- **Concept**: Vendor Expertise vs. Leader Expertise.
- **Key Point**: Close the asymmetry not by becoming technical, but by asking the right questions.
- **Visual**: Split-screen comparison.

### Slide 3: Framework 4: The Demo Skepticism Checklist
- **Headline**: A vendor demo is a sales tool. Treat it like one.
- **Content**: 8-point checklist (Data source, Edge cases, EHR integration, Confidence intervals, Equity, Post-deployment, Reference comparability, Workflow disruption).
- **Rule**: Any unchecked box is a question for the next meeting.

### Slide 4: The Curated Dataset Problem
- **Headline**: A model that works on their data may not work on yours.
- **Content**: Comparison of Vendor Training Data vs. Your Operational Data.
- **Three Questions**: Demographic composition? EHR structures? Data completeness rates?

### Slide 5: Technical Literacy: Sensitivity vs. Specificity
- **Headline**: Two numbers that tell you more than accuracy ever will.
- **Definitions**: 
    - **Sensitivity**: Finding real cases (Recall).
    - **Specificity**: Ruling out false alarms (True Negative Rate).
- **The Leadership Question**: Which is more costly: a missed case or a false alarm?

### Slide 6: The Tradeoff is Contextual
- **Examples**: 
    - Sepsis (Sensitivity > Specificity)
    - Scheduling (Specificity > Sensitivity)
    - Cancer Screening (Sensitivity > Specificity)
    - Med Alerts (Specificity > Sensitivity)
- **Key Message**: Ask for the specificity at the vendor's chosen sensitivity threshold.

### Slide 7: Why Accuracy Can Mislead
- **Headline**: Accuracy is the most cited and least informative metric.
- **The Base Rate Problem**: A model predicting "no readmission" for a 6% base rate is 94% accurate but useless.
- **The Question**: What is the base rate in our population?

### Slide 8: Understanding Validation Levels (1-4)
- **Headline**: "Validated" is overused. Know the hierarchy.
- **Levels**: 
    - L1: Internal (Retrospective)
    - L2: External (Retrospective)
    - L3: Prospective (Live)
    - L4: Prospective in Comparable Setting (The Gold Standard).
- **Key Ask**: Request the full validation report, not just the summary slide.

### Slide 9: Training Data Bias
- **Headline**: A model learns what it is shown.
- **Bias Types**: Demographic underrepresentation, Historical bias, Setting bias.
- **The Question**: Show me performance broken down by age, sex, ethnicity, and geography.

---

## Lecture 2: Challenging Claims & The Evaluation Scorecard
**Focus**: Practical application, reference checks, and the decision scorecard.
**Slides**: 10-18

### Slide 10: Framework 5: The 7 Defensible Questions
- **Headline**: Seven questions that change the quality of every AI conversation.
- **Questions**: Problem-Solution Fit, Validation Comparability, Data Requirements, Workflow Integration, Post-Deployment Monitoring, Failure/Escalation, Commercial/Data Terms.

### Slide 11: Going Deeper: Monitoring & Failure (Q5 & Q6)
- **Q5 (Monitoring)**: Weak (Dashboard) vs. Strong (Automated drift detection + contractual retraining).
- **Q6 (Failure)**: What happens when the model is wrong? Who is notified?
- **Insight**: A vendor who can't answer Q6 hasn't thought through failure modes.

### Slide 12: Framework 6: The Reference Check Protocol
- **Headline**: Reference clients are your most underused source of intelligence.
- **Questions**: What would you do differently? Performance gaps? Staff resistance? Ongoing operational burden?
- **Pro Tip**: Ask for references from churned or discontinued clients.

### Slide 13: Framework 7: Procurement Red Flags Checklist
- **Content**: 7 Red Flags (Vendor-defined SLAs, No performance guarantees, Ambiguous data ownership, Silent updates, No exit clause, Hidden integration costs, Auto-conversion pilots).
- **Rule**: Identify these before legal review to get better outcomes faster.

### Slide 14: Case Track A: Applying the Framework (Scheduling AI)
- **Assessment**: Gaps in population comparability (Academic vs. Community) and data requirements (14 months vs. 24 months).
- **Verdict**: Not ready to approve. Specific info requests required.

### Slide 15: Case Track B: Applying the Framework (Screening AI)
- **Assessment**: L2 validation only (needs L3+ for high stakes), missing SDoH data, no primary care agreement.
- **Verdict**: High potential but gaps exist. Approve Discovery Phase only.

### Slide 16: Framework 8: The Vendor Evaluation Scorecard
- **Headline**: Make your evaluation defensible and comparable.
- **Dimensions**: Evidence (25%), Comparability (20%), Feasibility (15%), Workflow (15%), Governance (10%), Terms (10%), References (5%).
- **Thresholds**: >= 3.5 (Proceed), 2.5-3.5 (More info), < 2.5 (Do not proceed).

### Slide 17: Capstone Artifact 2: AI Initiative Evaluation Worksheet
- **Headline**: Section 2: Vendor Evaluation.
- **Content**: A preview of the worksheet sections (Demo Checklist, 7 Questions, Validation Level, Bias Assessment, Scorecard).
- **Visual**: Stylized worksheet preview.

### Slide 18: Module 3 Summary & Bridge
- **Recap**: Technical literacy (Sensitivity/Specificity), Validation Hierarchy, 7 Defensible Questions, Scorecard.
- **Bridge to Module 4**: You've selected a vendor. Now: What happens when you try to actually implement it?

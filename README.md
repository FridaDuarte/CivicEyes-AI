# CivicEyes AI

### See. Connect. Contribute.

*Better communities begin with what we notice.*

**University:** San José State University  
**Course:** BUS4-110A — Fundamentals of Management Information Systems  
**Semester:** Fall 2026  
**Team:** Group 3  
**Project:** AI for Social Good  
**Location:** San José, California  

---

## Problem

Public spaces play an important role in the quality of life of San José residents. Accessibility barriers, litter, and damaged infrastructure can affect mobility, environmental conditions, and community well-being.

Although existing services such as San José 311 allow residents to report these issues, noticing a community need does not always mean knowing how to respond or contribute.

CivicEyes AI proposes a human-centered information system that transforms everyday observations into structured information and opportunities for responsible community action.

Rather than replacing existing municipal services, CivicEyes AI aims to complement them by connecting residents with appropriate resources, professional assistance, and authorized community initiatives.

### Fictional Persona

Sofia is a San José resident who regularly walks around her neighborhood. She notices a partially obstructed sidewalk that could affect wheelchair users, older adults, and other pedestrians. However, she is uncertain about whom to contact or whether there is a safe way to help.

CivicEyes AI aims to reduce this information-to-action gap.

### Alternative Without AI

A traditional reporting form could allow residents to upload photographs, manually categorize issues, and describe their observations.

While this approach is simpler and potentially less expensive, it requires residents to interpret and classify the situation themselves.

Our project explores whether AI can reduce manual effort and improve information consistency while maintaining human oversight.

### Sustainable Development Goals

- SDG 11: Sustainable Cities and Communities (Primary)
- SDG 10: Reduced Inequalities
- SDG 17: Partnerships for the Goals

## AI Capability

CivicEyes AI proposes combining two capabilities explored in our course labs:

### Image Recognition — Lab 3

Gemini analyzes submitted photographs to describe visible public-space conditions and identify potential community needs.

### Structured Data Extraction — Lab 2

Gemini organizes observations into consistent fields that can be validated and processed by an information system.

The proposed structured output includes:

- Issue category
- Visible observations
- Resident-provided location
- Uncertainty
- Human review requirement

These capabilities support information processing rather than autonomous decision-making.

Actual observations and performance will be evaluated through our Google Colab prototype.

## Workflow

The proposed system follows this information flow:

1. A resident voluntarily submits a photograph, general location, and optional description.
2. Google Colab sends the photograph and instructions to the Gemini API.
3. Gemini returns a structured observation.
4. Python validates the returned information.
5. Local business rules determine a proposed next step.
6. A simulated record is created for human review.

Potential downstream outcomes include:

- Referral to appropriate municipal or professional services.
- Authorized community participation.
- Further review when information is insufficient.

Gemini performs image interpretation and structured extraction. Validation, business rules, and simulated action records are handled locally in Python.

A human reviewer retains responsibility for final decisions.

### Community Improvement Cycle

Observe → Understand → Connect → Act → Verify

### Prototype Evidence

Google Colab screenshots and actual execution outputs will be added after implementation and testing.

## Edge Case Test

### Proposed Testing Scenario

An ambiguous photograph shows an object near a sidewalk without enough information to determine whether it creates an accessibility obstruction.

### Potential Risk

The AI may make unsupported assumptions or recommend an inappropriate intervention.

### Proposed Safeguard

When visual evidence is insufficient, the system should flag uncertainty, require human review, and avoid recommending physical intervention.

### Testing Documentation

The following evidence will be added after notebook execution:

- Prompt used to generate candidate edge cases.
- AI-generated test suggestions.
- Selected test case.
- Actual initial output.
- Instruction revision decision.
- Retest results, where applicable.
- Remaining limitations.

## Oversight and Tradeoff

CivicEyes AI is designed around voluntary participation, privacy, transparency, and human oversight.

### Responsible AI Principles

- No continuous monitoring.
- No facial recognition or individual tracking.
- No automatic location tracking.
- No public identification or targeting of individuals.
- No automatic authorization of physical interventions.
- Human oversight before real-world action.
- AI observations are not definitive legal or safety judgments.

### Tradeoffs

AI-assisted interpretation may reduce manual reporting effort, but it introduces risks such as incorrect classifications, unsupported assumptions, privacy concerns, and additional operational costs.

Requiring human review may reduce these risks but increases reviewer workload and processing time.

A traditional reporting form should remain available as an alternative.

### Future Vision

CivicEyes AI envisions three ways for residents to participate:

1. Identify a need.
2. Discover an opportunity.
3. Share an improvement.

Future development could include connections to existing municipal resources, authorized volunteer initiatives, accessibility improvements, and verification of completed community projects.

These capabilities represent future development rather than implemented integrations.

---

**Our Philosophy**

Technology should bring people closer to their communities, not further away from them.

CivicEyes AI is not about watching people. It is about caring for the places we share.

*Your community. Your choice. Your contribution.*

# Draft v0.1 — AI-Readable Professional Identity (ARPI)

## An Open Standard for Representing, Verifying and Exchanging Professional Capabilities

**Founder and Originator:** Valerii Kosenko  
**Principal Author:** Valerii Kosenko  
**Version:** 0.1  
**Status:** Initial Draft — Open for Discussion  
**Document Type:** Conceptual and Architectural Specification  
**Date:** December 2026

---

# 1. Introduction

## 1.1. Background

Professional identity is traditionally represented through fragmented documents and systems: CVs, résumés, diplomas, certificates, professional profiles, portfolios, project records, recommendations, and employment histories.

These representations are often difficult to compare, verify, exchange, and interpret consistently. Their structures are primarily designed for human readers rather than automated information systems.

The increasing use of artificial intelligence in recruitment, education, professional development, and organizational management creates a need for structured, interoperable representations of professional identity.

AI systems need more than lists of job titles, skills, and qualifications. They need to understand the relationships between:

- A person's professional context.
- Knowledge and its structure.
- Capabilities and competencies.
- Tasks, tools, and methods.
- Experience and project contributions.
- Achievements and measurable outcomes.
- Evidence supporting professional claims.
- Verification methods and their limitations.
- Learning and professional development.

ARPI proposes a common structure for representing these elements in a format that can be interpreted and exchanged by different AI systems and digital platforms.

## 1.2. Purpose

AI-Readable Professional Identity (ARPI) is an open, interoperable standard for representing, verifying, managing, and exchanging professional identity information.

Its purpose is to enable individuals and organizations to create structured, evidence-supported professional profiles that can be interpreted by AI systems without depending on a single platform or proprietary assessment methodology.

ARPI is intended to support:

- Skills-based recruitment.
- Professional capability assessment.
- Talent discovery and matching.
- Career development and mobility.
- Project-based collaboration.
- Professional learning.
- Organizational capability analysis.
- AI-supported workforce planning.
- Portable and individually controlled professional identity.

## 1.3. Scope

ARPI defines a conceptual and technical framework for representing professional identity and its supporting information.

It addresses:

1. Identity and professional context.
2. Knowledge architecture.
3. Cognitive and learning architecture.
4. Capabilities, competencies, skills, tasks, tools, and methods.
5. Experience and projects.
6. Evidence and verification.
7. Performance and achievements.
8. Learning and development.
9. Behavioral and collaboration context.
10. AI interpretation and information exchange.
11. Privacy and access control.
12. Versioning and governance.

ARPI does not prescribe a single career model, recruitment methodology, personality theory, educational system, or AI implementation.

It does not guarantee that a person is competent merely because a profile is complete or contains verified records.

## 1.4. Intended Users

ARPI is intended for:

- Individuals managing their professional identity.
- Employers and recruitment organizations.
- Educational institutions and training providers.
- Professional associations.
- Project and consulting marketplaces.
- AI developers and technology providers.
- Assessment and verification organizations.
- Researchers studying professional capabilities and labor markets.
- Organizations managing internal talent and knowledge.

---

# 2. Terminology and Definitions

For the purposes of this draft:

**Professional Identity:** A structured representation of an individual's professional context, knowledge, capabilities, experience, achievements, and supporting evidence.

**ARPI Profile:** A machine-readable collection of professional identity information conforming to ARPI requirements.

**Claim:** A statement about a person's knowledge, capability, experience, qualification, or achievement.

**Evidence:** Information or an artifact supporting or challenging a claim.

**Verification:** A process used to examine the authenticity, origin, relevance, or accuracy of a claim or evidence.

**Competency:** An integrated ability to apply knowledge, skills, and judgment to achieve an intended result in a particular context.

**Skill:** A specific learned ability to perform an activity or task.

**Task:** An identifiable unit of work with an expected outcome.

**Knowledge Architecture:** A structured representation of knowledge domains, concepts, relationships, sources, and levels of understanding.

**Cognitive Architecture:** A representation of cognitive processes and learning-related characteristics. It may contain self-reported, assessed, or demonstrated information.

**Professional Context:** Conditions and circumstances in which a person applies knowledge and capabilities.

**AI Interpretation:** Machine-assisted analysis of ARPI data, including extraction, classification, comparison, matching, and explanation.

**Verification Scope:** The precise aspect of a claim or evidence that has been checked.

**ARJTS:** AI-Readable Job & Task Specification, a complementary standard for describing organizational requirements and work opportunities.

---

# 3. Core Principles

## 3.1. Individual Ownership and Control

Individuals should retain control over their professional identity information.

They should be able to:
- Create and maintain their profiles.
- Correct inaccurate information.
- Export their information.
- Share selected information with authorized parties.
- Withdraw access permissions.
- Decide which information is public, private, or selectively disclosed.

The standard must not require an individual to publish their complete professional identity.

## 3.2. Evidence-Based Representation

Professional claims should be distinguishable from evidence supporting those claims.

A profile may contain self-declared information, but its status must be transparent.

The existence of an artifact does not automatically prove:
- Its authenticity.
- Its authorship.
- The individual's contribution.
- The quality of the work.
- The level of competence demonstrated.

## 3.3. Separation of Claims and Verification

ARPI must preserve the distinction between:
- What an individual claims.
- What evidence is available.
- Who or what verified the evidence.
- What verification method was used.
- What exactly was verified.
- What remains uncertain.

Verification must not imply more than the verification process actually establishes.

## 3.4. Interoperability

ARPI should be usable across platforms, AI systems, organizations, and jurisdictions.

It should reuse established data formats, vocabularies, and identity technologies where appropriate.

## 3.5. Transparency of AI Interpretation

AI-generated interpretations must be distinguishable from original profile data.

AI systems should identify:
- Source information.
- Interpretation methods, where available.
- Assumptions.
- Uncertainty.
- Missing evidence.
- Contradictions.
- Limitations.

## 3.6. Privacy by Design

ARPI should support data minimization, purpose limitation, consent-based sharing, selective disclosure, and appropriate access controls.

## 3.7. Non-Discrimination

ARPI must not prescribe discriminatory classifications or unsupported assumptions about professional suitability.

Information should be evaluated in relation to relevant tasks and requirements rather than used as an unrestricted proxy for personal worth or potential.

## 3.8. Human Accountability

AI may support professional assessment and matching, but consequential decisions concerning employment, education, or access to opportunities require appropriate human accountability.

---

# 4. ARPI Architecture

ARPI is organized into twelve interconnected modules.

## Module 1. Identity and Professional Context

This module describes the identity and professional context of the individual.

Suggested fields:

- ARPI Profile ID.
- Profile version.
- Display name or approved pseudonym.
- Professional domains.
- Current professional roles.
- Career context.
- Languages and proficiency.
- Geographic and work-location preferences.
- Availability.
- Professional interests.
- Profile creation date.
- Last update.
- Access and disclosure settings.

The profile identifier should be designed to support portability and continuity without unnecessarily exposing sensitive personal identifiers.

Identity verification and professional competence verification are separate processes.

A verified identity does not establish professional capability.

## Module 2. Knowledge Architecture

This module describes the structure and organization of a person's knowledge.

It may include:

- Knowledge domains.
- Subdomains.
- Concepts and terminology.
- Relationships between concepts.
- Knowledge sources.
- Publications and learning materials.
- Practical applications.
- Knowledge artifacts.
- Context of use.
- Self-assessed or externally assessed depth.
- Last reviewed date.

Knowledge may be represented as a graph connecting concepts, sources, projects, tasks, and demonstrated applications.

Potential sources include:
- Personal knowledge bases.
- Obsidian vaults.
- Research repositories.
- Publications.
- Technical documentation.
- Professional databases.
- Educational materials.
- Project archives.

The existence of a knowledge repository does not establish that its owner understands or can apply all its contents.

ARPI should distinguish:
- Access to information.
- Familiarity with information.
- Understanding of concepts.
- Ability to apply knowledge.
- Demonstrated expertise.

## Module 3. Cognitive and Learning Architecture

This module describes cognitive and learning-related characteristics relevant to professional activity.

Potential dimensions include:
- Analytical reasoning.
- Critical thinking.
- Systems thinking.
- Abstract reasoning.
- Creative thinking.
- Problem framing.
- Decision-making.
- Pattern recognition.
- Learning agility.
- Metacognition.
- Information processing preferences.
- Knowledge acquisition and integration.

Each characteristic must have an identifiable source and evidence status.

Possible sources:
- Self-description.
- Structured assessment.
- Observed performance.
- Practical tasks.
- Longitudinal evidence.
- Independent evaluation.

ARPI must not treat cognitive characteristics as directly established facts without appropriate evidence.

Assessment results must include relevant information about the assessment method, date, context, limitations, and interpretation.

## Module 4. Capabilities and Competencies

This module describes what an individual can do and under what conditions.

A proposed hierarchy:

**Professional Domain → Competency → Skill → Task → Tool → Method → Evidence**

Example:

- Domain: Project Management.
- Competency: Project Planning.
- Skill: Schedule Development.
- Task: Create and maintain a project schedule.
- Tool: Project scheduling software.
- Method: Critical Path Method.
- Evidence: Verified project schedule and documented contribution.

The model must distinguish between:
- Knowing a tool.
- Using a tool.
- Performing a task with a tool.
- Solving a professional problem.
- Achieving a measurable result.

Competency descriptions should include context, expected outcomes, and evidence where available.

ARPI should support mappings to external competency frameworks, including ESCO, without requiring all users to adopt a single taxonomy.

## Module 5. Experience and Projects

This module records professional experience and project participation.

Suggested fields:

- Project ID.
- Project name.
- Industry or domain.
- Objective.
- Problem addressed.
- Individual role.
- Responsibilities.
- Tasks performed.
- Methods and tools used.
- Team and organizational context.
- Project duration.
- Deliverables.
- Outcomes.
- Evidence references.
- Contribution description.
- Verification status.

The model must distinguish individual contributions from collective project outcomes.

Where results are attributed to a team, ARPI should not automatically attribute the entire result to every participant.

Confidential projects may be represented through controlled descriptions or selectively disclosed evidence.

## Module 6. Evidence and Verification

This module defines how claims are supported and how verification is recorded.

### 6.1. Evidence Types

Possible evidence includes:

- Work samples.
- Software repositories.
- Project documentation.
- Publications.
- Research outputs.
- Professional certificates.
- Educational credentials.
- Practical task results.
- Customer confirmations.
- Employer references.
- Peer recommendations.
- Independent assessments.
- Performance records.
- Demonstrations and presentations.

### 6.2. Evidence Metadata

Suggested fields:

- Evidence ID.
- Related Claim ID.
- Evidence type.
- Description.
- Source.
- Source owner.
- Creation date.
- Verification date.
- Verification method.
- Verifier identity or organization.
- Verification status.
- Verification scope.
- Expiration date, where applicable.
- Access permissions.
- Integrity information or digital signature, where supported.

### 6.3. Verification Statuses

Proposed statuses:

1. **Self-Declared** — provided by the individual without independent verification.
2. **Source-Verified** — checked against an identifiable source.
3. **Independently Verified** — examined by an independent qualified party or process.
4. **Disputed** — challenged or subject to unresolved disagreement.
5. **Expired** — no longer valid for the stated purpose or time period.
6. **Unverified** — verification has not been performed.

Verification status should not be confused with competence level.

For example, a certificate may be authentic and independently verified, but its existence alone does not prove current practical competence.

### 6.4. Verification Scope

Every verification record should state what was actually checked.

Examples:
- The repository exists.
- The individual has access to the repository.
- The individual authored specific code.
- The individual contributed to a project.
- The deliverable meets defined technical requirements.
- The individual demonstrated a skill in a practical assessment.

A verification process must not imply broader validation than it performed.

## Module 7. Performance and Achievements

This module represents demonstrated results and professional achievements.

Possible information:
- Key Performance Indicators (KPIs).
- Objectives and Key Results (OKRs).
- Project outcomes.
- Economic impact.
- Productivity improvements.
- Cost reduction.
- Quality improvements.
- Delivery performance.
- Customer feedback.
- Awards and recognition.
- Publications and contributions.

Performance claims should include:
- Measurement context.
- Time period.
- Baseline, where available.
- Measurement method.
- Source.
- Individual contribution.
- Verification status.

ARPI should distinguish measured results from estimated or self-reported outcomes.

## Module 8. Learning and Development

This module records professional growth over time.

It may include:
- Formal education.
- Courses and training.
- Independent learning.
- Certifications.
- New skills.
- New knowledge domains.
- Learning projects.
- Mentoring.
- Feedback.
- Competency development.
- Changes in professional interests.
- Learning outcomes.

Learning activity and demonstrated learning outcomes must remain distinct.

Completing a course does not automatically establish competence.

## Module 9. Behavioral and Collaboration Context

This optional module describes information relevant to collaboration and professional interaction.

Possible dimensions:
- Communication preferences.
- Collaboration preferences.
- Decision-making preferences.
- Leadership approaches.
- Conflict-management preferences.
- Change-related preferences.
- Working environment preferences.
- Self-described behavioral characteristics.

Information may come from self-description, structured questionnaires, assessments, or observed behavior.

Every item must identify its source and limitations.

Behavioral information must not be treated as direct proof of competence, performance, or job suitability.

Assessment systems, including SDTEST®, may contribute optional data when the individual explicitly permits its use.

No behavioral model should become a mandatory ARPI classification system.

## Module 10. AI Interpretation and Exchange Protocol

This module defines how AI systems should interpret and exchange ARPI information.

AI systems should be able to:

- Read and parse ARPI profiles.
- Identify claims, evidence, and verification records.
- Map knowledge and capabilities to external taxonomies.
- Identify relationships between skills, tasks, projects, and outcomes.
- Compare profiles with structured requirements.
- Identify missing information and evidence gaps.
- Detect contradictions and inconsistencies.
- Explain matching results.
- Communicate uncertainty.
- Generate questions for human review.

### 10.1. Interpretation Rules

AI systems must:
- Preserve the distinction between source data and generated interpretation.
- Identify the evidence supporting each significant conclusion.
- Avoid treating missing information as proof of missing competence.
- Avoid treating self-declared claims as verified facts.
- Avoid inferring unsupported characteristics.
- Explain uncertainty and limitations.
- Respect access permissions.
- Preserve the original profile data.

### 10.2. AI-Generated Outputs

Possible outputs include:
- Capability summaries.
- Knowledge maps.
- Evidence maps.
- Competency comparisons.
- Role and task matching explanations.
- Development recommendations.
- Identified evidence gaps.
- Suggested interview questions.
- Verification requests.

AI-generated outputs should identify the system, date, relevant source version, and interpretation context where technically feasible.

AI systems must not modify source profile data without authorization.

## Module 11. Privacy, Permissions, and Access Control

ARPI must support individual control over information disclosure.

Suggested access levels:

- **Public:** Information available to anyone.
- **Restricted:** Information available to approved users or organizations.
- **Selective Disclosure:** Specific attributes or evidence shared for a defined purpose.
- **Private:** Information retained by the individual and not disclosed.

The standard should support:
- Consent records.
- Purpose-specific permissions.
- Access expiration.
- Permission withdrawal.
- Data portability.
- Correction of inaccurate information.
- Data minimization.
- Appropriate security controls.

Sensitive personal information should not be required unless it is necessary for a clearly defined and legitimate purpose.

Implementations must consider applicable data protection laws and jurisdictional requirements.

## Module 12. Versioning and Governance

ARPI profiles and specifications must support versioning.

### 12.1. Profile Versioning

A profile should identify:
- ARPI version.
- Profile version.
- Creation date.
- Last update.
- Changes, where appropriate.
- Source and evidence update history.

Changes to claims or evidence should not silently overwrite previous verification records.

### 12.2. Standard Governance

The initial specification is developed under the direction of the Founder and Originator.

As the standard matures, governance should evolve toward an independent, transparent structure involving relevant stakeholders.

Potential participants:
- Individuals.
- Employers.
- Academic institutions.
- AI and technology developers.
- Professional associations.
- Verification providers.
- Researchers.
- Independent auditors.

A future ARPI Foundation or Consortium may oversee:
- Specification maintenance.
- Version management.
- Working groups.
- Public consultation.
- Technical interoperability.
- Conformance requirements.
- Trademark and certification policies, where applicable.

Governance authority and authorship are distinct and must be documented separately.

---

# 5. Data Representation and Interoperability

## 5.1. Design Approach

ARPI should use established machine-readable technologies rather than inventing an isolated data ecosystem.

Potential technologies include:

**JSON Schema:** Validation of profile structures and data constraints.

**JSON-LD:** Representation of structured information and semantic relationships.

**Knowledge Graphs:** Representation of relationships between knowledge, competencies, tasks, projects, and evidence.

**W3C Verifiable Credentials:** Cryptographically verifiable claims issued by identifiable entities.

**Decentralized Identifiers (DIDs):** Potential mechanisms for decentralized identification, where justified by implementation requirements.

**ESCO:** Mapping of skills, occupations, and qualifications to an established European classification.

**European Learning Model:** Interoperable representation of learning opportunities and achievements.

**Open Badges:** Digital representation of learning achievements and credentials.

The selection of technologies must be justified by practical interoperability, security, usability, and adoption requirements.

ARPI should not require blockchain or decentralized identity technologies where simpler mechanisms are sufficient.

## 5.2. Conceptual Data Structure

The following example illustrates a simplified ARPI profile structure. It is not a final JSON Schema.

```json
{
  "arpi": {
    "standard_version": "0.1",
    "profile_id": "arpi:example:001",
    "profile_version": "1.0",
    "last_updated": "2026-12-01"
  },
  "identity": {
    "display_name": "Example Professional",
    "professional_domains": [
      "Project Management",
      "Organizational Development"
    ],
    "languages": [
      {
        "language": "English",
        "proficiency": "Professional"
      }
    ]
  },
  "knowledge": [
    {
      "domain": "Project Management",
      "concepts": [
        "Project Planning",
        "Risk Management"
      ],
      "status": "Self-Declared"
    }
  ],
  "capabilities": [
    {
      "competency": "Project Planning",
      "skills": [
        "Schedule Development",
        "Resource Planning"
      ],
      "evidence_refs": [
        "evidence-001"
      ]
    }
  ],
  "experience": [
    {
      "project_id": "project-001",
      "role": "Project Manager",
      "description": "Example project contribution",
      "evidence_refs": [
        "evidence-001"
      ]
    }
  ],
  "evidence": [
    {
      "evidence_id": "evidence-001",
      "type": "Project Documentation",
      "verification_status": "Source-Verified",
      "verification_scope": "Document existence and source authenticity"
    }
  ],
  "access_control": {
    "default_visibility": "Restricted"
  }
}
```

This example is illustrative. Field names, mandatory properties, data types, validation rules, identifiers, and formal schemas require further technical development and testing.

## 5.3. Interoperability Requirements

An ARPI implementation should aim to:
- Export profiles in documented machine-readable formats.
- Import compatible external records.
- Preserve original source references.
- Map external taxonomies without losing original terminology.
- Identify unsupported fields.
- Preserve verification metadata.
- Support different AI systems without dependence on one provider.
- Document transformations and data loss.

---

# 6. Relationship Between ARPI and ARJTS

ARPI represents the professional identity and capabilities of an individual.

ARJTS represents the requirements and conditions of an organizational opportunity.

They form complementary components of an AI-readable professional matching process.

### ARPI describes:
- Who the professional is in a professional context.
- What the professional knows.
- What the professional can do.
- What experience the professional has.
- What outcomes have been achieved.
- What evidence supports the claims.
- What limitations or uncertainties exist.

### ARJTS describes:
- Organizational objectives.
- Required outcomes.
- Tasks and responsibilities.
- Required competencies and skills.
- Required evidence or qualifications.
- Available resources.
- Budget and compensation.
- Working conditions.
- Constraints and dependencies.
- Evaluation criteria.

Together, ARPI and ARJTS can enable AI systems to compare requirements with evidence-supported capabilities.

A matching result should explain:
- Relevant capabilities.
- Supporting evidence.
- Missing or insufficient evidence.
- Uncertainties.
- Contextual limitations.
- Potential development requirements.

Matching must not be represented as an absolute judgment of a person's value or suitability.

---

# 7. Recruitment as a Tender (RaaT)

ARPI and ARJTS may support a new recruitment model: **Recruitment as a Tender**.

In this model, recruitment becomes a transparent, two-sided process.

1. An employer publishes an ARJTS opportunity.
2. Candidates review requirements and conditions.
3. Candidates submit relevant ARPI information and evidence.
4. AI analyzes the relationship between requirements and demonstrated capabilities.
5. Both sides receive explanations of the evaluation.
6. Candidates and employers can ask questions, negotiate, and make independent decisions.
7. Humans remain accountable for final employment or contracting decisions.

The process should not create a race to the lowest salary or reduce candidates to numerical scores.

It should also support:
- Equal access to opportunities.
- Candidate privacy.
- Explanation and appeal mechanisms.
- Human review.
- Protection against manipulated profiles and fabricated evidence.
- Clear distinction between employment and project contracting.
- Transparent compensation and working conditions.

---

# 8. Security, Trust, and Limitations

ARPI implementations should address:

- Unauthorized access.
- Identity impersonation.
- Fabricated credentials.
- Manipulated portfolios.
- False authorship claims.
- Altered evidence.
- Unauthorized AI profiling.
- Data leakage.
- Misinterpretation of assessment results.
- Discriminatory inference.
- Excessive reliance on automated decisions.

The standard should distinguish between data integrity, source authenticity, identity verification, claim verification, and competence assessment.

These are different assurance properties and should not be conflated.

ARPI cannot guarantee the truth of every claim or the quality of every implementation. It provides a structured framework for representing information and making verification processes more transparent.

---

# 9. Implementation Strategy

ARPI should be developed incrementally.

### Phase 1 — Concept and Core Specification

- Publish the concept paper.
- Define terminology and principles.
- Develop the initial profile architecture.
- Define claims and evidence metadata.
- Publish illustrative examples.

### Phase 2 — Technical Specification

- Develop formal JSON Schemas.
- Define JSON-LD contexts where appropriate.
- Establish identifier and versioning rules.
- Define verification metadata.
- Test data portability and interoperability.

### Phase 3 — Prototype

- Build an ARPI profile demonstrator.
- Support profile creation and export.
- Integrate evidence references.
- Test AI interpretation.
- Demonstrate matching against structured requirements.

### Phase 4 — Pilot Projects

- Engage individuals and employers.
- Test real recruitment and project-matching scenarios.
- Evaluate usability, fairness, privacy, and evidence quality.
- Collect feedback from independent participants.
- Revise the specification.

### Phase 5 — Governance and Adoption

- Establish open contribution procedures.
- Form technical and domain working groups.
- Publish governance and licensing rules.
- Consider an independent ARPI Foundation or Consortium.
- Develop conformance testing and certification policies only when justified by demonstrated demand.

---

# 10. Open Issues for Further Development

The following issues are not fully resolved in Draft v0.1:

1. The formal identity and identifier model.
2. Mandatory versus optional profile attributes.
3. The formal JSON Schema structure.
4. JSON-LD vocabulary and context definitions.
5. Mapping to ESCO and other competency frameworks.
6. Evidence authenticity and verification levels.
7. Independent verifier requirements.
8. Digital signatures and credential integration.
9. Selective disclosure and consent protocols.
10. AI interpretation and explainability requirements.
11. Data retention and deletion policies.
12. Conformance testing.
13. Licensing and intellectual property framework.
14. Trademark and brand governance.
15. Independent governance structure.
16. Certification and conformity assessment.
17. ARJTS interoperability.
18. Practical pilot design and evaluation criteria.

These issues should be resolved through documented design decisions, technical testing, expert review, and practical implementation.

---

# 11. Conformance Concept

An implementation may claim ARPI compatibility only to the extent that it meets documented requirements of the relevant specification version.

Future versions should define:
- Mandatory data structures.
- Optional extensions.
- Validation rules.
- Evidence metadata requirements.
- Version compatibility.
- Exchange requirements.
- Privacy and access-control expectations.
- Conformance test procedures.

Until formal conformance requirements and testing procedures exist, no implementation should claim ARPI certification.

---

# 12. Conclusion

Professional identity is becoming an important component of the interaction between individuals, organizations, educational institutions, and AI systems.

Existing representations of professional experience and qualifications are fragmented and often difficult to interpret consistently.

ARPI proposes a common, open structure for representing professional identity through knowledge, capabilities, experience, achievements, and supporting evidence.

Its fundamental objective is not to create another CV format or a proprietary talent-scoring system.

It is to establish an interoperable foundation through which individuals can manage and exchange professional identity information, organizations can describe their needs, and AI systems can interpret the relationship between requirements and evidence more transparently.

The long-term success of ARPI depends on technical interoperability, evidence quality, individual control, independent participation, practical usefulness, and adoption by organizations beyond its original contributors.

**ARPI is intended to be an open standard developed for an ecosystem—not a closed product controlled by a single platform.**

---

# Document History

| Version | Date | Status | Description |
|---|---|---|---|
| 0.1 | December 2026 | Initial Draft | Initial conceptual and architectural specification |

**Founder and Originator:** Valerii Kosenko

**Principal Author:** Valerii Kosenko

**Contributors:** To be documented according to actual contributions.

**Governance:** Not yet established.

**Standard Status:** Proposed open standard. Not formally adopted, certified, or internationally recognized.

**Feedback and Contributions:** To be established through the official ARPI project channels.

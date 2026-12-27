# ARPI — AI-Readable Professional Identity

## An Open, Interoperable Standard for Representing, Verifying, and Exchanging Professional Identity Information

**Founder and Originator:** [Valerii Kosenko](https://www.linkedin.com/in/valeriikosenko/)  
**Principal Author:** [Valerii Kosenko](https://www.linkedin.com/in/valeriikosenko/)  
**Version:** 0.2  
**Status:** Draft for Review  
**Document Type:** Conceptual and Architectural Specification  
**Date:** December 2026

---

# 1. Introduction

## 1.1. Background

Professional identity is traditionally represented through fragmented documents and systems: CVs, résumés, diplomas, certificates, professional profiles, portfolios, project records, recommendations, and employment histories.

These representations are often difficult to compare, verify, exchange, and interpret consistently. Their structures are primarily designed for human readers rather than automated information systems.

The increasing use of artificial intelligence in recruitment, education, professional development, and organizational management creates a need for structured and interoperable representations of professional identity.

AI systems need more than lists of job titles, skills, and qualifications. They need to understand the relationships between:

- A person's professional identity and context.
- Knowledge and its structure.
- Capabilities, competencies, and skills.
- Tasks, tools, and methods.
- Experience and project contributions.
- Achievements and measurable outcomes.
- Claims and supporting evidence.
- Verification methods and their limitations.
- Learning and professional development.
- Contextual conditions in which capabilities are demonstrated.

ARPI proposes a common structure for representing these elements in formats that can be interpreted and exchanged by different AI systems and digital platforms.

## 1.2. Purpose

AI-Readable Professional Identity (ARPI) is a proposed open, interoperable standard for representing, verifying, managing, and exchanging professional identity information in formats readable by AI systems.

Its purpose is to enable individuals and organizations to create structured, evidence-aware professional profiles without depending on a single platform, proprietary assessment methodology, or AI provider.

ARPI aims to support:

- Skills-based recruitment.
- Professional capability assessment.
- Talent discovery and matching.
- Career development and mobility.
- Project-based collaboration.
- Professional learning.
- Organizational capability analysis.
- AI-supported workforce planning.
- Portable professional identity.
- Evidence-informed professional decisions.

ARPI is intended to provide an infrastructure layer for professional identity information rather than another proprietary CV format or talent-scoring platform.

## 1.3. Scope

ARPI defines a conceptual and architectural framework for representing professional identity and its supporting information.

Its architecture comprises twelve interconnected modules:

1. Identity and Professional Context.
2. Knowledge Architecture.
3. Cognitive and Learning Architecture.
4. Capabilities, Competencies, Skills, Tasks, Tools, and Methods.
5. Experience and Projects.
6. Evidence and Verification.
7. Performance and Achievements.
8. Learning and Development.
9. Behavioral and Collaboration Context.
10. AI Interpretation and Information Exchange.
11. Privacy and Access Control.
12. Versioning and Governance.

ARPI does not prescribe:

- A single career model.
- A single recruitment methodology.
- A personality theory.
- A universal competency taxonomy.
- A specific educational system.
- A particular AI model or provider.
- A mandatory identity technology.
- A universal method of measuring professional performance.

ARPI does not guarantee that a person is competent merely because a profile is complete, contains credentials, or includes verified records.

## 1.4. Scope Boundaries

ARPI distinguishes between:

**Professional identity representation:** Structured information about an individual's professional context, knowledge, capabilities, experience, and achievements.

**Evidence representation:** Information about sources and artifacts that support or challenge professional claims.

**Verification:** Documented procedures for checking specific properties of claims or evidence.

**Assessment:** Evaluation of capabilities or performance against defined criteria.

**AI interpretation:** Machine-assisted processing and interpretation of professional identity information.

These activities are related but are not interchangeable.

ARPI provides a framework for representing their results and relationships. It does not automatically validate every claim or establish professional competence.

## 1.5. Intended Users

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
- Public and private institutions developing skills-based systems.

## 1.6. Status of This Document

This document is a conceptual and architectural draft.

It defines the proposed scope, principles, terminology, and architecture of ARPI.

It is not yet a complete technical specification.

Machine-readable schemas, formal conformance requirements, detailed exchange protocols, validation rules, and implementation profiles require further development, review, and testing.

The term "standard" refers to the proposed standard under development. It does not imply formal adoption, certification, regulatory approval, or international recognition.

## 1.7. Interpretation of Requirement Language

This document is primarily conceptual and architectural.

The terms MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are used to communicate design intent.

Unless a later normative specification explicitly defines their conformance meaning, these terms do not constitute a complete set of testable implementation requirements in Draft v0.2.

Future normative specifications should establish:

- Requirement identifiers.
- Mandatory and optional properties.
- Conformance levels.
- Validation procedures.
- Implementation obligations.
- Compatibility requirements.
- Test methods.

---

# 2. Terminology and Definitions

The following definitions establish the conceptual vocabulary of ARPI.

## 2.1. Professional Identity

A structured representation of an individual's professional context, knowledge, capabilities, experience, achievements, and supporting information.

Professional identity is not limited to employment history or formal qualifications.

## 2.2. ARPI Profile

A machine-readable collection of professional identity information structured according to the ARPI architecture.

An ARPI Profile may contain information from multiple sources, with different origins, verification states, and disclosure permissions.

## 2.3. Person Identifier

An identifier used to refer to an individual within a defined identity or organizational context.

A Person Identifier is distinct from an ARPI Profile ID.

## 2.4. ARPI Profile ID

An identifier assigned to a particular professional identity profile.

It identifies the profile record rather than establishing the legal identity of the individual.

## 2.5. Claim

A statement about an individual's knowledge, capability, competency, qualification, experience, contribution, or achievement.

Claims may be self-declared, externally asserted, assessed, or supported by evidence.

A claim is not automatically true because it appears in an ARPI Profile.

## 2.6. Evidence

An information source, record, artifact, observation, or other material used to support or challenge a claim.

Examples include:

- Project documentation.
- Work products.
- Publications.
- Credentials.
- Performance records.
- Employer confirmations.
- Client references.
- Demonstrations.
- Structured assessments.
- Verified activity records.

Evidence must be interpreted in relation to the claim it is intended to support.

## 2.7. Evidence Provenance

Information describing the origin, authorship, ownership or control, creation context, transmission history, and transformations of evidence.

Provenance supports transparency but does not automatically establish authenticity or quality.

## 2.8. Verification

A documented process for examining one or more specific properties of a claim, evidence item, source, or record.

Verification must identify its scope, method, responsible party, date, and limitations.

## 2.9. Verification Record

A structured record describing a verification activity and its result.

A Verification Record must not imply that properties outside its documented scope have been verified.

## 2.10. Assessment

A structured evaluation of knowledge, capabilities, skills, performance, or other defined characteristics against stated criteria.

An assessment may use tests, observations, work samples, interviews, simulations, or other methods.

Assessment results depend on the method, context, criteria, and limitations of the assessment.

## 2.11. Capability

The potential or demonstrated ability to perform an activity or achieve an outcome under specified conditions.

Capability may be inferred from multiple sources, but the basis and uncertainty of such inference must remain transparent.

## 2.12. Competency

An integrated ability to apply knowledge, skills, judgment, and other relevant resources to achieve an intended result in a particular context.

## 2.13. Skill

A specific learned ability to perform an activity or task.

## 2.14. Knowledge

Information, concepts, principles, relationships, and understanding that an individual has acquired or developed.

Access to information does not automatically demonstrate understanding or application.

## 2.15. Qualification

A formally or informally recognized result of learning or achievement, issued or recognized by an identified organization or authority.

The meaning and recognition of a qualification depend on its issuer, jurisdiction, framework, and context.

## 2.16. Credential

A digital or physical representation of an assertion about an individual, such as a qualification, achievement, authorization, or professional status.

A credential may be digitally signed or otherwise verifiable, but its existence does not automatically establish competence for every professional context.

## 2.17. Task

An identifiable unit of work with a defined objective, expected outcome, and relevant conditions.

## 2.18. Method

A defined approach, procedure, or technique used to perform work or achieve an outcome.

## 2.19. Tool

A physical or digital instrument, technology, application, or resource used to perform an activity.

## 2.20. Experience

A record of an individual's participation in professional, educational, research, volunteer, or other relevant activities.

Experience records should identify the context, period, role, responsibilities, and contribution where available.

## 2.21. Achievement

A documented outcome or result associated with an individual's activity or contribution.

An achievement should distinguish individual contribution from team or organizational outcomes.

## 2.22. Professional Context

The conditions and circumstances in which a person applies knowledge and capabilities.

Context may include sector, organization, role, task complexity, resources, constraints, team structure, and environmental conditions.

## 2.23. AI Interpretation

Machine-assisted processing of ARPI information, including extraction, classification, mapping, comparison, assessment support, inference, matching, and recommendation.

## 2.24. Verification Scope

The precise property or properties examined during a verification process.

## 2.25. Proficiency

A description of the demonstrated or assessed level of ability in a defined skill or competency, using an identified scale and method.

Proficiency levels must not be treated as universally comparable unless the underlying frameworks and assessment methods are demonstrably aligned.

## 2.26. ARJTS

AI-Readable Job & Task Specification, a complementary standard for describing organizational requirements, tasks, expected outcomes, resources, and working conditions.

## 2.27. Conformance

The degree to which an implementation satisfies formally defined requirements of a specified ARPI version and conformance profile.

## 2.28. Interoperability

The ability of different systems to exchange, interpret, and use information consistently while preserving its meaning, provenance, and relevant limitations.

---

# 3. Core Principles

## 3.1. Individual Control

Individuals should retain meaningful control over access to and sharing of their professional identity information.

They should be able to:

- Create and maintain their profiles.
- Correct inaccurate information.
- Export their information.
- Share selected information with authorized parties.
- Review access permissions.
- Withdraw permissions where applicable.
- Decide which information is public, restricted, or selectively disclosed.

This principle concerns control, consent, and portability. It does not make a universal legal determination about ownership of data, records, or intellectual property.

The standard must not require individuals to publish their complete professional identity.

## 3.2. Evidence-Based Representation

Professional claims should be distinguishable from the evidence supporting them.

A profile may contain self-declared information, but its origin and verification state must be transparent.

The existence of an artifact does not automatically prove:

- Its authenticity.
- Its authorship.
- The individual's contribution.
- The quality of the work.
- The relevance of the work.
- The level of competence demonstrated.
- The individual's current proficiency.

## 3.3. Separation of Claims, Evidence, and Verification

ARPI must preserve the distinction between:

- What an individual claims.
- What another party asserts.
- What evidence is available.
- Where the evidence originated.
- What properties have been checked.
- Who or what performed verification.
- Which methods were used.
- What remains uncertain or disputed.

Verification must not imply more than the verification process actually establishes.

## 3.4. Interoperability

ARPI should be usable across platforms, AI systems, organizations, and jurisdictions.

It should reuse established data formats, vocabularies, and identity technologies where appropriate.

Interoperability must preserve meaning, provenance, and uncertainty rather than merely transfer field values.

## 3.5. Transparency of AI Interpretation

AI-generated interpretations must be distinguishable from original profile data.

AI systems should identify, where applicable:

- Source information.
- Processing operations.
- Interpretation methods.
- Assumptions.
- Uncertainty.
- Missing evidence.
- Contradictions.
- Limitations.
- Generated recommendations.

AI-generated information must not silently overwrite original claims or evidence.

## 3.6. Privacy by Design

ARPI should support:

- Data minimization.
- Purpose limitation.
- Consent-based sharing.
- Selective disclosure.
- Access control.
- Appropriate retention.
- Secure information exchange.
- Privacy-preserving verification where feasible.

## 3.7. Non-Discrimination and Accessibility

ARPI must not prescribe discriminatory classifications or unsupported assumptions about professional suitability.

Information should be evaluated in relation to relevant tasks and requirements rather than used as an unrestricted proxy for personal worth or potential.

Implementations should consider accessibility, language differences, alternative career paths, and unequal access to formal credentials or assessment opportunities.

## 3.8. Human Accountability

AI may support professional assessment and matching, but consequential decisions concerning employment, education, or access to opportunities require appropriate human accountability.

Individuals should have access to meaningful explanations and appropriate review or appeal mechanisms where consequential decisions rely on ARPI information.

## 3.9. Contextual Interpretation

Capabilities and performance must be interpreted in relation to the conditions under which they were demonstrated.

The same individual may perform differently depending on:

- Task complexity.
- Available resources.
- Time constraints.
- Organizational environment.
- Team composition.
- Authority and responsibility.
- External conditions.

ARPI should avoid presenting context-dependent performance as an unconditional or permanent personal characteristic.

## 3.10. Absence of Evidence Is Not Evidence of Absence

The absence of a credential, record, assessment, or supporting artifact does not establish the absence of a capability.

An implementation must distinguish:

- No evidence available.
- Evidence not requested.
- Evidence not disclosed.
- Evidence not yet verified.
- Evidence insufficient for a particular claim.
- Evidence contradicting a claim.

Missing information must not automatically be interpreted as a negative assessment.

## 3.11. Technology Neutrality

ARPI should not require the use of a particular AI provider, database, blockchain, decentralized identity system, credential technology, or assessment platform.

Technology choices should be justified by interoperability, security, privacy, usability, and practical requirements.

## 3.12. Separation of Standard and Commercial Services

The ARPI standard should remain independent of commercial platforms and service providers.

Organizations may develop products, assessments, verification services, and applications using ARPI, subject to the applicable specification and licensing conditions.

No single provider should be treated as the exclusive source of professional identity verification or assessment.

---

# 4. ARPI Architecture

ARPI is organized into twelve interconnected modules.

The modules describe information domains and their relationships. They are not necessarily twelve separate software components.

## Module 1. Identity and Professional Context

This module describes the identity reference and professional context of an individual.

Suggested information includes:

- ARPI Profile ID.
- Profile version.
- Person Identifier references, where applicable.
- Display name or approved pseudonym.
- Professional domains.
- Current and previous professional roles.
- Career context.
- Languages and declared proficiency.
- Geographic and work-location preferences.
- Availability.
- Professional interests.
- Profile creation date.
- Last update.
- Access and disclosure settings.

### Identity Separation

The following identifiers must be conceptually distinct:

1. Person Identifier — refers to an individual within a defined context.
2. ARPI Profile ID — identifies a professional profile record.
3. Claim ID — identifies an individual professional assertion.
4. Evidence ID — identifies an evidence record.
5. Verification Record ID — identifies a verification activity.
6. Credential ID — identifies an external or internal credential.

An ARPI Profile ID must not automatically be interpreted as a verified legal identity.

Identity verification and professional competence verification are separate processes.

The profile should support pseudonymous and privacy-preserving use where appropriate.

## Module 2. Knowledge Architecture

This module describes the structure and organization of an individual's knowledge.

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

Knowledge claims should be linked to supporting evidence or assessment records where available.

## Module 3. Cognitive and Learning Architecture

This module describes information relevant to cognitive processes and learning-related characteristics.

It may include:

- Learning preferences.
- Declared learning strategies.
- Problem-solving approaches.
- Information-processing preferences.
- Metacognitive practices.
- Learning progress.
- Demonstrated learning outcomes.
- Relevant assessment information.

This module is optional.

Cognitive and learning information must not be treated as proof of competence, intelligence, professional potential, or job suitability.

Assessment results must identify:

- Assessment provider.
- Assessment method.
- Assessment date.
- Scope.
- Context.
- Limitations.
- Interpretation status.

ARPI should not prescribe a single cognitive model or psychological theory.

Sensitive cognitive or psychological information requires appropriate protection and consent.

## Module 4. Capabilities, Competencies, Skills, Tasks, Tools, and Methods

This module describes professional capabilities and the resources and activities associated with their demonstration.

It should support relationships between:

- Knowledge.
- Capabilities.
- Competencies.
- Skills.
- Tasks.
- Tools.
- Methods.
- Outcomes.
- Evidence.

These elements should not be treated as one mandatory linear hierarchy.

For example:

- A competency may involve several skills.
- A task may require several competencies.
- A skill may be used across multiple tasks.
- A tool may support different skills.
- A method may be applied through different tools.
- A single outcome may depend on several individuals and resources.

### Capability Representation

A capability record may include:

- Capability identifier.
- Name.
- Description.
- Related knowledge.
- Related competencies.
- Related skills.
- Relevant tasks.
- Tools and methods.
- Context.
- Proficiency information, if available.
- Supporting claims.
- Evidence references.
- Assessment references.
- Last demonstrated date.

### Proficiency

Proficiency may be represented through:

- Self-assessment.
- Third-party assessment.
- Demonstrated performance.
- Formal qualification.
- Repeated professional application.

The source and assessment method must be identifiable.

ARPI should not impose a universal proficiency scale without evidence that the scale is meaningful across domains and contexts.

## Module 5. Experience and Projects

This module describes professional and other relevant experience.

It may include:

- Project identifier.
- Organization or client reference.
- Project description.
- Period.
- Role.
- Responsibilities.
- Tasks performed.
- Team context.
- Resources available.
- Constraints.
- Deliverables.
- Individual contributions.
- Outcomes.
- Supporting evidence.

### Individual and Team Contribution

ARPI should distinguish:

- Individual work.
- Shared work.
- Team outcomes.
- Organizational outcomes.
- External contributions.
- Unattributed outcomes.

A project result must not automatically be attributed in full to every participant.

Where possible, contribution records should describe the individual's actual role and the available basis for attribution.

Confidential projects may be represented through restricted metadata or appropriately redacted evidence.

## Module 6. Evidence and Verification

This module is central to ARPI.

It provides a structured way to represent claims, evidence, provenance, verification activities, and their limitations.

### 6.1. Claim–Evidence–Verification Model

The fundamental relationship is:

**Claim → Evidence → Verification Record**

A claim may be supported by zero, one, or multiple evidence items.

An evidence item may support multiple claims.

A verification record describes a specific verification activity and its scope.

A verification record must not automatically change the original claim into an established fact.

### 6.2. Claim Information

A claim may include:

- Claim ID.
- Subject reference.
- Claim type.
- Claim statement.
- Related competency or experience.
- Claim origin.
- Creation date.
- Relevant period.
- Context.
- Evidence references.
- Current claim status.
- Limitations or qualifications.

### 6.3. Evidence Information

An evidence record may include:

- Evidence ID.
- Evidence type.
- Title or description.
- Source reference.
- Issuer or creator.
- Creation date.
- Relevant period.
- Provenance information.
- Integrity information, where available.
- Related claims.
- Access restrictions.
- Retention information.
- Verification references.

Evidence may be a document, digital credential, work sample, project record, structured observation, or other relevant information.

### 6.4. Verification Information

A verification record may include:

- Verification Record ID.
- Verified claim or evidence reference.
- Responsible verifier.
- Verification method.
- Verification date.
- Verification scope.
- Result.
- Supporting references.
- Limitations.
- Expiration or review date, where applicable.

### 6.5. Separate Status Dimensions

ARPI should not combine claim origin, evidence status, verification status, and dispute status into a single status field.

They represent different dimensions.

**Claim origin:**

- Self-Declared.
- Third-Party Asserted.
- System-Generated.
- Imported.
- Other documented origin.

**Evidence status:**

- Available.
- Unavailable.
- Restricted.
- Withdrawn.
- Expired.
- Superseded.

**Verification status:**

- Not Verified.
- Verification Pending.
- Source Verified.
- Authenticity Verified.
- Scope Verified.
- Partially Verified.
- Verification Failed.
- Verification Expired.

These are illustrative values. Formal definitions and permitted transitions require further technical development.

**Dispute status:**

- Not Disputed.
- Disputed.
- Under Review.
- Resolved.
- Unresolved.

These dimensions must remain separate.

For example, a self-declared claim may have source-verified evidence and still be disputed regarding the individual's contribution.

### 6.6. Verification Scope

Verification must specify what has actually been checked.

Examples:

- Document existence.
- Issuer authenticity.
- Digital signature validity.
- Source authenticity.
- Date or period.
- Identity of the document holder.
- Authorship.
- Individual contribution.
- Completeness.
- Relevance to a claim.

Verification of document authenticity does not automatically verify the truth of every statement contained in the document.

Verification of authorship does not automatically establish the quality of the work.

Verification of a qualification does not automatically establish current professional proficiency.

### 6.7. Independent Verification

Where independent verification is used, the verifier's identity, competence, relationship to the subject, and potential conflicts of interest should be disclosed where appropriate.

ARPI should not assume that every verifier is independent or impartial.

### 6.8. Evidence Quality

Evidence may be evaluated according to:

- Authenticity.
- Relevance.
- Reliability.
- Recency.
- Completeness.
- Directness.
- Context.
- Independence.
- Consistency with other evidence.

These characteristics should be represented transparently rather than collapsed into an unexplained universal evidence score.

## Module 7. Performance and Achievements

This module describes outcomes associated with professional activity.

It may include:

- Achievement identifier.
- Description.
- Intended outcome.
- Actual outcome.
- Performance indicators.
- Measurement method.
- Measurement period.
- Baseline.
- Result.
- Individual contribution.
- Team contribution.
- External conditions.
- Supporting evidence.
- Verification references.

Performance results should be interpreted in context.

An outcome may depend on factors outside the individual's control.

ARPI should distinguish:

- Activity from outcome.
- Output from impact.
- Individual contribution from team results.
- Measured performance from subjective evaluation.
- Correlation from causation.

A reported improvement does not establish that an individual's actions caused the improvement unless the causal relationship has been adequately examined.

## Module 8. Learning and Development

This module describes an individual's learning activities and development over time.

It may include:

- Learning objectives.
- Courses and programs.
- Qualifications.
- Training activities.
- Self-directed learning.
- Mentoring.
- Practical exercises.
- Demonstrated learning outcomes.
- Development plans.
- Updated competencies.
- Learning evidence.

ARPI should distinguish participation from successful completion and completion from demonstrated capability.

A certificate of attendance does not automatically establish competence.

Learning records should preserve the source, date, scope, and nature of the learning activity.

## Module 9. Behavioral and Collaboration Context

This module describes optional information relevant to professional interaction and collaboration.

It may include:

- Self-described collaboration preferences.
- Communication preferences.
- Preferred working conditions.
- Team interaction experiences.
- Conflict-resolution approaches.
- Self-reported behavioral patterns.
- Relevant assessment results.

This module is optional and context-dependent.

Behavioral information must not be treated as proof of competence, intelligence, character, or job suitability.

Assessment results must identify their methodology, source, date, scope, limitations, and interpretation.

No particular behavioral model or assessment provider is mandatory within ARPI.

Behavioral information must not be used as an unrestricted substitute for demonstrated professional capabilities.

Sensitive information requires appropriate consent, access controls, and purpose limitation.

## Module 10. AI Interpretation and Information Exchange

This module defines the conceptual requirements for AI systems that consume, transform, interpret, or exchange ARPI information.

### 10.1. AI Processing Categories

ARPI should distinguish between the following operations:

**Extraction:** Retrieving information from documents, records, or other sources.

**Classification:** Assigning information to defined categories or taxonomies.

**Mapping:** Relating information to external frameworks, vocabularies, or competency models.

**Assessment Support:** Assisting the evaluation of claims or capabilities against defined criteria.

**Inference:** Producing conclusions that are not explicitly stated in the source information.

**Comparison:** Comparing professional information with defined requirements.

**Matching:** Identifying relationships between professional capabilities and organizational needs.

**Recommendation:** Suggesting possible actions, opportunities, or development pathways.

These operations have different evidential requirements and risks.

An AI-generated inference must not be represented as an original claim or verified fact.

### 10.2. Traceability

AI-generated interpretations should retain references to:

- Input claims.
- Supporting evidence.
- Relevant verification records.
- Data sources.
- Processing operations.
- Applied criteria.
- Assumptions.
- Uncertainty.
- Limitations.

Where technically feasible, implementations should allow reviewers to trace significant conclusions back to the information on which they depend.

### 10.3. Uncertainty

AI systems should distinguish:

- Explicitly stated information.
- Verified information.
- Self-declared information.
- Inferred information.
- Missing information.
- Conflicting information.
- Information with uncertain provenance.

AI confidence must not be confused with evidence quality or factual truth.

### 10.4. AI-Generated Content

AI-generated profile content must be identifiable as generated or transformed information.

Original claims and evidence should remain distinguishable from AI-generated summaries, classifications, and recommendations.

AI systems should not silently modify source information.

### 10.5. Human Review

Consequential interpretations and recommendations should support appropriate human review.

Individuals should have meaningful opportunities to correct inaccurate information and challenge interpretations where appropriate.

### 10.6. No Automatic Professional Judgment

ARPI does not define a universal professional suitability score.

AI matching should explain relevant relationships between requirements, capabilities, evidence, and uncertainty.

Missing information should not automatically result in a negative suitability conclusion.

## Module 11. Privacy and Access Control

This module describes principles for managing access to professional identity information.

It may include:

- Public information.
- Private information.
- Restricted information.
- Selectively disclosed information.
- Consent records.
- Access permissions.
- Data retention rules.
- Data export.
- Correction requests.
- Revocation records.
- Audit information.

### 11.1. Data Minimization

Implementations should collect and disclose only information relevant to a defined purpose.

### 11.2. Purpose Limitation

Information shared for one purpose should not automatically be treated as available for unrelated purposes.

### 11.3. Selective Disclosure

Individuals should be able to share relevant portions of their profiles without unnecessarily exposing unrelated information.

### 11.4. Consent

Consent and access permissions should be understandable, purpose-specific, and appropriately recorded.

The withdrawal of consent should be handled according to applicable law, contractual obligations, and the capabilities of the relevant systems.

Withdrawal of access does not necessarily delete copies already lawfully received or records held by independent third parties.

### 11.5. Security

Implementations should address:

- Unauthorized access.
- Data leakage.
- Impersonation.
- Credential misuse.
- Unauthorized profiling.
- Excessive data retention.
- Insecure exchange.
- Unauthorized secondary use.

ARPI does not itself provide a complete security implementation.

## Module 12. Versioning and Governance

This module describes how ARPI information and the standard itself may evolve.

### 12.1. Standard Versioning

The ARPI standard should have an explicit version identifier.

Each version should document:

- New features.
- Changed requirements.
- Deprecated features.
- Removed features.
- Compatibility considerations.
- Migration guidance.

### 12.2. Profile Versioning

An ARPI Profile should have its own version history.

Changes to a profile must not silently overwrite previous information where historical traceability is required.

### 12.3. Evidence Versioning

Evidence records should preserve references to the specific artifact or version that was examined.

Replacing an artifact must not automatically invalidate or rewrite the historical verification record.

### 12.4. Verification Versioning

Verification records should be independently identifiable and traceable.

A later verification activity should not erase the result of an earlier activity.

### 12.5. Governance

ARPI governance is not yet established.

Future governance arrangements should address:

- Specification maintenance.
- Contribution procedures.
- Technical review.
- Version approval.
- Intellectual property.
- Licensing.
- Conflict resolution.
- Transparency.
- Community participation.
- Conformance policy.

An independent foundation or consortium may be considered when the initiative has sufficient participation and operational maturity.

No future governance authority should be assumed to exist before it is formally established.

---

# 5. Data Representation and Interoperability

## 5.1. General Approach

ARPI should use established machine-readable technologies wherever appropriate.

Potential technologies include:

- JSON.
- JSON Schema.
- JSON-LD.
- Knowledge graphs.
- W3C Verifiable Credentials.
- Decentralized Identifiers (DIDs).
- Established competency frameworks.
- Open Badges.
- European Learning Model.
- ESCO.

These technologies serve different purposes and should not be treated as interchangeable.

Their adoption should depend on demonstrated requirements and interoperability testing.

## 5.2. Conceptual Entity Model

The ARPI information model should distinguish the following entities:

- Person Reference.
- Professional Profile.
- Professional Context.
- Knowledge Record.
- Capability.
- Competency.
- Skill.
- Task.
- Tool.
- Method.
- Experience Record.
- Project.
- Achievement.
- Claim.
- Evidence.
- Evidence Source.
- Verification Record.
- Assessment Record.
- Learning Record.
- Access Permission.
- AI Interpretation.
- Version Record.

These entities should be connected through explicit relationships.

Examples:

- A profile contains claims.
- A claim concerns a capability.
- A claim references evidence.
- Evidence has provenance.
- A verification record examines a defined property.
- An experience record references a project.
- A project contains tasks and contributions.
- An achievement references outcomes and evidence.
- An AI interpretation references its source information.

The final entity model requires formalization in technical schemas.

## 5.3. Illustrative ARPI Data Structure

The following example illustrates a simplified conceptual structure.

It is not a final JSON Schema and does not define mandatory field names or validation rules.

```json
{
  "arpi": {
    "standard_version": "0.2",
    "profile_id": "arpi:example:001",
    "profile_version": "1.0",
    "last_updated": "2026-12-01"
  },
  "identity": {
    "display_name": "Example Professional",
    "professional_domains": [
      "Project Management",
      "Organizational Development"
    ]
  },
  "claims": [
    {
      "claim_id": "claim-001",
      "type": "competency",
      "statement": "Demonstrates project planning capability",
      "origin": "Self-Declared",
      "evidence_refs": [
        "evidence-001"
      ]
    }
  ],
  "capabilities": [
    {
      "capability_id": "capability-001",
      "name": "Project Planning",
      "related_skills": [
        "Schedule Development",
        "Resource Planning"
      ]
    }
  ],
  "experience": [
    {
      "project_id": "project-001",
      "role": "Project Manager",
      "description": "Example project contribution",
      "claim_refs": [
        "claim-001"
      ]
    }
  ],
  "evidence": [
    {
      "evidence_id": "evidence-001",
      "type": "Project Documentation",
      "status": "Available",
      "provenance": {
        "source": "Example Organization"
      }
    }
  ],
  "verification_records": [
    {
      "verification_id": "verification-001",
      "evidence_ref": "evidence-001",
      "verification_status": "Source Verified",
      "verification_scope": "Document existence and source authenticity"
    }
  ],
  "access_control": {
    "default_visibility": "Restricted"
  }
}
```

The example is illustrative and does not establish that the evidence proves the stated competency.

## 5.4. External Standards and Technologies

ARPI should evaluate existing technologies rather than unnecessarily reinventing them.

### JSON Schema

Potential role: validation of structured JSON data.

### JSON-LD

Potential role: expressing semantic relationships and supporting linked-data interoperability.

### W3C Verifiable Credentials

Potential role: representing digitally verifiable claims issued by identifiable parties.

A valid credential does not automatically establish the relevance or quality of the underlying claim.

### Decentralized Identifiers

Potential role: providing decentralized identifier mechanisms where justified.

DIDs should not be mandatory for every ARPI implementation.

### ESCO and Other Competency Frameworks

Potential role: mapping skills, occupations, and professional terminology to established vocabularies.

External mappings should preserve original terminology and identify mapping limitations.

### Open Badges and European Learning Model

Potential role: exchanging information about learning achievements and qualifications.

Their use should not replace ARPI's broader professional identity and evidence architecture.

## 5.5. Interoperability Requirements

Future technical specifications should address:

- Documented export formats.
- Import and transformation rules.
- Preservation of original source references.
- Mapping to external taxonomies.
- Unknown and unsupported fields.
- Evidence metadata preservation.
- Version compatibility.
- Backward compatibility.
- Data loss disclosure.
- Semantic consistency.
- Exchange security.

An implementation should not silently discard information it cannot interpret.

## 5.6. Extension Mechanisms

ARPI should support documented extensions.

Extensions should identify:

- Extension name.
- Publisher.
- Version.
- Namespace.
- Purpose.
- Dependencies.
- Compatibility requirements.

Extensions must not redefine the meaning of established core fields without an explicit specification change.

---

# 6. Relationship Between ARPI and ARJTS

ARPI and ARJTS are complementary but distinct proposed standards.

## 6.1. ARPI

ARPI describes professional identity information:

- Knowledge.
- Capabilities.
- Competencies.
- Skills.
- Experience.
- Projects.
- Achievements.
- Evidence.
- Verification.
- Learning and development.

## 6.2. ARJTS

AI-Readable Job & Task Specification describes organizational requirements:

- Organizational objectives.
- Job and project context.
- Required outcomes.
- Tasks and responsibilities.
- Required competencies.
- Required skills.
- Required qualifications, where relevant.
- Required evidence.
- Available resources.
- Budget and compensation.
- Working conditions.
- Constraints and dependencies.
- Evaluation criteria.

## 6.3. Complementary Relationship

ARPI describes the professional information of an individual.

ARJTS describes the requirements and conditions of an organizational opportunity.

Together, they may support structured comparison between professional capabilities and organizational needs.

## 6.4. Matching

A matching process should explain:

- Relevant capabilities.
- Supporting claims.
- Supporting evidence.
- Verification scope.
- Missing information.
- Uncertainty.
- Contextual limitations.
- Development requirements.
- Potential mismatches.

A matching result must not be represented as an absolute judgment of an individual's value.

ARPI and ARJTS should remain independently usable.

Neither standard should require adoption of the other.

---

# 7. Illustrative Application: Recruitment as a Tender (RaaT)

Recruitment as a Tender (RaaT) is a proposed application model that may use ARPI and ARJTS.

It is not a mandatory component of ARPI conformance.

## 7.1. Concept

RaaT describes a transparent, two-sided process in which organizations publish structured requirements and individuals respond with relevant professional identity information and evidence.

## 7.2. Illustrative Process

1. An organization publishes an ARJTS opportunity.
2. Individuals review requirements and conditions.
3. Interested candidates submit relevant ARPI information.
4. AI analyzes the relationship between requirements, claims, evidence, and uncertainty.
5. Both sides receive explanations of the analysis.
6. Both parties can ask questions and negotiate.
7. Individuals and organizations retain the right to accept or reject the opportunity.
8. Humans remain accountable for consequential decisions.

## 7.3. Principles

The model should support:

- Transparent requirements.
- Evidence-informed evaluation.
- Candidate privacy.
- Equal access to opportunities.
- Explanation and appeal mechanisms.
- Human review.
- Protection against fabricated evidence.
- Clear compensation and working conditions.
- Distinction between employment and contracting.
- Avoidance of opaque ranking and lowest-price competition.

## 7.4. Risks

Potential risks include:

- Manipulated profiles.
- Fabricated credentials.
- Biased AI interpretation.
- Discriminatory criteria.
- Strategic misrepresentation.
- Excessive collection of personal information.
- Unequal access to verification.
- Overreliance on automated recommendations.

RaaT requires separate research, validation, and governance.

---

# 8. Security, Trust, and Limitations

ARPI implementations should address the following risks:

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
- False or misleading verification claims.
- Conflicts of interest among verifiers.
- Reuse of outdated evidence.
- Context-free performance comparisons.

## 8.1. Distinct Assurance Properties

Implementations should distinguish:

1. Data integrity.
2. Source authenticity.
3. Identity verification.
4. Authorship verification.
5. Contribution verification.
6. Claim verification.
7. Competence assessment.
8. Performance evaluation.

These properties are related but not interchangeable.

## 8.2. Limitations

ARPI cannot guarantee:

- The truth of every claim.
- The quality of every piece of evidence.
- The impartiality of every verifier.
- The accuracy of every assessment.
- The correctness of every AI interpretation.
- The suitability of an individual for every professional context.

ARPI provides a structured framework for representing information and making verification processes more transparent.

The reliability of an implementation depends on its data sources, methods, security, governance, and operational practices.

---

# 9. Implementation Strategy

ARPI should be developed incrementally.

## Phase 1 — Concept and Architecture

Objectives:

- Establish the concept.
- Define terminology.
- Define core principles.
- Establish the twelve-module architecture.
- Define the Claim–Evidence–Verification model.
- Identify open technical questions.

Deliverables:

- Concept and Architecture Draft.
- Terminology.
- Conceptual entity model.
- Illustrative examples.

## Phase 2 — Technical Specification

Objectives:

- Develop formal data models.
- Define JSON Schemas.
- Define JSON-LD contexts where appropriate.
- Establish identifier rules.
- Define evidence and verification metadata.
- Establish versioning rules.
- Define interoperability requirements.

Deliverables:

- ARPI technical specification.
- ARPI JSON Schemas.
- Terminology and vocabulary definitions.
- Exchange profiles.
- Technical examples.

## Phase 3 — Prototype

Objectives:

- Demonstrate profile creation.
- Support structured claims and evidence.
- Support profile export and import.
- Demonstrate verification records.
- Test AI interpretation.
- Demonstrate comparison with ARJTS requirements.

Deliverables:

- ARPI demonstrator.
- Sample profiles.
- Sample ARJTS specifications.
- Interoperability tests.
- Documented limitations.

## Phase 4 — Pilot Projects

Objectives:

- Engage individuals and organizations.
- Test professional identity exchange.
- Evaluate evidence quality.
- Examine usability and accessibility.
- Evaluate privacy and fairness.
- Test recruitment and project-matching scenarios.

Deliverables:

- Pilot reports.
- Technical findings.
- User feedback.
- Revised specifications.
- Risk assessments.

## Phase 5 — Governance and Adoption

Objectives:

- Establish open contribution procedures.
- Form technical and domain working groups.
- Publish governance and licensing rules.
- Consider independent organizational governance.
- Develop conformance procedures when justified.

Deliverables:

- Governance framework.
- Licensing policy.
- Contribution policy.
- Conformance framework.
- Adoption strategy.

---

# 10. Open Issues for Further Development

The following issues require further design, research, and validation:

1. Formal identity and identifier model.
2. Mandatory versus optional profile attributes.
3. Formal JSON Schema architecture.
4. JSON-LD vocabulary and contexts.
5. Mapping to ESCO and other competency frameworks.
6. Claim classification and lifecycle.
7. Evidence provenance requirements.
8. Evidence quality representation.
9. Verification levels and methods.
10. Independent verifier requirements.
11. Assessment metadata.
12. Digital signatures and credential integration.
13. Selective disclosure and consent protocols.
14. AI interpretation and traceability requirements.
15. Data retention and deletion policies.
16. Backward compatibility.
17. Extension mechanisms.
18. Conformance testing.
19. Licensing and intellectual property framework.
20. Trademark and brand governance.
21. Independent governance structure.
22. Certification and conformity assessment.
23. ARJTS interoperability.
24. Practical pilot design and evaluation criteria.
25. Fairness and accessibility testing.
26. Security threat modeling.

These issues should be addressed through documented design decisions, technical testing, expert review, and practical implementation.

---

# 11. Conformance Concept

An implementation may claim conformance to ARPI only to the extent that it meets formally documented requirements of a specified ARPI version and conformance profile.

Future normative specifications should define:

- Mandatory data structures.
- Optional extensions.
- Validation rules.
- Evidence metadata requirements.
- Verification metadata requirements.
- Version compatibility.
- Exchange requirements.
- Privacy and access-control expectations.
- Security requirements.
- Conformance test procedures.

Conformance should be assessed against explicit requirements rather than general claims of compatibility.

The following concepts must remain distinct:

**Compatibility:** The ability to process or exchange specified data structures.

**Interoperability:** The ability of different implementations to exchange and interpret information consistently.

**Conformance:** Satisfaction of documented requirements for a defined specification version and profile.

Until formal conformance requirements and testing procedures exist, no implementation should claim ARPI certification.

No certification authority is currently established by this draft.

---

# 12. Conclusion

Professional identity is becoming an important component of interaction between individuals, organizations, educational institutions, and AI systems.

Existing representations of professional experience and qualifications are fragmented and often difficult to interpret consistently.

ARPI proposes an open, interoperable structure for representing professional identity through knowledge, capabilities, experience, achievements, claims, evidence, and verification records.

Its fundamental objective is not to create another CV format or proprietary talent-scoring system.

It is to establish an interoperable foundation through which:

- Individuals can manage and exchange professional identity information.
- Organizations can describe their needs and work requirements.
- Evidence can be represented with clear provenance and verification scope.
- AI systems can interpret professional information more transparently.
- Different platforms can exchange information without depending on one provider.
- Humans retain accountability for consequential decisions.

The Claim–Evidence–Verification model is central to this architecture.

A professional claim must remain distinguishable from its supporting evidence, the verification process, and any subsequent assessment or AI interpretation.

The long-term success of ARPI depends on technical interoperability, evidence quality, individual control, privacy, transparency, independent participation, practical usefulness, and adoption beyond its original contributors.

**ARPI is intended to become an open standard developed for an ecosystem, not a closed product controlled by a single platform.**

---

# Document History

| Version | Date | Status | Description |
|---|---|---|---|
| 0.1 | December 2026 | Initial Draft | Initial conceptual and architectural specification. |
| 0.2 | December 2026 | Draft for Review | Expanded terminology, clarified scope and requirement language, introduced the Claim–Evidence–Verification model, separated status dimensions, strengthened privacy and AI interpretation principles, refined architecture, and clarified the relationship with ARJTS and RaaT. |

**Founder and Originator:** [Valerii Kosenko](https://www.linkedin.com/in/valeriikosenko/)

**Principal Author:** [Valerii Kosenko](https://www.linkedin.com/in/valeriikosenko/)

**Contributors:** To be documented according to actual contributions.

**Governance:** Not yet established.

**Standard Status:** Proposed open standard under development. Not formally adopted, certified, or internationally recognized.

**Feedback and Contributions:** To be established through the official ARPI project channels.
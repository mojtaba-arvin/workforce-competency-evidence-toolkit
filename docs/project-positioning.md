# CompetencyLedger: Product Positioning and Scope

## Canonical definition

CompetencyLedger is an owner-authorized shared-package concept for versioned workforce role and skill taxonomies, competency definitions, proficiency descriptors, source-linked evidence, rubric assessment records, skills-gap analysis, and development objectives.

Its intended purpose is to make competency definitions and the evidence associated with them reusable, traceable, and interpretable over time. It is not intended to make hiring, promotion, compensation, performance, or termination decisions.

**Status:** definition and engineering-foundation stage. This document describes the authorized product direction. It does not claim that a production package, API, SDK, database, assessment engine, or consumer integration exists.

## Problem hypothesis

Role expectations and evidence of work-related capability are often represented in different systems and formats. Role descriptions, skill taxonomies, work samples, observations, learning activity, assessments, and manager feedback may use inconsistent terminology and may lose their source or historical context.

The product hypothesis is that shared, versioned competency contracts can help consuming systems connect:
- the skills and competencies expected for a role;
- the proficiency descriptors and rubrics used to discuss those expectations;
- the evidence available for a particular person and competency;
- the limitations and quality of that evidence;
- development objectives that respond to an identified gap.

This is a problem hypothesis. No user research, customer validation, market sizing, or measured outcome is recorded here.

## Intended users and consumers

Potential users and consumers may include systems that manage role definitions, workforce development, learning, assessment, or internal skills inventories. These are candidate integration contexts, not confirmed customers or adopters.

A consuming organization remains responsible for its own role model, policies, employee communications, permissions, and decisions. A planned consumer in a portfolio register is not proof of an integration or adoption. Adoption requires a named consumer maintainer, a documented interface contract, compatibility expectations, and integration tests.

The Learning & Assessment Engine retains learning-progress and assessment primitives. CompetencyLedger is intended to connect competency definitions to roles and source-linked work evidence; it does not replace the learning system.

## Domain model boundaries

### Role and skill taxonomy

Represent roles, skills, competencies, and proficiency descriptors using stable identifiers and explicit versions. Taxonomy changes must preserve historical interpretation: an assessment against an earlier version must not silently acquire the meaning of a later definition.

### Evidence

Evidence records should preserve, as appropriate:
- the referenced role, skill, competency, or proficiency descriptor;
- source identity or source reference and provenance;
- date or relevant time period;
- context and the work or activity being described;
- evidence type and recording actor;
- confidence, recency, coverage, and known limitations;
- correction, dispute, and supersession history.

Evidence should not be detached from its origin or converted into an unexplained score.

### Evidence quality

Keep these categories distinct:
- **Observed fact:** directly recorded behavior or artifact with a traceable source.
- **Self-report:** a person's own account of experience, skill, or activity.
- **Inference:** an interpretation derived from other evidence, with its method and limitations made explicit.
- **Manager judgment:** an assessment or interpretation attributed to the responsible reviewer and its context.

These categories are not interchangeable. Confidence and evidence coverage do not erase the category or provenance.

### Assessment and proficiency

An assessment record should identify the rubric and taxonomy versions, assessor context, evidence references, outcome, and limitations. It is a contextual assessment, not an immutable fact about a person's capability or potential.

### Gap analysis

A gap is a comparison between versioned role/competency expectations and the evidence available for the relevant context. The model must distinguish:
- evidence supports the expected proficiency;
- evidence suggests further development may be useful;
- evidence is insufficient, stale, disputed, or not applicable;
- the competency is not assessed.

Insufficient evidence is unknown. It must not be interpreted as lack of competence.

### Development objectives

A development objective may link a competency gap to learning resources, practice, mentoring, or other development activity and to observable outcomes. Learning activity and assessment execution remain with the appropriate consumer or Learning & Assessment Engine. CompetencyLedger stores the relationship to role and evidence context.

### Longitudinal history

Preserve versioned role definitions, competency expectations, evidence, assessment records, and corrections over time. Effective dates and supersession relationships should make it possible to reconstruct what was known and which definitions applied at a historical point.

## Fairness, correction, and contestability

The package must make evidence coverage gaps, limitations, and uncertainty visible. People affected by a record should have a defined path to understand its source, request correction, challenge an interpretation, and appeal an assessment through the responsible consuming organization.

No single universal employee score or ranking is part of the authorized scope. Missing evidence, uneven access to opportunities, or differences in documentation practices must not be treated as proof of lower competence.

## Privacy and security requirements

Before any real employee or candidate data is processed, define:
1. the specific purpose and minimum necessary data for each use case;
2. tenant isolation and purpose-bound access controls;
3. data minimization, retention, deletion, export, and correction;
4. source provenance and auditability for access and changes;
5. controls for sensitive information and potentially biased evidence;
6. transparent explanation and correction/appeal workflows;
7. separation between evidence records and consumer employment decisions.

No compliance status, legal basis, privacy architecture, or production security review is established by this repository.

## Explicit non-goals

CompetencyLedger is not:
- an HRIS, payroll, recruiting, or learning-management system;
- a universal employee or candidate score, leaderboard, or ranking engine;
- a candidate-rejection, selection, promotion, compensation, or termination recommender;
- an autonomous decision-maker for employment or educational outcomes;
- a cross-organization pool of employee/candidate personal data;
- a certification authority or a substitute for professional judgment;
- a replacement for consumer-owned access policies, workflows, or domain rules.

Consumers retain final domain decisions. The package must not automate or recommend consequential employment decisions.

## Product and implementation status

The repository is currently at definition and engineering-foundation stage. The documentation identifies the intended shared-package boundary and proposed milestones. It does not establish that the domain schemas, validation library, API, SDKs, storage, assessment workflow, privacy controls, or integrations have been implemented.

The inherited GitHub Repository Bootstrap workflows, policies, agent skills, schemas, maintenance scripts, and tests are repository engineering scaffolding. They are not CompetencyLedger product architecture or functionality.

## Proposed validation and delivery sequence

1. Validate terminology and the initial role/skill taxonomy scope with intended consumers.
2. Specify versioned role, skill, competency, and proficiency contracts.
3. Specify source-linked evidence and evidence-quality categories.
4. Specify assessment provenance, gap semantics, and unknown/insufficient evidence behavior.
5. Specify longitudinal history, corrections, disputes, and appeals.
6. Complete privacy, tenant-isolation, authorization, retention, deletion, and audit requirements.
7. Add synthetic-data examples, schema validation, and contract tests.
8. Agree consumer-specific mappings and integration tests.
9. Select implementation technology and define a release boundary from the validated contracts.

This sequence is a proposed plan, not an approved delivery schedule or production-readiness claim.

## Public description

**Short:** Versioned workforce competency definitions and source-linked evidence for skills, roles, proficiency, and development.

**Expanded:** CompetencyLedger explores reusable, versioned contracts for role and skill taxonomies, competency evidence, assessment context, skills-gap analysis, and development objectives. It is in definition and engineering-foundation work; production implementation and consumer adoption are not established.

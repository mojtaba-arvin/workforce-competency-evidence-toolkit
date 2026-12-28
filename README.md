# CompetencyLedger

**A proposed shared package for workforce competency definitions and evidence.**

CompetencyLedger is an owner-authorized package concept for representing role and skill taxonomies, competency expectations, proficiency descriptors, source-linked evidence, rubric assessments, skills gaps, and development objectives in a versioned, auditable form.

**Current status:** the repository is in definition and foundation work. The documentation and engineering scaffolding do not establish that a production package, API, SDK, database, assessment engine, or consumer integration has been implemented or released.

## Purpose

Organizations describe work through roles, skills, and competency expectations, but evidence about those competencies is often scattered across work samples, observations, assessments, learning activity, and manager feedback. CompetencyLedger is intended to provide reusable data contracts that connect those definitions to evidence over time—without becoming the system that makes employment or learning decisions.

## Intended domain capabilities

1. **Versioned role and skill taxonomy** — stable identifiers and versioned definitions for roles, skills, competencies, and proficiency descriptors. Changes must be traceable rather than silently rewriting historical meaning.
2. **Source-linked evidence** — evidence records identify their source, date, context, author or recording actor where appropriate, and the competency or descriptor they relate to. Evidence should remain traceable to its origin.
3. **Evidence-quality distinctions** — observed facts, self-reports, inferences, and manager judgments remain distinguishable. Confidence, recency, coverage, limitations, and provenance must not be collapsed into one opaque score.
4. **Rubric-based assessment records** — assessment results retain the rubric/version, assessor context, evidence references, and limitations used to reach them. An assessment record is not an immutable statement of a person's ability.
5. **Skills-gap analysis** — identify where evidence is missing, stale, insufficient, or mismatched to a role requirement. Missing evidence is **unknown**, not proof of missing competence.
6. **Development objectives** — connect an identified development need to an objective, relevant learning or practice resources, and observable outcomes. Learning-progress and assessment primitives remain with the Learning & Assessment Engine; CompetencyLedger is intended to connect competencies to roles and work evidence.
7. **Longitudinal history** — preserve changes to role definitions, competency expectations, evidence, and assessments with effective dates and version references so past decisions can be interpreted in their original context.
8. **Fairness and contestability** — expose evidence coverage gaps and limitations; support correction, explanation, and appeal workflows. Affected people must not be reduced to a universal ranking or hidden score.
9. **Privacy and employee control** — minimize personal data, restrict use to declared purposes, and define access, retention, deletion, audit, and correction before any real employee or candidate data is processed.

These are intended domain boundaries, not claims that the capabilities are already implemented.

## Shared-package boundary

CompetencyLedger is intended to publish reusable schemas, definitions, validation rules, and eventually compatible package interfaces for consuming systems. A consumer may map its own roles and evidence into the shared contracts, but retains responsibility for its own policies, user experience, access model, and final decisions.

It is not intended to become:
- an HRIS, payroll, recruiting, or learning-management system;
- a universal employee or candidate score, leaderboard, or ranking service;
- a candidate-rejection or employee-selection system;
- an autonomous decision-maker for hiring, promotion, compensation, performance ratings, or termination;
- a cross-organization pool of employee or candidate records;
- a certification authority or proof that a person is competent merely because a record exists.

Consumers retain final domain decisions. CompetencyLedger must not automate or recommend consequential employment decisions.

## Evidence and interpretation principles

- Preserve the difference between **observed fact**, **self-report**, **inference**, and **manager judgment**.
- Store source and context so an evidence item can be reviewed and corrected.
- Treat missing, stale, disputed, or low-coverage evidence as a limitation, not a negative competency judgment.
- Keep rubric and taxonomy versions with every assessment so historical records remain interpretable.
- Do not turn evidence volume, recency, or confidence into a universal score without an explicitly justified and reviewed domain contract.
- Make explanations and correction/appeal paths part of the domain design, not optional presentation features.

## Privacy, security, and fairness

Before real personal data is used, the project must define:
- the purpose and minimum necessary data for each supported use case;
- tenant isolation and purpose-bound authorization;
- data minimization, retention, deletion, export, and correction;
- provenance and access auditing for evidence and assessment records;
- how sensitive or potentially biased evidence is identified and challenged;
- how people can understand, correct, and appeal inaccurate or incomplete records;
- the separation between evidence support and decisions made by consumer organizations.

No privacy architecture, compliance status, data-processing basis, or production security review is claimed by this repository at present.

## Integration and adoption

The portfolio register may describe candidate consumers, but a planned mapping is not an adoption. Adoption requires a named consumer owner, a documented contract, compatibility expectations, and integration tests. The Learning & Assessment Engine retains learning-progress and assessment primitives; CompetencyLedger is intended to connect those outcomes to role and competency definitions and source-linked work evidence.

No consumer integration, external data source, customer deployment, or production adoption is currently established.

## Current repository contents

The repository contains product-definition documents and an inherited GitHub Repository Bootstrap engineering baseline, including repository policies, workflows, agent skills, schemas, maintenance scripts, and tests. The inherited baseline governs repository operations; it is not CompetencyLedger product functionality or product architecture.

Start here:
- [Product positioning and scope](docs/project-positioning.md)
- [Implementation readiness and proposed milestones](docs/PRODUCT-READINESS.md)
- [Project execution specification](docs/EXECUTION-SPECIFICATION.md)
- [Repository governance](docs/repository-governance.md)
- [Agent and contributor guidance](AGENTS.md)

## Near-term sequence

1. Validate the domain vocabulary and taxonomy versioning rules.
2. Define evidence and assessment contracts, including provenance and evidence-quality distinctions.
3. Define gap semantics and the rule that missing evidence remains unknown.
4. Specify longitudinal history, corrections, disputes, and appeal semantics.
5. Complete privacy, tenant-isolation, authorization, retention, and audit requirements.
6. Add synthetic-data examples and schema/contract tests.
7. Establish consumer contracts and integration tests before claiming adoption.
8. Only then select implementation technology and define a release boundary.

This sequence is a proposed discovery and engineering order, not a delivery commitment or a statement of completed work.

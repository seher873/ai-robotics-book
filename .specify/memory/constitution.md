<!--
Sync Impact Report:

- Version change: Initial creation -> 0.0.1
- List of modified principles: "All code runnable" (added)
- Added sections: Project Overview, Core Principles (partial), Governance (partial), Document Details (partial) - filled from template.
- Removed sections: None, template was filled.
- Templates requiring updates:
    - .specify/templates/plan-template.md: ⚠ pending (Constitution Check section needs to reference the new principle explicitly)
    - .specify/templates/spec-template.md: ✅ updated (implicitly, as requirements generation will now be influenced by "All code runnable")
    - .specify/templates/tasks-template.md: ✅ updated (implicitly, as task generation will now be influenced by "All code runnable")
- Follow-up TODOs:
    - TODO(RATIFICATION_DATE): Original adoption date in .specify/memory/constitution.md
    - Remaining [PRINCIPLE_X_NAME] and [PRINCIPLE_X_DESCRIPTION] placeholders.
    - Remaining [SECTION_2_NAME], [SECTION_2_CONTENT], [SECTION_3_NAME], [SECTION_3_CONTENT] placeholders.
-->
# AI Book Project Constitution
<!-- Example: Spec Constitution, TaskFlow Constitution, etc. -->

## Core Principles

### All code runnable
<!-- Example: I. Library-First -->
All code committed to the repository must be immediately executable, testable, and free of syntax errors or broken dependencies. This ensures continuous integration and rapid feedback cycles.

### [PRINCIPLE_2_NAME]
<!-- Example: II. CLI Interface -->
[PRINCIPLE_2_DESCRIPTION]
<!-- Example: Every library exposes functionality via CLI; Text in/out protocol: stdin/args → stdout, errors → stderr; Support JSON + human-readable formats -->

### [PRINCIPLE_3_NAME]
<!-- Example: III. Test-First (NON-NEGOTIABLE) -->
[PRINCIPLE_3_DESCRIPTION]
<!-- Example: TDD mandatory: Tests written → User approved → Tests fail → Then implement; Red-Green-Refactor cycle strictly enforced -->

### [PRINCIPLE_4_NAME]
[PRINCIPLE_4_DESCRIPTION]

### [PRINCIPLE_5_NAME]
[PRINCIPLE_5_DESCRIPTION]

### [PRINCIPLE_6_NAME]


[PRINCIPLE_6_DESCRIPTION]

## [SECTION_2_NAME]
<!-- Example: Additional Constraints, Security Requirements, Performance Standards, etc. -->

[SECTION_2_CONTENT]
<!-- Example: Technology stack requirements, compliance standards, deployment policies, etc. -->

## [SECTION_3_NAME]
<!-- Example: Development Workflow, Review Process, Quality Gates, etc. -->

[SECTION_3_CONTENT]
<!-- Example: Code review requirements, testing gates, deployment approval process, etc. -->

## Governance
<!-- Example: Constitution supersedes all other practices; Amendments require documentation, approval, migration plan -->
### Versioning
The constitution follows semantic versioning (MAJOR.MINOR.PATCH).
- **MAJOR**: Backward incompatible governance/principle removals or redefinitions.
- **MINOR**: New principle/section added or materially expanded guidance.
- **PATCH**: Clarifications, wording, typo fixes, non-semantic refinements.

### Amendment Procedure
Amendments to this constitution require a consensus of Project Maintainers and must be proposed via a formal change request.

### Compliance
All project activities and decisions must align with the principles outlined in this document. Regular compliance reviews will be conducted by Project Leads.

**Version**: 0.0.1 | **Ratified**: TODO(RATIFICATION_DATE): Original adoption date | **Last Amended**: 2025-12-07
<!-- Example: Version: 2.1.1 | Ratified: 2025-06-13 | Last Amended: 2025-07-16 -->
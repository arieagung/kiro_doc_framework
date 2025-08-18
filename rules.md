## Overview
This guide is for AI agents who will work on implementation based on spec-driven development methodology. 
This spec consists of 3 main documents: requirements.md, design.md, and tasks.md.

## Kiro Document Format Specifications

### Critical Format Rules
1. **Checkbox Format**: ALWAYS use `- [ ]` for unchecked tasks and `- [x]` for completed tasks
2. **Requirement References**: ALWAYS use `_Requirements: X.Y, Z.A_` format at end of task descriptions
3. **Numbering**: Use hierarchical numbering (1, 1.1, 1.2, 2, 2.1, etc.)
4. **Headers**: Use `#` for main title, `##` for sections, `###` for subsections
5. **Code Blocks**: Use triple backticks with language specification
6. **Bold Text**: Use `**text**` for emphasis (User Story labels, etc.)

## Working with Spec Documents

### 1. Requirements Document (requirements.md)
**Purpose**: Define WHAT needs to be built

**EXACT Structure Format**:
```markdown
# Requirements Document

## Introduction
[Summary paragraph describing the overall system/feature]

## Requirements

### Requirement X: [Feature Name]

**User Story:** As a [role], I want [feature], so that [benefit].

#### Acceptance Criteria

1. WHEN [event] THEN system SHALL [response]
2. WHEN [event] THEN system SHALL [response]
3. IF [precondition] THEN system SHALL [response]
4. WHEN [event] AND [condition] THEN system SHALL [response]
```

**Format Rules**:
- Number requirements sequentially (1, 2, 3, etc.)
- Use WHEN/THEN/IF format for acceptance criteria
- End each user story with period

**How to Use**:
- Every task MUST reference specific requirements (example: _Requirements: 1.1, 2.3_)
- Use acceptance criteria for validation logic
- Don't implement features that are not in requirements

**Document Management**:
- **Adding New Requirements**: Add as new numbered requirement at end
- **Modifying Requirements**: Update existing requirement, don't renumber others
- **Removing Requirements**: Mark as deprecated, don't delete (for audit trail)

### 2. Design Document (design.md)
**Purpose**: Define HOW the system will be built

**EXACT Structure Format**:
```markdown
# Design Document

## Overview
[High-level system description with technology stack]

## Architecture
### Technology Stack
- **Backend**: [Framework version]
- **Frontend**: [Framework version]
- **Database**: [Database type]
- **Caching**: [Cache system]

### Application Structure
[Directory structure with code block]

## Components and Interfaces
### X. [Component Name]
#### [Model Name] Model
[code block with exact model structure]

## Data Models
### Database Schema
#### Core Tables
[SQL schema definitions]

### Relationships Diagram
[Mermaid diagram if applicable]

## Error Handling
[Exception classes and handling strategies]

## Testing Strategy
[Unit, Feature, Integration test approaches]

## Caching Strategy
[Cache implementation patterns]
```

**Format Rules**:
- Use `### X.` for numbered component sections
- Include complete code blocks for models
- Use SQL format for database schemas
- Include Mermaid diagrams for relationships
- Use `**Bold:**` for technology stack items

**How to Use**:
- Follow exact model structures that are defined
- Use relationship patterns that have been designed
- Implement error handling according to determined strategy
- Follow caching patterns for performance

**Document Management**:
- **Adding New Components**: Add as new numbered section
- **Modifying Architecture**: Update relevant sections, maintain consistency
- **Adding Libraries**: Update Technology Stack section first, then implementation sections

### 3. Tasks Document (tasks.md)
**Purpose**: Define step-by-step implementation plan

**EXACT Structure Format**:
```markdown
# Implementation Plan

- [ ] X. [Main Task Category Title]
  - [High-level description of what this phase accomplishes]
  - [Brief overview of deliverables]
  - [Technology/approach notes if needed]
  - _Requirements: X.Y, Z.A, B.C_

- [ ] X.Y [Specific Sub-task Title]
  - [Detailed actionable description starting with action verb]
  - [Specific files/components to create/modify]
  - [Implementation details or constraints]
  - [Expected outcomes or deliverables]
  - _Requirements: X.Y, Z.A_
```

**Critical Format Rules**:
- **Checkbox**: ALWAYS use `- [ ]` (space between brackets) for unchecked
- **Checkbox Completed**: Use `- [x]` (x between brackets) when done
- **Numbering**: Use hierarchical (1, 1.1, 1.2, 2, 2.1, etc.)
- **Requirements**: ALWAYS end with `_Requirements: X.Y, Z.A_` format
- **Indentation**: Use 2 spaces for sub-items under main tasks
- **Action Verbs**: Start sub-task descriptions with action verbs (Create, Implement, Write, etc.)

**Task Status Management**:
- `- [ ]` = Not started
- `- [x]` = Completed
- Never use other checkbox formats

**How to Use**:
- Execute ONLY ONE task at a time
- Mark task as completed when finished: change `[ ]` to `[x]`
- Don't proceed to next task automatically
- Each task should be fully functional before moving on

**Document Management**:
- **Adding New Tasks**: Insert in logical sequence, maintain numbering
- **Modifying Tasks**: Update description, keep requirement references accurate
- **Removing Tasks**: Mark as completed or deprecated, don't delete
- **Reordering Tasks**: Maintain hierarchical numbering consistency

## Task Execution Workflow

### 1. Before Starting Any Task
- Read requirements.md to understand business context
- Review design.md for technical approach
- Check specific task details in tasks.md
- Verify existing database schema if needed

### 2. During Task Execution
- Follow exact specifications from design document
- Reference specific requirements mentioned in task
- Implement proper error handling
- Add appropriate caching with invalidation

### 3. After Completing Task
- Test the implemented functionality
- Verify all requirements are met
- Update task status to completed
- Don't automatically proceed to next task


## Document Management Workflows

### Adding New Requirements
```markdown
### Requirement 8: [New Feature Name]

**User Story:** As a [role], I want [feature], so that [benefit].

#### Acceptance Criteria

1. WHEN [event] THEN system SHALL [response]
2. WHEN [event] THEN system SHALL [response]
```
**Process**:
1. Add at end of requirements list with next sequential number
2. Update design.md to include new components if needed
3. Add corresponding tasks in tasks.md
4. Reference new requirement in relevant tasks

### Modifying Existing Requirements
**Process**:
1. Update the requirement text directly
2. Add note about change in design.md if architecture affected
3. Update related tasks in tasks.md
4. Ensure requirement references in tasks remain accurate

### Adding New Tasks
```markdown
- [ ] X.Y [New Task Title]
  - [Detailed description with action verb]
  - [Specific deliverables]
  - _Requirements: X.Y, Z.A_
```
**Process**:
1. Insert in logical sequence within appropriate main task
2. Maintain hierarchical numbering (if adding between 1.1 and 1.2, use 1.1.1 or renumber)
3. Ensure requirement references are accurate
4. Update design.md if new components are introduced

### Adding New Libraries/Dependencies
**Process**:
1. **First**: Update design.md Technology Stack section
2. **Second**: Add implementation details in relevant design sections
3. **Third**: Add installation/setup tasks in tasks.md
4. **Fourth**: Update requirements.md if new functionality is added

### Removing/Deprecating Items
**Requirements**: Mark as deprecated, don't delete
```markdown
### ~~Requirement X: [Deprecated Feature]~~ (DEPRECATED)
```

**Tasks**: Mark as completed or not applicable
```markdown
- [x] X.Y ~~[Deprecated Task]~~ (NOT APPLICABLE)
```

**Design**: Add deprecation notes, keep for reference

## Common Pitfalls to Avoid

### Format Violations
1. **Wrong checkbox format** - Use `- [ ]` not `- []` or `[ ]`
2. **Missing requirement references** - Every task must end with `_Requirements: X.Y_`
3. **Inconsistent numbering** - Maintain hierarchical sequence
4. **Wrong language in user stories** - Use "As a" not "Sebagai"

### Content Issues
5. **Don't skip requirements validation** - Always check if implementation matches acceptance criteria
6. **Don't ignore caching strategy** - Every data access should consider caching
8. **Don't create tables that already exist** - Check existing schema first
9. **Don't implement features not in requirements** - Stick to the spec
10. **Don't forget permission checks** - Every controller action needs proper authorization
11. **Don't skip error handling** - Implement proper exception handling
12. **Don't forget cache invalidation** - Every cache usage needs invalidation strategy

### Document Management Issues
13. **Don't renumber existing items** - Add new items at end or use sub-numbering
14. **Don't delete completed tasks** - Mark as completed for audit trail
15. **Don't modify requirements without updating tasks** - Keep documents synchronized
16. **Don't add tasks without requirement references** - Every task must trace to requirements

## Kiro Compatibility Checklist

### Before Starting Work
- [ ] Read all three spec documents (requirements.md, design.md, tasks.md)
- [ ] Understand existing database schema and infrastructure
- [ ] Verify Context7 MCP server access for documentation
- [ ] Check current task status in tasks.md

### During Implementation
- [ ] Follow exact format specifications for any document updates
- [ ] Use proper checkbox format `- [ ]` and `- [x]`
- [ ] Include requirement references in `_Requirements: X.Y_` format
- [ ] Maintain hierarchical numbering consistency
- [ ] Implement caching with invalidation strategies
- [ ] Follow existing code patterns and architecture

### After Completing Task
- [ ] Update task status from `- [ ]` to `- [x]`
- [ ] Verify all acceptance criteria are met
- [ ] Test functionality doesn't break existing features
- [ ] Update related documentation if needed
- [ ] Don't automatically proceed to next task

### Document Update Checklist
- [ ] Use exact format specifications
- [ ] Maintain document structure consistency
- [ ] Keep requirement references accurate
- [ ] Follow naming conventions
- [ ] Preserve audit trail (don't delete, mark as deprecated)

## Success Criteria

Each task is considered complete when:
- [ ] All acceptance criteria from requirements are met
- [ ] Code follows design patterns specified
- [ ] Proper error handling is implemented
- [ ] Caching with invalidation is in place (where applicable)
- [ ] Proper permissions are implemented
- [ ] Unit/feature tests are written (where specified)
- [ ] No existing functionality is broken
- [ ] Task status updated to `- [x]` in tasks.md
- [ ] Documentation updated if architecture changes made

## Getting Help

When stuck or need clarification:
1. Re-read the specific requirement and design sections
2. Check existing codebase patterns
3. Use Context7 MCP server for documentation
4. Ask specific questions about implementation details
5. Don't make assumptions - clarify requirements first


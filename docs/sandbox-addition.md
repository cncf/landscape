# CNCF Landscape: Sandbox Addition Workflow

This document provides a structured workflow for adding new projects to the CNCF Landscape. Using this guide ensures your PR complies with maintainer requirements and avoids common review bottlenecks.

## 1. Preparation Checklist
- [ ] **Verify Eligibility**: Ensure your project is accepted as a CNCF Sandbox project.
- [ ] **Collect Metadata**:
    - Project Name
    - Homepage URL
    - Repository URL
    - Crunchbase URL (must be the CNCF organization)
    - Logo (SVG format, hosted in `hosted_logos/`)
- [ ] **Category Mapping**: Identify the single best fit within the landscape categories.

## 2. Validation Steps
Before opening your PR, manually verify your entry against these common requirements:

1.  **Duplicate Check**: Search `landscape.yml` to confirm the project is not already listed.
2.  **Metadata Fields**:
    - `project`: Must be `sandbox`.
    - `extra.accepted`: Must be in `YYYY-MM-DD` format.
    - `extra.lfx_slug`: Verify the correct LFX slug.
3.  **Logo Requirements**:
    - File must be an SVG.
    - Must not have a reversed/non-transparent background.
    - Reference the file path in the `logo` field.
4.  **Local Validation**: Run the official `landscape2` validator to catch structural errors:
    ```bash
    landscape2 validate data --data-file landscape.yml
    ```

## 3. Pull Request Template
Please use the following format for your PR title and description:

### PR Title
`Add <Project Name> to Sandbox`

### PR Description
```markdown
## Description
Adding <Project Name> to the CNCF Sandbox.

## Metadata
- Project: <Name>
- Category: <Category / Subcategory>
- TOC Acceptance Issue: <Link to the TOC issue>

## Checklist
- [ ] No existing entry for the project.
- [ ] Placed in the single best subcategory (alphabetical order).
- [ ] project: sandbox
- [ ] extra.accepted: 'YYYY-MM-DD'
- [ ] Crunchbase set to the CNCF organization.
- [ ] Valid SVG logo in `hosted_logos/`.
- [ ] PR title and description follow the standard format.
- [ ] `landscape2 validate` passed locally.
- [ ] Signed-off-by included in commits.
```

# BriefReady

**Team:** bawaharman881  
**Project:** BriefReady — A lightweight project-brief generator for turning vague client requests into structured, reviewable drafts.

## Overview

BriefReady helps users turn an unstructured project request into a draft project brief. It separates information that appears to be explicitly stated from unclear or tentative wording, missing decisions, and possible conflicts.

The user can review the analysis, edit the draft brief, and copy or download the result.

**Important:** The current Round 2 MVP uses browser-based, rule-based text analysis. It does not use a live AI model or backend service. Its classifications are suggestions for review, not confirmed client approvals.

## Features

- Paste a project request (up to 8,000 characters).
- Load a sample bakery request to try the workflow.
- Identify and group:
  - Explicitly stated requirements
  - Unclear or tentative wording
  - Information not specified
  - Possible conflicts
- Show source excerpts and evidence snippets where available.
- Generate an editable draft brief containing:
  - Project overview
  - Requirements
  - Uncertainties
  - Missing information
  - Possible conflicts
  - Deliverables checklist
  - Questions for the client
  - Original request
- Edit the generated brief and client questions.
- Copy the brief or questions.
- Download the draft as a text file.
- Use the interface in a modern browser without signing in.

## Technology

The current MVP is built with:

- **HTML5** — page structure
- **CSS3** — styling and responsive layout
- **Vanilla JavaScript** — browser-side analysis and interactions
- **Browser APIs** — clipboard and text-file download functionality

The current version does not include a server, database, authentication, React, Node/Express, or an integrated LLM/API.

## Run Locally

1. Download or clone this repository.
2. Open `BriefReady_Round2.html` in a modern web browser.
3. Paste a project request or load the sample request.
4. Review the generated sections carefully.
5. Edit the draft and questions as needed.
6. Copy or download the result.

No package installation or build step is required for the current standalone MVP.

## How to Use

1. Enter the client's original project request.
2. Generate the analysis.
3. Review each category and its supporting excerpts.
4. Check the generated brief, deliverables checklist, and client questions.
5. Edit the draft to correct any missed or incorrectly classified details.
6. Copy the content or download the text file.
7. Confirm uncertain requirements directly with the client before treating them as approved.

## Limitations

- Analysis uses predefined browser-side rules and keyword/pattern matching.
- A phrase may be classified incorrectly or lack context.
- The tool does not independently verify facts or infer client approval.
- It does not save projects to an account or database.
- There is no multi-user collaboration or approval workflow.
- The current MVP does not generate a PDF directly.

Always review the output and confirm uncertain requirements with the client.

## Planned Improvements for Round 3

1. **AI-assisted requirement extraction:** Add an LLM-backed analysis flow with evidence references and user validation.
2. **Client clarification and approval workflow:** Let users track questions, responses, and approved requirements.
3. **Saved briefs and export options:** Add project history, versioning, and polished PDF export.

These are planned improvements and are not implemented in the current MVP.

## Team

**Team Name:** bawaharman881

- Harman Bawa
- Pranav Dutta
- Sharanpreet Kaur
- Harshveer Singh

## Repository Contents

- `BriefReady_Round2.html` — Standalone application.
- `README.md` — Project overview, setup, usage, technology, and limitations.

## Submission Checks

Before sharing the project:

- Confirm the deployed project link opens in a private/incognito browser window.
- Confirm the source repository is public and its files are visible without signing in.
- Test the main workflow: enter a request, generate the brief, edit it, copy it, and download the text file.
- Make sure the public links in the submission PDF point to the correct resources.

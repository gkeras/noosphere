# Requirements: add-new-work
Status: Draft

## Story
As a user, I want to add a new work with its title and author, so that I can start building my library.

## Purpose
Intellectual works are the foundational core of Noosphere. This feature establishes the primary entry flow for works, allowing users to record titles and associated authors into their local library with optional historical/linguistic metadata, while preventing accidental duplicates and supporting author reuse.

## Scope
**In:**
- Top bar with an "Add work" button positioned on the right.
- Accessible modal dialog containing the work creation form.
- Required fields: Title and Author name.
- Optional fields: Original Title, Original Language, and First Publication Year.
- Author lookup / suggestions while typing so the user can link an existing author or create a new one.
- Soft duplicate check that displays a visible warning if a work with the same title already exists, but allows the user to proceed.
- Success card shown upon creation displaying the newly created work and author details, with options to dismiss or add another work.

**Out:**
- Editing or deleting existing works or authors (scheduled for Phase 2).
- Browsing or filtering a full catalog list of works (next story in Phase 1).
- Volumes, copies, publishers, shelf tracking (Phase 2).
- Markdown notes creation (Phase 3).

## Behavior
- **R1.** The application header displays an "Add work" button aligned to the right.
- **R2.** Activating "Add work" opens a modal dialog with the creation form and sets initial focus to the Title field.
- **R3.** The form enforces that Title and Author are required. Submitting with either empty displays clear validation feedback and halts submission.
- **R4.** The form includes optional inputs for Original Title, Original Language, and First Publication Year.
- **R5.** As the user types in the Author field, existing author names matching the input are suggested. Submitting with an existing name links to that author; entering a new name creates a new author.
- **R6.** Entering a Title that matches an existing active work displays a non-blocking warning notice informing the user that a work with this title already exists, allowing them to proceed anyway.
- **R7.** Upon successful submission, the dialog renders a success confirmation card with the created work's summary, clearing or providing a path to add another work.

## Edge cases
- **E1.** Title or Author containing only whitespace is treated as empty and fails validation.
- **E2.** First Publication Year rejects non-numeric characters.
- **E3.** Closing the modal (via Escape, dismiss button, or backdrop click) aborts creation and leaves existing data untouched.
- **E4.** Soft-deleted (removed) works are ignored by the duplicate title warning check.
- **E5.** Storage or save errors display an informative error banner inside the modal without clearing the user's typed inputs.

## Open questions
<!-- Must be empty before Status: Approved -->

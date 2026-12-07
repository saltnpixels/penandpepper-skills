---
name: pen-and-pepper
description: Read and edit notes in a Pen & Pepper writing project. Use whenever the working folder, or a folder above it, contains a `.penandpepper` folder, or the user mentions Pen & Pepper, and you are about to create or change a Markdown note there.
---

# Pen & Pepper projects

Pen & Pepper is a writing app. A project is a folder on the writer's computer,
and the notes are Markdown files with Pen & Pepper's own blocks for sections,
columns, callouts, images and text formatting.

A folder is a Pen & Pepper project when it contains a `.penandpepper` folder.

## Before you change a note

1. Read `.penandpepper/FORMAT.md` in full. The app writes it each time the
   project opens, so it describes the format of the app the writer has
   installed. Follow it exactly: a note that breaks its rules opens as
   read-only in the app.
2. If the project has `.penandpepper/blocks/`, read the `block.json` of any
   custom block you intend to use.
3. Read `AGENTS.md` and `GLOSSARY.md` at the top of the project if they exist.
   They hold the writer's own rules and the spelling of their names and terms.
4. Read the note you are about to change.

If `.penandpepper/FORMAT.md` is missing, ask the writer to open the project in
Pen & Pepper once, which creates it. Until then, limit yourself to ordinary
Markdown and leave existing `:::penandpepper-block` regions untouched.

## While you work

- Notes live under `binder/`. Pictures live in `assets/images/`.
- Leave everything inside `.penandpepper/` alone, except where the guide says
  otherwise.
- Reorder, rename or move notes and folders only when the writer asks, and
  only by the guide's "Organizing the binder" steps, including its checks.
- Never delete a note or folder; ask the writer to do that in the app.
- Change only what the writer asked for and keep their wording otherwise.
- After editing, read the note back and check that every block you opened is
  closed and every property and value appears in the guide.

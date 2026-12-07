# Pen & Pepper skill

A skill that teaches AI tools such as Claude, Codex and Cursor how to work in a
[Pen & Pepper](https://penandpepper.app) writing project.

A Pen & Pepper project is a folder of Markdown notes on your computer. With
this skill installed, your own AI can edit those notes directly: write and
restyle them with sections, columns, callouts, images and text formatting, and
reorder, rename or move notes when you ask.

## How it works

Each time you open a project, Pen & Pepper writes a guide to its note format
into the project's `.penandpepper` folder. The guide always matches the version
of the app you have installed. The skill tells your AI to read that guide
before it changes anything, so there is nothing here to keep up to date.

Open the project in Pen & Pepper at least once before using the skill, so the
guide exists.

## Install

**Claude Code**

```
/plugin marketplace add saltnpixels/penandpepper-skills
```

```
/plugin install pen-and-pepper@penandpepper-skills
```

**Cursor, Codex, Copilot and other tools that support Agent Skills**

```
npx skills add https://github.com/saltnpixels/penandpepper-skills
```

**By hand, or any other tool**

Copy the folder `plugins/pen-and-pepper/skills/pen-and-pepper` into your tool's
skills folder. You can also give your AI this page's address and ask it to
install the skill for you.

## Use

Open your project folder in your AI tool and ask for what you want, for
example:

- "Lay out my Harbor note in two columns with a callout for the warning."
- "Add a header image and subtitle to the Prologue."
- "Move Timeline into the Places folder and put it first."

Your project can stay open in Pen & Pepper while the AI works. A note that is
open in the app reloads after the AI saves it.

## What the AI will not do

- Delete notes or folders. Do that in the app, where there is a Trash.
- Create interactive embeds. Those are built inside the app.

This textbook is a collaborative effort between faculty and teaching staff at the University of Chicago. To ensure that the finished result is cohesive, please follow the instructions below.

## Setting Up

To author content, you will need Python version 3.9 or greater and the ability to edit Jupyter Notebooks (using Jupyter Lab, VSCode, or another IDE). You should clone this repository and create a new branch for your edits. Using separate branches for each section, chapter, etc that you are writing will make it easier to keep track of changes and minimize merge conflicts.

## File Structure

The `textbook` directory contains numbered directories (ie 01, 02, 03). Each of these refers to a chapter of the textbook. Every chapter directory should have an introduction file (either .md or .ipynb) that introduces students to the concepts that will be covered in that chapter. Each chapter directory should contain have additional directories for sections of the chapter (ie 1, 2, 3). Files within those directories should be .md or .ipynb files that contain the content of those sections. If necessary, this nested structure can continue for subsections etc.

Introduction files should start with and h1 header containing the title of the chapter which will appear at the top of the page. Below the title should be the author's name in italics. 

```
# Title
*Author Name*
```

Sections and subsections do not need to include the author's name unless each is written by a different author. No file should contain more than one h1 header.

Any necessary data and images should be places in the `data` and `images` directories contained within the `textbook` directory. All images used should be created by the author of the chapter when possible and cited when not possible. All data used should be properly introduced to the student the first time it is seen and cited. If you are using a dataset that has been used previously, you do not need re-introduce it, but you should refer back to the last time it was used.

Any chapter which introduces new terms or coding concepts should also include the files `chapter{number}-glossary.md` and `chapter{number}-code-glossary.md` at the top level of the chapter directory. See below for how to structure these files.

## General Style

Chapters should be written at a beginner level and use Chicago- or UChicago-related examples or branding where possible. Coding examples should be interspersed among the writing and comments should be used in any long code blocks to help orient the students to what the code is doing.

Each chapter should be written as if it is one long document and not multiple documents, meaning that if you load libraries and data in one document, you do not need to show that again in the next document. To hide this (or any other code cells) use the tag `remove-cell`. You can also make code or markdown collapsable. For all possible options, see the [Jupyter Book Guide](https://jupyterbook.org/en/stable/interactive/hiding.html). Other useful tags include: `raises-exception` for when you are purposely writing code that will generate an error and `hide-cell` for when you want a cell to be able to be expanded or collapsed.

The introduction to a chapter should acknowledge what the student has learned in the previous chapter and show the link between that and where we are going in the next chapter. It should also make it clear why the student should care about the topic being introduced. In the same way, the end of each chapter should help transition to the next chapter. Each section within a chapter should contain proper transitions as well.

When referencing past or future chapters/sections link the relevant files without using absolute file paths whenever possible (in case we change the ordering). To do that use the following syntax to create a label associated with a heading:

```
(sec-data-frames)=
# DataFrames
```

Then, use:

```
{ref}`Text for link goes here <sec-data-frames>`
```

to link to that heading.

Be sure to always include 'sec' in your labels to ensure that these labels are distinguished from any glossary labels we create.

In addition:

- Any new terms introduced should be **bolded** and included in the chapter glossary file (see below). Only include an item in a chapter glossary if that chapter is the canonical first introduction of the term or coding concept, unless the editor has approved a repeated glossary entry for a specific pedagogical reason.
- *Italics* should be used for emphasis (not **bold** to distinguish emphasis from new terms).
- DataFrame should be written as DataFrame and not data frame, dataframe, etc.
- Libraries should be written in all lowercase (ie `numpy`, `pandas`)
- Libraries, function names, variable names, and other code should be written with backticks (ie `np.array()`).
- Functions and methods should be written with accompanying parentheses in text (ie. The function `np.array()` comes from the `numpy` library.)
- In text, methods and attributes should be written starting with the dot operator to avoid students confusing, for example, `str` with a library like `pd`. (ie We can find the dimensions of a DataFrame using the attribute `.shape`.
- Citations should be in footnotes and in MLA format.
- Images should be centered and have captions that are also centered and written in *italics*
- When referring to past or future chapters/sections, capitalize Chapter or Section and use Section when referring to a subsection of a chapter (ie. Section 3.4) and Chapter when referring to a full chapter (ie Chapter 3).
- If possible, use next chapter/section or previous chapter/section instead of the number (to reduce issues if new chapters are added)
- When referring to sections within the same chapter, use relative paths to create links (more stable than absolute when within a chapter) or create a label as explained above.

## Special Content

Where possible, special content blocks including algorithms, tips, notes, etc should be used. 

A note or tip can be added to a markdown cell using:
```
:::{note}
Content goes here, written in _Markdown_
:::
```

or

```
:::{tip}
Content goes here, written in _Markdown_
:::
```

additional blocks types (warning, danger, information, see also, etc) or custom blocks can be added following instructions [here](https://jupyterbook.org/en/stable/content/content-blocks.html#notes-warnings-and-other-admonitions).

When introducing math equations, follow instructions [here](https://jupyterbook.org/en/stable/content/math.html) for formatting. Inline math should be used only for short expressions. Otherwise, expressions or equations should be on their own line. When referring back to equations in text, number the equations following the instructions in the earlier link.

When introducing proofs, theorems, algorithms, etc., use the appropriate instructions [here](https://jupyterbook.org/en/stable/content/proof.html). For algorithms, use the ordering: input, output, process.

```{prf:algorithm} Ford–Fulkerson
:label: my-algorithm

**Inputs** Given a Network $G=(V,E)$ with flow capacity $c$, a source node $s$, and a sink node $t$

**Output** Compute a flow $f$ from $s$ to $t$ of maximum value

1. $f(u, v) \leftarrow 0$ for all edges $(u,v)$
2. While there is a path $p$ from $s$ to $t$ in $G_{f}$ such that $c_{f}(u,v)>0$
	for all edges $(u,v) \in p$:

	1. Find $c_{f}(p)= \min \{c_{f}(u,v):(u,v)\in p\}$
	2. For each edge $(u,v) \in p$

		1. $f(u,v) \leftarrow f(u,v) + c_{f}(p)$ *(Send flow along the path)*
		2. $f(u,v) \leftarrow f(u,v) - c_{f}(p)$ *(The flow might be "returned" later)*
```

Use proper references in text to help student navigate back to the algorithms or equations used.

## Continuity and First Introductions

Before introducing a term, function, method, notation, dataset, or concept as new, search the existing textbook and glossary to determine whether it has already been introduced.

If the concept has already been introduced, do not redefine it as new. Instead, use it directly, provide a brief reminder if needed, or link back to the relevant earlier section.

Authors should review the prerequisite chapters or sections listed for their assignment before drafting. New chapters should be written with the assumption that students retain knowledge from earlier chapters unless a brief reminder is pedagogically useful.

When a chapter introduces a genuinely new concept, term, function, method, or notation, that item should be added to the appropriate chapter glossary and recorded in the textbook continuity map as its canonical first introduction.

If you discover that a concept appears to be introduced in multiple places, flag it for editorial review rather than choosing independently which definition should be canonical.

## Glossary Files

To include terms, functions, etc in the textbook glossary, you must include them in the chapter-specific `-glossary.md` and `-code-glossary.md` files. For example: `chapter5-glossary.md` and `chapter5-code-glossary.md`. The format should be: h2 header, term, newline, definition, newline. For example, 

```
## `max(...)`
Maximum function: Returns the maximum of the given inputs.

## `min(...)`
Minimum function: Returns the minimum of the given inputs.
```

or

```
## Modulo / Mod / Modulus
The **modulo operation** (`%` in python) finds the remainder after division of one number by another.

## Floor Division
Division where the result is rounded down to the nearest whole number
```

## Writing and Editing Workflow

Textbook work is completed through a cycle of drafting, editorial review, collaborative review, and revision. Assignments and deadlines will be tracked on the GitHub Project Board.

### Writing an Initial Draft

Before beginning an assignment:

1. Review the description and requirements of the assigned GitHub issue
2. Review the relevant prerequisite chapters or sections and consult the Textbook Continuity Map
3. Check the existing textbook and glossaries before introducing terms, functions, methods, notation, or concepts as new
4. Create a branch for your work

Unless otherwise specified in the assignment, a complete first draft should:

- include all sections described in the assignment
- follow the style and formatting guidelines on this page
- include appropriate transitions between sections
- include citations and references where needed
- include chapter glossary entries for terms and coding concepts that are introduced for the first time
- be written in the appropriate `.ipynb` or `.md` files within the textbook repository
- build without unexpected errors or warnings

If you are unable to complete an assignment by its deadline, please let Amanda know as early as possible. Assignments may be modified or reassigned when necessary to keep the textbook project moving.

### Submitting a Draft

When a complete draft is ready for review, create a pull request from your branch to the `dev` branch and assign Amanda Jotte as the reviewer.

Amanda will complete an initial editorial review to identify any major structural, continuity, formatting, or completeness issues. The author may be asked to address these issues before the chapter is circulated for collaborative review.

Once the draft is ready for broader review, it will be merged into the `dev` branch and added to the development build of the textbook.

### Collaborative Review

Drafts that will be discussed at a Textbook Meeting must be available for review before the meeting. Whenever possible, collaborators should have at least one week to read the material.

Comments should be added to the designated Google Doc for the chapter before the meeting. Reviewers should focus on issues that benefit from discussion, including:

- clarity and accessibility for beginning students
- correctness
- organization and flow
- consistency with earlier chapters
- duplicated or incorrectly reintroduced concepts
- missing explanations or prerequisites
- examples, exercises, or applications that could be improved
- terminology, notation, and coding conventions

Minor copyediting issues should be noted in the document but do not need to take up meeting time.

### Textbook Meetings

Textbook Meetings will generally be scheduled approximately once per month when there is sufficient completed work or substantive project business to discuss. Meetings may be canceled or rescheduled when there is not enough material to warrant a group meeting.

Meeting dates do not determine assignment deadlines. Each assignment will have its own deadline, and authors should continue submitting work through GitHub as it is completed rather than waiting for the next Textbook Meeting.

Drafts intended for collaborative discussion should normally be submitted at least one week before the meeting so collaborators have adequate time to review them.

Textbook Meetings are intended for substantive editorial discussion, resolving reviewer comments, making decisions about organization or content, identifying blockers, and assigning next steps. They should not be used primarily for status updates.

If an assignment is not completed by its deadline, the author should communicate with Amanda about the remaining work and an appropriate next step. Depending on the circumstances, the assignment may receive a revised deadline, be divided into smaller pieces, or be reassigned.

### Revising a Draft

After collaborative review, the author should address the agreed-upon revisions and update the existing pull request or create a new pull request, as appropriate.

Amanda will review the revisions and determine whether the chapter:

1. is ready to be considered complete,
2. requires another targeted revision, or
3. contains an issue that requires additional group discussion.

Revised chapters do not automatically require discussion at another Textbook Meeting. If the agreed-upon changes have been addressed satisfactorily, the chapter can be marked complete without using additional meeting time.

### Completing an Assignment

An assignment is considered complete when:

- the required content has been written
- agreed-upon revisions have been addressed
- the chapter follows the textbook's style and continuity guidelines
- genuinely new terminology and coding concepts have been added to the appropriate glossary files
- references, links, figures, and citations are complete
- the content builds successfully
- the final changes have been approved and merged

Once an assignment is complete, the corresponding GitHub issue and Project item should be updated accordingly.

## Useful Links

[Textbook Draft]( https://textbook-datascience-1-dev.vercel.app/intro.html)

[Official Release](https://ds1.datascience.uchicago.edu/)

[Jupyter Book Guide](https://jupyterbook.org/en/stable/content/index.html)

[Google Drive](https://drive.google.com/drive/folders/1VBqZA7PrlEtl89mOz2tj-LAy4WKii4FH?usp=drive_link)

## Questions?
Email Amanda Jotte at akube@uchicago.edu
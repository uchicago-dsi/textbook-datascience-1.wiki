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

- Any new terms introduced should be **bolded** and included in the chapter glossary file (see below).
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

When you have a full draft written and are ready for comments, create a pull request from your branch to the dev branch and choose Amanda Jotte as your reviewer. She will merge it into the dev branch, edit the toc, and build the new draft. Then, she will send an email to the group explaining that a new chapter is ready for comments. 

All comments should be written in the designated [Google Doc](https://drive.google.com/drive/folders/1VBqZA7PrlEtl89mOz2tj-LAy4WKii4FH?usp=drive_link) for that chapter. Comments will be discussed at the next Textbook Meeting. Please try to give collaborators enough time to read the draft and make comments before the meeting (at least one week).

After the meeting, you should address comments and create another pull request with any changes made to your chapter. These edits will be reviewed at the next meeting along with any newly written chapters.

## Useful Links

[Textbook Draft]( https://textbook-datascience-1-dev.vercel.app/intro.html)

[Official Release](https://ds1.datascience.uchicago.edu/)

[Jupyter Book Guide](https://jupyterbook.org/en/stable/content/index.html)

[Google Drive](https://drive.google.com/drive/folders/1VBqZA7PrlEtl89mOz2tj-LAy4WKii4FH?usp=drive_link)

## Questions?
Email Amanda Jotte at akube@uchicago.edu
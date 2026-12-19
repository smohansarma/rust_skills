# Rust Learning Material Generation

## 1. Objective

This experiment demonstrates how all eight Rust Agent Skills can be used together as primary knowledge sources to generate structured Rust learning materials for beginners.

Instead of using the Skills individually, a single detailed prompt instructs an AI coding agent to inspect and combine the knowledge from all eight Skills into one progressive learning resource.

## 2. Generation Workflow

1. Install all eight Rust Agent Skills.
2. Provide the AI agent with the learning material generation prompt.
3. Instruct the agent to inspect the installed Skills and follow their actual learning sequence.
4. Generate beginner-friendly explanations, code examples, practical tutorials, exercises, solutions, diagrams, and source references.
5. Export the generated material into HTML, Markdown, and PDF formats.

## 3. Skills Used

1. rust-getting-started-and-basics
2. rust-ownership-and-strings
3. rust-types-errors-and-collections
4. rust-workspaces-cli-and-testing
5. rust-generics-traits-and-lifetimes
6. rust-concurrency-and-async-services
7. rust-unsafe-ffi-and-macros
8. rust-performance-and-multi-target-shipping

## 4. Initial Experimental Output

The initial experiment successfully generated a 763-page Rust coursebook in three formats:

- HTML — Browser-readable learning material.
- Markdown — Editable source document.
- PDF — Compiled coursebook.

The generated material includes eight learning modules, prerequisite relationships, practical exercises, separate solutions, source references, and a glossary.

**Note:** This is an initial experimental output, not a finalized or fully validated coursebook. Its structure, level of detail, formatting, and content can be refined by customizing the generation prompt.

## 5. Reusability and Customization

The generation prompt is provided separately in `generation-prompt.md`.

Developers can customize it to change:

- Target audience and difficulty level.
- Depth of explanations.
- Document structure and organization.
- Practical exercises and solutions.
- Output format and presentation.
- Source verification and code validation requirements.

This allows the eight Skills to serve as reusable knowledge sources for generating different types of Rust learning resources.

## 6. Generated Files

The initial experiment produced:

| Format | Description |
|---|---|
| HTML | Browser-readable coursebook |
| Markdown | Editable source document |
| PDF | Compiled coursebook |

The raw generated files are not included in this repository. This documentation and the reusable prompt are provided so others can reproduce and customize the experiment.

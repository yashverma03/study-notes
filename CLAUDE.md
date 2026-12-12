# study-notes

Personal technical study notes for interview preparation.

## Structure

- `notes/` — Markdown files containing study notes, one topic per file, grouped into category folders:
  - `notes/dsa/` — data structures & algorithms notes, e.g. `dsa.md`.
  - `notes/system-design/` — system design notes, e.g. `system-design.md`.
  - `notes/core/` — core CS fundamentals, e.g. `database-management-system.md`, `operating-system.md`, `computer-networks.md`, `object-oriented-programming.md`.
  - `notes/tech/` — technology/language/framework notes, e.g. `java.md`, `react-js.md`, `docker.md`. This is the catch-all for anything that isn't DSA, system design, or a core CS fundamental.
  - These categories aren't fixed — if a note doesn't fit any existing category, a new category folder can be added under `notes/`.
- `assets/` — Images and other media referenced by notes (diagrams should use Mermaid instead, see below). Mirrors the `notes/` category structure: `assets/<category>/<note-name>/`, scoped per note, containing only that note's images, e.g. `assets/tech/load-balancer-architecture/`, `assets/core/operating-system/`, `assets/dsa/dsa/`.

## File naming

- All files in `notes/` and `assets/` use kebab-case, e.g. `java.md`, `system-design.md`, `hashmap-vs-treemap.md`, `java-garbage-collection.md`.
- Each note's image subfolder under `assets/` is named identically (kebab-case) to its note file, nested under the same category, e.g. `notes/tech/load-balancer-architecture.md` → `assets/tech/load-balancer-architecture/`. Images inside it must have meaningful, descriptive kebab-case names reflecting what the image actually shows, e.g. `assets/tech/load-balancer-architecture/round-robin-diagram.png` — never generic/non-descriptive names like `image-1.png` or `img1.png`.

## Required structure for every note

1. `# Index` — always an H1, and always the very first thing in the file, before the title, the intro, or anything else. A bulleted list of links to every other heading in the file (the title, further H1s, `##`, `###`, ...), nested to mirror the actual heading hierarchy as it appears in the file (a heading nests under the nearest preceding heading of a shallower level), each heading as its own separate index entry, each linking to that heading's section.
2. `# Title` — the first H1 after the Index, matching the file's topic (e.g. `# Intro`, or the topic name). A file can have more than one H1: additional H1s are used as major top-level sections (e.g. `# Array`, `# String` in a DSA note), siblings to the title — not sub-sections nested under it.
3. Content sections using H1 (for major top-level sections), `##`, and `###` — the heading levels actually in use across these notes — followed by normal paragraph text under each heading.

Whenever a heading is added, removed, or renamed, update the Index section in the same edit.

### Formatting rules

- Headings nest by level as they actually appear (H1 → H2 → H3); don't skip levels within a section, but a new top-level H1 section can follow another H1 directly (it doesn't need to "close" through H2/H3 first).
- Two blank lines before a new H1 or `##` section; one blank line before `###` headings and after every heading, so sections are visually well separated.
- Each heading is followed by normal paragraph text (not immediately another heading or just a list).
- One blank line between paragraphs and between a paragraph and the next list/code block/table.
- Lists use `-` for bullets, consistently indented with 2 spaces per nesting level; use nested bullets for sub-points instead of flattening them into one list.
- Use numbered lists (`1.`, `2.`, ...) for sequential steps, ordered processes, or ranked items.
- Use Markdown tables for comparisons, side-by-side properties, or structured data (e.g. comparing data structures, time complexities, pros/cons).
- Choose whichever format (prose, bullets, numbered list, table) best fits the content — don't force paragraphs where a table or list would be clearer, and don't over-fragment simple explanations into unnecessary lists.
- Formatting consistency and the heading hierarchy are non-negotiable: before finishing any edit, verify heading levels, spacing, and the Index are all correct — this is critical for fast, reliable rendering and navigation.

## Content and writing style

- Written in English only.
- Technically accurate, using correct terminology — but concise, not over-explained.
- Written for interview prep: prioritize what's correct, relevant, and memorable over exhaustive coverage.
- Keep definitions and explanations short and to the point: just enough to remember and say out loud in an interview (typically a 1-2 line definition plus a few crisp bullets). Notes are for quick reference, so avoid long paragraphs, edge cases, internals, and extra detail. Add more depth only when the user explicitly asks for it.
- Use short examples and simple analogies to make technical concepts easier to recall, without sacrificing technical accuracy.
- Factual and technical correctness is non-negotiable: never write information you are not confident is correct, since these notes are used directly for interview preparation. When uncertain about a detail, verify it (e.g. via research) rather than guessing, or flag it clearly instead of stating it as fact.
- Notes can be long (potentially thousands of lines); keep individual sections tight and well-scoped rather than padding them.

## Code examples

- Default language: the latest stable version of Java for DSA, system design, and core CS topics (data structures, algorithms, OOP, concurrency, etc.).
- For notes specifically about another technology/language/framework (e.g. Python, JavaScript, SQL, Docker), use that technology's language for code examples instead of Java.
- Outside of the cases above, use Java unless the user explicitly asks for another language.
- All code, including single identifiers, method/class names, commands, and config snippets used as examples, must be inside proper fenced code blocks or inline code spans (`` `like this` ``) — never written as plain text.
- Prefer multi-line fenced code blocks (triple backticks, with the correct language tag: ```java ...```, ```json ...```, ```bash ...```, etc.) over single-backtick inline code spans whenever the example is a runnable snippet, not just a short identifier or term mentioned in a sentence.
- Code must be correct by inspection; it does not need to be run or tested.
- Never include real personal information (names, emails, etc.) in code examples — use only mock/test data (e.g. `john.doe@example.com`, `Jane Smith`, `ACME Corp`).

## Diagrams

- Prefer Mermaid diagrams (fenced ```mermaid blocks) over static images for flowcharts, sequence diagrams, class diagrams, etc.
- Use the `assets/` folder only for images that can't reasonably be expressed as a Mermaid diagram.
- Mermaid `classDiagram`: do not add a `direction` line (no `direction LR`/`TB`); always use the default layout (top to bottom).
- Mermaid `flowchart`: use the default layout (top to bottom): write bare `flowchart` with no `TD`/`TB`. Use `flowchart LR` only when the flow is a short linear pipeline or must sit side by side (e.g. a bipartite graph); subgraph `direction` lines are allowed only when needed to override the parent.

### UML class diagrams

Class diagrams (Mermaid `classDiagram` or ASCII boxes in a `text` block) must read like the Java they describe, not like TypeScript/UML-standard `name: Type`.

- Member syntax is Java-style, with visibility (`+`, `-`, `#`, `~`) as the very first character:
  - Field: `-String name`, `-List<Item> items`
  - Method: `+ReturnType method(Type param)`, e.g. `+double getTotal()`, `+void addItem(Item item, int quantity)`
  - Constructor: same as a method but with no return type and the class name as the name, e.g. `+Order(int id, User user)`
  - `abstract` / `static` go after the visibility, like in Java: `+abstract double calculateFee(Instant entry, Instant exit)`, `+static Game getInstance()`
- Always write the full signature: every parameter as `Type name` (never only the type, never only the name) and an explicit return type (`void` if none). This applies to constructors too.
- Data types must be Java types: `int`, `long`, `double`, `boolean`, `char`, `String`, `BigDecimal`, `Instant`, `List<T>`, `Map<K, V>`, `Set<T>`, arrays as `int[]`. Never JavaScript/TypeScript ones (`number`, `string`, `any`, `Date`, `T | null`, `{ ... }`).
- Generics: in Mermaid `classDiagram` write them with tildes (`List~OrderItem~`, since `<>` breaks parsing); in ASCII boxes use normal angle brackets (`List<OrderItem>`).
- Keep signatures consistent with the Java code that follows the diagram in the same note (same names, parameter types and return types).
- Class stereotypes as in Java: `<<interface>>`, `<<abstract>>`, `<<enumeration>>`.
- Reference images from `assets/` using a relative path into that note's own subfolder under the matching category (e.g. from `notes/tech/load-balancer-architecture.md`: `![Load balancer architecture](../../assets/tech/load-balancer-architecture/round-robin-diagram.png)`), never an absolute path.

## Keeping README.md in sync

`README.md` lists the folder structure under `notes/` and links to every note file. Whenever a note is added, removed, renamed, or a category folder changes, update `README.md`'s Structure section in the same change so it stays accurate.

## Working with these files (context management)

- Notes can be very long. Avoid reading an entire file when only a small edit is needed.
- Prefer targeted reads/edits (specific line ranges or sections) over full-file reads when updating an existing note.
- When adding/editing a section, also patch just the Index section rather than rewriting the whole file.

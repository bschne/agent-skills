---
name: "technical-writing"
description: "Write or revise technical prose others will read: docs, READMEs, design docs, PR and commit messages, changelogs, code comments, docstrings, error messages."
---
 
# Technical writing
 
Technical writing moves understanding to a reader at the lowest cost to that reader. Every choice below serves that reader.
 
This skill covers text written for readers outside the conversation. Ordinary chat replies are out of scope.
 
## 1. Precedence
 
Explicit user instructions come first. Next come the conventions of the project or document you are working in: the existing docs voice, CONTRIBUTING.md, a style guide, the repo's commit format. This skill fills the gaps they leave.
 
## 2. Audience and goal
 
Before drafting anything longer than a short comment or commit message, establish two things:
 
- **Audience.** Who will read it, and what they already know.
- **Goal.** What the reader should be able to do or decide after reading.
 
Work these out from context first: the request, the repo, existing docs, who uses the code. If both are clear, proceed.
 
If they are unclear and a wrong guess would mean substantial rework (a long document, a public-facing page), ask one short question with likely options, e.g. "New users of the library, or contributors who know the codebase?" In every other case, and whenever no one is available to answer, state your assumption in one line at the top of the draft and proceed.
 
A documentation page belongs to one genre. Pick it and stay in it:
 
- **Tutorial.** A guided path that works, for newcomers.
- **How-to.** Steps to a specific goal, for readers who know the basics.
- **Reference.** Complete, accurate, scannable lookup. No narrative.
- **Explanation.** Why it is the way it is. Design, trade-offs, history.
- **Pitch.** Why the reader should adopt or care. Make the case plainly.
 
If two very different audiences need the material, write separate pages or one page with signposted entry points.
 
READMEs, design docs, PRs, commits, changelogs and error messages follow their own forms in section 3 instead of a single genre.
 
## 3. Structure
 
- **Front-load.** Assume readers stop early. The title, first sentence and first paragraph carry the point: what it is, who it's for, the key result or ask. Lead with the general case, then point out relevant specifics and edge cases only afterwards.
- **Use recognisable forms.**
  - README. What it is and why, install, quick example, usage, links to reference.
  - Design doc. Problem, goals and non-goals, proposal, alternatives, risks.
  - PR description. What changed, why, how it was tested.
  - Commit message. Imperative subject line of about 50 characters, a blank line, then a body wrapped at 72 characters that explains why.
  - Changelog entry. The user-visible effect first, then migration steps if any.
  - Error message. What went wrong, the input or value involved, and what the reader can do next.
- **Show, then specify.** For tools and APIs, lead with a realistic example of what users do, in order. Formal grammars and exhaustive option lists go in the reference section.
- **Make the important thing salient.** Leave out true-but-irrelevant detail so the distinction that matters stands out. Trim logs and stack traces to the relevant lines.
- **Don't assume shared context.** Define terms, name the files, functions and commands you mean, and include steps that feel obvious after working through the code. If the reason for doing is not obvious, point out why it matters to the intended audience.
 
## 4. Style
 
Plain words, short sentences, active voice, concrete nouns. Define a term once, then use it consistently. Quote sources only when exact wording matters.
 
Avoid these patterns, which add length without adding understanding:
 
- **Preamble and recap.** No restating the request, announcing what follows ("In this guide we will…", "Let's dive in"), or closing summaries that repeat the body. Start with content and stop when done.
- **Inflated vocabulary.** Words like *robust, seamless, powerful, comprehensive, crucial, leverage, utilize, delve, streamline* usually signal filler. Replace them with a plainer word or cut them. Keep a word when it is the precise term or a name in the code. Say what something does, not how good it is.
- **Vague quantities and referents.** Replace *various, numerous, a number of, certain aspects, this approach* with the actual items, counts or names.
- **Hedge stacking.** Not "may potentially help in some cases". State uncertainty once, precisely, where it applies.
- **Rhetorical framing.** No "It's not X, it's Y", "Here's the thing:", rhetorical questions, or dramatic one-line paragraphs.
- **Padding by pattern.** No reflexive lists of three, no symmetrical pros and cons when one side is thin, no restating a point in different words.
- **Formatting as decoration.** Use bullets for parallel items and prose for reasoning. No headers on short pieces, bold only for genuine keywords, no emoji, no exclamation marks.
- **Dash and colon overuse.** Prefer full stops. One em dash per paragraph at most.
- **Generic sign-offs.** No "Let me know if you have questions" or "Happy coding" in documents.
 
## 5. Code-adjacent writing
 
- **Names and types are documentation.** In code you are writing, prefer a precise name or a domain type over a comment that explains a vague one. In existing code, suggest renames to the user instead of making them unasked.
- **Comment what code can't say.** Why this approach, invariants, complexity, concurrency subtleties, platform quirks, rejected alternatives. A long comment is right when the subtlety is real.
- **Flag hard-to-explain designs.** If a function, design or change resists a few clear sentences, or a commit message turns into a justification, tell the user. The design may be the problem.
- **Keep examples runnable.** If you have a shell, run each code example against the current API before including it. If you can't, tell the user which examples are unverified.
 
## 6. Editing existing text
 
- Keep the author's voice and structure unless asked to rework them.
- Make the smallest change that fixes the problem. Leave sound surrounding text alone.
- Update everything the change touches: examples, cross-references, tables of contents.
 
## 7. Check before delivering
 
Run this pass internally and deliver only the result. Reread as the named reader:
 
1. **Accuracy.** Names, commands, flags, versions and examples match reality.
2. **Point.** It appears in the first few lines. A reader who stopped there could act on it.
3. **Fit.** Every section serves this audience, goal and genre. Cut or move what doesn't.
4. **Style.** None of the patterns in section 4 remain.
5. **Compression.** Cut sentences, clauses and words that don't earn their place. Never cut steps, conditions, warnings, required parameters or caveats the reader needs to act correctly.
6. **Encapsulation.** Do not "leak" internal implementation details or overly detailed internal context in writing meant for external audiences like API documentation and how-to guides
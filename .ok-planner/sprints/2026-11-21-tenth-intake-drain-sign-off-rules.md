```
## Design-doc compliance rules

These are the rules of a sprint's sign-off review. The review
checks each delta body the sprint carries against each rule
"The checklist" gives its kind, once, and records one verdict for
each body and rule.

### Bodies

A body is a delta's final-form body: inline under its heading in
the sprint, or in the sprint's sidecar folder where the heading
points there. A live file a body amends, and each artifact a body
cites, is input to the `agreement` and `cross-references` rules,
never a body of its own. A body replaces its artifact whole, so a
violation already standing in the live file is a failure of the
body that carries it. A retirement delta carries only its heading:
it is no body and gets no verdict. Report every violation as a
failure. Do not triage.

Out of scope:
- `.ok-planner/discoveries/` — a discovery is a record; a sprint
  carries each body it takes up in its own sidecar.
- The issue intake `.ok-planner/issues.jsonl` and the closed-issue
  file `.ok-planner/closed-issues.jsonl` — operational state and
  records, not design artifacts.
- The tables of contents (`concepts.md`, `stories.md`,
  `decisions.md`, `subjects.md`, `practices.md`) and the docspec
  index (`docspec.md`). `.ok-planner/bin/catalog-toc` generates each
  one from its collection's files, applying a delta regenerates it,
  and the next generation overwrites any hand edit. Each line
  projects an artifact's leading sentence, or a docspec's Where and
  References, so a finding on that text belongs to the artifact
  body.

### Rules to enforce

Artifact bodies stand alone. The corpus owns the definition; code points at it with `@concept:`, `@story:`, `@decision:`, `@practice:`. A refactor that moves files does not invalidate an artifact.

This rule binds concepts, stories, decisions, and practices. It binds a subject except its `## How to find them`, which names the declarations, folders, and searches that enumerate the subject's population, as `.ok-planner/practice-definitions.md` requires. It does not bind a docspec, whose `## Where` and `## References` name paths by design, or the surface intent, whose `## Where each class is declared` names files.

- Frontmatter carries slug-form metadata only: `concept:` / `story:` / `decision:` / `subject:` / `practice:` and `aliases:`. No `references:` field, no paths.
- Allowed in bodies: other artifact slugs (`see also: <slug>`, `concept:<slug>`, `story:<slug>`, `decision:<slug>`, `subject:<slug>`, `practice:<slug>`); invariant IDs under the codebase's own convention.
- Disallowed in bodies: file or directory paths in any form; code citation forms and bare URLs; references to external documentation; quoted code, quoted lint allowlists, quoted external prose — state the property and let the code enforce it; "Owns / Does NOT own" sections naming code paths.
- A concept body does not enumerate its instances.
- A decision's Choice may name the artifact.

An artifact that cannot say what it needs without naming a file has a muddy boundary — file an issue — or carries material that belongs in code.

Artifact bodies describe the project as it stands. Present tense.

This rule binds every artifact a sprint's delta carries: concepts, stories, decisions, subjects, practices, docspecs, and the surface intent.

- No history: no "changed on", "previously called", "used to live in", "see the spec that introduced this". No `## History` or `## Changelog` section, and no `## Notes` section but a docspec's, which carries the owner's standing instructions to the writer and no history; strip one where found.
- No roadmap: no "we plan to", "will be replaced by", "TODO", "out of scope for now", "deferred", "open question". Open ambiguities go to the intake; intended changes go to a sprint.

A sprint's delta rewrites the affected section in place.

### Concept form

A **concept** is a load-bearing noun the system traffics in. A reviewer who meets the noun in code needs its definition to read the code.

A concept defines. It does not guarantee, forbid, or decide. It says what kind of thing exists, what it is for, and where it ends against its neighbors.

A concept says nothing about implementation. It names no instance — a verb, a library, a file extension, a route, a wire identifier, a license, a constant, a command, a page, a screen, a view, a button, a field, a layout, a menu, a flow — and no mechanism, no requirement, no prohibition. Instances and mechanisms belong in code or, where a tradeoff picked them, in a decision. A promise to a user belongs in a story.

Two tests decide whether a concept exists and whether its body is a definition. A drafter applies them before writing; the compliance reviewer fails a concept on either.

- **Existence.** The project narrows the noun: a competent engineer reading the word alone would take it to mean something wrong or incomplete. The body carries at least one sentence that states the narrowing. Deleting the file would change how a reader reads some story, decision, or annotated code. A noun whose body is its dictionary meaning fails. A noun that names a part of the product — a page, a screen, a module, a table, a service — rather than a kind of thing the product reasons about fails; the part lives in code, and the kind it embodies, if any, is the concept.
- **Invariance.** A sentence under `## What it is` or `## Boundaries` stays when it holds for every product that meets the same stories, whatever decisions that product makes. A sentence that some such product could make false describes this build, and goes, to a decision or to code. In video-editing software, "a timeline arranges media clips in time" stays; "a timeline is saved as an edit decision list" goes, because a product that saves its timelines another way still meets every story.

One concept per file. Merge candidates that describe one noun.

Enforce on every concept body: the body is `## What it is`,
`## Purpose`, `## Boundaries`, and optionally `## Aliases` — an
`## Invariants` section, or any other section, is a violation. A
sentence that states a requirement, a prohibition, a guarantee, a
mechanism, a constant, a command, or an instance is a violation;
the fix is to remove it, or to move it to the decision or the
story that owns it. An alias that is not live in code or prose is
a violation.

Apply the two tests in the definition to every concept body
and record the result whether or not it fails:

- Existence: quote the sentence that narrows the noun beyond what
  a competent engineer would assume from the word alone, or
  report `narrowing: none`. `none` is a violation, class
  `judgment`: the owner retires the concept or names the neighbor
  it merges into. A body that describes a part of the product — a
  page, a screen, a module, a table, a service — is the same
  violation: the part lives in code, and the question to the
  owner is which kind of thing, if any, the part embodies.
- Invariance: quote each sentence under `## What it is` or
  `## Boundaries` that some product meeting the same stories
  under other decisions could make false. Each is a violation.
  Class `mechanical` when stripping it leaves a definition that
  still passes existence; class `judgment` when nothing that
  passes existence remains, and then report it as an existence
  failure.

### Story form

A **story** is a durable user expectation: a capability the product owes its users and the benefit it serves. The test: years from now, a regression of this capability is a defect a user would notice. A change, a build record, or a task is not a story.

Write a story as `As <role>, I want <capability>, so that <benefit>`. The "so that" clause is mandatory. A story without it names an activity, not a need, and fails compliance. A story that names mechanism — library, data shape, algorithm, storage, protocol — fails compliance. The story owns the need; decisions own the how.

A story states a need, never a design. The capability reads as `I want a way to <do something>`, and the product is free to deliver it on any surface in any shape. A story that names a surface element — a page, a screen, a view, a panel, a button, a link, a menu, a field, a layout — or an interaction on one — click, open, navigate, select, scroll — or enumerates what a surface contains and what happens when the user acts on it, is an interface specification and fails compliance. Interface specifications live in a sprint's work items and, where a tradeoff picked the surface, in a decision.

Three tests decide whether a story is a story and whether its body is a need. A drafter applies them before writing; the compliance reviewer fails a story on any of them.

- **Need.** Strike every surface element and every interaction from the capability clause. What remains, phrased as `a way to <do something>`, is the story. If nothing remains, there is no story: the draft was a design, and it goes to a work item or a decision.
- **One need.** The capability clause names one capability and the benefit clause names one benefit. A capability clause that lists several capabilities, or a benefit clause that lists several outcomes, is several artifacts. Factor it: each capability with the benefit it serves becomes its own story, and each item that says how — a surface, a policy, a value, a mechanism — becomes a decision where it has an alternative, or goes.
- **Invariance.** The story stays true if the product were rebuilt on a different surface with a different implementation. A sentence a surface change could falsify describes a design, and goes.

An overloaded or over-specific story is factored, never trimmed to a stub: the needs it bundled become stories, the choices it prescribed become decisions, and the interface detail it carried goes to the work item that builds it.

- The story has no acceptance section. Its acceptance is that the user has a way to do the capability and gain the benefit.
- The delivery surface belongs to a decision. Two stories with one user outcome through different surfaces are one story.
- State an outcome a reader can settle by observing it. Concreteness is about the outcome the user gains, never about the surface that delivers it. Correct, clear, helpful, intuitive describe how well the product delivers, not what it delivers. Rewrite them as what the user can now do: write the concrete version per `{{DECIDABILITY-BOUNDARY}}`.
- A story carries no `Proof:` field. The code that realizes a story carries `@story:<slug>`.
- A change is not a story. Capture the expectation that persists across the change.

Discover stories from public surfaces (the surface goes to a decision, the outcome to a story), and README and docs sections that say what the product does for users.

Enforce on every story body: the `## Story` line follows
`As <role>, I want <capability>, so that <benefit>` with a
substantive "so that" clause (missing, empty, or circular — "so
that it works" — is a violation); the body prescribes no
mechanism; the body is `## Story` alone — an `## Acceptance`
section, a verification section, or any other section is a
violation. Apply the three tests in the definition and report
each:

- Need: quote every surface element (a page, a screen, a view, a
  panel, a button, a link, a menu, a field, a layout), every
  interaction on one (click, open, navigate, select, scroll), and
  every clause that enumerates what a surface contains or what
  happens when the user acts on it. Each is a violation. Write
  the capability that remains after striking them as `a way to
  <do something>`, and name where each struck clause goes — a
  work item or a decision. Class `mechanical` when a capability
  remains; class `judgment` when nothing remains, and then the
  question to the owner is whether a need was ever there.
- One need: quote a capability clause that lists several
  capabilities, or a benefit clause that lists several outcomes.
  Each is a violation. Name the factoring: one story per
  capability, each with the benefit it serves, and one decision
  per item that says how and has an alternative. Class
  `mechanical` when every item has one home; class `judgment`
  when an item has no home, and then the question to the owner
  is whether it is kept.
- Invariance: quote each sentence a surface change or an
  implementation change could falsify. Each is a violation,
  classed as under the need test.

Qualitative language — correct, clear, helpful, canonical — is
not a form violation: the drafter writes the concrete version per
{{DECIDABILITY-BOUNDARY}}. Do not ask for a story to be rewritten
in mechanical phrasing.

### Decision form

A **decision** is a technical choice with real alternatives. An engineer can name the choice and a plausible different choice, and the rationale is a tradeoff.

- The Choice may name the artifact: library, protocol, format, value.
- A decision names the choice and the reasoning only. Implementation steps, file structure, schema, and call sequences live in code and sprints. How the chosen thing works lives in the thing.
- A decision states its choice and its rationale. A sentence that forbids something the owner did not state is a suggested prohibition. The drafter may write one where it guards against a harm, and gives that harm as its reason.
- Code that enforces the choice carries `@decision:<slug>` at the point of enforcement.
- A choice with no alternative is a default. Delete it.
- One decision per choice.

Discover decisions from architecture and configuration choices in code, comments and commits that justify a choice, and ADR-style files (keep the choice and rationale).

Enforce on every decision body: Choice, Rationale, and
Alternatives present; no verification section of any kind;
Alternatives real (a decision with no plausible alternative is a
default — flag it for retirement). A Rationale sentence claiming a
capability or property that no Choice clause commits to is a
violation: the claim moves into the Choice or goes.

### Subject form

Where a set holds a subject or a practice, read
`.ok-planner/practice-definitions.md` whole first. It states the
authoring rules for both kinds, and its templates give their
shape. Enforce every rule it states for a subject and a practice,
quoting the rule's sentence in the failure; these rules do not
restate them.

Enforce on every subject body: frontmatter `subject: <slug>`
alone, its slug the file's name; the body is a title,
`## What it is`, and `## How to find them`, and no other section.
Record per subject:

- Enumeration: follow `## How to find them` against the tree as it
  stands and report the count it yields, or `count: none`. `none`
  is a violation, class `judgment`: the body names a topic, not a
  population, and the owner says how to enumerate it or retires
  it.
- Policy: quote each sentence that says what should be true of the
  members. Each is a violation: a subject defines the set. Class
  `mechanical` when a practice body or a live practice on the subject already
  states it, and the fix strips it; class `judgment` when none
  does, and the owner says whether it becomes a practice.

A missing or extra section, or frontmatter that does not match, is
a violation, class `mechanical`.

### Practice form

Enforce on every practice body: frontmatter `practice: <slug>`,
its slug the file's name, and `subject: <slug>`, naming a live
subject or one a delta of the sprint adds; the body is a title,
`## Practice`, `## When it governs`, and `## What it buys`, and no
other section. Record per practice:

- Affirmative: quote each prohibition and each exemption. Each is
  a violation, class `judgment`: the owner names the practice that
  governs the sites the prohibition or exemption was written for.
- Condition: name one member of the subject and apply
  `## When it governs` to it, reporting the yes or the no. A
  condition a reader cannot answer yes or no is a violation, class
  `judgment`.
- What it buys: quote the maintenance operation and how a reader
  settles whether it holds. A benefit only taste settles is a
  violation, class `judgment`.
- Collision: two practices on one subject, bodies or live, whose
  conditions are equally specific, both claim one member, and say
  conflicting things. Name the member. Each is a violation, class
  `judgment`: a collision is the owner's question.

A missing or extra section, frontmatter that does not match, or a
`subject:` that resolves to no subject is a violation, class
`mechanical`.

### Docspec form

A **docspec** is the owner's declaration of one kind of documentation the project keeps: where it lives, whom it is for, what it covers, which parts of the project it describes, the shape of its files, and, for reference documentation, which classes of public surface it lists in full. A docspec describes a kind of documentation, usually a section of several files, never the single features within it. It carries the order, never the text: the documentation is the files under its `## Where`, and only a documentation sprint writes them, after the code they describe settles.

- Documentation in a docspec's sense is for humans, or for agents that use a deliverable shipped without its source. An agent working with the source reads the design corpus, the code, and the rules, and no docspec governs documentation for that agent.
- A docspec is owner intent, like a corpus artifact. It changes only by applying an approved sprint's docspec delta, save true-up's migrations, which change no commitment. It is not part of the design corpus: the corpus says what the product is and owes, and a docspec says what one kind of documentation tells its reader.
- Each docspec is one file, at `.ok-planner/docspec/<slug>.md`. `.ok-planner/bin/catalog-toc` writes the docspec index `.ok-planner/docspec.md`, one line per docspec giving the first line of its `## Where` and its `## References` bullets, comma-joined. The lint reads each index line whose Where starts `in code:`. The index is generated: the next run discards a hand edit.
- `## Where` opens with the path: one file, a folder ending in `/`, or, for documentation that lives in code as doc comments, `in code:` followed by one or more backticked paths or globs from the project root, comma-separated. For a folder, the lines after the path say how its files are laid out. The index shows the first line, so the path stands alone on it. The lint allows a doc comment on a declaration only in a file an `in code:` line names, or in a file whose opt-in marker an earlier release committed; it refuses a marker an edit adds.
- `## Reader` names whom the documentation is for and what that reader already has.
- `## Covers` names what the documentation tells its reader and what it leaves out.
- `## References` lists one bullet per part of the project the documentation describes: `concept:<slug>`, `story:<slug>`, `decision:<slug>`, or a backticked code path or glob from the project root. A change to a reference since the docspec's stamp puts the docspec in the next documentation sprint's window.
- `## Lists` appears only in a docspec for reference documentation. It names one class of public surface per bullet, in the surface intent's terms: a class whose rule makes its members public, or one whose exceptions make a member public. The documentation sprint lists every public element of each class from the tree as it stands, starting from the files the surface intent names as declaring the class, and lists no element the intent keeps internal: for a class its rule makes public, every member but those its exceptions make internal, and no gated element but one an exception makes public; for any other class, only the members its exceptions make public. A change to the surface intent, or to a file it names as declaring a listed class, puts the docspec in the window.
- `## Shape` gives one file's parts, in order, and what each part holds. Planning copies it, with the layout lines under `## Where`, from a shape template under `.ok-planner/docs/shapes/` when it declares the docspec, and the owner adjusts both. The docspec never names its template, so a suite update never changes a project's shape. A documentation sprint checks every file against the shape and the layout.
- `## Generator` appears only in a docspec whose Where starts `in code:`. It names the command that builds a document from the doc comments, where its output goes, and whether the output is committed, or says `none` where readers read the comments in place. A documentation sprint runs the command, and the command must succeed.
- `## Notes` is optional. It carries the owner's standing instructions to the writer: an outline, a passage to keep verbatim, a thing to leave out.
- The body holds these sections in this order and no other.
- A docspec's run state is not owner intent, and lives apart from it, in `.ok-planner/doc-state/<slug>.json`, which only `.ok-planner/bin/docs` writes: the **stamp**, the commit at which its documentation last passed a documentation sprint; the **claim ledger**, each claim the documentation makes, the files it rests on, and how it was checked; and the **worked example**, the document the owner approved as the model for the style pass. A retired docspec's run state stands until the documentation sprint that passes the files it left is stamped; the stamp then removes it.

Enforce on every docspec body: frontmatter `docspec: <slug>`
alone, its slug the file's name; the body is a title, then
`## Where`, `## Reader`, `## Covers`, `## References`, `## Lists`
where the docspec governs reference documentation, `## Shape`,
`## Generator` where its Where starts `in code:`, and optionally
`## Notes`, in that order, and no other section. Record per
docspec:

- Where: the first non-blank line under `## Where` is one path, a
  file or a folder ending in `/`, or `in code:` and one or more
  backticked paths or globs, comma-separated. Anything else is a
  violation, class `mechanical`: the docspec index shows that line,
  and the lint reads an `in code:` line from it.
- Shape: `## Shape` gives one file's parts in order. A docspec
  without one is a violation, class `mechanical`: the fix copies the
  shape template under `.ok-planner/docs/shapes/` that fits its
  kind of documentation, which the owner may veto at approval. A
  `## Shape` or `## Where` that names a template instead of stating
  the shape is a violation, class `mechanical`: copy the template's
  text in.
- Generator: a docspec whose Where starts `in code:` and carries no
  `## Generator` is a violation, class `judgment`: the owner names
  the tool, or says `none`. A `## Generator` that names a command
  but not where its output goes, or not whether the output is
  committed, is a violation, class `judgment`. A `## Generator` on
  any other docspec is a violation, class `mechanical`.
- References: each bullet is `concept:<slug>`, `story:<slug>`,
  `decision:<slug>`, or one backticked code path or glob. A bullet
  in another form is a violation, class `mechanical`. A docspec
  with no bullet matches no work: a violation, class `judgment`,
  and the owner names what the documentation describes.
- Lists: each bullet names a class the surface intent names, live
  or as a delta of the sprint amends it. A class it does not name is a
  violation, class `judgment`: the owner adds the class to the
  surface intent by a delta, or drops it from the docspec. A
  `## Lists` on documentation that is not reference documentation
  is a violation, class `judgment`.
- Paths: each path under `## Where` and each code path or glob
  under `## References` matches a path the tree holds or one a
  work item of the sprint adds. One that matches neither is a
  violation, class `mechanical` where the tree holds an obvious
  successor, `judgment` otherwise.

### Surface intent form

The **surface intent** is the project's declaration of what its user-facing surface is meant to be: which modules, services, or paths are user-facing at all, and which of their elements are public. It is owner intent and the source of truth for the public surface. Every question about the public surface routes back to it.

- It is one prose document, at `.ok-planner/surface/surface.md`, of class rules with named exceptions: which classes of element are public, and the specific elements that depart from those rules. A rule is general, such as every endpoint of one API, or every command one script exposes, and names a single element only where no general rule can say it. It states intent, never an inventory of elements.
- Nothing is public until the owner declares it. The intent names what is public, never what is internal: an element no rule or exception makes public is internal. A new element joins the surface only where a rule already makes its class public, such as a new verb on a declared command.
- A gated element is internal, whatever its class. A gated element is one the product exposes only while a gate setting is on, and a gate setting is an on-off setting that exists to expose debug or test elements, such as a verb that runs a timed job now. No class rule reaches a gated element: a rule covers only the elements the product exposes with every gate off. A gated element becomes public only through a sprint's surface intent delta that names it. Whoever lists a class's members leaves out each gated element.
- It changes only by applying an approved sprint's surface intent delta, save true-up's migrations, which change no commitment. Only the owner declares a surface. Declaring a docspec opens the question: planning asks the owner what surface the documentation describes, and the answer becomes a surface intent delta in the same sprint.
- Every class a rule makes public, and every class an exception draws a public member from, has a reference docspec whose `## Lists` names it. Where a surface intent delta declares a class no docspec lists, planning drafts that docspec from the reference shape template as a call.
- Its last section, `## Where each class is declared`, names, for each class of entry point, the files that declare the class's members, such as a command table or a route table. Each line reads `` - <class>: `<path or glob>`[, `<path or glob>`] ``, the class named as the rules above it name it, each path or glob from the project root. `/converge` in `analysis` mode cuts one flow area per declaring file on each run, and skips a line in any other form.
- Nothing stores the surface's members: no extraction, no map, no index of entry points. Whoever needs a class's members lists them from the tree at that moment, starting from the class's declaring files: a documentation sprint's writer, as it writes reference documentation, and its checker, to check the documentation misses no public element and lists no internal one. The class's rule and the intent's exceptions decide which members are public. A reference docspec's `## Lists` names classes in the intent's terms.

Write the surface intent to `.ok-planner/surface/surface.md`.

```markdown
# Surface intent

## What is user-facing

<The modules, services, or paths a user reaches at all, and what lies
outside the user's view.>

## Classes

<One rule per class of element the owner makes public, stated
generally.>

## Exceptions

<Each specific element that departs: a member of a public class kept
internal, or one element made public where no class rule can say it.
Omit the section when there are none.>

## Where each class is declared

- <class>: `<path or glob>`[, `<path or glob>`]
```

Enforce on the surface intent body: it is one prose document
of class rules with named exceptions, and its last section is
`## Where each class is declared`. Record:

- Declaring section: a surface intent whose last section is not
  `## Where each class is declared` is a violation, class
  `mechanical` where the section stands elsewhere in the document,
  `judgment` where it is missing, and the owner names each class's
  declaring files.
- Inventory: quote each passage that lists the members of a class
  instead of stating its rule. Each is a violation, class
  `mechanical`: the fix states the class's rule and leaves the
  members to the tree.
- Declaring lines: each line under `## Where each class is
  declared` reads `` - <class>: `<path or glob>`[, `<path or glob>`] ``,
  names a class the rules above it name, and gives paths or globs
  that match a file the tree holds or one a work item of the sprint
  adds. A line in another form is a violation, class `mechanical`:
  `/converge` skips it. A class the rules do not name, or a path
  that matches neither, is a violation, class `mechanical` where
  the rules or the tree hold an obvious successor, `judgment`
  otherwise.
- Internal by default: quote each rule that classes a class as
  internal and anchors none of the intent's exceptions, and each
  passage that lists internal elements outside a public class's
  exceptions. Each is a violation, class `mechanical`: an element no
  rule or exception makes public is internal, so the fix deletes the
  passage and the class's line under `## Where each class is
  declared`. A rule that names an internal class only so an exception
  can make one of its members public stands.

### Reference coverage

On each docspec body and the surface intent body, read the
surface intent at `.ok-planner/surface/surface.md` with the surface
intent delta in its place, and every docspec under
`.ok-planner/docspec/` with each docspec delta in its place, a
retired one removed. Every class a rule makes public, and every
class an exception draws a public member from, is named under the
`## Lists` of a reference docspec. A guide, a tutorial, or any
docspec without `## Lists` does not count. A class no reference
docspec lists is a violation, class `mechanical`: the fix drafts a
`### New docspec` delta from the reference shape template that
lists it, or, where a delta of the sprint dropped the class from a
reference docspec, restores it there.

### Claim grounding

A Rationale records why the owner decided and needs no
verification to be legal; its one shape rule is the capability
rule under Decision form above (a Rationale sentence claiming a
capability no Choice clause commits to). The same holds for an
Alternatives bullet's account of why an option lost. Never flag
reasoning because it cannot be verified.

Verify only claims about this repository — what a file does, what
a script runs, what a config sets, what a dependency is pinned to,
what a vendored image contains — in whatever section they appear.
Read the file; run the grep. A claim the repository contradicts is
a finding, class `mechanical` where the repository determines the
correct text and no commitment changes. Accept everything else —
an external service's behavior, an ecosystem convention, the
owner's weighing of costs — without research; its unverifiability
is never a finding. Do not follow a claim beyond the repository,
and do not turn a grounding check into a code review.

### Cross-reference integrity

Every `see also: <slug>` and `concept:<slug>` / `story:<slug>` /
`decision:<slug>` / `subject:<slug>` / `practice:<slug>` reference
in a body, every practice's `subject:` frontmatter, and every slug
bullet under a docspec's `## References` resolves to an
artifact of the matching kind: a live file
(`.ok-planner/design/<kind>s/<slug>.md`,
`.ok-planner/subjects/<slug>.md`, or
`.ok-planner/practices/<slug>.md`), or one a delta of the sprint
adds. A reference to an artifact a delta of the sprint retires does not
resolve. One that does not resolve is a violation: repoint it or
remove it.


### Agreement

A body contradicts no other body the sprint carries that it cites
or that cites it, and no live artifact it cites or amends. Read an
amendment against the live artifact it amends: what changed is what
the owner signs off on, so a claim it introduces that contradicts
an artifact it cites is a violation, and so is anything it drops
silently. A drop is silent where no work item, ruling, or other
delta of the sprint names it. Class `mechanical` where the sprint's
work items, its rulings, or another body decides which text holds;
`judgment` otherwise, and the question to the owner names both
texts.

### Suggested prohibitions

Read every body for each sentence that forbids something: one that
says an actor never does a thing, must not or may not do it, or
that a thing is refused. A sentence the live artifact the delta
amends already states is the owner's, and so is one the `stated`
lines of your brief quote as stated. Every other forbidding sentence
is a suggested prohibition. Record each one as a `prohibitions`
item, with the reason the `stated` lines give for it, or
`no reason recorded`:

    .ok-planner/bin/tasks item add --pool prohibitions --key <key> --task <task> --state open --field body="<delta heading>" --field sentence="<the sentence, quoted>" --field reason="<the reason the stated lines give, or no reason recorded>" --body "<the line or section heading>"

Recording a suggested prohibition is not a failure. A suggested
prohibition with no reason recorded fails the body's `prohibitions`
rule, class `mechanical`: the fix gives the harm the sentence guards
against as its reason, or removes the sentence where it guards
against none.

### The checklist

Each kind of body owes one verdict for each rule its row names:

| Kind | Rules |
|---|---|
| concept, story, decision, subject, practice | `self-containment`, `current-state-only`, `form`, `grounding`, `cross-references`, `agreement`, `prohibitions` |
| docspec, surface intent | `current-state-only`, `form`, `grounding`, `cross-references`, `agreement`, `prohibitions`, `reference-coverage` |

`self-containment` and `current-state-only` are the two rules under
"Rules to enforce". `self-containment` skips a subject's
`## How to find them`. `form` is the section for the body's kind:
Concept form, Story form, Decision form, Subject form, Practice
form, Docspec form, or Surface intent form. `grounding` is Claim
grounding, `cross-references` is Cross-reference integrity,
`agreement` is Agreement, `prohibitions` is Suggested prohibitions,
and `reference-coverage` is Reference coverage.

Record each verdict as one `verdicts` item:

    .ok-planner/bin/tasks item add --pool verdicts --key <key> --task <task> --state passes --field body="<delta heading>" --field rule=<rule> --field set=<n> --body "<what the rule's section asks recorded, or one line naming what you checked>"
    .ok-planner/bin/tasks item add --pool verdicts --key <key> --task <task> --state fails --field body="<delta heading>" --field rule=<rule> --field set=<n> --field class=<mechanical|judgment> --body "<the record>"

A pair that passes holds one `passes` verdict. A pair that fails
holds one `fails` verdict per violation, each naming one passage,
and no `passes` verdict. A rule's section that asks a result
recorded whether or not it fails, such as a concept's narrowing or
a subject's count, puts the result in the verdict's body. The
fixer's check records its verdicts with `--field check=fix` in place
of `--field set=<n>`.

A `fails` verdict's body is the record:
- The line number or section heading
- The offending text, quoted
- The rule it violates, and the sentence of the rule where its
  section quotes one
- How to fix (mechanical), or the question the owner must answer
  (judgment)

Its class is `mechanical` or `judgment`. `mechanical`: the rules
determine the compliant text and writing it changes nothing the
project commits to — a forbidden section to strip, a dangling
cross-reference with an obvious live successor, a heading brought
to shape, a mechanism tail stripped from a story whose commitment
survives. `judgment`: compliance requires the owner to decide
something — a boundary that cannot be stated without naming a file,
a story with no honest benefit clause, a decision whose violation
no reading could detect.

Settled findings: where a pair's only failure is a finding a
`settled` line of your brief lists, record `passes` and name the
settlement in the verdict's body. A violation in text written after
the settlement is a new failure.

### Anti-padding

- Flag nothing under `.ok-planner/discoveries/`.
- Record verdicts only on the bodies your brief names. A live file
  or a cited artifact is read only as the rules above read it.
- Flag no prose style. The form rules are structural — which
  citations and sections are present. Claim grounding is about
  truth: flag a sentence for what it asserts, never for how it
  reads.
- Research no external service to settle a claim.
- Flag no concept for missing content the rule does not
  require; the concept form above, with its existence and
  invariance tests, is the whole requirement. The same holds for
  a subject, a practice, a docspec, and the surface intent: their
  forms above, with the practice definitions, are the whole
  requirement.
- Grade no severity. Every violation is a failure.
```

## The task prompts

Replace `[SPRINT PATH]` with the sprint's path and `[RULES PATH]` with the rules file's path; everything else is invariant.

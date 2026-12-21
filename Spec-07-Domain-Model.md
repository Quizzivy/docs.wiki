_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-06-Class-Join-Codes) · [Next](Spec-08-Screens-and-Routes-Teacher)_

## 7. Domain model (frontend types)

Mirrors §13. IDs are UUID strings; timestamps ISO 8601 UTC.

```ts
interface User {
  id; email; fullName;
  displayName?: string;
  avatarUrl?: string;
  hasPassword: boolean;                 // false for Google-only accounts
  linkedProviders: ('google')[];
  mustChangePassword: boolean;
  createdAt;
}

type PermissionKey = 'content.tests.write' | /* … */ 'system.leads';  // the 22 keys of 70 §4.1, in catalogue order
type Workspace = 'teacher' | 'admin' | 'app';

interface CurrentUser extends User {    // the signed-in user only; a payload about anyone else carries User
  role?: CurrentUserRole;               // the role the user holds, for display; never read to decide what the user may do
  permissions: PermissionKey[];         // the role's effective keys, in catalogue order
  workspaces: Workspace[];              // derived from permissions; the web guards read these (§5.4)
  phone?: string;
  locale?: 'vi' | 'en';
  timeZone?: string;
  preferences?: UserPreferences;
}

interface CurrentUserRole {             // on the caller's own document only; the server always sends it
  id: UUID;
  builtinKey: 'admin' | 'teacher' | 'assistant' | 'student' | null;   // null for a custom role
  name: string;                         // the stored name, 1 to 60 characters
}

interface UserPreferences {
  theme?: 'light' | 'dark' | 'system';
  workspace?: 'teacher' | 'admin';      // the console the user last switched to; a built-in Admin opens it after sign-in
  compactTables?: boolean;
  largerTestText?: boolean;
  assignmentDefaults?: {
    mode?: AssignmentMode;              // F1: the mode a new assignment starts from
    durationMinutes?: number;
    shuffleQuestions?: boolean;
    showScore?: boolean;
    blockCopyPaste?: boolean;
    requireFullscreen?: boolean;
  };
}

interface Class {
  id; name; description?;
  scheduleLabel?: string | null;        // 1 to 120 characters
  room?: string | null;                 // 1 to 60
  studentCount: number;
  selfJoinEnabled: boolean;
  joinCode?: { hint: string; expiresAt: string; maxUses: number | null; usesCount: number } | null; // teacher responses only; the code itself comes from getJoinCode, or from listClasses with withCodes (§6.4)
  averageScore?: AttemptScore | null;   // teacher responses only (T-R4.18)
  createdAt;
}

interface MediaAsset {
  id; kind: 'image' | 'audio';
  url: string;                          // short-lived signed URL
  mimeType: string; bytes: number;
  durationMs?: number;                  // audio only
  originalFilename: string;
}

type QuestionType =
  | 'single_choice' | 'multiple_choice' | 'true_false'
  | 'fill_blank' | 'short_answer'
  | 'tfng' | 'matching' | 'essay';

type QuestionLevel = 'pre_a1' | 'a1' | 'a2' | 'b1' | 'b2' | 'c1' | 'c2';
type QuestionSkill = 'grammar' | 'vocabulary' | 'reading' | 'listening' | 'writing' | 'speaking';

interface AudioPolicy {
  maxPlays: number | null;              // null = unlimited
  allowSeek: boolean;                   // default false for listening
  showTranscriptAfterSubmit: boolean;
  allowPause?: boolean;                 // default true; the server always sends it (§11.1)
}

// What a student receives: the same four fields, all present.
interface StudentAudioPolicy extends Required<AudioPolicy> {}

interface Question {
  id; type: QuestionType;
  level: QuestionLevel | null;
  skill: QuestionSkill | null;
  prompt: string;                       // Markdown, rendered sanitized
  media?: MediaAsset;
  mediaAlt?: string;                    // image only; frozen at publish; read to students by a screen reader
  audio?: AudioPolicy;                  // present iff media.kind === 'audio'
  transcript?: string;                  // admin-authored; student sees it only per policy
  options?: { id; text; isCorrect: boolean }[];
  blanks?: { id; ordinal: number; acceptedAnswers: string[]; caseSensitive: boolean }[];
  points: number;
  explanation?: string;
  sampleAnswer?: string;                // short_answer and essay; ADMIN ONLY, never in a student payload
  selectCount?: number | null;          // multiple_choice: "choose exactly N", 2..7
  maxWords?: number | null;             // short_answer: word limit, 1..100; advice, never truncation
  matchAllowReuse?: boolean | null;     // matching only, where it is required
  matchItems?: { id; ordinal: number; key: string; text: string; correctOptionId: string }[];  // matching; the choices are options
  rubric?: { id; ordinal: number; label: string }[];   // essay; at most six criteria
  tags: string[];
}

interface Section { id; title; instructions?; questionIds: string[] }

interface Test {
  id; title; description?;
  sections: Section[];
  totalPoints: number;                  // server-computed
  status: 'draft' | 'published' | 'archived';
  currentVersion: number;
  nextVersion: number;                  // server-computed: the number the next publish takes (last published + 1), whatever was deleted
  createdAt; updatedAt;
}

interface IntegrityPolicy {
  requireFullscreen: boolean;
  blockCopyPaste: boolean;
  maxFocusLoss: number;                 // -1 = none allowed; 0 = unlimited; stored, not applied under flexible
  onLimitExceeded: 'warn' | 'flag' | 'auto_submit';   // stored, not applied under flexible
}

// F1. strict: the deadline is the earlier of the start plus the time limit and
// the student's close, and the leaving rule acts. flexible: the deadline is the
// student's close, and no absence submits or locks the paper (§10.2).
type AssignmentMode = 'strict' | 'flexible';

// R9. How an assignment counts in the gradebook (§8). The weight is the source
// of truth: a category's share of a term is derived from the weights of the
// term's assignments, never stored. A weight of 0 keeps the column visible and
// out of the Final. Every assignment made before R9 reads test, 10.
interface GradebookSettings {
  category: 'test' | 'homework';
  weight: number;                       // whole number, 0 to 100
}

interface Assignment {
  id; testId; testVersionId; testVersion: number;
  targets: { classIds: string[]; studentIds: string[] };
  window: { opensAt: string; closesAt: string };
  mode: AssignmentMode;                 // omitted on a write: strict on a create, the stored mode on an update
  durationMinutes: number;              // server-enforced under strict; stored, not applied under flexible
  maxAttempts: number;
  shuffleQuestions: boolean; shuffleOptions: boolean;
  review: {
    showScore: boolean; showCorrectAnswers: boolean; showExplanations: boolean;
    release: 'on_submit' | 'after_close';   // when a result is released; on a write, omitted keeps the stored value
    showClassAverage: boolean;              // whether the result may carry classAverage; omitted on a write keeps the stored value
  };
  integrity: IntegrityPolicy;
  studentNote: string | null;           // the teacher's note on the Test intro; plain text, trimmed, at most 500 characters (counted before trimming on a write); null clears
  gradebook: GradebookSettings;         // R9; omitted on a write: test, 10 on a create, the stored values on an update; never locked
  status: 'scheduled' | 'open' | 'closed';
}

type AttemptStatus = 'in_progress' | 'submitted' | 'timed_out' | 'graded' | 'voided';

interface Attempt {
  id; assignmentId; studentId; testVersionId; attemptNo: number;
  status: AttemptStatus;
  startedAt; deadlineAt; submittedAt?; gradedAt?;
  answers: Record<string, Answer>;
  audioPlays: Record<string /*questionId*/, number>;   // server-authoritative (§11.4)
  score?: { earned: number; total: number; pendingManual: number; band?: number };  // band: only when every scored question is a graded essay
  integrity?: { focusLossCount: number; flagged: boolean };
}

type Answer =
  | { type: 'choice'; optionIds: string[] }
  | { type: 'true_false'; value: boolean }
  | { type: 'fill_blank'; values: Record<string, string> }
  | { type: 'text'; value: string }
  | { type: 'matching'; pairs: Record<string /*itemId*/, string /*optionId*/> };
```

An option or a blank keeps its id across saves of its question: a write that sends an id the question holds updates that row, one that omits the id or sends an id the question does not hold creates a new one, and one that leaves a row out deletes it. An id read from a question therefore stays valid until its option or blank is removed.

The engine writes a true/false answer as `choice`, with the id of the option the student chose. `{ type: 'true_false'; value: boolean }` is the legacy form: the server still accepts and grades it (`true` is the first option), but no screen sends it.

**Question types, answers and marking.** Each type, the answer the engine sends and how it is marked when the attempt is submitted:

| Type | What the teacher authors | Answer | Marked |
|---|---|---|---|
| `single_choice` | 2 to 8 options, one correct | `choice`, one id | all or nothing |
| `multiple_choice` | 2 to 8 options, at least one correct | `choice`, the ids picked | all or nothing: every correct option and no other |
| `multiple_choice` with `selectCount` N ("Choose N", 2 to 7, at most the options less one) | exactly N options correct | `choice`; the engine keeps at most N, the (N+1)th pick replacing the oldest | `round(points × correct picks ÷ N, 2)`; more than N distinct picks scores 0 |
| `true_false` | the options `True` and `False`, one correct | `choice`, one id (`true_false` `{value}` is the legacy form) | all or nothing |
| `tfng` | three options in fixed order, `True`, `False`, `Not given`, one correct; never shuffled, labelled in the reader's language by position | `choice`, one id | all or nothing, as a single choice |
| `fill_blank` | gaps, each with accepted answers and a case rule | `fill_blank`, a value per blank | `round(points × blanks matched ÷ blanks, 2)`; a value matches after Unicode NFC, collapsing white space and, unless the blank is case-sensitive, lower-casing |
| `short_answer` | an optional sample answer and an optional `maxWords` (1 to 100) | `text` | by hand, in points |
| `essay` | an optional sample answer and up to six rubric criteria; default 9 points | `text` | by hand, on a band |
| `matching` | 2 to 12 choices (the options, keyed i, ii, iii …, none marked correct) and 2 to 20 items (keyed A, B, C …), each naming its correct choice; with `matchAllowReuse` false a choice answers at most one item | `matching`, `pairs` from item id to option id | `round(points × items matched ÷ items, 2)` |

An unanswered question scores 0. A word limit is advice, never truncation: the engine counts words as it is typed (a whitespace-separated token, a hyphenated word or a number counting once) and flags "too many", the server stores whatever was typed, and the grader sees the over-limit badge and decides.

**The band rule.** An essay is graded on a band from 3 to 9 in half steps. Without criteria the teacher picks the band; with criteria the teacher picks a band for each, and the essay's band is their mean rounded half up to 0.5, `floor(mean × 2 + 0.5) ÷ 2` (6.25 → 6.5, 6.75 → 7.0). The band becomes points as `manual_score = round(band × points ÷ 9, 2)`, so at the default 9 points the points equal the band, and `final_score`, Finish grading and every total stay in points. `AttemptScore.band` is the essays' points-weighted mean band rounded to 0.5, present only when every scored question on the paper is a graded essay. A student sees bands, criteria and correct matches only on the result, behind the review policy (§9, §15), never while taking the test.

**Invariant:** an attempt references `testVersionId`. Editing a published test creates a new version; in-flight attempts keep rendering the version they started with. In the student flow, test content is fetched **only** via `GET /app/attempts/:id`.

**Learn (R10).** A word list and a course belong to one teacher, as a test does.

```ts
type PartOfSpeech = 'noun' | 'verb' | 'adjective' | 'adverb' | 'phrasal_verb';

interface WordList {
  id; name: string; level: QuestionLevel | null; description: string | null;
  wordCount: number; access: ContentAccess; owner: PersonRef; sharedWith: number; createdAt; updatedAt;
}

interface Word {
  id; term: string; partOfSpeech: PartOfSpeech | null; meaning: string | null; example: string | null;
  audioAssetId: string | null; audio: MediaAsset | null;   // null: the browser's voice reads the word
}

type LessonKind = 'reading' | 'video' | 'listening' | 'flashcards' | 'test';

interface CourseUnit {
  id; title: string;
  releaseRule: 'open' | 'after_previous' | 'on_date';
  releaseOn: LocalDate | null;                             // set exactly when on_date
  lessons: CourseLessonRow[];
}

interface CourseLesson {
  id; kind: LessonKind; title: string; status: 'draft' | 'published';
  missing: 'body' | 'media' | 'word_list' | 'test' | null; // what its kind still needs before it can be published
  minutes: number | null; estimatedMinutes: number | null; // what the teacher set, and the estimate
  body: SemanticContent | null;                            // the text of a reading, the notes of a video or a listening
  media: MediaAsset | null; wordList: LessonWordList | null; test: LessonTest | null;
  course: PersonRef; unit: PersonRef; access: ContentAccess; updatedAt;
}
```

What a student reads is typed apart (`Flashcard`, `FlashcardsHome`, `StudentCourse`, `StudentLesson`), so a field added for teachers cannot reach a student.

---

### 7.1 Word milestone content contract (foundation)

Every question write and publication uses the same interaction invariants:
nonempty prompt and option text, supported type, choice/key cardinality,
nonempty accepted blank answers, unique blank ordinals matching the prompt,
media/audio consistency and content projection validity. Single-choice and
true/false require exactly one correct option; true/false has exactly two options.
Points must be greater than zero, no greater than 999999.99 and have no more than
two decimal places. Do not silently round source or teacher-entered points.
Publication requires a nonempty exam and an exact total within numeric(8,2).

Teacher question metadata is nullable: level is `pre_a1`, `a1`, `a2`, `b1`,
`b2`, `c1` or `c2`; skill is grammar, vocabulary, reading, listening, writing
or speaking. Bank and shared-group authoring requests cap choice arrays at eight;
existing stored arrays remain readable, copyable, publishable and restorable.
The stored editable contract is separate from the capped request contract.
Import assessment also refuses an included question above the authoring cap;
excluded questions do not prevent commit. Publishing freezes both metadata
fields, including grouped questions, and restoring a version preserves them.
Draft test-list skills are distinct, sorted and omit null values.

Question-bank filtering is OR within level or skill and AND across dimensions.
`tagMatch=any|all` preserves today's any default. Each metadata facet omits only
its own dimension while retaining the other filters and normal owner scope;
tag enumeration omits tag filtering. These reads do not promise a new atomic
cross-query snapshot or measured performance.

`ContentDocument` is an application-owned discriminated union: `legacy_markdown_v1`
retains the exact historical Markdown string; `semantic_v1` contains typed
paragraphs, three heading levels, lists, tables, asset references and inline
text/marks, safe links, line breaks and stable gaps. Its normative structural
schema is in `api/openapi.yaml`; aggregate and cross-node rules are described in
[the content contract](Plan-19-Content-Contract) and enforced by both domain
validators. Unknown fields, answer metadata, raw HTML nodes and editor-specific
JSON are refused. Text is not rewritten or Unicode-normalized during validation.

The general content components and value object provide the foundation for the
inline option and question prose profiles below. Each new profile needs matching
persistence, publication, restoration and delivery before enabling its writes.
Media/group integration is pending.
The renderer never resolves an asset ID
without an authorized media binding. Existing question payloads above remain the
active contract with the additive option and prose rollouts below.

**Inline option rollout (W-05a).** Choice options may carry optional `content`
using the `OptionContent` subset: exactly one semantic paragraph of text marks
and line breaks. Existing option text is literal, not Markdown, and stays exact.
`text` is the deterministic plain projection when `content` is present. Preserve
both fields in bank copies, version snapshots, restored drafts, previews,
attempts, results and teacher review. The document cannot contain links, gaps,
assets, source metadata or answer keys; grading remains in normalized columns.
An omitted document on update may retain existing formatting only when the
current option ID and text match. Stale or changed legacy writes fail atomically;
explicit `content: null` removes formatting. Options are plain inputs, as the
deck draws them; `VITE_RICH_OPTION_EDITOR=true` (off in production)
enables the pilot affordance to format plain options; readers and editing
existing rich options remain available. This is not an import release or final
editor acceptance. Grouped content and shared audio remain on their existing paths until their
separate integration gates pass.

**Question prose rollout (W-05b).** Since R4 (v0.10.0) a prompt and an
explanation are written in the rich editor by every teacher, in the builder, the
bank's question editor, the group composer and the import review; the opt-in
`VITE_RICH_QUESTION_EDITOR` is gone. Optional `promptContent` and
`explanationContent` support semantic paragraphs, headings, lists and tables with
text marks, breaks and safe links. `QuestionContent` excludes assets and gaps;
`QuestionPromptContent` additionally allows bound gaps for fill-blank questions. `prompt`/`explanation`
are exact plain projections when their document exists; otherwise they retain
legacy Markdown semantics. Rich fill-blank prompts require a bijection between gap node IDs and blank
`gapId` values. Labels never bind answers. Legacy `{{n}}` prompts retain ordinal
binding; rich explanations support all five types.
Snapshots, restoration, bank duplication and all relevant readers preserve these
fields. Active attempts and learner previews never contain explanations; results
release both explanation fields only when `review.showExplanations` permits it.
Legacy writes omitting a rich field must leave its companion string unchanged;
otherwise the update fails atomically. Explicit null clears a document. A
field is written in the form it is stored in: a document in the rich editor, a
Markdown string in the Markdown editor; a field with no text is rich text, and
so is the builder's and the group composer's starter prompt, which opens empty
under the placeholder while its text is still the starter. The
form changes only through "Switch to Markdown" (which keeps text, bold, italic,
strikethrough, headings, lists, tables and links, and drops underline,
superscript and subscript) and "Apply conversion", each after its confirmation.
"Markdown" is unavailable while a fill-in-the-blank prompt holds a gap, because
the gaps bind the accepted answers. Markdown, for the teacher and the student,
reads GitHub's tables and `~~strikethrough~~` and no other GFM syntax.
Conversion from Markdown is explicit, validates the supported subset
and refuses unsupported structures (for example a table's column alignment,
raw HTML, code, images, quotations and links that are not HTTPS) without
changing the original.

Formatted clipboard content follows the same principle: parse locally into the
allowlisted semantic vocabulary, preview the complete resulting field, and apply
only after confirmation. Preserve supported marks, list starts, table spans and
safe links; adapt fonts, colors and spacing to the application's design. Reject
files, active/hidden content, unbound gaps, unsupported styles or incomplete
structure as one paste. The one exception is an image inside copied content
(`img`, `picture`, `svg`, `video`, `canvas`): it is left out without being
loaded, and the preview says how many were left out; a paste holding nothing
else is refused like a file. No fallback to text without the teacher explicitly using
plain-text paste. The converter cannot infer answer keys from visual formatting.
Cancel/stale preview leaves current edits unchanged; one undo reverses insertion.
Field profiles and aggregate budgets apply to the whole resulting document.

### 7.2 Word milestone group ordering (approved, not yet enabled)

For the new group-aware delivery version, `shuffleQuestions` shuffles complete
question groups and standalone questions as units within each section. Sections
retain their authored order. Members of a shared passage/listening/cloze group
retain their authored order even when the groups move. With shuffle disabled,
all units retain authored order. These rules were approved by Thuong as D-03.

Snapshot group membership and member order at publication. Persist the delivery
algorithm version with the assigned snapshot/attempt so reload, takeover and
restoration cannot choose a new deal; preserve stable answer IDs. Historical
versions/attempts continue using their existing section-scoped algorithm and
seeds. `test_versions.delivery_version` stores this marker: existing standalone
versions default to `section_v1`; prerelease group snapshots are classified as
`group_v1` without changing their content or identities. New publications
explicitly write `group_v1`, whose standalone ordering matches `section_v1`.
Rollback refuses to remove the marker while group-aware snapshots exist.
A choice member with semantic references to its option labels declares
`optionOrder: fixed`; assignment with option shuffling is rejected for that member.
Other members use `shuffle`; this never changes the member order inside a group.

### 7.3 Word milestone group graph (contract foundation, not yet enabled)

`QuestionGroup` owns ordered members and materials, optional rich instructions,
and explicit recording bindings. A material's gap targets either a choice member
or the stable `blankGapId` of a rich fill-blank member. Printed labels and mutable
answer-row IDs cannot bind responses. Each material gap has exactly one target;
a response appears only once across that group's material gaps. Gap names are
local to their material or question. Empty groups are valid drafts but cannot
publish; existing sections are not reinterpreted as groups.

What a material's gap prints to a reader (the student's test, the preview, the
result and the teacher's reviews of an attempt): a gap bound to a choice member
prints that question's number. So does a gap bound to a blank when it is the
only gap of the group that its question answers: it stands for the whole
question, which is how the builder's pane draws it (DG-231). Where several gaps
are answered by blanks of one question, each prints its own label, which is what
tells them apart. The grading queue's answer card knows the number of the answer
being marked only, and prints the other gaps' labels.

The complete resolved context is bounded to 200 members, 16 materials, 16 shared
recordings and 4 MiB, with per-document content limits still enforced. Materials
may repeat an audio asset but resolve it to one recording binding in the group;
the same asset cannot also grant a per-question allowance inside that group.
Distinct member recordings can keep their existing per-question policy. Asset
kind, existence, authorization and deletion locks remain required at persistence.

Copying remaps group, question, material, answer, gap and recording identities,
preserving all grading data, labels, order and content. Immutable media IDs are
reused through new protected bindings. The teacher-only group API and independent
bank editor and mixed builder are available on the milestone branch; release
still requires import and pilot acceptance gates. Relational ownership uses a nullable section owner for each group
(null means an independent bank group) and explicit ownership/order on its member questions.
Section units distinguish standalone questions from groups. Material gaps and
media references have relational bindings; cross-group response/playback links
are rejected. Owned children cannot be archived separately. Restrictive owner
foreign keys require explicit whole-graph cleanup; existing section deletion
cannot leave questions detached from their context. Internal graph creation and
copy materialization are atomic with their audits. Legacy question operations
hide or refuse owned children; active and archived groups protect referenced
media under the same asset lock used by deletion. Full-group editing checks an
aggregate revision; section groups also check the enclosing test revision. Edits
replace content and member order atomically. Bank archive/restore/delete checks
the same revision; permanent deletion requires archival and keeps audit history.
Removing a section-owned group deletes its complete draft graph and compacts unit
order. Copy materialization checks an observed source revision and creates new
editable identities. Draft/snapshot/delivery readers preserve the complete graph.
The builder inserts bank groups as complete independent copies into an explicitly
chosen section, and can save the current group graph as an independent bank copy.

A question crosses a group's boundary without leaving its test's draft. A standalone
question dragged into a section's group, or moved there from its menu, becomes a
member copy: the group gets a new question with new option and blank ids and shuffled
options, and the section's reference to the bank question is dropped. The bank
question is not touched, because other drafts may still reference it; the builder says
so after the drop. A member dragged out of its group becomes a unit of the section at
the drop position. Normally it keeps its id and becomes an ordinary question of the
bank, owned by the test's owner and so listed, editable and protected by the usual
reference check. A member that is an unedited copy of a bank question that is still in
the bank goes back as that original instead: the copy remembers the question it was
made from, it is removed, and the original takes the drop position, so a round trip
leaves one bank question, not two. A copy edited since stays a new bank question, and
the builder says so; one whose original is deleted, belongs to another teacher or is in
the test already is not restored. A member also moves to another group of the same
test, or to another place in its own, in place and under its own id, and keeps the
memory of its original. A member that a gap of its group's shared
material is bound to does not leave its group until the teacher unbinds it in Shared
content. A group left with no member stays as an empty draft and cannot publish. A
bank group is neither a source nor a destination. One transaction does the move under
the test's revision and the revision of every group it touches, so a stale tab meets
`STALE_WRITE`; it is not optimistic, and the builder goes on from the revisions in the
answer. No published version, deal or attempt is touched. The next publish freezes the
new structure, and a version diff against the draft reads a copy into a group as one
question removed and one added, not as a move.

Draft totals and tag filters include owned members alongside standalone questions.
Listening counts count each question once when it has its own audio or a shared
group recording. Independent bank groups are not part of a test's totals. The
legacy question-only whole-outline writer refuses a draft containing groups with
`GROUP_OUTLINE_REQUIRED` before changing metadata or structure; metadata-only
updates remain supported. The group-aware writer accepts complete mixed units and
moves whole groups transactionally. The builder keeps new section client identities
until server IDs arrive, preserving edits and order during acknowledgement. The
outline distinguishes group and standalone IDs, moves empty groups as units and
keeps continuous learner numbering across member questions. Group and outline
writes share a serialized enclosing-test revision. Only acknowledged own moves
advance the active group's revision baseline; external conflicts remain visible.
Preview and publication flush pending content and outline writes. Group findings
open the owning group editor instead of the standalone question endpoint.

The independent group bank supports search, remembered URL filters, newest-first
updates, inline/menu duplication and bulk archive/restore/permanent deletion.
Copies keep the teacher on the list with a small indicator. The group editor has
one active rich editor, ordered materials/members, explicit gap-target selectors,
authorized image/audio picking and upload, HTTPS links and shared recording policy.
Historical Markdown material remains editable. Material preview preserves undo
history; full desktop/phone preview uses the learner renderer without answer keys,
explanations or transcripts. Archived groups must be restored before editing.

Full-group autosave serializes writes with the observed revision, keeps newer
keystrokes when an earlier write is acknowledged, and flushes before route exit.
Incomplete edits remain locally recoverable. Quota/storage errors are visible;
only a server acknowledgement marks the matching revision saved. Recovery from a
stale revision never overwrites current data: the teacher can edit the recovered
content and save a fully remapped independent bank copy.

Publication freezes the entire group into version-owned rows, including ordered
units, member order, materials, stable gap targets and explicit recording policy.
Frozen context points only to frozen question/blank identities and immutable media;
editing or deleting a source group cannot alter it. The app role cannot update
these new snapshot graph rows. Deleting an unreferenced version removes its owned
graph together. Restoring a version replaces the current owned draft graph with
fresh editable copies and remaps both ends of material/blank gap links. Duplicating
a draft preserves mixed unit order and independently copies every group; standalone
bank references retain their existing duplication semantics. Permanent test deletion
removes its owned draft groups after the assigned-version reference checks pass.
Published previews resolve the selected default when no version is specified,
read one coherent frozen version, and expose ordered sections/groups plus safe
material bindings. Their projection never selects answer keys or transcripts;
media URLs come only from relational bindings on that version. Group material
appears before its first member, and material gaps link to the corresponding
question. Teacher playback consumes no student allowance. The builder's preview,
Test detail and the import's "Preview and create" draw the take-test engine in a
frame, Computer or a 390px phone, laid out by the frame's width rather than the
window's (T-D4.16, DG-188): the paper can be answered, and what is chosen is kept
only while the preview is open; nothing is saved, recorded for integrity or
counted as a play, no time is shown, because a time limit is the assignment's,
and Finish says that students submit there. The question group's preview dialog
keeps the read-only paper. Assignment detail › Questions draws no paper and no
test card: as the deck draws it, the tab is the item analysis and its AI insights
alone. Settings › Test & timing names the test, as a link to it once its versions
are read, with the pinned version's facts and the sentence that students get that
version, or took it once the assignment is closed (D-055).
Existing version questions and historical attempts are unchanged.

Archived tests must be restored before creating a draft from a version or changing
their default version. Both flat and grouped tests return `TEST_ARCHIVED` without
rewriting content. An unused, non-current version may still be deleted while its
parent is archived; existing reference checks continue protecting assigned history.

Start, resume and read-attempt responses include the same safe frozen group
projection. Membership comes from the attempt's version, regardless of the test's
current default. The tests module owns the reader, invoked through an application
port after attempt authorization. Shared media is reachable only through protected
relational bindings on a version the learner has an attempt on; assignment
targeting alone grants no media access. A missing context reader fails explicitly
instead of serving grouped questions without their materials. Learner material
is drawn by the renderer the teacher's preview shares: in a passage pane beside
the question from 768px, and below 768px in a drawer from the left that lies
over the question and opens from a handle at the screen's edge or by a swipe
(§9). A shared recording's card is drawn at its audio node in the stimulus pane,
in reading order, the drawer below 768px; with several recordings each card is
headed by its node's label, and a recording no node names is drawn after the
materials. The pane stays
mounted while the student moves between the group's questions and across 768px,
so a recording plays on behind a closed drawer. Stable gap targets navigate to the
question or blank input without losing pending answers. Group players stay mounted
across child navigation.

Learner results retain the frozen material when filtering questions and expose
only transcripts released by each recording's `showTranscriptAfterSubmit` flag.
The score, answer-key and explanation flags do not override that release policy.
Teacher paper review includes the complete shared transcript and that attempt's
recording counts. Grading by question includes only the selected question's
group, without an aggregate playback count across students. Material links focus
the matching question where navigation is available. Review playback is unlimited
and does not append attempt playback events or change recorded counts. Legacy
flat results/reviews keep their existing payload and require no group reader.

### 7.4 Reviewing words (R10)

- **The schedule is an SM-2 variant, worked out by the server.** A new word, or one whose last grade was Again: Again comes back in 1 minute, Hard in 1 day, Good in 3, Easy in 7. After that, with interval I and ease E: Hard `max(1, round(I × 1.2))`, Good `max(3, round(I × E))`, Easy `max(7, round(I × E × 1.3))`, at most 365 days. E starts at 2.5, stays from 1.3 to 3.0 and moves by −0.20, −0.15, 0 and +0.15. A grade button shows the interval it will give.
- **A word is known** when its interval is at least 7 days and its last grade was not Again. Every "known" and "mastered" figure uses this rule.
- **How a word is going** has one of four names, over the students of the reader's classes that have the list, tested in this order: *not started*, nobody has graded it; *mastered*, 70 % or more know it; *hard*, at least three have graded it and half or more of their last grades are Again or Hard; *learning*, the rest.
- **New words** come in list order, up to the class's daily number (5, 10, 15 or 20). A student of two classes with one list gets the larger number, not the sum. Words that are due have no limit, and a flashcards lesson offers its whole list.
- **A day counts** once the student grades a word in it, in their own time zone. The days in a row end today or yesterday.

### 7.5 Courses and lessons (R10)

- **A unit is open** when its rule holds (open now; every published lesson of the unit before is done; its date has come), the course has started for the student's class and, at one unit a week, when its week has come. Inside an open unit a lesson opens once the one before it is done. Nothing is stored and no timer runs: the server works it out at each read, in the student's time zone.
- **What has opened stays open.** A lesson published late locks nothing a student had reached, and a start day moved later closes no unit.
- **The earliest class decides** for a student whose classes share a course. Archived classes are left out.
- **Done** is pressed for a reading, a video and a listening lesson, reached for flashcards when every word of the list has been graded once, and read from the attempts for a test: handed in.
- **A test lesson is an ordinary assignment**, one per teacher who gives the course, made from that teacher's defaults and open for 365 days at a time, extended while a class has the course. Its window does not hold the order: the lesson gate does. `startOrResumeAttempt` answers `409 LESSON_LOCKED` for a lesson that is not open, and never refuses to resume a live attempt. Such an assignment is in Grading and the Assignments list, and nowhere that describes a class's schedule or its grades.
- **Who needs a look**: *not started*, no lesson done three days after the student could begin; *stuck*, the same lesson for three days or more; *behind the pace*, the class's pace is in a later unit than the student.
- **A course points only at its owner's** word lists and tests. Deleting a list or a file that a lesson uses, or a course a class that is not archived has, is refused.

---

_Section of [Quizzivy — Frontend Portal & Data Model Specification](Spec-v0-3) · [Previous](Spec-06-Class-Join-Codes) · [Next](Spec-08-Screens-and-Routes-Teacher)_


---
<sub>Generated from [`docs/quizzivy-spec-v0.3.md`](https://github.com/Quizzivy/docs/blob/develop/docs/quizzivy-spec-v0.3.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->

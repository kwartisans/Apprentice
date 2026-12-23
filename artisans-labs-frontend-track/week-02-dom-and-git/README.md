# Week 2: DOM & Git
**Dates:** 13 January – 19 January 2027
**Submit by:** Friday 17 January, 5:00 PM
**Prerequisite:** Week 1 PRs merged
**Labs this week:** 2

---

## Lab 1 — Note Taking App
**Topic:** DOM & Browser APIs · localStorage · Event Delegation · Accessibility

### What you will learn
- Full DOM CRUD (create, read, update, delete)
- Event delegation with a single listener
- `localStorage` and `sessionStorage`
- Form validation and keyboard navigation
- Light/dark theme with preference persistence

### Assignment
Build a fully functional note-taking app in vanilla JavaScript:

1. **Note CRUD:** Create, display, edit, and delete notes — synced to `localStorage`
2. **Organisation:** Archive toggle, tags with a sidebar filter, search by title/content/tags
3. **Events:** One delegated listener for all note actions; keyboard navigation (Enter/Escape); focus management
4. **Storage:** `localStorage` for notes and preferences; `sessionStorage` for draft state
5. **Validation:** Title is required; show inline error messages; submit disabled until valid
6. **Themes:** Light and dark mode toggle, saved to `localStorage`

**Requirements:**
- ES6 modules: `storage.js`, `noteManager.js`, `ui.js`, `themes.js`
- Semantic HTML only — no CSS frameworks
- All note actions accessible via keyboard
- Notes persist across page refreshes

**Stretch goal:** Add Markdown preview (render `**bold**`, `_italic_`, `# heading`).

### How to submit
1. Branch: `week-02/lab-01/your-name`
2. Add your project to: `week-02-dom-and-git/lab-01/your-name/`
3. PR must include a screenshot showing notes list, a note open, and the dark theme

---

## Lab 2 — Note App: Git Version Control
**Topic:** Git · Branching · Pull Requests · Conflict Resolution

### What you will learn
- Three-branch workflow: `main`, `dev`, `feature/<name>`
- Writing meaningful commit messages
- Opening and reviewing Pull Requests
- Resolving merge conflicts

### Assignment
Extend your Lab 1 Note App by adding 4 features, each on its own branch:

1. **Export/Import:** Export notes as JSON; import with duplicate prevention and validation
2. **Categories:** Group notes into folders/categories with filter and badge display
3. **Rich Text:** Bold, italic, underline, and list formatting saved to `localStorage`
4. **Shareable Links:** Generate a read-only shareable link; copy to clipboard

**Workflow for each feature:**
1. Branch from `dev`: `feature/<feature-name>`
2. Make at least 3 meaningful commits
3. Push and open a PR into `dev` with: description, changes made, testing steps, and screenshots
4. Assign your TA as reviewer

**Requirements:**
- Public GitHub repo with at least 4 merged PRs and 12 total commits
- A `GIT_WORKFLOW.md` file documenting your branching strategy and commit conventions
- Resolve at least one real merge conflict (document it in `GIT_WORKFLOW.md`)

**Stretch goal:** Add a `CONTRIBUTING.md` with your team's Git conventions.

### How to submit
1. Branch: `week-02/lab-02/your-name`
2. Add a link to your public repo in: `week-02-dom-and-git/lab-02/your-name/README.md`
3. PR must include a screenshot of your merged PR history on GitHub

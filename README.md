# Categorize & Sort Student Papers (AI Agent Skill)

An autonomous AI agent skill designed to accurately categorize, visually verify, sort, and rename collections of student test papers or assignment images from messy folders into clean, standardized directories (`LastName_FirstName`).

---

## Why This Skill Is Needed

When processing photos of physical test papers or handwritten assignments captured via phone cameras or scanners:
- **Stacked Papers**: Images frequently capture multiple sheets stacked on a desk. Background papers or stray names can mislead basic OCR or quick classification attempts.
- **Ambiguous Filenames**: Mobile phone captures (`IMG_1724.jpg`, `att.xyz.jpg`, `.HEIC`) provide zero context about which student submitted the paper or the page sequence.
- **Verification Bottlenecks**: Manual sorting across dozens of students is time-consuming and prone to human misplacement.

This skill equips AI coding agents with a **rigorous, multi-phase agentic workflow** leveraging exact visual inspection (`view_file`), multi-agent parallel audit passes (`invoke_subagent`), and safe two-step batch renaming.

---

## Repository Structure

- **[`SKILL.md`](./SKILL.md)**: The core specification-compliant agent skill file containing required YAML frontmatter (`name`, `description`) and detailed execution instructions.
- **[`README.md`](./README.md)**: This human-facing overview, usage guide, and architecture documentation.

---

## Installation & Usage

### Option 1: Workspace Installation (Recommended)
Clone this repository directly into your project's `.agents/skills/` directory so the agent automatically discovers it when working inside the workspace:

```bash
mkdir -p .agents/skills/categorize_student_papers
git clone https://github.com/charusui/categorize_papers_skill.git .agents/skills/categorize_student_papers
```

### Option 2: Global Installation
Place the skill inside your global agent configuration root so it is automatically available across all your projects:

```bash
mkdir -p ~/.gemini/config/skills/categorize_student_papers
git clone https://github.com/charusui/categorize_papers_skill.git ~/.gemini/config/skills/categorize_student_papers
```

---

## The 5-Phase Agent Workflow

```
[Phase 1: Format Pre-Processing] ➔ Convert `.heic` photos to `.jpg` & list images
                               ⬇
[Phase 2: Visual Extraction]     ➔ Inspect foreground sheet via `view_file` to read name
                               ⬇
[Phase 3: Directory Sorting]     ➔ Create `LastName_FirstName` folders & relocate files
                               ⬇
[Phase 4: Multi-Agent Audit]     ➔ Spawn parallel subagents to visually verify 100% accuracy
                               ⬇
[Phase 5: Meaningful Renaming]   ➔ Safe sequential renaming (`LastName_FirstName_Page_X.jpg`)
```

### Phase 1: Discovery & Format Conversion
Detects all image formats (`.jpg`, `.jpeg`, `.png`, `.heic`). If Apple `.heic` photos are present, converts them automatically to standard `.jpg` using Python (`pillow-heif` + `PIL`) before inspection.

### Phase 2: Visual Inspection (`view_file`)
Instead of relying on ambiguous filenames, the agent opens and visually inspects each image. It reads the student's name on the **active foreground/top sheet** while ignoring background sheets. Unidentified or blank sheets are routed to an `others` directory.

### Phase 3: Directory Organization
Standardizes names into `LastName_FirstName` (e.g., `Doe_John`, `Smith_Jane`), creates the folder structure, and relocates the files.

### Phase 4: 100% Multi-Agent Visual Audit
To guarantee zero misclassifications, the agent launches parallel research subagents (`invoke_subagent`). Each subagent independently calls `view_file` on every relocated image inside their assigned folders to confirm a 100% match. Discrepancies are fixed immediately and empty directories cleaned up.

### Phase 5: Meaningful Sequential Renaming
Renames images within each student folder to `LastName_FirstName_Page_1.jpg`, `Page_2.jpg`, etc. (`Unassigned_Paper_Page_1.jpg` for `others`). Uses temporary intermediate filenames (`.tmp_rename`) to guarantee zero file-locking errors or overwrite collisions.

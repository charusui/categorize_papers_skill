---
name: categorize_student_papers
description: Automatically categorizes, verifies, sorts, and renames student test papers or assignment images from a folder into organized student-specific directories (LastName_FirstName) with 100% visual verification.
---

# Categorize & Sort Student Papers (Agent Instructions)

This skill instructs the agent on how to accurately categorize, visually verify, sort, and rename collections of student test papers or assignment images into clean, standardized folders ready for Google Drive or LMS submission.

---

## Phase 1: Discovery & Pre-Processing (Format Conversion)

1. **Scan the Directory**: Identify all image files (`*.jpg`, `*.jpeg`, `*.png`, `*.heic`).
2. **Convert HEIC to JPG** (if applicable):
   If `.heic` files are present, convert them to high-quality `.jpg` files using Python (`pillow-heif` + `PIL`) before proceeding:
   ```python
   from PIL import Image
   from pillow_heif import register_heif_opener
   import glob, os

   register_heif_opener()
   for heic_file in glob.glob("*.heic") + glob.glob("*.HEIC"):
       jpg_file = os.path.splitext(heic_file)[0] + ".jpg"
       if not os.path.exists(jpg_file):
           img = Image.open(heic_file)
           img.convert("RGB").save(jpg_file, "JPEG", quality=95)
   ```

---

## Phase 2: Visual Inspection & Name Extraction

When dealing with photos of physical test papers, papers are frequently **stacked** or captured at angles. Do **NOT** rely on guesswork or basic file names.

1. **Inspect Every Image via `view_file`**:
   - Look specifically at the **foreground/top sheet** where the student's name section is located.
   - Extract the exact name written (e.g., `Name: Doe, John A.` or `Jane Smith Section-A`).
2. **Standardize Folder Naming (`LastName_FirstName`)**:
   - Convert full names into a clean `LastName_FirstName` format (e.g., `Doe_John`, `Smith_Jane`).
   - For papers where no name is written, illegible, or missing, assign them to a designated **`others`** folder.

---

## Phase 3: Initial Sorting & Folder Creation

Using PowerShell or Python, create the student directories and move the categorized images:

```powershell
$root = "."
# Example: Create directory and move file
if (!(Test-Path "$root\Doe_John")) { New-Item -ItemType Directory -Path "$root\Doe_John" }
Move-Item -Path "$root\IMG_0001.jpg" -Destination "$root\Doe_John" -Force
```

---

## Phase 4: 100% Multi-Agent Visual Verification & Audit

To prevent false positives or errors caused by stacked sheets where a background paper was mistakenly read:

1. **Launch Parallel Research Subagents (`invoke_subagent`)**:
   - Divide the sorted folders among 2 or more subagents.
   - Instruct each subagent to call `view_file` on every single file inside their assigned directories.
2. **Verify & Cross-Reference**:
   - Each subagent confirms whether the student name on the **top/foreground sheet** matches the `LastName_FirstName` folder name.
   - Report any discrepancies/mismatches in a structured summary table (`File Path`, `Extracted Student Name`, `Target Folder`).
3. **Correct Mismatches & Cleanup**:
   - Move any mismatched files to their correct `LastName_FirstName` folders immediately.
   - Remove any empty folders remaining after relocation:
     ```powershell
     Get-ChildItem -Directory | Where-Object { (Get-ChildItem $_.FullName -File).Count -eq 0 } | Remove-Item -Force
     ```

---

## Phase 5: Meaningful Sequential Renaming

Once 100% accuracy is confirmed across all folders, rename the images themselves to be meaningful and self-documenting.

1. **Naming Pattern**:
   - Student Folders: `LastName_FirstName_Page_1.jpg`, `LastName_FirstName_Page_2.jpg`, etc.
   - Unassigned Folder (`others`): `Unassigned_Paper_Page_1.jpg`, `Unassigned_Paper_Page_2.jpg`, etc.
2. **Safe Renaming via Temporary Files (`.tmp_rename`)**:
   Always rename files in two steps to completely eliminate file locking errors or overwrite collisions:
   ```powershell
   $folders = Get-ChildItem -Directory | Sort-Object Name
   foreach ($folder in $folders) {
       $files = Get-ChildItem -Path $folder.FullName -Filter "*.jpg" | Sort-Object LastWriteTime, Name
       $tempFiles = @()
       foreach ($file in $files) {
           $tempPath = "$($file.FullName).tmp_rename"
           Move-Item -Path $file.FullName -Destination $tempPath -Force
           $tempFiles += Get-Item $tempPath
       }
       $idx = 1
       foreach ($t in $tempFiles) {
           $prefix = if ($folder.Name -eq "others") { "Unassigned_Paper" } else { $folder.Name }
           $newName = "${prefix}_Page_${idx}.jpg"
           $newPath = Join-Path $folder.FullName $newName
           Move-Item -Path $t.FullName -Destination $newPath -Force
           $idx++
       }
   }
   ```

---

## Best Practices & Tips

- **Always prioritize top sheet accuracy**: When test papers are stacked on a table, make sure to read the name on the active paper at the front/top of the stack.
- **Use clear progress reporting**: Keep the user updated on exactly how many files have been checked, matched, corrected, and renamed.
- **Maintain clean directories**: Ensure no leftover temporary `.heic` duplicates or empty folders remain before concluding the task.

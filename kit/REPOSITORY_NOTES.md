# Document Repository (new)

A browsable library of the *actual* training files — manuals, electrical drawings,
spare-part lists, certificates, format sheets — organised as a tree by machine and
category. Opens alongside the chatbot.

## How it's organised
```
repository/<machine_id>/<Category>/<the real file>
```
Example (shipped for Posimat):
```
repository/posimat/Operator Manuals/Operator Manual (EN).pdf
repository/posimat/Electrical Drawings/Electrical Diagram.pdf
repository/posimat/Mechanical & Parts/Mechanical Parts.pdf
repository/posimat/Spare Parts/Recommended Spare Parts — MASTER.pdf
repository/posimat/Spare Parts/Recommended Spare Parts — Giramat.pdf
repository/posimat/Safety & Compliance/CE Declaration (EN).pdf  (+ ES)
repository/posimat/Formats & Data/Format Label 01.xlsx
```
Categories are shown in this order: Operator Manuals, Electrical Drawings,
Mechanical & Parts, Spare Parts, Maintenance, Safety & Compliance, Formats & Data, Other.

## Using it
- Sign in → hub → **Document Repository** tile.
- Pick a machine tab → expand a category → **Open** (views the real file in a new tab)
  or **Save** (downloads it).

## Adding documents — two ways
1. **Drop files in the repo folder** (what I did): create
   `repository/<machine>/<Category>/<file>` and commit. They appear automatically —
   the category is just the folder name. Add a new category by making a new folder.
2. **Admin upload button** (in the repository view): uploads a file to that machine +
   category. These are stored on the Render **persistent disk** (`/var/data/repository`)
   so they survive redeploys, and they don't bloat your git repo. (Requires the disk from
   Stage 2; admins = `TRAINMATE_ADMINS`.)

## Routes
- `GET /repository` → the full tree (per machine → categories → files).
- `GET /file/<machine>/<category>/<name>` → the real file (PDF/image inline, others
  download; add `?dl=1` to force download).
- `POST /admin/repo_upload`, `POST /admin/repo_delete` → admin only.

## Notes
- Big files are fine (GitHub allows up to 100 MB/file; the electrical diagram is ~19 MB).
  To keep git light, you can instead upload large/extra docs via the admin button (disk).
- Nothing about the chatbot changed — it still answers per machine with diagrams, streaming,
  language and voice.

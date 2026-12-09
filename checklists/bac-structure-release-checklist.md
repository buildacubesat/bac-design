# BAC Structure Release Checklist

The steps for releasing one or more structure parts from a bac-structure feature branch. Modelled on the BAC Hardware Release Checklist; conventions: Project & Tooling Guide §2.1 (licensing), §2.2 (versioning and merging), §2.3 (STEP and 3MF metadata), §2.11 (status labels), §2.12 (sign-off). Git is this checklist's history.

A release is one tag per part. Variants that always change together share one tag: a change to one variant would also be made to all others (all rail sizes and edges, all PCB holder lengths, the deployment switch parts). Variants that change on their own get one tag each (end pieces, EPS bay, heatsinks). The tag is the part's docs URL slug, `docs_url()` in its module.

A part's files live in `freecad26/[part]/` (FreeCAD 26.3, as `kicad10/` in bac-hardware); its releases in `freecad26/[part]/releases/`.

**Prerequisites**

- FreeCAD 26.3 (`freecadcmd` on the PATH)
- For full assemblies, fetch the boards once:
  ```
  freecadcmd generator/tools/fetch_boards.py
  ```

**Preparation**

0. Pick names – used everywhere:
   - `[display]`: Part Name vVrR, e.g. Rail v3r1
   - `[tag]`: part-name[-variant]-vVrR, e.g. `rail-v3r1`, `eps-hs-lower-cm5-v1r1`
   - `[part]`: the tag without its version, e.g. `rail`, `eps-hs-lower-cm5` – the folder `freecad26/[part]/`
   - `[version]`: vVrR, e.g. `v3r1`
   - `[family]`: the generator's part family, e.g. `rail`
   - `[variants]`: the variants in this tag, comma-separated, e.g. `frame` for `end-frame-v1r2`; `all` when the tag holds every variant of the family
1. Make sure you are on the correct feature branch
   ```
   git branch
   git switch <branch>
   ```
2. Pull latest changes
   ```
   git pull
   ```
3. Prune local tags
   ```
   git fetch --prune --prune-tags
   ```

---

**Artifacts & Documentation** *(repeat for each part)*

4. Check the design
   - `VERSION` in the part module is the one to release; a geometry change to a released variant needs a new version (from step 12 on the build enforces it)
   - The assemblies pass with this version (release.py runs the part's own checks in step 5)
     ```
     PART=assembly CONFIG=all freecadcmd generator/build.py
     ```
   - `DEVIATION.md` lists every deliberate change from the previous release
5. Generate the release files
   ```
   PART=[family] VARIANT=[variants] freecadcmd generator/release.py
   ```
   *Writes `freecad26/[part]/releases/[version]/artifacts/` – the files you upload in step 18: STEP (anodised parts as `-dev` and `-flight` machining sizes), drawings, 3MF and STL for printed parts, the render, the ordering instructions – with `dfm-report.md` and `sha256sums` next to `artifacts/`. It drafts the release summary as `freecad26/[part]/releases/[version].md`; if that file exists, it is not overwritten and the new draft goes to `summary-draft.md` beside it. The run ends with `0 open DFM finding(s)`: fix a finding, or accept it in the module's `DFM_ACCEPTED` with the reason.*

   The render `bac-[tag]-render.webp` comes from `bac-cad-preview`, which release.py calls when it is on the PATH (`RENDERS=yes` makes a missing tool an error). Install it once from the bac-utils checkout:
   ```
   uv tool install './tools/bac-cad-preview[step]'
   ```
   To render by hand (machined parts from the STEP, printed parts from the 3MF, which renders red):
   ```
   bac-cad-preview freecad26/[part]/releases/[version]/artifacts/<model file> --out-dir /tmp
   mv /tmp/<model file stem>.webp freecad26/[part]/releases/[version]/artifacts/bac-[tag]-render.webp
   ```
6. Check the files in `artifacts/`
   - Drawings: version and date in the title block, docs link `bac.page/[tag]`, a dev and a flight sheet for machined parts (dev only for FDM parts)
   - STEP opens with the right size, and its header names Manuel Imboden and nihil.space GmbH (§2.3); the 3MF opens in the slicer and carries the designer
   - Render shows the part as released
   - `dfm-report.md` has no **Open** line; every Accepted line is still true
7. Check the ordering instructions, `bac-[tag]-pcbway-ordering.md` (machined) or `bac-[tag]-printing.md` (printed), against the PCBWay CNC form: material, surface finish, tolerance, threads
8. Update repo README: part index, version and status label (`TESTING` until this version is tested, then `RELEASED`; see step 18)
9. Make or update the release summary
   - Fill in every `[bracket]` of `freecad26/[part]/releases/[version].md` in place (merge in `summary-draft.md` if step 5 wrote one, then delete it). It follows the release summary template in `templates/hardware/`. This file is the only copy: the Codeberg release takes its text from it
   - Links are full URLs, never relative: the text is shown outside the repository
   - Open an issue for every open test and to-do item, and a tracking issue for the next version; link them in the summary ("Tracked in #…") and put them into their milestone
10. Make or update bac-page URL:
    ```
    bac-page [docs-url] "[tag]"
    ```
    *(use `--edit` flag to regenerate QR code)*

    The drawings print this link, and the release summary links it: open it once and check it lands on the part's docs page

---

**Git Workflow** *(repeat for each part)*

11. Check nothing unwanted is staged
    ```
    git status
    ```
12. Record the fingerprints
    ```
    RECORD=only PART=[family] VARIANT=[variants] freecadcmd generator/release.py
    ```
    *Writes nothing but `generator/fingerprints/[family].json`, after checking that the STEP files in `artifacts/` (step 5) still have the current geometry; it fails if the design changed since step 5 (then go back to step 5). One tag per run, so a tag you are not releasing never gets recorded. From the release commit on, build.py and release.py fail when a recorded variant's geometry changes.*
13. Make release commit, signed off
    - Update revision history in README
    - Add the generator as a whole – part module, shared code, fingerprints – plus the part folder `freecad26/[part]/` (summary and FCStd files; the FCStd files go through git LFS) and the repo README. Naming single files is how a changed helper gets left out of the tag. Everything changed under `generator/` goes into this commit, so commit unrelated work before step 4
    - Commit message: `[tag]`
    ```
    git add generator freecad26/[part] README.md
    git status
    git commit -s -m "[tag]"
    ```
14. Make signed tag
    ```
    git tag -s [tag] -m "Release [display]"
    ```
15. Verify the tag signature, and that no design file changed after the tag
    ```
    git tag -v [tag]
    git diff --stat [tag] -- generator
    ```
    *The diff prints nothing. If a design file changed after the tag, commit the change and move the tag before the Codeberg release exists:*
    ```
    git tag -d [tag]
    git push origin --delete refs/tags/[tag]
    git tag -s [tag] -m "Release [display]"
    ```
    *The second line is only needed for a tag that was already pushed.*

    Then fill the commit hash into Version Control in `freecad26/[part]/releases/[version].md` and commit it before the push:
    ```
    git rev-parse [tag]^{commit}
    git add freecad26/[part]/releases/[version].md
    git commit -s -m "[tag]: commit hash in release summary"
    ```
16. Repeat steps 4–15 for all remaining parts in the branch
17. Push commits and tags
    ```
    git push
    git push --tags
    ```

---

**Codeberg Releases** *(repeat for each part)*

18. Create Codeberg release from tag
    - Run the diff of step 15 once more: it prints nothing
    - Title: `[display]`
    - Upload everything in `freecad26/[part]/releases/[version]/artifacts/` (the step 5 run). `dfm-report.md` and `sha256sums` stay local
    - Check the attachment list against "Files in This Release" in the summary
    - Release notes: the text of `freecad26/[part]/releases/[version].md`, unchanged. A later correction goes into the file first and from there into the release
    - Tick **pre-release** while the part is `TESTING`. Once this version is tested, untick it and set `RELEASED` in the summary and the repo README (§2.11)
19. Open the release page and verify tag, attachments and release notes; the links in the notes work
20. Relabel the previous release of this part
    - In `freecad26/[part]/releases/[previous].md`, and from there in its release notes: `DEPRECATED` (works, but superseded) or `DO NOT USE` (known defect), and a "Superseded by" line pointing at the new release
    - A release from before the summary files (the Fusion releases) is edited on Codeberg only
    - The repo README lists the new version only (step 8)
21. Close the issues this release resolves and the tracking issue of this version; move what is left to the next version's tracking issue and milestone

---

**Merge**

22. Switch to main and pull
    ```
    git switch main
    git pull
    ```
23. Merge feature branch with a descriptive commit
    ```
    git merge --no-ff <branch> -m "merge: <branch description> into main

    - Part Name vVrR (brief description)
    ..."
    ```
24. Push
    ```
    git push
    ```
    *Never squash and never rebase a tagged branch: either leaves the tags off `main`.*
25. Delete the feature branch once every tag of this branch is on `main`
    ```
    git fetch
    git tag --merged origin/main | grep [tag]
    git branch -d <branch>
    git push origin --delete <branch>
    ```

---

**Promotion**

26. Announce and promote the release:
    - Post in Discord (release summary + Codeberg release link)
    - YouTube post or short
    - Check the part on docs.buildacubesat.space after the next build

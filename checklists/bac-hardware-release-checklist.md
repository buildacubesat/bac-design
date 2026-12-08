# BAC Hardware Release Checklist

The steps for releasing one or more boards from a bac-hardware feature branch. Conventions: Project & Tooling Guide §2.1 (licensing), §2.2 (versioning and merging), §2.11 (status labels), §2.12 (sign-off). Git is this checklist's history.

**Preparation**

0. Pick names – used everywhere:
   - `[display]`: Board Name vVrR
   - `[tag]`: subsystem-board-name-vVrR, e.g. `eps-main-board-v2r3`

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

**Artifacts & Documentation** *(repeat for each board)*

4. Check the design, then run artifact generation
   - In KiCad: Update PCB from Schematic leaves nothing to change, ERC and DRC are clean, the title block carries the revision and date of this release. Save.
   - The same checks from the command line. Schematic parity lists where board and schematic disagree – footprints, their links to the symbols, attributes such as DNP. Left in, they become centroid lines the BOM lacks and BOM lines without a part number.
     ```
     kicad-cli sch erc --severity-error --exit-code-violations -o /tmp/erc.rpt [project].kicad_sch
     kicad-cli pcb drc --schematic-parity --severity-error --severity-warning -o /tmp/drc.rpt [project].kicad_pcb
     ```
     *ERC exits with 5 on an error. `/tmp/drc.rpt` shows no errors and no schematic parity findings; other warnings are judged as in KiCad.*
   - Generate. On a board with the thin BOM scheme, add `--freeze dev`: it writes the frozen dev project next to the project folder; zip it for the release.
     ```
     bac-kicad-generate-artifacts [projectfolder] --ibom
     ```
5. Check all output files on the Desktop
   - The centroid file lists the same parts as the BOM (nothing that is DNP, nothing missing)
   - `…-bom-issues.csv` is empty, or every line in it is understood
   - Every BOM line has a part number; footprints that take several parts carry the right quantity
6. If needed: manually make pinout graphic
7. If BOM: make manual corrections and notes, upload to DigiKey for a public list, add tags like `[tag]` or e.g. `devkit-v1` if part of an assembly – copy the public list URL for use in step 10 and the release
8. Make or update README from template (bac-design `templates/hardware/`)
   - Add DigiKey public list URL as sourcing instructions link
   - Open problems of this revision go under Known Limitations; test reports and to-do lists do not go into the README
9. Update repo README: board index, version and status label (`TESTING` until this revision is tested, then `RELEASED`; see step 19)
10. Make or update release summary from template (bac-design `templates/hardware/`)
    - Save it as `releases/[vVrR].md` in the board folder. This file is the only copy: the Codeberg release takes its text from it and docs.buildacubesat.space pulls it in
    - Links are full URLs, never relative: the text is shown outside the repository
    - Add DigiKey public list URL as sourcing instructions link
    - Open an issue for every To-Do item and every open test, and a tracking issue for the next revision; link them in the summary ("Tracked in #…") and put them into the milestone they belong to
    - Make the PCBWay fabrication and assembly instructions from their templates, as `.md`
11. Make or update bac-page URL:
    ```
    bac-page [docs-url] "[tag]"
    ```
    *(use `--edit` flag to regenerate QR code)*
12. docs.buildacubesat.space needs no edit: the Hardware Index follows the board index of the repo README (step 9) and the release summary follows the file of step 10. The site rebuilds every night; to see it sooner, start the docs workflow in bac-docs by hand after step 18

---

**Git Workflow** *(repeat for each board)*

13. Check nothing unwanted is staged
    ```
    git status
    ```
14. Make release commit, signed off
    - Update revision history in README
    - Add the board folder as a whole – KiCad files, README and `releases/[vVrR].md` – plus the repo README and any library file changed for this board. Naming single files is how the final board gets left out of the tag
    - Commit message: `[tag]`
    ```
    git add [boardfolder] README.md
    git add <library files changed for this board>
    git status
    git commit -s -m "[tag]"
    ```
15. Make signed tag
    ```
    git tag -s [tag] -m "Release [display]"
    ```
16. Verify the tag signature, and that no design file changed after the tag
    ```
    git tag -v [tag]
    git diff --stat [tag] -- [boardfolder]
    ```
    *The diff prints nothing. If a design file changed after the tag, commit the change and move the tag before the Codeberg release exists:*
    ```
    git tag -d [tag]
    git push origin --delete refs/tags/[tag]
    git tag -s [tag] -m "Release [display]"
    ```
    *The second line is only needed for a tag that was already pushed. Other machines drop the old tag with step 3.*

    Then fill the commit hash into Version Control in `releases/[vVrR].md` – the summary cannot hold the hash of its own commit – and commit it on the feature branch before the push:
    ```
    git rev-parse [tag]^{commit}
    git add [boardfolder]/releases/[vVrR].md
    git commit -s -m "[tag]: commit hash in release summary"
    ```
    *From here the diff of this step lists `releases/[vVrR].md` and nothing else. That is expected; any other file is a design change after the tag.*
17. Repeat steps 4–16 for all remaining boards in the branch

18. Push commits and tags
    ```
    git push
    git push --tags
    ```

---

**Codeberg Releases** *(repeat for each board)*

19. Create Codeberg release from tag
    - Run the diff of step 16 once more: it lists `releases/[vVrR].md` at most
    - Title: `[display]`
    - Upload artifacts from Desktop: the ZIP (Gerbers, drill, centroid), schematic PDF, dev BOM CSV, BOM HTML, render WebP, the pinout WebP if there is one, panel files if the board is panelized, the frozen dev project as a ZIP
    - Upload the PCBWay fabrication and assembly instructions, `…-pcbway-ordering.md` and `…-pcbway-assembly.md` (step 10). They are written by hand, not by `bac-kicad-generate-artifacts`, so they are not on the Desktop with the rest
    - Check the attachment list against "Files in This Release" in the summary: every file marked Included is attached
    - Attach the STEP model like the other files, also the large ones (about 16 MB for the 6-layer boards). Release files are not kept on external storage: such a link breaks when the other place changes
    - Attach only what this list names – Codeberg's storage is shared with every other project there
    - Release notes: the text of `releases/[vVrR].md`, unchanged. A later correction goes into the file first and from there into the release
    - Add DigiKey public list URL as sourcing instructions link
    - Tick **pre-release** for a revision that is not tested yet. The board keeps `TESTING` and its pre-release until this revision is tested – also when it ships, for example with a dev kit. Once it is tested, or its copper is identical to a tested revision and the release says so, untick pre-release and set `RELEASED` in the summary, the board README and the repo README (§2.11)

    *A fix found before the merge that still belongs to this revision: push it to the feature branch, move the tag (step 16) and update the release. Anything later goes into the next revision.*

20. Open the release page and verify tag, artifacts, and release notes look correct; the links in the notes work

21. Relabel the previous release of this board
    - In `releases/[previous].md`, and from there in its release notes: the status becomes `DEPRECATED` (works, but superseded) or `DO NOT USE` (known defect), and a "Superseded by" line points at the new release. A different board that takes over is named in a "Successor" line (release summary template)
    - A release from before the summary files is edited on Codeberg only
    - The repo README lists the new revision only (step 9)

22. Close the issues this release resolves and the tracking issue of this revision; move what is left open to the next revision's tracking issue and milestone

---

**Merge**

23. Switch to main and pull
    ```
    git switch main
    git pull
    ```
    *If `main` is checked out in a second worktree (e.g. `~/bac/bac-hardware-main`), `git switch main` fails and the next commands would run on the feature branch. Run steps 23–25 in that worktree instead: `cd` there, then `git pull`.*
24. Merge feature branch with a descriptive commit
    ```
    git merge --no-ff <branch> -m "merge: <branch description> into main

    - Board Name vVrR (brief description)
    - Board Name vVrR
    ..."
    ```
25. Push
    ```
    git push
    ```
    *Tags travel with their commits – all releases now point to commits reachable from `main`. Never squash and never rebase a tagged branch: either leaves the tags off `main`.*

26. Delete the feature branch – a separate step, once every tag of this branch is on `main`
    ```
    git fetch
    git tag --merged origin/main | grep [tag]
    ```
    *Each tag of the branch is listed. Then:*
    ```
    git branch -d <branch>
    git push origin --delete <branch>
    ```

---

**Promotion**

27. Announce and promote the release:
    - Post in Discord (release summary + Codeberg release link)
    - YouTube post or short
    - *(Future)* Update store page
    - Check the board on docs.buildacubesat.space after the next build

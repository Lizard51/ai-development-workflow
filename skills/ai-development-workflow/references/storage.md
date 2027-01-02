# Storage optimization at project close

Only the user decides when the project is complete. Start the project-wide review only on their explicit closure decision. Acceptance, a successful export, a release, a handoff or a finished task alone does not trigger it. Use the user's retention policy and existing project instructions. For an active project, limit work to authorized task artifacts. An explicit request to archive or move an existing project can use this procedure directly.

## Identify what must survive

1. Locate the approved deliverable, source of truth, build and launch paths, validation evidence and dependencies. Inspect the actual files, version control status when available, local edits, ignored data and running jobs. Check for linked folders, shared dependencies and paths outside the project. Identify the largest items and measure the starting footprint in the affected locations.
2. Keep the final deliverable, current documentation, reusable modules, examples of solved problems and the files required for normal use accessible. Preserve the active repository structure, build manifests, lockfiles, tests and user-owned inputs. Keep enough evidence to reproduce important decisions.
3. Archive valuable material that is rarely needed, such as large editable sources, original media, supporting assets and recovery snapshots. Include dependencies, relative layout, versions and restore instructions. Avoid duplicating an existing verified archive. Keep confidential data under its existing protections. Use the agreed local destination.
4. Consider removing only confirmed disposable items, such as redundant exports, obsolete generated builds, temporary files and reproducible project-local caches. Check that they contain no unique work and that regeneration is feasible. A dependency directory may contain local changes or be needed offline. A file's age, size, extension or ignored status is insufficient evidence. Keep uncertain material.

## Apply changes safely

Check the user's authorization for the exact scope. A standing cleanup policy warrants a review, not blanket permission for destructive changes. Honor explicit authorization already given. Ask before irreversible removal or relocation outside that scope. Never change shared installations, other projects, external storage or remote repositories as part of routine cleanup.

Use an inventory of exact paths and verify resolved boundaries. Exclude linked targets, active files and unrelated data. Avoid broad deletion patterns. Stage moves by copying to a separate destination without overwriting existing files. Check space for the copy and archive. Preserve user edits and compare the source inventory again before removal.

Verify each archive by reading its contents and comparing the required files against the source, using hashes for critical artifacts. Restore a representative sample to a separate location and check dependencies, paths and usability. Confirm the final deliverable opens or runs at its destination. If verification fails or the source changed, keep the originals and resolve the discrepancy before proceeding.

Remove only the verified, authorized items. For an authorized move, remove the original after successful verification. Recheck the retained entry point and clean up temporary verification copies created during this work. Do not remove the only working copy of a deliverable or its recovery source.

## Record the outcome

Update the existing handoff and validation notes with current paths, archive contents, restoration steps, checks performed, limitations and any regeneration cost. Replace obsolete links. Report the measured before and after sizes and net savings across affected locations, counting the archive and retained copies. Distinguish logical file size from actual disk space where relevant. If nothing qualifies, finish without creating a new archive or report file.

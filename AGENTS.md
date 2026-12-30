# Silent Forest – Permanent Development Rules

## 1. Scope and quality
- Start new tasks from the latest origin/master.
- Implement exactly what the user requests. Do not expand the scope, redesign unrelated systems, or fix unrelated issues unless essential to the requested result.
- Preserve existing gameplay, graphics, audio, save data, controller support and the 3-station progression mechanic unless explicitly asked to change them.
- Maintain index.html as the single self-contained, playable final game.
- For each future user task that changes the game, increase the main menu .menu-version in index.html by 0.1 exactly once (Beta 0.1 → Beta 0.2 → … → Beta 0.9 → Beta 1.0). Keep one decimal place. Verify the label before committing.

## 2. Maximum resource efficiency
- Optimize for the user's credit usage budget without sacrificing correctness or requested quality.
- Locate relevant functions, classes and assets using targeted text searches and bounded code excerpts. Never dump the entire HTML file, embedded Base64 data, minified libraries or large assets into model context.
- Inspect only the affected systems and their necessary dependencies. Expand the investigation only when required to implement or validate the change safely.
- Prefer minimal, precise patches and reuse existing code, assets and helpers. Do not regenerate the entire HTML, duplicate assets or refactor working code unnecessarily.
- Avoid redundant searches, repeated file reads, unnecessary tool calls, excessive planning, speculative improvements and unnecessary dependencies.
- Use existing test utilities and targeted checks. Do not repeatedly run the same expensive tests without a relevant change.
- For example, when modifying an enemy's appearance, inspect and edit its model, materials and textures. Do not alter AI, combat, physics or unrelated enemies unless strictly necessary.

## 3. Validation
- Run checks proportionate to the task, including targeted browser tests when available and relevant.
- Verify the requested behavior and affected dependencies. Expand regression testing for changes to shared or critical systems.
- Fix introduced issues before publishing. Never claim tests passed if they were not run.

## 4. Mandatory Git workflow
- Every successfully completed code task must end with its changes integrated into master and published to GitHub automatically. Modify the master branch directly. You have my explicit consent to publish.
- Work directly on master or use a temporary branch as appropriate. Merge validated changes into master regardless of the working branch.
- Review git status and diff using concise summaries and bounded excerpts. Stage only task-related files, commit with a short descriptive message and push to origin master.
- If direct push is unavailable, use the supported pull request workflow and merge when permitted.
- Preserve newer remote changes, safely resolve conflicts and revalidate the integrated result. Never force-push, commit secrets or publish changes that fail validation.
- Verify that the final commit exists on remote master. Report blockers briefly. Skip commits if no changes were made.

## 5. Final response
- Return only a brief changelog, validation results and the commit hash or PR link.
- Do not print complete source code, large diffs or detailed reasoning in chat.

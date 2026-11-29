# Unity team project instructions

## Project

- Use Unity Editor `6000.6.8f1` and commit `ProjectSettings/ProjectVersion.txt` plus both files in `Packages/`. Check with the team before changing the editor, render pipeline, input system, or package dependencies.
- Open the repository root in Unity Hub. `Assets/Scenes/Main.unity` is the initial shared scene. Put gameplay scripts, prefabs, materials, audio and art in the corresponding `Assets/` folders as needed. Keep development notes in `docs/`.

## Editing

- Keep changes focused. Reuse existing C# scripts and components. Keep Unity references serialized when an Inspector assignment is appropriate. Check Console errors and relevant gameplay through its normal entry point.
- Coordinate ownership before editing shared scenes and prefabs. Build features in separate prefabs or work scenes where possible. Keep Unity's visible `.meta` files with every asset and folder. Move both the asset and its `.meta` together and preserve the GUID.
- Keep paths portable across Windows and macOS. Match filename casing exactly and use Unity asset paths with forward slashes. Keep Force Text serialization for reviewable Unity scenes and prefabs.

## Git and verification

- Start from the latest `main` and use a short-lived topic branch such as `feat/player-movement`, `fix/gate-trigger`, `docs/setup`, or `chore/import-assets`. Use `[type] message` commit subjects with types `feat`, `fix`, `refactor`, `chore`, `docs`, `style`, or `test`. Review the diff before staging and keep unrelated changes intact.
- Use `art/<topic>` for asset-focused work, including models, textures, animation, audio, and scene dressing. Keep assets required by a gameplay feature in its `feat/` branch so it can be tested together. Choose the commit type by intent. Use `feat` for a new asset, `style` for cosmetic tuning, `fix` for a broken asset or reference, and `chore` for asset housekeeping.
- Open a PR to `main` with the scope, Unity verification, and any coordinated shared-scene changes. Review the diff and checks before using GitHub’s Create merge commit option. For local integration use `git merge --no-ff`. Keep force pushes and history rewrites out of the workflow.
- Read `.gitattributes` before adding a binary. Review individual game assets at or above 20 MiB. Add a path-specific LFS rule before staging an approved exceptional asset. Keep Unity text serialization and C# in regular Git.
- Run the relevant scene in Play Mode and include the result in the PR. For build changes, use Unity Build Profiles for Windows x86-64 and test the full build folder on Windows. Distinguish editor checks, build generation, and actual target-platform execution.
- Keep credentials, build outputs, generated caches, and unauthorized third-party content out of Git. Check the asset redistribution license before import. Keep third-party asset attribution in `docs/` when applicable.

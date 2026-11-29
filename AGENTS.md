# Unity team project instructions

## Project

- Use Unity Editor `6000.6.8f1` and commit `ProjectSettings/ProjectVersion.txt` plus both files in `Packages/`. Check with the team before changing the editor, render pipeline, input system, or package dependencies.
- Open the repository root in Unity Hub. `Assets/Scenes/Main.unity` is the initial shared scene. Put gameplay scripts, prefabs, materials, audio and art in the corresponding `Assets/` folders as needed. Keep development notes in `docs/`.

## Editing

- Keep changes focused. Reuse existing C# scripts and components. Keep Unity references serialized when an Inspector assignment is appropriate. Check Console errors and relevant gameplay through its normal entry point.
- Coordinate ownership before editing shared scenes and prefabs. Build features in separate prefabs or work scenes where possible. Keep Unity's visible `.meta` files with every asset and folder. Move both the asset and its `.meta` together and preserve the GUID.
- Keep paths portable across Windows and macOS. Match filename casing exactly and use Unity asset paths with forward slashes. Keep Force Text serialization for reviewable Unity scenes and prefabs.

## Git and verification

- Start from `main` and use a short-lived `feature/`, `fix/`, or `art/` branch. Use `[type] message` commit subjects with types `feat`, `fix`, `refactor`, `chore`, `docs`, `style`, or `test`. Review the diff before staging and keep unrelated changes intact.
- Open a pull request and have a teammate review changes before merging. Coordinate any changes to the shared scene in the PR. Keep force pushes and history rewrites out of the workflow.
- Read `.gitattributes` before adding a binary. Review individual game assets at or above 20 MiB. Add a path-specific LFS rule before staging an approved exceptional asset. Keep Unity text serialization and C# in regular Git.
- Run the relevant scene in Play Mode and include the result in the PR. For build changes, use Unity Build Profiles for Windows x86-64 and test the full build folder on Windows. Distinguish editor checks, build generation, and actual target-platform execution.
- Keep credentials, build outputs, generated caches, and unauthorized third-party content out of Git. Check the asset redistribution license before import. Keep third-party asset attribution in `docs/` when applicable.

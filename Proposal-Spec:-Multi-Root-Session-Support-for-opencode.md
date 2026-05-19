This proposal defines a first pass implementation for enabling one opencode session to operate across multiple working directories. Today, an opencode session is anchored to a single directory. The proposed change preserves that behavior as the default while allowing users to add, view, rename, remove, and switch between registered working directories during the same session.

The first pass is designed for compatibility, safety, and usability. Existing sessions continue to work as they do today. New sessions still begin with one default working directory. Additional directories become available only after explicit user action, and paths outside registered directories continue to require explicit permission.

The scope is limited to core multi root session awareness, root aware tool behavior, user interface support, prompt context, validation, and client integration. Cross repository git orchestration, remote workspace synchronization improvements, and automatic root discovery are intentionally left for future work.

## 2. Objectives

1. Allow a single opencode session to work across multiple registered directories.

2. Preserve current single directory behavior for existing sessions.

3. Keep one primary directory as the default target for relative paths.

4. Allow users to manage additional directories from the terminal user interface.

5. Treat absolute paths inside registered directories as part of the active session.

6. Continue to require permission for paths outside every registered directory.

7. Make registered directories visible to the model through prompt context.

8. Keep the first pass focused, safe, and compatible.

## Current State

The current session behavior is centered on one working directory. Session creation, tool defaults, permission checks, snapshots, language server routing, and footer display all assume a single directory.

Tools can sometimes operate on absolute paths or temporary shell working directories, but this is not the same as first class session support for multiple registered directories. The system does not currently maintain an intentional list of working directories for a session, and paths outside the main directory are generally treated through external directory permission handling.

This proposal formalizes multi directory awareness while preserving the current primary directory behavior.

## Proposed User Experience

Users should be able to open a root management dialog from the session interface. The dialog should show all registered directories, clearly mark the primary directory, and provide actions for adding, renaming, making primary, and removing a directory.

The primary directory remains the default for relative paths. Additional directories are available through absolute paths or tool inputs that point inside those registered directories. This avoids ambiguity and keeps existing model behavior stable.

The footer should remain compact. It should show the primary directory and a count of additional registered directories, rather than listing every directory inline.

When a new directory is added, the session should receive a short system reminder so the model understands that the session can now work in that additional location.

## 3. Scope

### Included

1. Session support for multiple registered working directories.

2. A compatibility path where current sessions continue to load normally.

3. Root management through dedicated session operations.

4. Root aware path resolution for shell, search, read, write, edit, and patch operations.

5. Permission boundary updates so registered directories are trusted and unregistered directories are not.

6. Terminal user interface support for viewing and managing registered directories.

7. Footer updates that show the primary directory and the number of additional directories.

8. Prompt context updates so the model knows which directories are available.

9. Snapshot and language server updates where practical in the first pass.

10. Client type updates after the new session root operations are exposed.

### Excluded

1. Cross repository atomic git operations.

2. Multi repository branch management.

3. Remote workspace synchronization changes.

4. Per tool explicit directory selector fields.

5. Slash command argument parsing for direct command line root management.

6. Automatic discovery of sibling project directories.

7. Cross repository status dashboards.
<h1 align="center">Gitbutler - Stacked Branch Git Client on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-166534?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Gitbutler - stacked branches, commit editing, git client, branch management</i></p>

<p align="center"><img src="./assets/cover.png" alt="Gitbutler on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Get Started on Windows</h2>

<p align="center">
  <a href="https://anhwright.github.io/gitbutler/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Gitbutler

GitButler is a desktop Git client built by the GitButler team for managing stacked branches and editing commits in place. It runs on Windows and Mac and layers visual branch workflows on top of a standard Git repository.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit, 21H2) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | Network access for account sign-in and updates | Broadband connection |
| Storage | 300 MB free for install | 1 GB free for app data and caches |
| Repo support | Git 2.30+ compatible repositories | Repositories with a configured remote |

## Recipes

### Recipe 1: Create your first stacked branch

Split uncommitted work into two dependent branches instead of one pile.

1. Open your repository and click the **Branches** panel on the left.
2. Click **New Stack** and name the bottom branch.
3. Drag the changed files you want on the first branch into that lane.
4. Click **New Branch on Top** to create the dependent second branch.
5. Drag the remaining changes into the upper lane and commit each lane.

**Gotcha:** A stacked branch only builds cleanly if the upper branch's changes do not touch the same lines as the lower one.

### Recipe 2: Edit an existing commit message or contents
​
Rewrite history on a branch you have not pushed yet without the command line.

1. Select the branch in the **Branches** panel to show its commits.
2. Click the commit you want to change in the commits list.
3. Choose **Edit Message** to reword it, or drag new file changes into that commit.
4. Click **Save** to apply the rewrite.

**Gotcha:** Editing a commit that already exists on the remote rewrites its hash, so expect a force-push on that branch.

### Recipe 3: Move changes between stacked lanes

Reassign a file from one branch to another after you realize it belongs elsewhere.

1. Open the **Branches** panel and locate the file under its current lane.
2. Drag the file entry to the target lane in the stack.
3. Confirm the move in the **Changes** preview that appears.
4. Review the diff to confirm the file no longer appears in the source lane.

**Gotcha:** A move that breaks a dependency, such as an upper lane using an API the lower lane no longer defines, leaves the stack in a conflicting state.

### Recipe 4: Squash or split commits inside a lane

Clean up noisy commits before opening a pull request.

1. Select the branch and open its commit list.
2. To squash, drag one commit onto the commit below it until the merge target highlights.
3. To split, right-click a commit and choose **Split Commit**.
4. Assign the split-off file changes to the new commit and confirm.

**Gotcha:** Squashing across a stack boundary is blocked; squash only within a single lane, then reorder if needed.

### Recipe 5: Resolve a merge conflict in the GUI
​
Handle a conflict that appears after a rebase or remote update.

1. Trigger a fetch or rebase and watch for the conflict indicator in the **Branches** panel.
2. Click the conflicting commit to open the conflict view.
3. Pick **Ours** or **Theirs** per hunk, or edit the file in your configured editor.
4. Save the file and click **Mark Resolved** to continue the operation.

**Gotcha:** If your editor is not configured, GitButler opens the file in the default system editor, which may not highlight conflict markers.

### Recipe 6: Add a second remote and push a stack

Publish your stacked branches to a fork or a second remote.

1. Open repository settings and click **Remotes** then **Add Remote**.
2. Paste the remote URL and name it (for example, `fork`).
3. Select the stack in the **Branches** panel.
4. Click **Push** and choose the `fork` remote from the dropdown.

**Gotcha:** Each branch in the stack pushes separately, so the remote receives several refs and you must open a pull request per lane.

## FAQ

### How do stacks map to pull requests?

Each lane in a stack becomes its own branch, so each lane is a separate pull request targeting the branch below it.
​
### Does GitButler change my .git directory?

GitButler uses a virtual branch layer in its own workspace area and writes real commits and branches only when you push or apply.

### Can I use GitButler alongside the git command line?

Yes. Repositories opened in GitButler stay ordinary Git repositories, and CLI operations run normally, though you should refresh the app afterward.

### What happens to my stacks if I close the app?

Stacks persist in the local workspace and are restored when you reopen the repository, as long as you do not delete the workspace data.

## Notes

GitButler is a product of the GitButler team. Windows is a trademark of Microsoft Corporation. Git is a trademark of the Software Freedom Conservancy. All other product names are the property of their respective owners.

<!-- m:27e3d9f8a1 -->

---
name: Update ContainerizedAndroidBuilder git submodule
description: Guide updating the ContainerizedAndroidBuilder git submodule in rova_builder via the builder's TUI "Self-update" feature and committing the gitlink bump separately as "Auto-update submodule ContainerizedAndroidBuilder to <short-sha>".
---

# Update the ContainerizedAndroidBuilder submodule

`ContainerizedAndroidBuilder` is a git submodule, which is the core of the `rova_builder` TUI app. The builder must stay aligned with it, and **not** updated in isolation with an ad-hoc `git -C ContainerizedAndroidBuilder pull` or `git submodule update`, which in turn consists of other submodules. For that, the TUI builder provides the **Self-update** feature.

Use this skill when the user asks to update the `ContainerizedAndroidBuilder` git submodule (or the `rova_builder` itself). Go through the update guide, asking the user to confirm or perform the required actions when needed.

## Before updating

1. Work from the repository root, with a clean trees `git status --porcelain -uno` and `git -C ContainerizedAndroidBuilder status --porcelain -uno`, otherwise prompt the user to resolve or stash any local changes in `rova_builder` or inside `ContainerizedAndroidBuilder` first.
3. Note the current gitlink and submodule HEAD for later comparison:
   ```console
   git submodule status
   git -C ContainerizedAndroidBuilder rev-parse --short HEAD
   ```

## Update

1. Tell the user to launch the builder (`./builder.sh`) TUI from the repo root.
2. Tell the user to run the **Self-update** from the **Main menu** and follow the steps provided by updater.
3. Wait for the user to confirm that the upgrade was successful.

## After updating

1. Inspect what changed before committing anything:
   ```console
   git status --short
   git submodule status
   git -C ContainerizedAndroidBuilder status --short
   git -C ContainerizedAndroidBuilder log -1 --oneline
   ```
   A leading `+` in `git submodule status` means the checked-out submodule HEAD differs from the gitlink recorded in the index; `-` means the submodule is not initialized.
2. Wait for the user to review the changes.
3. Stage the submodule gitlink and commit using the expected message format.
4. Confirm with `grep` that the commit's message short SHA contains `git -C ContainerizedAndroidBuilder rev-parse --short HEAD`.

### What the commit message must look like after updating

Assuming the reference commit (short SHA) after updating the submodule is `c4824b9`:

```
Auto-update submodule ContainerizedAndroidBuilder to c4824b9

Signed-off-by: <name> <email>
```

Notice the `Signed-off-by` trailer in commit message due to `git commit --signoff`.

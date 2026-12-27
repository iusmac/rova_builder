---
name: Welcome Android Version
description: Welcome a new Android version in rova_builder by creating the <N>-dev/<N>-stable branches.
---

# Welcome a new Android version

`rova_builder` keeps one pair of long-lived branches per Android major version `<N>`:

- `<N>-dev` — points to the maintainer's kernel / device / vendor trees at revision `<N>-dev`.
- `<N>-stable` — points to the upstream crDroid trees at revision `<N>.0`.

Use this skill when the user asks to "welcome" a new Android version (e.g. `18`), to create a new `<N>-dev` branch, or to create/promote `<N>-stable` after working is done on the `<N>-dev` branch. Confirm the target Android version number with the user before making any git changes.

## Example

Assuming we want to welcome a new Android version (e.g. `N`) on a development (`<N>-dev`) branch. These are the steps to perform the branch creation, exact file edits, and signed-off commit:

1. Check `git status --porcelain -uno` is empty and confirm using `git branch --list <N>-dev` that the target branch do not already exist.
2. Create a new `<N>-dev` branch from the previous `<N-1>-dev` branch (fall back to `origin/<N-1>-dev` if the local branch is missing).
3. Perform the file edits using following steps (use exclusively the `sed` tool to perform replacements):
    - Replace **all** mentions of the previous branch with the new branch in the following files:
    ```
    README.md
    local_manifests/rova.xml
    ```
    - Update the upstream crDroid trees revision in `--android` and `--repo-revision` arguments located in the `builder.sh` file.
    - Update the `local_manifests/rova.xml` file according to the target branch.
    - Since it's a development branch, the line containing the dev-branch instability note (plus its extra blank line) should be preserved in the `README.md` file.
7. Wait for the user to review the changes and commit using the message appropriate for the target branch.
8. Since it's a development branch, propose the user to also update the `ContainerizedAndroidBuilder` dependency git submodule, which contains changes required to build the target Android version.

## What the commit message must look like depending on the branch

### Development (`<N>-dev`) branch

Assuming the branch is `18-dev`, based on `17-dev`:

```
Welcome to Android 18

Signed-off-by: <name> <email>
```

### Stable (`<N>-stable`) branch

Assuming the branch is `<N>-stable`, based on `<N>-dev`:

```
Use stable device tree sources

Signed-off-by: <name> <email>
```

Notice the `Signed-off-by` trailer in all commit messages due to `git commit --signoff`.

## What the `local_manifests/rova.xml` file must look like depending on the branch

Each manifest depending on the branch will have a `<remote>` with its corresponding `fetch` and `revision` attributes, and the `<project>`s its corresponding `path`s and `name`s.

### Development (`<N>-dev`) branch

Assuming the target Android version is `18`,

```
<remote name="iusmac" fetch="https://github.com/iusmac" revision="18-dev" />
<project path="kernel/xiaomi/rova" name="kernel_rova" remote="iusmac" />
<project path="device/xiaomi/rova" name="device_rova" remote="iusmac" />
<project path="vendor/xiaomi/rova" name="vendor_rova" remote="iusmac" />
```

### Stable (`<N>-stable`) branch

Assuming the target Android version is `18`.

```
<remote name="crdroid" fetch="https://github.com/crdroidandroid" revision="18.0" />
<project path="kernel/xiaomi/rova" name="android_kernel_xiaomi_rova" remote="crdroid" />
<project path="device/xiaomi/rova" name="android_device_xiaomi_rova" remote="crdroid" />
<project path="vendor/xiaomi/rova" name="android_vendor_xiaomi_rova" remote="crdroid" />
```

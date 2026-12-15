# workflows
Reusable workflows
## build_and_release_mcmod.yml
this builds and releases a minecraft mod from its source, to use it create a file ```.github/workflows/build.yml``` with the following content:
```
on: [push, workflow_dispatch]
jobs:
  build:
    uses: TGGamesYT/workflows/.github/workflows/build_and_release_mcmod.yml@main
    permissions:
      contents: write
```
## build_and_release_mcmod_branches.yml
this builds the mod on **every branch** of the repository (e.g. one branch per Minecraft version) the same way as `build_and_release_mcmod.yml`, and uploads all the jars to **one** release. When run you can pick which branches to build: `only_branches` builds just those, `exclude_branches` skips those (comma or space separated, `*` wildcards allowed, both empty = all branches). To use it create a file ```.github/workflows/build-all-branches.yml``` with the following content:
```
on:
  workflow_dispatch:
    inputs:
      only_branches:
        description: "Only build these branches (comma separated, * wildcards ok). Empty = all"
        required: false
        default: ""
      exclude_branches:
        description: "Don't build these branches (comma separated, * wildcards ok)"
        required: false
        default: ""
jobs:
  build:
    uses: TGGamesYT/workflows/.github/workflows/build_and_release_mcmod_branches.yml@main
    with:
      only_branches: ${{ inputs.only_branches }}
      exclude_branches: ${{ inputs.exclude_branches }}
    permissions:
      contents: write
```
The release is tagged with the version part the branches share (`1.21.8-26.11.23` and `26.4-26.11.23` → `26.11.23`), or else the default branch's version; `.1`, `.2`, … is appended if that release already exists. Branches that fail to build are left out of the release.

# `action-setup-build-env`

> Sets up source and build directories for the Phlex build environment.

## Usage

```yaml
- uses: Framework-R-D/action-setup-build-env@780fd75b00a291df6a42d9d2337651330ebdb907 # v1
  with:
    input-name: value
```

## Inputs

| Name | Description | Required | Default |
|------|-------------|----------|---------|
| `source-path` | Path where source code is checked out | false | `phlex-src` |
| `build-path` | Path for build directory | false | `phlex-build` |

## Outputs

| Name | Description |
|------|-------------|
| `source-dir` | Absolute path to source directory |
| `build-dir` | Absolute path to build directory |

## Path contract

Trusted Python 3.12 or newer from the runner or container image is required; this action does not install Python.
Install Python 3.12+ before this step, or select a runner/container image that provides it.
Source/build inputs must be nonempty workspace-relative paths without traversal or control characters.
Existing symlinks must remain inside the workspace, and the source/build directories must not overlap.
Redundant `.` segments and repeated or trailing separators are normalized.
Both paths are validated before build-directory creation or output publication.
The existing default paths and absolute-path output names are preserved.
This action sets up directories only.
It does not authorize target source execution or make build scripts and compiler configuration trusted.

## License

[Apache 2.0](LICENSE)

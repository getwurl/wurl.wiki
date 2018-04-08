This page contains the steps needed in order to release a new version of the project.

Ensure cargo-release is installed:

    cargo install --force cargo-release

Run cargo-release:

    cargo release --upload-doc --sign --dry-run <level>
    cargo release --upload-doc --sign <level>
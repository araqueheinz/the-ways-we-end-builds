# The Ways We End · Windows builds

[Latest build](https://github.com/araqueheinz/the-ways-we-end-builds/releases/latest) · [All versions](https://github.com/araqueheinz/the-ways-we-end-builds/releases)

This repository distributes playtest builds to invited testers. The Git branch holds this guide and repository rules. Download the Windows ZIP from the release assets. GitHub's automatic source archives contain only the distribution repository.

## Installing a build

Choose a version and download its ZIP and checksum file. Compare the SHA-256 value from `Get-FileHash -Algorithm SHA256 <archive>` with the published value. Extract each version into its own directory. Launch the executable identified in the release notes. Close the game before removing that version's directory. Keep saves and settings outside the installation directory.

## Publishing a version

1. Obtain Heinz's approval for the build and audience. Record the development commit and test results privately. Package the Windows Shipping build outside this checkout. Exclude source, editor tools, symbols, credentials, local configuration and test data.
2. Use a new tag `vMAJOR.MINOR.PATCH` for a stable build or `vMAJOR.MINOR.PATCH-rc.N` for a candidate. Use a distinct tag for every build. Keep previous releases available and never replace a published package.
3. Create a draft on the distribution repository's `main` branch. Upload `TheWaysWeEnd-v1.0.0-Win64.zip` and its `.sha256` companion using the actual tag. The checksum file contains the lowercase SHA-256 digest followed by two spaces and the ZIP filename. Each release asset must be under 2 GiB. Agree on a multipart format before distributing a larger package.
4. Include the executable's relative path, Windows requirements, changes, known issues and save compatibility in the notes. Download the draft assets, verify the checksum, extract and test launch on a clean Windows installation.
5. Publish candidates as prereleases. Mark the approved stable build as latest. Confirm the latest link and the older version links. If a package is faulty, document the issue and publish a corrected version with a new tag.

## Future launcher

Use the [releases API](https://docs.github.com/en/rest/releases/releases) for this repository. Read `/repos/araqueheinz/the-ways-we-end-builds/releases/latest` for the primary release and paginate `/releases` for history. Handle an empty catalog and distinguish missing access from an unavailable release. Exclude drafts and show prereleases only when the user opts in. Compare semantic versions and track installed tags separately.

Use the selected release's asset IDs to download the matching ZIP and checksum. Authenticate invited users with their own read access. Keep credentials in the operating system's credential store and out of distributed files. Verify the digest before extracting to a temporary directory. Reject paths outside the install directory and only register the version after successful extraction and executable validation.

Maintain a local installation record with the tag, asset ID, digest, install path and executable path. Check that the executable exists before launch. Remove only the selected version's managed directory and update the record after successful removal. Preserve user data and other versions. Check for updates on demand or with conditional requests.
# SpotArc Build

CI-only repository for building SpotArc Mobile. It contains **no application source**: the workflow checks out the private source repository with a read-only deploy key, builds the APK and IPA on GitHub-hosted runners, and attaches the raw files to releases in this repository.


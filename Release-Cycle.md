This document describes development and release cycle of Gogs, starting from 0.10. The dates in this documents are not promises and will be influenced by irresistible events, and subject to change once reached 1.0.

The main purpose of this document is to design a pattern to make every minor release as stable as possible to encourage people who are running Gogs without restarting in long term (>6 months) to upgrade.

## Terminology

- Version: `major.minor.revision.mmdd`

## Release

The first release candidate of a minor version is on **Third Tuesday of Every Month**, the `develop` branch will be merged to `master` branch. After the first RC is published, bug fixes will be all going to branch `release/{major.minor}`, e.g. `release/0.10`. Then the cycle goes into two directions:

1. If there is no critical bug fix for on-going minor release, official release will be published on **next Tuesday**.
2. If there are critical bug fixes for on-going minor release, next version of RC (RC -> RC2, RC2 -> RC3) will be published instead on **next Tuesday**.

Once the official release is published, the release branch will be removed after it's been merged to `master`, and `develop` branch will do a rebase against `master` branch.

There will be no revision release unless security updates or critical bug fixes.
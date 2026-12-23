# Proposal: plymouth-theme-88kbleirad-intro

- **package**: `plymouth-theme-88kbleirad-intro`
- **package type**: `local`
- **source kind**: `release-asset`
- **state**: `UPDATE_AVAILABLE`
- **current version**: `1.0`
- **proposed version**: `1.1`
- **upstream reference**: `plymouth-theme-88kbleirad-intro-1.1-frames.tar.zst`
- **upstream URL**: <https://github.com/88kbleirad/88kbleirad-arch-repo/releases/download/sources/plymouth-theme-88kbleirad-intro-1.1-frames.tar.zst>
- **risk level**: `medium`
- **requires rebuild**: `true`
- **validation evidence**: upstream 1.1 > current 1.0 (vercmp-confirmed)
- **detail**: newer payload 1.1 (plymouth-theme-88kbleirad-intro-1.1-frames.tar.zst)
- **verified upstream sha256**: `3e0f6af4f9048fc2d47db10178f60c5a1b9aa11e249c10b7fb0ab3ef2d13af0b` (GitHub release asset digest)
- **upstream changelog**:

    * Rebuilt payload from 88KBLEIRAD-Intro-V6.mp4 (471 frames, 1920x1080 60 fps, 24-bit BMP), pixel-identical to 1.0.
    * Verified the automated update flow end-to-end: payload asset on the sources release -> update detection -> update-proposal PR -> signed release.


## Required human review

No checksums are proposed automatically. Any checksum change must be verified by the maintainer (updpkgsums with a verified source) — never guessed.

This is a review proposal only. Merging this PR does NOT publish
anything: publication happens through the existing release
workflows after separate owner authorization.

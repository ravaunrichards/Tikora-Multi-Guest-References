# Tikora-Multi-Guest-References

Tikora reference collection — Multi-Guest invitations, participant layouts, participant lifecycle and guest publishing controls. Separate from Co-Host.

## Authority and boundaries

- Production source of truth: https://github.com/ravaunrichards/Tikora
- Central directory: https://github.com/ravaunrichards/Tikora-References
- This repository stores reference material only. It does not replace production implementation or production architecture.
- Preserve original source attribution, source repository, source commit and original path for every imported file.
- Do not store secrets, credentials, customer data or unrelated project material.
- Multi-Guest and Co-Host are distinct features and must not be merged.

## Organization

Imported files are kept beneath sources/<source-repository>/<original-path> to preserve their original path and avoid filename collisions. Category-specific documentation, manifests and research belong in the corresponding folders as they are added.

## Index

See INDEX.md and manifests/SOURCE-MANIFEST.csv.

## Retrieve all pinned references

Clone this repository with its pinned source collections:

```bash
git clone --recurse-submodules https://github.com/ravaunrichards/Tikora-Multi-Guest-References.git
```

If already cloned, initialize or refresh the pinned collections with:

```bash
git submodule update --init --recursive
```

See `manifests/SOURCE-MANIFEST.csv` for direct file migrations and pinned source commit records.

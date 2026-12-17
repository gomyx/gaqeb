# gaqeb design notes

These design notes explain why gaqeb keeps its entrypoint scan report sorted, small and free of runtime dependencies.

Covers entrypoint scan for Dockerfiles. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image, so this case is handled explicitly.

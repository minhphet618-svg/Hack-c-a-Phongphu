# PhoGPhuanTiTrap Ultimate

## Build and release gates

- [ ] Compile against the exact Minecraft 1.21.11 and Meteor dependency versions.
- [ ] Verify Fabric metadata and module registration.
- [ ] Inspect the generated JAR contents and embedded source.
- [ ] Launch-test with the target Fabric Loader and Meteor client.
- [ ] Test detection, Pearl retries, movement recovery, and lobby fallback.
- [ ] Confirm every exposed setting changes real behavior.
- [ ] Document server-dependent limitations; never promise inventory preservation or server-side teleport behavior.

A successful Gradle build is not a substitute for in-game validation. Do not publish this artifact as a paid release until all applicable checks pass.

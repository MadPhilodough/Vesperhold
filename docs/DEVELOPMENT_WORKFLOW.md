# Vesperhold development workflow

## Source control

- Treat `main` as the stable integration branch. Create a descriptive feature, fix, or documentation branch for each change.
- Keep commits small, cohesive, and attributable to one engineering purpose.
- Review pull requests before merging. Include the reason for each change, test results, compatibility notes, and outstanding risks.
- Never force-push shared history. Reconcile separately developed source builds against the actual upstream history before opening an integration PR.
- Do not commit credentials, locally generated engine caches, player saves, or unpublished playtest assets to the public repository.

## Engineering standards

- Prefer readable, typed GDScript with cohesive game domains and explicit responsibilities.
- Separate combat decision-making, gameplay state, visual animation, navigation, and persistence where the separation clarifies the design.
- Use design patterns only when they eliminate real complexity. Avoid speculative abstractions.
- Keep combat contact events authoritative; animation must communicate gameplay timing rather than generate duplicate damage.
- Maintain deterministic seeds for reproducible dungeon generation and regression scenarios.

## Toolchain

Godot 4.8 is the project engine. Blender is used for model creation and rigging; export assets as glTF/GLB and qualify the imported assets in both engines. Record the exact tool versions used in each validation run instead of assuming compatibility.

Recommended asset checks:

1. Validate geometry, naming, materials, and scale.
2. Validate skeletal bones, normalized skin weights, and equipment sockets.
3. Validate required Godot meshes and animation tracks.
4. Inspect contact poses visually, including hand placement, shield orientation, clipping, footwork, and telegraph fidelity.

## Release qualification

See [qualification plan](QUALIFICATION_PLAN.md). Test gameplay and asset changes independently, then validate them together. Use isolated saves for automated runs and retain logs with the corresponding commit. A local headless pass is not a substitute for visual review or a successful hosted workflow.

The current public branch must be assessed independently of any locally developed candidate. No test or dependency is represented as integrated merely because it is proposed in these documents.

## Documentation maintenance

Update this directory alongside relevant pull requests. Record architectural decisions, player-facing changes, provenance, third-party license obligations, and unresolved issues. Keep the public documentation free of private source archives and secrets.

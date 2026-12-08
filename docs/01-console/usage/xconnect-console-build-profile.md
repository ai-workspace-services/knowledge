# XConnect Portal build profile

The `xconnect` build profile creates a standalone Portal image for `xconnect.svc.plus`. Its route and asset allowlists live in `config/feature_flags.yaml`; the generic Portal build remains the default.

## What the profile includes

The build generator creates `.xconnect-console-build` from the allowlist. It exposes the XConnect product page at `/`, login and account recovery routes required by the customer flow, and `/panel` plus `/panel/subscription`. It includes only the listed same-origin auth, account, billing, subscription, XConnect API and health handlers, along with the listed public assets.

The generated Next app has no `/panel/[...segments]` catch-all, so unlisted Portal pages and APIs are not registered in this image and return 404. Source files remain in the repository. Modules reached transitively by the selected pages and shared Panel shell can still appear in Next's dependency trace; this profile prunes route entries and assets, not the shared source tree or package installation.

## Build and publish

CI validates both the generated Next build and its standalone container. To publish an immutable production candidate after this change is merged, dispatch **Console Service Pipeline** from `main` with:

- `deployment_environment=prod`
- `portal_build_profile=xconnect`
- `feature_sit=false`

The pipeline builds `Dockerfile.frontend-server` and pushes `ghcr.io/ai-workspace-services/console:xconnect-sha-<commit>`. A main-branch build may also update `xconnect-latest`. The retained `console-build-provenance-*` artifact records the immutable image digest and `build_profile: xconnect`; use the digest reference in GitOps.

Set Helm environment values `PORTAL_BUILD_PROFILE=xconnect` and `PORT=8080` for this image. It listens on 8080 by default, matching the XConnect service port. The container compares the runtime profile with its baked `PORTAL_IMAGE_BUILD_PROFILE` before starting and exits on mismatch. The generic pipeline remains on the existing all-in-one Dockerfile and `console:latest` naming.

This PR only adds the build and publish path. It does not deploy the image or change the production route.

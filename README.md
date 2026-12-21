# shared-pipeline

Reusable GitHub Actions workflows for Java builds and container publishing.

## Using the scoped workflow

Register this repository as a scoped-workflow source in GitHub, then invoke its
workflow from a consumer repository. The caller workflow in this repository is
configured for the `main` branch and manual dispatch.

The consumer repository must provide a Dockerfile at its root. The default path
is `Dockerfile`; set the consumer repository variable `DOCKERFILE` to use a
different path. The file is read from the consumer repository checked out by
the reusable workflow.

Configure the following secrets in the consumer repository so the caller can
pass them to the reusable workflows:

- `REGISTRY_USER`
- `REGISTRY_TOKEN`

The workflow publishes to `ghcr.io/brewbank/<repository>`. It accepts
the `BUILD_TOOL` repository variable (`gradle` or `maven`); the selected build
image must include that tool and Bash, and determines the Java runtime version.
The build job selects exactly one executable JAR and uploads it as
`application-jar`. The dependent container job downloads it to
`build/libs/app.jar` before building and publishing the image, so Dockerfiles
that copy from `build/libs/*.jar` work with the artifact handoff. Set the
`DOCKERFILE` repository variable only when the default Dockerfile path is not
suitable.

## Recommendations

- Replace mutable `latest` build-image tags with versioned tags or image digests
  so builds are reproducible and Java/build-tool upgrades are deliberate.
- Pin third-party Actions to reviewed commit SHAs, updating them through a
  scheduled dependency review.
- Give the registry token only the package permissions needed to publish, and
  rotate it regularly.
- Keep the consumer Dockerfile and build context compatible with the selected
  JAR output path; the supplied root Dockerfile is a template, not an app source
  or build artifact.


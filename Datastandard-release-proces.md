Datastandards are subject to a governance where releases are crucial to let standards evolve but also to indicate which parts where changed in a backwards-compatible or breaking-change manner. The OSLO UML Transformer incorporates a bundling proces which can be activated to pull in all resources related to a datastandard when a release is made. This way, it is possible to trace changes in standards, internally and re-used to avoid introducing breaking-changes to users.

# Proces

When a new version of a datastandard is created, several steps are taken from making the change to communicating the new version to users. The following steps are followed:

1. Changes are documented in the `CHANGELOG.md` file following [Keep A Changelog](https://keepachangelog.com/en/1.0.0/) best practices.
2. Git tag is created in the thema repository of the datastandard. For implementatiemodellen, this is the git tag with semantic versioning. For example: `v0.1.0`.
3. A new publication is created on the publication environment with the version tag of the datastandard.
4. When the bundler is enabled for the publication, it will perform the following steps:
  - Pull all external resources such as vocabularies from DCTerms, W3C, etc.
  - Pull all internal resources in the `artefacts` folder of the thema repository such as `CHANGELOG.md`, Swagger OpenAPI documents, etc.
  - If everything succeeds, include them as assets with the publication on the publication environment.
  - Diffs between versions can be seen in the generated repository of the publication environment.
5. The publication is published on the publication environment and the bundled resources are frozen for persistence to allow referencing to the resources, even if the original external resources are not available anymore.

# Technical details

TODO
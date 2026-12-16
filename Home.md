# Deep.BI Patched Apache Druid Releases

## Overview
Deep.BI provides extended support for Apache Druid by maintaining patched releases. These patched versions include security patches, critical bug fixes, and improvements. All patches are designed to be fully compatible with the corresponding upstream Apache Druid release. No functionality is removed or broken.

- Releases: [Deep.BI Druid Releases on GitHub](https://github.com/deep-bi/druid/releases)
- Docker images: [deepbi/druid on Docker Hub](https://hub.docker.com/r/deepbi/druid)


## Versioning and Compatibility
Starting with Apache Druid 33.0.x, patched releases use the format `<druid-version>-deepbiN` (for example: `33.0.0-deepbi1`). For Apache Druid versions up to 32.0.x, the format `<druid-version>-patchN` was used (for example: `30.0.1-patch3`).  

Each new patched release in a given line is cumulative, meaning that the **latest patch includes all fixes from earlier patches of the same base version**. 

Patched releases contain security updates, critical bug fixes, and stability or performance improvements that preserve API and query compatibility. They do not introduce experimental features, breaking changes, or modifications to user-facing functionality.
This ensures that upgrading to a patched release does not require application-level changes.


## Release Assets
Each release on GitHub includes the Druid distribution, `apache-druid-<version>-bin.tar.gz`, with a `.sha512` checksum. Where available, `apache-druid-<version>-contrib-extensions.tar.gz` adds community extensions that are not part of the distribution. Extract it over the distribution and add the extensions you need to `druid.extensions.loadList`.

Docker images are on [Docker Hub](https://hub.docker.com/r/deepbi/druid) as `deepbi/druid:<version>` for `linux/amd64`. They include the contrib extensions and can be used in place of the official `apache/druid` image of the same Druid version. Tags like `38.0-latest` follow the newest release of a line, and `latest` the newest release overall.


## Support and Maintenance
Deep.BI maintains patched releases for the latest three upstream Apache Druid versions. Older versions are updated only under a commercial support agreement. For long-term maintenance beyond this window, contact [druid@deep.bi](mailto:druid@deep.bi).  

Every release is tested by starting a full Druid cluster, ingesting sample data, verifying the APIs, and running queries in both native and MSQ execution modes to confirm correctness and stability.


## How to Choose the Right Version
Patched releases are **drop-in replacements** for the matching Apache Druid version. Upgrading requires no intermediate steps and rolling upgrades work the same way as in the upstream release.

- **Stay on your current major release with patches** if you need maximum stability and cannot upgrade due to dependencies or operational constraints.  
- **Upgrade to the latest patched release in your major line** to ensure you have all security and stability fixes.  
- **Move to a newer major release** if you want access to upstream features and improvements introduced since your current version. Always use the patched variant of the chosen release line.  


## Latest Patched Releases by Major Version

| Apache Druid version | Latest patched release (link)                                                    |
|----------------------|----------------------------------------------------------------------------------|
| 29.0                 | [29.0.1-patch6](https://github.com/deep-bi/druid/releases/tag/v29.0.1-patch6)    |
| 30.0                 | [30.0.1-patch6](https://github.com/deep-bi/druid/releases/tag/v30.0.1-patch6)    |
| 31.0                 | [31.0.2-patch11](https://github.com/deep-bi/druid/releases/tag/v31.0.2-patch11)  |
| 32.0                 | [32.0.1-patch6](https://github.com/deep-bi/druid/releases/tag/v32.0.1-patch6)    |
| 33.0                 | [33.0.0-deepbi4](https://github.com/deep-bi/druid/releases/tag/v33.0.0-deepbi4)  |
| 34.0                 | [34.0.0-deepbi10](https://github.com/deep-bi/druid/releases/tag/v34.0.0-deepbi10)|
| 35.0                 | [35.0.1-deepbi4](https://github.com/deep-bi/druid/releases/tag/v35.0.1-deepbi4)  |
| 36.0                 | [36.0.0-deepbi5](https://github.com/deep-bi/druid/releases/tag/v36.0.0-deepbi5)  |
| 37.0                 | [37.0.0-deepbi7](https://github.com/deep-bi/druid/releases/tag/v37.0.0-deepbi7)  |
| 38.0                 | [38.0.0-deepbi4](https://github.com/deep-bi/druid/releases/tag/v38.0.0-deepbi4)  |
| 39.0                 | [39.0.0-deepbi2](https://github.com/deep-bi/druid/releases/tag/v39.0.0-deepbi2)  |
| 40.0                 | Contact [druid@deep.bi](mailto:druid@deep.bi) for availability                   |

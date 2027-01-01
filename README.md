<p align="center">
  <img src="assets/banner.svg" alt="Awesome Binary Repository Management — Universal Artifact Registries, Private Package Managers & Software Supply-Chain Governance" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📦 Awesome Binary Repository Management

## 🚀 Top Binary Repository Management & Artifact Registry Ecosystem

**Curated List of SaaS Artifact Registries & Open-Source Package Repository Managers**  
*Focused on Universal Binary Repository Managers, Private Package Registries (Maven, npm, PyPI, NuGet, Go, Cargo, RPM/DEB), OCI Container Registries, SBOM & Software Supply-Chain Security*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Binary Repository Management** and **CI/CD artifact storage**. These tools store, version, proxy, and distribute compiled binaries, language packages (Maven, npm, PyPI, NuGet, Go, Cargo, RubyGems, Composer), OS packages (RPM, DEB), Helm charts, and OCI container images—acting as the single source of truth between CI/CD build pipelines and production deployments.

**Examples** include JFrog Binary Manager (Artifactory), Sonatype Nexus, Cloudsmith, ProGet, AWS CodeArtifact, Azure Artifacts, GitHub Packages, GitLab Package Registry, Harbor, and Gemfury (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, universal multi-format binary managers, lightweight language-specific registries, OCI artifact servers, and Git-forge integrated package hosts — ideal for DevOps engineers, release managers, platform architects, and build engineers.

> 💡 **Contributions welcome!** Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Artifact Registries](#️-saas--hosted-artifact-registries)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global **DevOps & Binary Artifact Management** market is estimated at **$12B–$15B+** (part of the broader DevSecOps & CI/CD tooling ecosystem) and is growing rapidly as organizations standardize software supply-chain security. The market is **moderately fragmented**: hyperscalers (AWS, Azure, Google Cloud) and Git forges (GitHub, GitLab) bundle basic registries for convenience, while specialized enterprise leaders (JFrog, Sonatype) and cloud-native challengers (Cloudsmith) compete on universal format support, edge distribution, and vulnerability governance.

## ☁️ SaaS / Hosted Artifact Registries

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Azure Artifacts](https://azure.microsoft.com/en-us/products/devops/artifacts)** | Cloud-hosted package management extension for Azure DevOps supporting private and upstream feeds for NuGet, npm, Python, Maven, Cargo, and Universal Packages. | `$2/GB/mo` (after free tier) | `2 GiB` storage free per organization | `$245B+` rev (Microsoft) |
| **[AWS CodeArtifact](https://aws.amazon.com/codeartifact/)** | Fully managed AWS artifact repository service for securely storing, publishing, and sharing software packages across Maven, Gradle, npm, Yarn, PyPI, NuGet, Swift, and Cargo. | `$0.05/GB/mo` storage + `$0.05/10k requests` | `2 GB` storage & `100,000` requests/mo free | `$107B+` ARR (AWS) |
| **[Google Cloud Artifact Registry](https://cloud.google.com/artifact-registry)** | Managed universal repository service on Google Cloud supporting Docker/OCI images, Maven, npm, Python, Go, APT, Yum, and Kubeflow pipelines with IAM governance. | `$0.10/GB/mo` storage | `0.5 GB` storage/mo free | `$40B+` ARR (Google Cloud) |
| **[GitHub Packages](https://github.com/features/packages)** | Software package hosting service integrated directly with GitHub repositories and Actions supporting Containers (GHCR), npm, Maven, NuGet, RubyGems, and Gradle. | `$0.25/GB/mo` storage + `$0.50/GB` transfer | `500 MB` storage & `1 GB` transfer/mo free (public repos unlimited) | `$2B+` ARR (GitHub) |
| **[GitLab Package Registry](https://docs.gitlab.com/ee/user/packages/package_registry/)** | Built-in binary and container registry within GitLab CI/CD supporting Maven, npm, PyPI, NuGet, Go, Composer, Terraform modules, Helm, and Generic packages. | `$29/user/mo` (Premium) | `5 GiB` storage & `10 GiB` transfer/mo free | `$750M+` ARR (GitLab) |
| **[JFrog Binary Manager (Artifactory)](https://jfrog.com/artifactory/)** | Enterprise universal binary repository manager supporting 30+ package formats, local/remote/virtual repositories, high-availability replication, and native Xray security scanning. | `$150/mo` (Pro Cloud) | `2 GB` storage & `10 GB` transfer/mo free | `$420M+` ARR (JFrog) |
| **[Sonatype Nexus Repository (Pro & Cloud)](https://www.sonatype.com/products/sonatype-nexus-repository)** | Enterprise binary and artifact repository manager providing multi-format package hosting, smart proxy caching, staging workflows, and Repository Firewall supply-chain protection. | `$120/user/yr` (Pro) | `14-day` free trial (OSS self-hosted free forever) | `$200M+` est. rev (Sonatype) |
| **[Cloudsmith](https://cloudsmith.com/)** | Cloud-native, multi-tenant universal artifact management platform featuring global edge CDN distribution, fine-grained entitlement tokens, provenance checks, and 28+ package formats. | `$50/mo` (Core) | `500 MB` storage & `5 GB` bandwidth/mo free | `$15M+` est. rev |
| **[Inedo ProGet](https://inedo.com/proget)** | Universal package manager and private binary repository supporting NuGet, npm, Docker, PyPI, Maven, Cargo, and Debian/RPM feeds with built-in license and vulnerability gating. | `$1,895/yr` (~`$158/mo` Basic) | Free edition for `1 user / 1 feed` (`30-day` Pro trial) | `$10M+` est. rev |
| **[Gemfury](https://gemfury.com/)** | Hosted private package repository service simplifying deployment and sharing of private Python, Ruby, Node.js, Java, Go, PHP, and OS packages via standard CLI tools. | `$49/mo` (Startup) | Free forever for public packages (`14-day` private trial) | `$5M+` est. rev |



## 🛠️ Open-Source GitHub Projects

- **[Gitea (Built-in Package Registry)](https://github.com/go-gitea/gitea)** [![GitHub stars](https://img.shields.io/github/stars/go-gitea/gitea?style=social&color=white)](https://github.com/go-gitea/gitea/stargazers)  
  Lightweight self-hosted DevOps platform including a native multi-format binary package registry supporting 20+ formats (npm, PyPI, Maven, NuGet, Cargo, Go, Helm, OCI, Debian, RPM).

- **[Harbor](https://github.com/goharbor/harbor)** [![GitHub stars](https://img.shields.io/github/stars/goharbor/harbor?style=social&color=white)](https://github.com/goharbor/harbor/stargazers)  
  CNCF graduated open-source OCI registry storing container images, Helm charts, and non-container OCI artifacts with RBAC, Trivy vulnerability scanning, and Cosign signature verification.

- **[Verdaccio](https://github.com/verdaccio/verdaccio)** [![GitHub stars](https://img.shields.io/github/stars/verdaccio/verdaccio?style=social&color=white)](https://github.com/verdaccio/verdaccio/stargazers)  
  Lightweight, zero-config open-source private npm registry and caching proxy enabling teams to publish private Node.js packages and mirror public npmjs dependencies.

- **[CNCF Distribution (Docker Registry)](https://github.com/distribution/distribution)** [![GitHub stars](https://img.shields.io/github/stars/distribution/distribution?style=social&color=white)](https://github.com/distribution/distribution/stargazers)  
  Official open-source OCI Distribution specification reference server for storing and distributing container images and OCI-compliant binary artifacts.

- **[Dragonfly](https://github.com/dragonflyoss/Dragonfly2)** [![GitHub stars](https://img.shields.io/github/stars/dragonflyoss/Dragonfly2?style=social&color=white)](https://github.com/dragonflyoss/Dragonfly2/stargazers)  
  CNCF incubating P2P-based intelligent image and file distribution system for accelerating large-scale binary, container, and AI model delivery across clusters.

- **[Athens (Go Module Proxy)](https://github.com/gomods/athens)** [![GitHub stars](https://img.shields.io/github/stars/gomods/athens?style=social&color=white)](https://github.com/gomods/athens/stargazers)  
  Open-source Go module proxy server implementing the `GOPROXY` protocol to host private Go modules and cache public dependencies reliably.

- **[Artifact Hub](https://github.com/artifacthub/hub)** [![GitHub stars](https://img.shields.io/github/stars/artifacthub/hub?style=social&color=white)](https://github.com/artifacthub/hub/stargazers)  
  CNCF web application for finding, installing, and publishing Cloud Native packages, Helm charts, OLM operators, and OCI artifacts.

- **[BaGet](https://github.com/loic-sharma/BaGet)** [![GitHub stars](https://img.shields.io/github/stars/loic-sharma/BaGet?style=social&color=white)](https://github.com/loic-sharma/BaGet/stargazers)  
  Lightweight, cross-platform open-source NuGet server built on .NET Core supporting symbol servers (`snupkg`), upstream NuGet.org read-through caching, and S3/Azure storage.

- **[ORAS (OCI Registry As Storage)](https://github.com/oras-project/oras)** [![GitHub stars](https://img.shields.io/github/stars/oras-project/oras?style=social&color=white)](https://github.com/oras-project/oras/stargazers)  
  CNCF open-source CLI and SDKs for pushing, pulling, and managing arbitrary binary artifacts, SBOMs, and configurations inside standard OCI registries.

- **[Aptly](https://github.com/aptly-dev/aptly)** [![GitHub stars](https://img.shields.io/github/stars/aptly-dev/aptly?style=social&color=white)](https://github.com/aptly-dev/aptly/stargazers)  
  Swiss-Army-knife open-source Debian/Ubuntu repository management tool for mirroring, snapshotting, merging, and publishing signed APT binary repositories.

- **[Zot Registry](https://github.com/project-zot/zot)** [![GitHub stars](https://img.shields.io/github/stars/project-zot/zot?style=social&color=white)](https://github.com/project-zot/zot/stargazers)  
  Vendor-neutral, OCI-native open-source container and artifact registry featuring built-in GraphQL search, Cosign/Notation signature verification, and Trivy scanning.

- **[Sonatype Nexus Repository OSS](https://github.com/sonatype/nexus-public)** [![GitHub stars](https://img.shields.io/github/stars/sonatype/nexus-public?style=social&color=white)](https://github.com/sonatype/nexus-public/stargazers)  
  Widely adopted open-source universal binary repository manager supporting hosted, proxy, and group repositories for Maven, npm, PyPI, Docker, NuGet, APT, Yum, Helm, and Raw binaries.

- **[Reposilite](https://github.com/dzikoysk/reposilite)** [![GitHub stars](https://img.shields.io/github/stars/dzikoysk/reposilite?style=social&color=white)](https://github.com/dzikoysk/reposilite/stargazers)  
  Lightweight, low-footprint open-source repository manager for Maven and JVM ecosystems featuring remote repository proxying, plugin extensibility, and a modern web UI.

- **[devpi](https://github.com/devpi/devpi)** [![GitHub stars](https://img.shields.io/github/stars/devpi/devpi?style=social&color=white)](https://github.com/devpi/devpi/stargazers)  
  Feature-rich open-source PyPI server and caching proxy supporting private Python wheel uploads, index inheritance, and automated test result attachment.

- **[Pulp Project](https://github.com/pulp/pulpcore)** [![GitHub stars](https://img.shields.io/github/stars/pulp/pulpcore?style=social&color=white)](https://github.com/pulp/pulpcore/stargazers)  
  Scalable open-source artifact and content repository manager supporting atomic versioning, mirroring, and publishing for RPM, DEB, PyPI, Container, Ansible, Maven, and File repositories.

- **[kellnr](https://github.com/kellnr/kellnr)** [![GitHub stars](https://img.shields.io/github/stars/kellnr/kellnr?style=social&color=white)](https://github.com/kellnr/kellnr/stargazers)  
  Self-hosted open-source Rust Cargo crate registry and documentation host written in Rust with crates.io caching proxy support.

- **[Forgejo](https://codeberg.org/forgejo/forgejo)**  
  Community-driven open-source software forge featuring an integrated multi-protocol package and container registry for self-hosted CI/CD workflows.

- **[Apache Archiva](https://github.com/apache/archiva)** [![GitHub stars](https://img.shields.io/github/stars/apache/archiva?style=social&color=white)](https://github.com/apache/archiva/stargazers)  
  Extensible open-source build artifact repository manager for Maven and JVM builds offering proxy caching, artifact search, and security auditing.

### 🧩 Additional Strong Open-Source Options

- **[MinIO](https://github.com/minio/minio)** [![GitHub stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers) for high-performance S3-compatible object storage serving as the durable, WORM-capable blob backend for Nexus, Harbor, and Pulp.
- **[Dependency-Track (OWASP)](https://github.com/DependencyTrack/dependency-track)** [![GitHub stars](https://img.shields.io/github/stars/DependencyTrack/dependency-track?style=social&color=white)](https://github.com/DependencyTrack/dependency-track/stargazers) for continuous SBOM and component vulnerability analysis across binaries stored in your repositories.
- **[ChartMuseum](https://github.com/helm/chartmuseum)** [![GitHub stars](https://img.shields.io/github/stars/helm/chartmuseum?style=social&color=white)](https://github.com/helm/chartmuseum/stargazers) for a standalone open-source Helm chart repository server with S3, GCS, Azure, and local filesystem backends.
- **[pypiserver](https://github.com/pypiserver/pypiserver)** [![GitHub stars](https://img.shields.io/github/stars/pypiserver/pypiserver?style=social&color=white)](https://github.com/pypiserver/pypiserver/stargazers) for a minimal, zero-dependency Python package server serving private wheels and sdists over HTTP.
- **[GitLab Community Edition (CE)](https://gitlab.com/gitlab-org/gitlab-foss)** for self-hosted Git and CI/CD with integrated multi-language binary and container registries.



**Frameworks for building custom systems**: Combine **Sonatype Nexus Repository OSS** or **Pulp Project** (multi-format binary hosting) with **Harbor / Zot** (OCI images & artifacts), **Verdaccio + devpi + Athens** (dedicated language registries), **MinIO** (S3 object storage backend), and **Dependency-Track** (SBOM & CVE monitoring) for an end-to-end open-source binary repository management platform.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Binary repository managers are critical software supply-chain infrastructure; always enforce immutable release tags, scoped publish tokens, namespace/scope isolation to prevent dependency confusion attacks, and automated vulnerability/license scanning.

- Self-hosted open-source solutions require proper storage backups, TLS termination, and high-availability configuration.



---



**Made for DevOps engineers, release managers, platform architects, and open-source builders.**  
Let's make binary artifact management faster, more reliable, and open.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Binary-Repository-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Binary-Repository-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Binary Repository Management**! If this curated list helped you evaluate artifact registries or build a self-hosted package pipeline, please **star ⭐, fork 🍴, and share** this repository with your team.

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor-%E2%9D%A4-db61a2?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007)

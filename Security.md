
## Software Bill of Materials (SBOM)

This repository publishes a Software Bill of Materials (SBOM) — a machine-readable inventory of all open-source libraries and transitive dependencies bundled in the TRUE Connector.

The file [sbom.json](https://github.com/user-attachments/files/27436144/sbom.json) is generated automatically (current version is from develop branch, version 0.6.12-SNAPSHOT) during every release using the CycloneDX
Maven Plugin (https://github.com/CycloneDX/cyclonedx-maven-plugin) and follows the CycloneDX 1.5 (https://cyclonedx.org/specification/overview/) standard in JSON format.

### What Does It Contain?

  The SBOM lists every dependency resolved at build time, including:

   - Component name, version, and group
   - Package URL (purl) — a globally unique identifier for each dependency
   - License information — declared license for each component
   - External references — links to source repositories, issue trackers, and documentation

  Test-scoped dependencies are excluded; only runtime and compile dependencies are included.

-------------------------------------------------------------------------------------------------------------------

### How Is It Used?

Vulnerability Monitoring

The SBOM is automatically scanned for known vulnerabilities (CVEs) on every push and pull request to develop, and on
a weekly schedule, using Trivy (https://github.com/aquasecurity/trivy). Results are published to the Security → Code
scanning (../../security/code-scanning) tab of this repository.

This means:

 - New CVEs affecting TRUE Connector dependencies are detected automatically, even without code changes
 - Pull requests that introduce a dependency with a known HIGH or CRITICAL vulnerability will be blocked

Manual Scanning

You can scan the SBOM locally using Trivy:

 #### Install Trivy (Linux/macOS)
 - brew install trivy
 
or

 - curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh

 #### Scan the SBOM
```
 trivy sbom sbom.json
```

Or using Docker:

```
 docker run --rm -v $(pwd):/project aquasec/trivy sbom /project/sbom.json
```

License Compliance

Load sbom.json into any CycloneDX-compatible tool to audit the licenses of all bundled dependencies. For example,
using the CycloneDX CLI (https://github.com/CycloneDX/cyclonedx-cli):

 cyclonedx analyze --input-file sbom.json

-------------------------------------------------------------------------------------------------------------------

### Regenerating the SBOM

The SBOM is regenerated automatically during mvn package. To regenerate it manually:

```
 mvn cyclonedx:makeAggregateBom
```

The output file sbom.json is written to the repository root.

-------------------------------------------------------------------------------------------------------------------

### Reporting a Vulnerability

If you discover a security vulnerability in TRUE Connector, please follow the responsible disclosure process described in SECURITY.md (../../security/policy) rather than opening a public issue.
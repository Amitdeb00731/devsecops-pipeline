# DevSecOps Pipeline: secure delivery as a control, not a hope

A bank-style CI/CD pipeline with nine gates between a developer's change and
production. Each gate enforces one control, blocks a change that fails it rather than
merely flagging it, and was proven by failing a planted weakness first and passing
once it was fixed. The third build in the portfolio, after the
[AD SecOps lab](https://github.com/Amitdeb00731/secops-ad-lab) and the cloud identity
labs on [Azure](https://github.com/Amitdeb00731/cloud-iam-lab) and AWS.

### ▶ Live portfolio site: https://amitdeb00731.github.io/devsecops-pipeline/

An interactive walkthrough: the pipeline end to end, every gate with how it was
proven, the release-gate logic, and the controls mapped to industry frameworks.


### 🧊 3D workflow scene: https://amitdeb00731.github.io/devsecops-pipeline/pipeline-3d-scene.html

An animated, interactive 3D view of a change travelling through all nine gates, from
the pull request to main. Play or pause each gate, step through them, and click any
gate to read its control, the planted weakness it was proven against, and its outcome.
It is embedded on the live site above and also runs standalone at the link. (GitHub
does not run scripts inside this README, so the scene only renders on the live site,
not here.)


## Start here

| If you are a... | Read |
| --- | --- |
| Recruiter or reviewer, short on time | the [live site](https://amitdeb00731.github.io/devsecops-pipeline/), then [`report/pipeline-security-report.md`](report/pipeline-security-report.md) |
| Risk, audit or governance reader | [`report/business-report.md`](report/business-report.md) and [`report/controls-mapping.md`](report/controls-mapping.md) |
| Engineer | the six phase guides in [`docs/`](docs/README.md) and the workflows in [`.github/workflows/`](.github/workflows/) |

## The business problem

A bank ships code to production continuously, and the pipeline that builds and
releases it is a control surface in its own right. It decides what reaches production,
who approved it, and whether anyone can prove it afterwards. Most incidents that begin
in the software supply chain, a leaked secret in a commit, a vulnerable dependency, an
unsigned build, a missing approval, are failures of the delivery process rather than
of any one developer.

This project asks: **can a delivery pipeline enforce a bank's change and security
controls automatically, so that insecure or unapproved code cannot reach production
and every release leaves an audit trail?**

## What this shows

- **Change control as code:** a branch-protected repository where no change reaches
  the main branch without review, passing checks and a recorded approver.
- **Shift-left security:** secrets and insecure code caught before commit and again in
  CI, with static analysis on every pull request.
- **Supply-chain assurance:** dependency scanning, a retained software bill of
  materials, and known-vulnerable dependencies flagged and upgraded.
- **Artefact integrity:** container and infrastructure-as-code scanned, the image
  signed and verified against the workflow identity, with build provenance attached.
- **A gate that blocks:** dynamic testing and a policy-as-code gate that fails the
  pipeline on a high-severity dynamic finding, not just a report.
- **Governance:** each control mapped to the NIST SSDF, OWASP SAMM and its DevOps
  profile DSOMM, and framed against SOX-style IT general controls and UK operational
  resilience.

## Architecture

```mermaid
flowchart LR
  DEV["Developer<br/>pre-commit hooks"]
  PR["Pull request<br/>branch protection, review"]
  subgraph CI["GitHub Actions pipeline"]
    SAST["Secrets + SAST<br/>Gitleaks, Semgrep, CodeQL"]
    SCA["Dependencies + SBOM<br/>pip-audit, Trivy, Syft"]
    ART["Container + IaC + sign<br/>Trivy, Checkov, cosign"]
    GATE["DAST + policy gate<br/>OWASP ZAP, OPA"]
  end
  PROD["Production<br/>signed, scanned build"]
  DEV --> PR --> SAST --> SCA --> ART --> GATE --> PROD
  GATE -. "fail: back to author" .-> PR
```

The full pipeline, gate-logic and control-mapping diagrams are in
[docs/architecture-diagrams.md](docs/architecture-diagrams.md).

## Phases

| Phase | Focus | Status |
| --- | --- | --- |
| 1 | Pipeline and change-control foundation | Complete |
| 2 | Secrets and static analysis | Complete |
| 3 | Dependencies, SBOM and supply chain | Complete |
| 4 | Container and infrastructure-as-code security, signing | Complete |
| 5 | Dynamic testing and the policy gate | Complete |
| 6 | Report, scorecard and governance mapping | Complete |

Each gate is built to fail a known-bad input first, then to pass once the weakness is
fixed, so the evidence shows the control working, not merely present. The Phase 6
write-ups are in [`report/`](report/README.md).

## Repository layout

```
index.html           the interactive portfolio site (served by GitHub Pages)
app/                 the vulnerable-bank-api test application
.github/workflows/   the pipeline: build, SAST, SCA, container, IaC, DAST, gate
policy/              Open Policy Agent rules (Conftest)
iac/                 the Terraform scanned by the pipeline
sbom/                retained software bills of materials
docs/                the plan and the six phase guides
evidence/            per-phase evidence: failing and passing runs, scans, signatures
report/              pipeline security report, controls mapping, business summary
```

## Scope and safety

The application in `app/` is a deliberately insecure test harness. Its planted
weaknesses are documented in its own README with the control each one exercises, and
the remediation commits remove them. No real secrets, personal data or production
systems are involved. Everything runs free on GitHub-hosted runners. This is a
demonstration build on a single service run by one person, so the segregation-of-duties
control proves the mechanism rather than the separate people a real team provides; the
limitation is documented in [`report/controls-mapping.md`](report/controls-mapping.md),
not hidden.

## A note on records

The detailed engineering lab notes (the gritty troubleshooting log) are kept in the
private working record rather than here, so this repository reads as a clean project
demonstration. Every gate's claim is cited to evidence under `evidence/`, and nothing
claims more than that evidence supports.

## About me

Built by **Amit Kiran Deb**, MSc graduate with a background in OT security (IEC 62443,
Purdue model), aiming at cyber security and technology-risk roles in financial
services. [GitHub](https://github.com/Amitdeb00731) · [LinkedIn](https://www.linkedin.com/in/amit-deb-038b642b5/)

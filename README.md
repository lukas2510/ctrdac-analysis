> **Moved to [docker-admission-control](https://github.com/lukas2510/docker-admission-control).** This repository is archived.

# ctrdac-analysis

Test cases and Open Policy Agent (OPA) policies used to evaluate container admission control on Siemens Industrial Edge.
This repository is part of the Bachelor's thesis *"Admission Control for Industrial Edge"* by Lukas Häußler, written at the Chair of Software & Systems Engineering (TUM) in collaboration with Siemens AG and supervised by Prof. Dr. Alexander Pretschner and Dr. Patrick Stöckle.

The companion repository [ctrdac-evaluation](https://github.com/lukas2510/ctrdac-evaluation) provides the infrastructure (Terraform/Ansible on AWS, the ctrdac binary, and a reference webhook) that hosts and runs these test cases.

## Background

Kubernetes can enforce security policies on workloads before they start through *admission control* (validating webhooks).
Plain Docker / containerd, as used on Industrial Edge devices, has no equivalent mechanism.

[ctrdac](https://github.com/google/ctrdac) (Container Runtime Docker Admission Controller, an open-source tool by Google) closes this gap.
It sits as a proxy between `dockerd` and `containerd`, translates each container specification into a Kubernetes `AdmissionReview`, and forwards it to an admission controller (here: OPA).
Only if the admission controller allows the request does the container start.

This repository provides the material to evaluate that setup:

- a set of edge applications that each deliberately violate a specific security property, and
- OPA/Rego policies that an admission controller uses to detect those violations.

## Repository structure

- `edge-apps/` - Variants of a Siemens Industrial Edge example application (Node-RED, Mosquitto MQTT broker, InfluxDB, and a Python data-analytics service).
  Each variant introduces one class of security risk through its Docker Compose configuration so the corresponding policy can be tested:
  - `example-app/` - Benign baseline; complies with all policies.
  - `baseline-risk/` - Violates the Kubernetes Pod Security Standard *baseline* (for example a non-default seccomp profile and a `/proc` mount).
  - `restricted-risk/` - Violates the Pod Security Standard *restricted* (for example adds `SYS_ADMIN` and sets `seccomp:unconfined`).
  - `confidentiality-risk/` - Mounts a sensitive host directory (`/etc`) into the container.
  - `integrity-risk/` - Weakens integrity guarantees (for example `privileged: true`, adds `CAP_SYS_MODULE`, group `0`, and a writable host mount).
  - `availability-risk/` - Changes the resource-limit and health-check configuration relevant to availability.
  - `container_cleanup.sh` - Removes the test containers after a run.
  - `start_app.sh` (per variant) - Starts the broker, edge app, and Node-RED containers in order.

- `policies/` - OPA/Rego policies evaluated against the translated `AdmissionReview`:
  - `cia-triad/` - Custom policies covering `confidentiality`, `integrity`, and `availability` (capabilities, host mounts, resource limits, and similar).
  - `podsecurity-baseline/` - The Kubernetes Pod Security Standard *baseline* level.
  - `podsecurity-restricted/` - The Kubernetes Pod Security Standard *restricted* level (extends baseline).
  - `system/main.rego` - Entry point that assembles the `AdmissionResponse`; select which policy sets to enforce by unioning their `deny` sets here.

- `errors/scenario.md` - Documents an issue encountered during testing and how it was resolved through ctrdac configuration.

- `ctrdac` - The ctrdac binary (built from [google/ctrdac](https://github.com/google/ctrdac)).

- `setup_ctrdac_opa.sh` - Sets up the runtime chain: starts containerd and OPA (serving `policies/`), starts ctrdac as the containerd proxy, and restarts `dockerd` against ctrdac.

## How it fits together

```
docker compose up  ->  dockerd  ->  ctrdac  ->  containerd
                                       |
                                       v  (AdmissionReview)
                                      OPA  (policies/)
                                       |
                                       v  (allow / deny)
```

`ctrdac` intercepts each container start, translates the spec, and asks OPA for a decision.
A benign `example-app` is allowed; each `*-risk` variant is denied by the policy that matches its violation.

## Usage

The setup is intended to run on the evaluation environment provisioned by [ctrdac-evaluation](https://github.com/lukas2510/ctrdac-evaluation), which clones this repository onto the target host.
On that host:

```bash
# Start the runtime chain (containerd, OPA, ctrdac, dockerd)
sudo ./setup_ctrdac_opa.sh

# Deploy an edge application variant and observe the admission decision
cd edge-apps/confidentiality-risk
./start_app.sh
```

Which policy sets are enforced is configured in `policies/system/main.rego`.
OPA and ctrdac logs are written to `logs/`.

## License and attribution

This repository is published for academic and reference purposes as part of the thesis noted above.
It bundles and derives from third-party material:

- `ctrdac` - the ctrdac binary by Google, see [google/ctrdac](https://github.com/google/ctrdac) (open source).
- `edge-apps/` - derived from Siemens' open-source Industrial Edge example application; the data-analytics sources (`app.py`, `data_analytics.py`) carry `Copyright (c) Siemens 2021` under the MIT License.

Redistribution and reuse of that material follow the licenses of the respective upstream projects.

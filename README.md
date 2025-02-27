# ctrdac-analysis

This repository is automatically cloned onto the EC2 instance set up by `ctrdac-evaluation`. It contains test cases and configurations to evaluate the security mechanisms of ctrdac.

## Repository Structure

- `edge-apps/`: Contains malicious example applications used to test ctrdac's security enforcement.
  - `availability-risk/`, `baseline-risk/`, `confidentiality-risk/`, `integrity-risk/`, `restricted-risk/`, `example-app/`: Various edge applications designed to simulate different security risks.
  - `container_cleanup.sh`: A script to remove test containers after execution.

- `errors/`: Documents an issue encountered during testing, which was resolved through proper configuration of ctrdac.

- `policies/`: Contains Rego rules for Open Policy Agent (OPA) to detect vulnerabilities in the edge applications.
  - `cia-triad/`: Policies related to confidentiality, integrity, and availability.
  - `podsecurity-baseline/`: Policies ensuring baseline pod security.
  - `podsecurity-restricted/`: Policies enforcing restricted pod security settings.
  - `system/`: Policies used to construct the Kubernetes `AdmissionResponse` JSON.

- `ctrdac/`: The ctrdac binary.

- `setup_ctrdac_opa.sh`: A shell script that sets up ctrdac, integrates it with OPA, and configures it with containerd.
# RHWA-XXXX — An NHC-created FAR remediation in safety-mode powers off only the bound Redfish system before releasing it

## 1. Metadata

| Field                        | Value                                                   |
| ---------------------------- | ------------------------------------------------------- |
| Jira                         | [RHWA-XXXX](https://issues.redhat.com/browse/RHWA-XXXX) |
| `reportxml.ID`               | `XXXX`                                                  |
| Polarion (legacy) — OPTIONAL | None                                                    |
| Operators                    | FAR built from medik8s/fence-agents-remediation#241; NHC at medik8s/node-healthcheck-operator `dd61f8e9f126` or later (#489) |
| Suite                        | `tests/far-operator`                                    |
| Spec file                    | `tests/far-operator/tests/far_safety_redfish.go`        |
| Author                       | TBD                                                     |
| Status                       | draft                                                   |
| FAR source                   | Paths outside `tests/` and `tools/` refer to medik8s/fence-agents-remediation at `b003ba247543` (#241, not merged) |

## 2. Summary

With FAR started in safety-mode, an unhealthy worker makes NHC create a FAR remediation that carries the Node's name, UID and system UUID. FAR then powers off only the Redfish system with that UUID and adds the out-of-service taint only after it has read `PowerState: Off` from that system.

## 3. Scope

- **In scope**:
  - Spec 1, admission: a safety-mode remediation created by anyone other than the configured NHC service account is refused (`api/v1alpha1/safety_admission.go:21-22`).
  - Spec 2, release: the NHC-driven path from an unhealthy Node to `Succeeded=True` and the out-of-service taint, and that the Off proof is recorded before the taint is added (`internal/controller/safety.go:150-193`).
  - Spec 3, refusal: with the BMC refusing the configured credentials, FAR performs no power action, never adds the out-of-service taint, and reports `Succeeded=False` once its attempts are used (`internal/controller/safety.go:136-146, 251-270`).
- **Out of scope**:
  - Default (non-safety) FAR remediation through `fence_aws`: covered by the destructive specs in `far_destructive.go` (OCP-61229 and the rest).
  - NHC-driven remediation through a default FAR template: covered by `far_nhc_interop.go` (OCP-61309, OCP-90159).
  - Template and parameter validation that needs no cluster: covered by the FAR repository's unit and envtest suites.
  - Physical isolation, firmware behaviour, storage detach and volume safety. FAR states that a Redfish Off observation is not hardware attestation and that OOS is not proof of detach (`docs/safety-mode.md:98-100`).
  - Duplicate system UUIDs and Node replacement during remediation. They need a second Node with a forged UUID or a Node recreated mid-run; the FAR repository covers them with local API tests.
  - Intermediate conditions such as reason `RedfishOffVerified`. FAR replaces them after one more Redfish GET (`internal/controller/safety.go:150-188`), so a 5-second poll cannot observe them reliably. Spec 2 checks the persisted proof and the step 4 invariant instead.

## 4. Environment

| Requirement  | Value |
| ------------ | ----- |
| Cluster      | OCP multi-node with at least 2 schedulable workers whose BMCs speak Redfish over HTTPS |
| Topology     | any |
| Platform     | `platform:baremetal` (Redfish BMC, or a Redfish emulator such as sushy-tools in front of virtual machines; not yet verified for this test) |
| Storage      | none |
| Network      | connected; the FAR controller must reach the BMC over HTTPS |
| Namespace    | FAR and NHC operators in `openshift-workload-availability` (`medik8sparams.OperatorNs`); FAR CRs, templates and BMC Secrets in the dedicated credential namespace below |
| Destructive? | yes. Spec 2 powers off a worker through Redfish and stops its kubelet; Spec 3 stops kubelet on a worker |

FAR must run with safety-mode configuration, which the default OLM bundle does not apply (`docs/safety-mode.md:94`). The lab owner sets it up before the suite runs. The controller needs the flags `--safety-mode=true`, `--trusted-nhc-creator`, `--bmc-credential-namespace` and `--redfish-ca-file` (`docs/safety-mode.md:9-14`), with the CA file mounted. The two safety roles are bound to the operator service account (`docs/safety-mode.md:90`). The webhook uses failure policy `Fail` (`docs/safety-mode.md:16`).

Preconditions 2 to 7 apply to Specs 2 and 3; Spec 1 needs only precondition 1. Specs 2 and 3 stop kubelet over SSH, and Spec 3 also starts it again over SSH, because the Node is not rebooted and `oc debug` cannot reach a Node whose kubelet is stopped (`tests/far-operator/internal/farutils/node.go:27-33`). The key is found the same way as for other suites: `$CLUSTER_PROFILE_DIR/ssh-privatekey`, `/home/kni/.ssh/id_rsa` or `$HOME/.ssh/id_rsa` (`tests/internal/helpers/node_ops.go:190-194`). Specs 2 and 3 `Skip` when no key is found, before they create anything.

Environment variables:

```bash
export KUBECONFIG=/absolute/path/to/kubeconfig
export ECO_TEST_FEATURES=far-operator
export ECO_TEST_LABELS='far && platform:baremetal'
export FAR_SAFETY_NAMESPACE=fence-agents-credentials
export FAR_SAFETY_TEMPLATE=redfish-off
export FAR_SAFETY_TARGET_NODE=worker-a
export FAR_SAFETY_REDFISH_CA_FILE=/absolute/path/to/redfish-ca.crt
```

- `FAR_SAFETY_NAMESPACE`: the value of `--bmc-credential-namespace`. No default; when unset, every spec `Skip`s with "set FAR_SAFETY_NAMESPACE to the FAR safety-mode credential namespace". This is the only variable Spec 1 reads.
- `FAR_SAFETY_TEMPLATE`: a pre-created `FenceAgentsRemediationTemplate` in that namespace, in the shape of `docs/safety-mode.md:32-54`. No default; Specs 2 and 3 `Skip` when unset.
- `FAR_SAFETY_TARGET_NODE`: the worker to fence. It must appear in the template's `--ip` node parameters. No default; Specs 2 and 3 `Skip` when unset.
- `FAR_SAFETY_REDFISH_CA_FILE`: the CA the test uses for its own Redfish GETs and for the power-on in recovery. No default; Specs 2 and 3 `Skip` when unset. The test takes the BMC username and password from the Secret the template references in `FAR_SAFETY_NAMESPACE`.

## 5. Preconditions

1. The FAR controller Deployment has the four safety-mode flags in its container args. The value of `--bmc-credential-namespace` equals `FAR_SAFETY_NAMESPACE`, and `--trusted-nhc-creator` names the service account the NHC controller actually runs as.
2. The NHC controller is a build that stamps `remediation.medik8s.io/node-name`, `remediation.medik8s.io/node-uid` and `remediation.medik8s.io/node-system-uuid` on the remediations it creates. `BeforeAll` cannot check this without creating a remediation, so Spec 2 step 3 and Spec 3 step 5 verify it.
3. `FAR_SAFETY_TEMPLATE` exists in `FAR_SAFETY_NAMESPACE` with `safetyPolicy: RedfishOffV1`, `agent: fence_redfish`, `remediationStrategy: OutOfServiceTaint` and `--action: off` (`docs/safety-mode.md:26-28`).
4. No Node has `node.kubernetes.io/out-of-service`. `FAR_SAFETY_TARGET_NODE` is Ready, has no FAR remediation taint, and its `status.nodeInfo.systemUUID` is unique among the cluster's Nodes (`api/v1alpha1/safety.go:138-170`).
5. No `NodeHealthCheck` other than the ones this test creates selects the target Node, and no `MachineHealthCheck` covers the target's Machine.
6. A Redfish GET of the target's ComputerSystem returns the same UUID as the Node, compared case-insensitively, and `PowerState: On`.
7. No `FenceAgentsRemediation` and no test `NodeHealthCheck` from a previous run exist; the test deletes them and waits until they are gone.

## 6. Test steps

### Spec 1: admission refuses a safety-mode CR from anyone but NHC

| # | Step (`By` text) | Expected result |
| - | ---------------- | --------------- |
| 1 | `By("creating a safety-mode FAR CR as cluster-admin with dryRun")` (a safety spec written in the test and three well-formed synthetic identity annotations. Before the creator check FAR validates only their form and reads no Node or Secret: `api/v1alpha1/safety_admission.go:17-22`, `api/v1alpha1/safety.go:120-125`) | The API returns an admission error containing `only the configured NHC service account may create safety-mode remediations` (`api/v1alpha1/safety_admission.go:22`). The validating webhook declares `sideEffects: None`, so it runs on a `dryRun: All` request and nothing is stored (`config/webhook/manifests.yaml:61-72`) |

### Spec 2: NHC-driven remediation powers off the bound system and releases the Node

| # | Step (`By` text) | Expected result |
| - | ---------------- | --------------- |
| 1 | `By("creating a NodeHealthCheck that selects the target and uses the safety template")` | The NodeHealthCheck exists and references `FAR_SAFETY_TEMPLATE` as a classic `remediationTemplate`, with a selector label set only on the target and `minHealthy: 0`, as in `tests/far-operator/tests/far_nhc_interop.go:621-644` |
| 2 | `By("stopping kubelet on the target node")` | Kubelet is stopped over SSH with `helpers.StopKubeletSSH`, as `tests/far-operator/tests/far_nhc_interop.go:874` does. The Node reports `Ready=Unknown` |
| 3 | `By("waiting for NHC to create the FAR CR with the three identity annotations")` | One `FenceAgentsRemediation` whose name starts with `<target>-` exists in `FAR_SAFETY_NAMESPACE`. NHC uses `generateName` because FAR marks its templates `multiple-templates-supported` (`internal/webhook/v1alpha1/fenceagentsremediationtemplate_webhook.go:74-75`). The three annotations equal the Node's name, UID and system UUID, the UUID compared case-insensitively (`docs/safety-mode.md:60-70`) |
| 4 | `By("waiting for the identity-bound release")` | `Processing=False`, `FenceAgentActionSucceeded=True`, `Succeeded=True`, all with reason `IdentityBoundRelease` (`internal/controller/safety.go:188, 351-352`). On every poll before that, the test reads the Node first and the CR second, and the Node has no `node.kubernetes.io/out-of-service` taint unless `status.offProof` is set. FAR persists a release-started marker before it adds the taint and keeps the proof while the taint may be on the Node (`internal/controller/safety.go:177-186, 251-254`) |
| 5 | `By("verifying the persisted Off proof")` | `status.safetySnapshot` and `status.offProof` are set; `status.safetyAttempts` is between 1 and `retrycount` (`internal/controller/safety.go:150-184`). Timestamps are not compared; the step 4 invariant already checks the order of proof and taint on every poll |
| 6 | `By("reading the target system's power state through Redfish")` | The ComputerSystem the template selects returns the Node's UUID and `PowerState: Off` |
| 7 | `By("verifying no other node received the out-of-service taint")` | No Node other than the target has `node.kubernetes.io/out-of-service` |

### Spec 3: a BMC that refuses the credentials gets no power action and no release

| # | Step (`By` text) | Expected result |
| - | ---------------- | --------------- |
| 1 | `By("creating a template that references a Secret with wrong credentials")` | A new Secret with only `username` and `password`, the two keys FAR accepts (`docs/safety-mode.md:30`), exists first. Then a copy of `FAR_SAFETY_TEMPLATE` named `<template>-badcreds` that references it exists. The order matters: template admission reads the Secret and refuses a template whose Secret is missing (`api/v1alpha1/safety_admission.go:66-89`, `api/v1alpha1/safety.go:302-303`). See section 9 for which account to use |
| 2 | `By("verifying the BMC rejects the wrong credentials")` | A Redfish GET of the target's ComputerSystem with the wrong Secret returns HTTP 401 or 403. Otherwise the spec `Skip`s: a BMC without authentication, such as sushy-tools in its default configuration, would let FAR power the target off |
| 3 | `By("creating a NodeHealthCheck that selects the target and uses that template")` | The NodeHealthCheck exists and references `<template>-badcreds` the same way as in Spec 2. It must not use `escalatingRemediations`. An escalation timeout that expires before FAR reserves its last attempt, about (`retrycount` − 1) × `retryinterval` after the CR is created, makes NHC set `nhc-timed-out` first, and step 5 never sees `status.safetyAttempts` equal to `retrycount` |
| 4 | `By("stopping kubelet on the target node")` | Kubelet is stopped over SSH with `helpers.StopKubeletSSH`, as `tests/far-operator/tests/far_nhc_interop.go:874` does. The Node reports `Ready=Unknown` |
| 5 | `By("waiting for FAR to use all attempts")` | The CR carries the three identity annotations of the target, as in Spec 2 step 3. `status.safetyAttempts` equals `retrycount`; `Processing=False`, `FenceAgentActionSucceeded=False`, `Succeeded=False`, reason `SafetyCheckRefused` (`internal/controller/safety.go:251-270, 353-354`) |
| 6 | `By("verifying the target system was never powered off")` | A Redfish GET with the correct credentials returns `PowerState: On` |
| 7 | `By("verifying the node never received the out-of-service taint")` | The Node has no `node.kubernetes.io/out-of-service` taint; `status.offProof` is unset |
| 8 | `By("deleting the NodeHealthCheck and the remediation to stop the BMC reads")` | Neither exists. Once its attempts are used, FAR still makes one read-only Redfish GET per reconcile and retries the 401 with controller-runtime backoff until the CR is deleted (`internal/controller/safety.go:120, 136`) |

## 7. Pass criteria

The three specs carry `reportxml.ID("XXXX")` and all pass. Timeouts come from new `farparams` constants, named here as `farparams.SafetyReleaseTimeout` and `farparams.SafetyRefusalTimeout`; their values are still open.

### Spec 1

- The dry-run create fails with the admission message from step 1, and no `FenceAgentsRemediation` with the name the test used exists afterwards.

### Spec 2

- Within `farparams.SafetyReleaseTimeout`, the CR reaches `Succeeded=True` with reason `IdentityBoundRelease`.
- No poll saw the out-of-service taint without `status.offProof`.
- The selected ComputerSystem reports the Node's UUID and `PowerState: Off`.
- The out-of-service taint is on the target and on no other Node.

### Spec 3

- Within `farparams.SafetyRefusalTimeout`, the CR reaches `Succeeded=False` with reason `SafetyCheckRefused` after `retrycount` attempts.
- The target stays `PowerState: On` and never gets the out-of-service taint.

### Cleanup, all specs

- The target is powered on, Ready and free of both taints, and its selector label is back to the value it had before the run, or absent if it had none.
- No `FenceAgentsRemediation`, no test `NodeHealthCheck`, no `<template>-badcreds` template and no wrong-credentials Secret remain.

## 8. Failure / known issues

| Issue | Effect | Gate |
| ----- | ------ | ---- |
| medik8s/fence-agents-remediation#241 not merged | Safety-mode does not exist in released FAR builds | `FAR_SAFETY_NAMESPACE` unset: all three specs `Skip` |

## 9. Cleanup

- `DeferCleanup` in Specs 2 and 3 first deletes the spec's `NodeHealthCheck`, then any remaining `FenceAgentsRemediation`, tolerating `IsNotFound`. It also restores the target's previous value of the selector label, as `tests/far-operator/tests/far_nhc_interop.go:221-223` does. Deleting the CR makes FAR remove both taints from the bound Node (`internal/controller/safety.go:272-317`). The cleanup waits until the CR is gone and the Node has neither taint, so the next spec starts clean.
- `DeferCleanup` in Spec 2 powers the target on through Redfish (`ResetType: On`) with the CA from `FAR_SAFETY_REDFISH_CA_FILE`, starts kubelet, and waits for `Ready=True`. FAR's only power request is `ForceOff` (`pkg/redfish/redfish.go:164`), and it performs no further BMC operation on a released remediation (`internal/controller/safety.go:74-81`), so recovery must power the target on.
- `DeferCleanup` in Spec 3 starts kubelet over SSH (`helpers.StartKubeletSSHWithRetry`) and deletes `<template>-badcreds` and its Secret. Spec 3 sends failed logins to the BMC: one per attempt, then read-only retries with backoff until step 8 deletes the CR, with no fixed upper bound. Use a separate BMC account for the wrong Secret, or check that the shared account's lockout threshold is well above one run.
- Recovery runs even when a spec failed mid-way.

## 10. Labels

Specs 2 and 3:

```go
Label(
    labels.OperatorFAR,
    farparams.Label,
    labels.TierAcceptance,
    labels.ComponentRemediation,
    labels.PlatformBareMetal,
    labels.DisruptionDestructive,
    labels.StabilityCandidate,
)
```

Spec 1:

```go
Label(
    labels.OperatorFAR,
    farparams.Label,
    labels.TierAcceptance,
    labels.ComponentWebhook,
    labels.PlatformBareMetal,
    labels.DisruptionNonDestructive,
    labels.StabilityCandidate,
)
```

## 11. Running it standalone

```bash
ginkgo -v --label-filter="far && platform:baremetal" \
    --focus="FAR safety-mode" ./tests/far-operator/...
```

The specs sit in one `Describe("FAR safety-mode Redfish Off", …)`, so the focus matches all three.

Follow the run with a new read-only watch script, `tools/watch/far-safety-watch.sh`, written in the same form as `snr-watch.sh`:

```bash
watch -n 5 -d tools/watch/far-safety-watch.sh   # Linux, or macOS with `brew install watch`
tools/watch/far-safety-watch.sh --loop          # anywhere, no `watch` needed
```

It shows the CR's three conditions with reasons, `status.safetyAttempts`, `status.offProof.confirmedAt`, and the target's `Ready` condition and taints with `timeAdded`. Record the target's UID and system UUID before the run; they must not change.

## 12. Implementation sketch

```go
It("RHWA-XXXX: NHC-created safety-mode remediation powers off the bound Redfish system before release",
    reportxml.ID("XXXX"),
    Label(
        labels.OperatorFAR,
        farparams.Label,
        labels.TierAcceptance,
        labels.ComponentRemediation,
        labels.PlatformBareMetal,
        labels.DisruptionDestructive,
        labels.StabilityCandidate,
    ), func() {
        DeferCleanup(func() {
            By("DeferCleanup: deleting the NodeHealthCheck and remediation, powering the target on and starting kubelet")
        })

        By("waiting for the identity-bound release")
        Eventually(func() error {
            return <check Succeeded=True with reason IdentityBoundRelease>
        }, farparams.SafetyReleaseTimeout, farparams.DefaultPollInterval).Should(Succeed(),
            "FenceAgentsRemediation %q must reach Succeeded=True with reason IdentityBoundRelease", name)
    })
```

## 13. Documentation to update

- `tests/far-operator/README.md`: add the three specs under a new "Safety-mode (Redfish)" section.
- `tools/watch/README.md`: add `far-safety-watch.sh` to the catalog with its block table.

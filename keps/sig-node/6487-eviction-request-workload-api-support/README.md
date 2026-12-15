<!--
**Note:** When your KEP is complete, all of these comment blocks should be removed.

Follow the guidelines of the [documentation style guide].
In particular, wrap lines to a reasonable length, to make it
easier for reviewers to cite specific portions, and to minimize diff churn on
updates.

[documentation style guide]: https://github.com/kubernetes/community/blob/master/contributors/guide/style-guide.md

To get started with this template:

- [ ] **Pick a hosting SIG.**
  Make sure that the problem space is something the SIG is interested in taking
  up. KEPs should not be checked in without a sponsoring SIG.
- [ ] **Create an issue in kubernetes/enhancements**
  When filing an enhancement tracking issue, please make sure to complete all
  fields in that template. One of the fields asks for a link to the KEP. You
  can leave that blank until this KEP is filed, and then go back to the
  enhancement and add the link.
- [ ] **Make a copy of this template directory.**
  Copy this template into the owning SIG's directory and name it
  `NNNN-short-descriptive-title`, where `NNNN` is the issue number (with no
  leading-zero padding) assigned to your enhancement above.
- [ ] **Fill out as much of the kep.yaml file as you can.**
  At minimum, you should fill in the "Title", "Authors", "Owning-sig",
  "Status", and date-related fields.
- [ ] **Fill out this file as best you can.**
  At minimum, you should fill in the "Summary" and "Motivation" sections.
  These should be easy if you've preflighted the idea of the KEP with the
  appropriate SIG(s).
- [ ] **Create a PR for this KEP.**
  Assign it to people in the SIG who are sponsoring this process.
- [ ] **Merge early and iterate.**
  Avoid getting hung up on specific details and instead aim to get the goals of
  the KEP clarified and merged quickly. The best way to do this is to just
  start with the high-level sections and fill out details incrementally in
  subsequent PRs.

Just because a KEP is merged does not mean it is complete or approved. Any KEP
marked as `provisional` is a working document and subject to change. You can
denote sections that are under active debate as follows:

```
<<[UNRESOLVED optional short context or usernames ]>>
Stuff that is being argued.
<<[/UNRESOLVED]>>
```

When editing KEPS, aim for tightly-scoped, single-topic PRs to keep discussions
focused. If you disagree with what is already in a document, open a new PR
with suggested changes.

One KEP corresponds to one "feature" or "enhancement" for its whole lifecycle.
You do not need a new KEP to move from beta to GA, for example. If
new details emerge that belong in the KEP, edit the KEP. Once a feature has become
"implemented", major changes should get new KEPs.

The canonical place for the latest set of instructions (and the likely source
of this file) is [here](/keps/NNNN-kep-template/README.md).

**Note:** Any PRs to move a KEP to `implementable`, or significant changes once
it is marked `implementable`, must be approved by each of the KEP approvers.
If none of those approvers are still appropriate, then changes to that list
should be approved by the remaining approvers and/or the owning SIG (or
SIG Architecture for cross-cutting KEPs).
-->
# KEP-6487: EvictionRequest Workload API Support

<!--
This is the title of your KEP. Keep it short, simple, and descriptive. A good
title can help communicate what the KEP is and should be considered as part of
any review.
-->

<!--
A table of contents is helpful for quickly jumping to sections of a KEP and for
highlighting any additional information provided beyond the standard KEP
template.

Ensure the TOC is wrapped with
  <code>&lt;!-- toc --&rt;&lt;!-- /toc --&rt;</code>
tags, and then generate with `hack/update-toc.sh`.
-->

<!-- toc -->
- [Release Signoff Checklist](#release-signoff-checklist)
- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [User Stories (Optional)](#user-stories-optional)
    - [Node maintenance for a hierarchical inference workload](#node-maintenance-for-a-hierarchical-inference-workload)
    - [Explicit eviction of one runtime group](#explicit-eviction-of-one-runtime-group)
  - [Notes/Constraints/Caveats (Optional)](#notesconstraintscaveats-optional)
  - [Risks and Mitigations](#risks-and-mitigations)
    - [Excessive blast radius](#excessive-blast-radius)
    - [Partial disruption and blocked members](#partial-disruption-and-blocked-members)
    - [Eventually consistent hierarchy data](#eventually-consistent-hierarchy-data)
    - [Membership churn and controller restart](#membership-churn-and-controller-restart)
- [Design Details](#design-details)
  - [API Changes](#api-changes)
    - [Validation](#validation)
  - [Target Resolution](#target-resolution)
  - [Eviction Fan-out](#eviction-fan-out)
  - [Responders and PodDisruptionBudgets](#responders-and-poddisruptionbudgets)
  - [Completion, Failure, and Cancellation](#completion-failure-and-cancellation)
  - [Membership](#membership)
  - [Controller Changes](#controller-changes)
  - [Test Plan](#test-plan)
      - [Prerequisite testing updates](#prerequisite-testing-updates)
      - [Unit tests](#unit-tests)
      - [Integration tests](#integration-tests)
      - [e2e tests](#e2e-tests)
  - [Graduation Criteria](#graduation-criteria)
    - [Alpha](#alpha)
    - [Beta](#beta)
    - [GA](#ga)
    - [Deprecation](#deprecation)
  - [Upgrade / Downgrade Strategy](#upgrade--downgrade-strategy)
  - [Version Skew Strategy](#version-skew-strategy)
- [Production Readiness Review Questionnaire](#production-readiness-review-questionnaire)
  - [Feature Enablement and Rollback](#feature-enablement-and-rollback)
  - [Rollout, Upgrade and Rollback Planning](#rollout-upgrade-and-rollback-planning)
  - [Monitoring Requirements](#monitoring-requirements)
  - [Dependencies](#dependencies)
  - [Scalability](#scalability)
  - [Troubleshooting](#troubleshooting)
- [Implementation History](#implementation-history)
- [Drawbacks](#drawbacks)
- [Alternatives](#alternatives)
  - [Evict the live members of the group](#evict-the-live-members-of-the-group)
  - [Store a snapshot of the members](#store-a-snapshot-of-the-members)
  - [Keep Pod-only targets](#keep-pod-only-targets)
  - [Do not expand Pod targets](#do-not-expand-pod-targets)
  - [Add PG and CPG targets to Eviction as well](#add-pg-and-cpg-targets-to-eviction-as-well)
- [Infrastructure Needed (Optional)](#infrastructure-needed-optional)
<!-- /toc -->

## Release Signoff Checklist

<!--
**ACTION REQUIRED:** In order to merge code into a release, there must be an
issue in [kubernetes/enhancements] referencing this KEP and targeting a release
milestone **before the [Enhancement Freeze](https://git.k8s.io/sig-release/releases)
of the targeted release**.

For enhancements that make changes to code or processes/procedures in core
Kubernetes—i.e., [kubernetes/kubernetes], we require the following Release
Signoff checklist to be completed.

Check these off as they are completed for the Release Team to track. These
checklist items _must_ be updated for the enhancement to be released.
-->

Items marked with (R) are required *prior to targeting to a milestone / release*.

- [ ] (R) Enhancement issue in release milestone, which links to KEP dir in [kubernetes/enhancements] (not the initial KEP PR)
- [ ] (R) KEP approvers have approved the KEP status as `implementable`
- [ ] (R) Design details are appropriately documented
- [ ] (R) Test plan is in place, giving consideration to SIG Architecture and SIG Testing input (including test refactors)
  - [ ] e2e Tests for all Beta API Operations (endpoints)
  - [ ] (R) Ensure GA e2e tests meet requirements for [Conformance Tests](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/conformance-tests.md)
  - [ ] (R) Minimum Two Week Window for GA e2e tests to prove flake free
- [ ] (R) Graduation criteria is in place
  - [ ] (R) [all GA Endpoints](https://github.com/kubernetes/community/pull/1806) must be hit by [Conformance Tests](https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/conformance-tests.md) within one minor version of promotion to GA
- [ ] (R) Production readiness review completed
- [ ] (R) Production readiness review approved
- [ ] "Implementation History" section is up-to-date for milestone
- [ ] User-facing documentation has been created in [kubernetes/website], for publication to [kubernetes.io]
- [ ] Supporting documentation—e.g., additional design documents, links to mailing list discussions/SIG meetings, relevant PRs/issues, release notes

<!--
**Note:** This checklist is iterative and should be reviewed and updated every time this enhancement is being considered for a milestone.
-->

[kubernetes.io]: https://kubernetes.io/
[kubernetes/enhancements]: https://git.k8s.io/enhancements
[kubernetes/kubernetes]: https://git.k8s.io/kubernetes
[kubernetes/website]: https://git.k8s.io/website

[KEP-4563]: /keps/sig-node/4563-eviction-request-api
[KEP-4671]: /keps/sig-scheduling/4671-gang-scheduling
[KEP-5710]: /keps/sig-scheduling/5710-workload-aware-preemption
[KEP-6012]: /keps/sig-scheduling/6012-composite-podgroup-api

## Summary

<!--
This section is incredibly important for producing high-quality, user-focused
documentation such as release notes or a development roadmap. It should be
possible to collect this information before implementation begins, in order to
avoid requiring implementors to split their attention between writing release
notes and implementing the feature itself. KEP editors and SIG Docs
should help to ensure that the tone and content of the `Summary` section is
useful for a wide audience.

A good summary is probably at least a paragraph in length.
-->

[KEP-4563] introduces the declarative `EvictionRequest` and `Eviction` APIs. An
`EvictionRequest` records a requester's intent, and the eviction request
controller turns active requests into Pod-targeted `Eviction` objects. Per-Pod
responders perform cooperative work before termination, with the imperative Pod
eviction API as the last fallback.

Today the eviction request controller fails an `EvictionRequest` (`Failed=True`,
reason `EvictionInvalid`) when its target Pod has `.spec.schedulingGroup` set,
and Pod validation forbids `.spec.evictionResponders` on such Pods. Pods that
are part of the Workload API therefore cannot be evicted through an
`EvictionRequest` and cannot register responders.

This KEP adds `podGroup` and `compositePodGroup` targets to
`EvictionRequest.spec.target`, and allows Pods in PodGroups to be targeted and
to declare responders. The controller resolves every request to an effective
disruption unit: a request is widened to the PodGroup, or to the highest
ancestor CompositePodGroup, whose disruption mode is `All`. A group that must
be disrupted together is therefore not evicted partially just because the
requester picked one of its Pods.

Execution remains Pod-oriented. One request can produce multiple Pod-targeted
`Eviction` objects, so the existing responders, PodDisruptionBudget (PDB)
handling, per-Pod status, and the imperative eviction responder are reused.

## Motivation

<!--
This section is for explicitly listing the motivation, goals, and non-goals of
this KEP.  Describe why the change is important and the benefits to users. The
motivation section can optionally provide links to [experience reports] to
demonstrate the interest in a KEP within the wider Kubernetes community.

[experience reports]: https://github.com/golang/go/wiki/ExperienceReports
-->

Many distributed AI training and inference workloads cannot make useful
progress when only part of a scheduling group remains. For example, evicting
one worker of a tightly coupled gang can leave the remaining workers running
but idle, consuming accelerators without doing useful work. Other parts of the
same application, such as a separate prefill or decode tree, may be able to
continue independently.

The Workload API models this with two kinds of runtime objects:

- a PodGroup (PG) contains member Pods and has a disruption mode;
- a CompositePodGroup (CPG) contains child PodGroups and/or
  CompositePodGroups and has a disruption mode.

The disruption mode (`.spec.disruptionMode`) is either `Single` or `All`.
`Single` is the default and permits independent disruption of the children.
`All` requires the children to be disrupted together. CPG parent references
allow these policies to form a hierarchy. [KEP-6012] resolves a preemption
victim by walking up this hierarchy to the highest ancestor configured with
`All` and treats that ancestor as the indivisible unit.

The EvictionRequest API cannot honor these policies today. A node maintenance
controller must either skip such Pods or fall back to the imperative eviction
API and risk evicting only part of a group. Reading only the immediate PodGroup
is not enough, because an ancestor CPG may also require collective disruption.

This was left as a future improvement in [KEP-4563]
([Workload API Support](/keps/sig-node/4563-eviction-request-api/README.md#workload-api-support)).
This KEP combines the cooperative eviction lifecycle of [KEP-4563] with the
disruption boundaries of [KEP-4671], [KEP-5710], and [KEP-6012].

### Goals

<!--
List the specific goals of the KEP. What is it trying to achieve? How will we
know that this has succeeded?
-->

- Allow `EvictionRequest.spec.target` to select exactly one of a Pod, a
  PodGroup, or a CompositePodGroup, each identified by name and UID.
- Honor disruption modes: widen any target to the highest ancestor whose
  disruption mode is `All`.
- Allow an explicitly targeted PG or CPG to select its whole group or subtree
  even when its own mode is `Single`.
- Translate group requests into Pod-targeted `Eviction` objects, without a new
  group-level responder API.
- Allow Pods in PodGroups to declare `.spec.evictionResponders`.
- Report the resolved scope and the aggregate result on the `EvictionRequest`,
  and keep partial progress observable.
- Bound a group eviction to the Pods that existed when the request was
  created, so that replacement Pods are not evicted again.
- Retain the resolved eviction scope across controller retries and restarts.

### Non-Goals

<!--
What is out of scope for this KEP? Listing non-goals helps to focus discussion
and make progress.
-->

- Add a `workload` target or evict every runtime group created from one
  `Workload` object.
- Change scheduling, gang admission, workload-aware preemption, or any
  `Workload`, PodGroup, or CompositePodGroup field.
- Change the imperative `pods/<name>/eviction` API or make it group-aware.
- Change PDB semantics or provide an atomic multi-Pod eviction.
- Add group-targeted `Eviction` objects or responder fields on PodGroup and
  CompositePodGroup.
- Implement responders in built-in or third-party workload controllers. Those
  integrations can follow this KEP independently.
- Migrate existing requesters from the imperative eviction API to
  `EvictionRequest`.
- Recreate or roll back Pods that were already evicted when a group eviction
  does not complete.

## Proposal

<!--
This is where we get down to the specifics of what the proposal actually is.
This should have enough detail that reviewers can understand exactly what
you're proposing, but should not include things like API designs or
implementation. What is the desired outcome and how do we measure success?.
The "Design Details" section below is for the real
nitty-gritty.
-->

A requester can use one of three target types. Name and UID are required for
all of them.

```yaml
apiVersion: lifecycle.k8s.io/v1alpha1
kind: EvictionRequest
metadata:
  name: drain-prefill-0
  namespace: inference
spec:
  target:
    pod:
      name: prefill-0
      uid: 123e4567-e89b-12d3-a456-426614174000
  requester: maintenance.example.com/node-drain
  intent: Eviction
```

```yaml
apiVersion: lifecycle.k8s.io/v1alpha1
kind: EvictionRequest
metadata:
  name: drain-prefill-group
  namespace: inference
spec:
  target:
    podGroup:
      name: prefill-replica-0
      uid: 123e4567-e89b-12d3-a456-426614174001
  requester: maintenance.example.com/node-drain
  intent: Eviction
```

```yaml
apiVersion: lifecycle.k8s.io/v1alpha1
kind: EvictionRequest
metadata:
  name: drain-prefill-subtree
  namespace: inference
spec:
  target:
    compositePodGroup:
      name: prefill
      uid: 123e4567-e89b-12d3-a456-426614174002
  requester: maintenance.example.com/node-drain
  intent: Eviction
```

The controller separates the **requested target** from the **effective
target**, which is the unit that is actually evicted:

1. A Pod target starts as a single Pod, unless its PodGroup has the `All`
   disruption mode. In that case the PodGroup is the initial unit.
2. An explicitly targeted PG or CPG starts as its whole group or subtree,
   regardless of its own disruption mode.
3. From that initial unit, the controller follows CPG parent references. Every
   ancestor with `All` widens the unit. The highest such ancestor wins.
4. A Pod unit produces one `Eviction`. A PG or CPG unit produces one `Eviction`
   per member Pod.

An explicitly targeted group therefore selects all its members by the
requester's choice, while the disruption mode decides whether a smaller
requested scope must be widened. The effective target is reported in
`EvictionRequest.status.effectiveTarget`.

### User Stories (Optional)

<!--
Detail the things that people will be able to do if this KEP is implemented.
Include as much detail as possible so that people can understand the "how" of
the system. The goal here is to make this feel real for users without getting
bogged down.
-->

#### Node maintenance for a hierarchical inference workload

An operator runs the following hierarchy:

```text
Root CPG (Single)
├── Prefill CPG (All)
│   ├── Prefill PG 1 (All): prefill-0, prefill-1
│   └── Prefill PG 2 (All): prefill-2, prefill-3
└── Decode CPG (All)
    └── Decode PG (All): decode-0, decode-1
```

A node maintenance controller finds `prefill-0` on a node being drained and
creates a Pod-targeted `EvictionRequest`. The controller resolves the highest
`All` ancestor, `Prefill CPG`, and creates Evictions for `prefill-0` through
`prefill-3`. It creates none for the decode Pods.

#### Explicit eviction of one runtime group

An application operator wants to restart one complete prefill replica without
disturbing the decode replicas. The operator creates an `EvictionRequest` that
targets the corresponding PodGroup by name and UID. The controller creates
the member Evictions. The requester does not have to list Pods or create one
request per Pod.

### Notes/Constraints/Caveats (Optional)

<!--
What are the caveats to the proposal?
What are some important details that didn't come across above?
Go in to as much detail as necessary here.
This might be a good place to talk about core concepts and how they relate.
-->

### Risks and Mitigations

<!--
What are the risks of this proposal, and how do we mitigate? Think broadly.
For example, consider both security and how this will impact the larger
Kubernetes ecosystem.

How will security be reviewed, and by whom?

How will UX be reviewed, and by whom?

Consider including folks who also work outside the SIG or subproject.
-->

#### Excessive blast radius

A request for one Pod may evict a large CPG subtree. This is intended when
`All` is configured, but it can surprise a requester.

Mitigations:

- Group references require a UID, and a UID mismatch fails the request.
- The requested target, the effective target, and every member Eviction are
  visible through the API.
- As agreed with SIG Auth in [KEP-4563], permission to create an
  `EvictionRequest` already implies permission to evict Pods and PodGroups in
  the namespace. The namespace remains the RBAC boundary. The new targets will
  be reviewed with SIG Auth again.

#### Partial disruption and blocked members

Some members may terminate while another is delayed by a responder or blocked
by a PDB.

Mitigations:

- The request reports `TargetEvicted=True` only after every member is evicted.
- Per-member Evictions show which Pod is blocked and why.
- Requesters can withdraw the request. Pods that were already evicted are not
  restored.

#### Eventually consistent hierarchy data

PG and CPG ancestry is resolved from informer caches, so resolution reflects
the hierarchy those caches have observed; arbitrary cache staleness is not
detected or mitigated. Hierarchy fields are immutable, so an observed object's
ancestry cannot later be changed by mutating that object.

If the target or an explicitly referenced ancestor is missing, the controller
waits briefly and then fails the request with `EvictionInvalid` without creating
member Evictions. The effective target is recorded before fan-out so retries
and controller restarts retain the resolved scope.

#### Membership churn and controller restart

Fan-out can span multiple reconciliations, and a workload controller can create
replacement Pods in the same groups after evicting the originals. The request
must therefore have a stable member set that can be reconstructed after retries
or a controller restart.

One alternative is to [persist a snapshot](#store-a-snapshot-of-the-members) of
the original member Pod UIDs in the request status. This KEP instead records
only the effective target UID and selects members created no later than the
request. This excludes replacements and allows the same membership to be
recomputed after a restart with less storage and status-update overhead than a
potentially large UID snapshot. Member Evictions remain pinned to Pod UIDs, so
recreating a Pod or group under the same name cannot confuse an existing
request.

## Design Details

<!--
This section should contain enough information that the specifics of your
change are understandable. This may include API specs (though not always
required) or even code snippets. If there's any ambiguity about HOW your
proposal will be implemented, this is the place to discuss them.
-->

### API Changes

`EvictionRequestTarget` gains two optional union members.

```go
// EvictionRequestTarget contains a reference to an object that should be
// evicted. Exactly one member must be specified.
// +union
type EvictionRequestTarget struct {
    // pod references a pod that is subject to eviction/termination.
    // If the pod is part of a PodGroup (.spec.schedulingGroup is set), the
    // request may be widened according to the disruption modes of the PodGroup
    // and its ancestor CompositePodGroups. See .status.effectiveTarget.
    // +optional
    // +k8s:optional
    // +k8s:unionMember
    Pod *EvictionRequestPodReference `json:"pod,omitempty" protobuf:"bytes,1,opt,name=pod"`

    // podGroup references a PodGroup in the same namespace. All pods of the
    // PodGroup are subject to eviction. The request may be widened according to
    // the disruption modes of the ancestor CompositePodGroups.
    // This field is alpha-level and is only honored by servers that enable the
    // EvictionRequestWorkloadSupport feature and its dependencies.
    // +featureGate=EvictionRequestWorkloadSupport
    // +optional
    // +k8s:optional
    // +k8s:unionMember
    PodGroup *EvictionRequestPodGroupReference `json:"podGroup,omitempty" protobuf:"bytes,2,opt,name=podGroup"`

    // compositePodGroup references a CompositePodGroup in the same namespace.
    // All pods of its descendant PodGroups are subject to eviction. The request
    // may be widened according to the disruption modes of the ancestor
    // CompositePodGroups.
    // This field is alpha-level and is only honored by servers that enable the
    // EvictionRequestWorkloadSupport and CompositePodGroup features and their
    // dependencies.
    // +featureGate=EvictionRequestWorkloadSupport
    // +optional
    // +k8s:optional
    // +k8s:unionMember
    CompositePodGroup *EvictionRequestCompositePodGroupReference `json:"compositePodGroup,omitempty" protobuf:"bytes,3,opt,name=compositePodGroup"`
}

// EvictionRequestPodGroupReference contains enough information to locate the
// referenced PodGroup inside the same namespace.
type EvictionRequestPodGroupReference struct {
    // name of the target PodGroup.
    // +required
    // +k8s:required
    // +k8s:format=k8s-long-name
    Name string `json:"name" protobuf:"bytes,1,opt,name=name"`

    // uid of the target PodGroup, from its .metadata.uid.
    // It is a lowercase UUID in 8-4-4-4-12 format.
    // +required
    // +k8s:required
    // +k8s:format=k8s-uuid
    UID apimachinerytypes.UID `json:"uid" protobuf:"bytes,2,opt,name=uid,casttype=k8s.io/apimachinery/pkg/types.UID"`
}

// EvictionRequestCompositePodGroupReference contains enough information to
// locate the referenced CompositePodGroup inside the same namespace.
type EvictionRequestCompositePodGroupReference struct {
    // name of the target CompositePodGroup.
    // +required
    // +k8s:required
    // +k8s:format=k8s-long-name
    Name string `json:"name" protobuf:"bytes,1,opt,name=name"`

    // uid of the target CompositePodGroup, from its .metadata.uid.
    // It is a lowercase UUID in 8-4-4-4-12 format.
    // +required
    // +k8s:required
    // +k8s:format=k8s-uuid
    UID apimachinerytypes.UID `json:"uid" protobuf:"bytes,2,opt,name=uid,casttype=k8s.io/apimachinery/pkg/types.UID"`
}
```

`EvictionRequestStatus` gains one field that is managed by the eviction request
controller:

```go
type EvictionRequestStatus struct {
    // Existing fields ...

    // effectiveTarget is the unit that is evicted on behalf of this request.
    // It is resolved from .spec.target and the disruption modes of the
    // PodGroup and CompositePodGroups the target belongs to. It can be wider
    // than .spec.target, but never narrower.
    // It is set before the first Eviction is created for a pod that is part of
    // a PodGroup, and it is immutable once set.
    // This field is managed by evictionrequest-controller.
    // This field is alpha-level and is set only by servers that enable the
    // EvictionRequestWorkloadSupport feature.
    // +featureGate=EvictionRequestWorkloadSupport
    // +optional
    // +k8s:optional
    EffectiveTarget *EvictionRequestTarget `json:"effectiveTarget,omitempty" protobuf:"bytes,3,opt,name=effectiveTarget"`
}
```

The field records the scope without storing a member list. It makes the blast
radius visible to the requester and pins the unit by UID, so a restarted
controller cannot move a request to a different group or to a group that was
recreated with the same name.

`AllTargetsEvicted` is added as a `TargetEvicted=True` reason when every member
of an effective PG or CPG is evicted.

The comments on `Eviction.spec.target.pod` and `Pod.spec.evictionResponders`
that describe Pods in PodGroups as unsupported are updated.

#### Validation

The API server will validate every populated field and:

- require exactly one `.spec.target` member and one member of a non-nil
  `.status.effectiveTarget`;
- require valid DNS subdomain names and lowercase UUIDs;
- enforce `.spec.target` immutability; and
- allow `.status.effectiveTarget` to be set once, but not changed or unset.

Writing new values requires `EvictionRequestAPI` and the following gates:

| Field | Additional required feature gates |
| --- | --- |
| `spec.target.podGroup`, `status.effectiveTarget` | `GenericWorkload`, `EvictionRequestWorkloadSupport` |
| `spec.target.compositePodGroup`, `status.effectiveTarget.compositePodGroup` | `GenericWorkload`, `EvictionRequestWorkloadSupport`, `CompositePodGroup`, `TopologyAwareWorkloadScheduling` |

When `EvictionRequestWorkloadSupport` is enabled, the API server also allows
`.spec.evictionResponders` on a Pod with `.spec.schedulingGroup`.

The eviction request controller validates the new cross-object references,
verifying that the referenced PG or CPG exists in the namespace of the request
and that its UID matches.

### Target Resolution

Resolution uses the runtime objects and the following fields:

- `Pod.spec.schedulingGroup.podGroupName`;
- `PodGroup.spec.disruptionMode`;
- `PodGroup.spec.parentCompositePodGroupName`;
- `CompositePodGroup.spec.disruptionMode`;
- `CompositePodGroup.spec.parentCompositePodGroupName`.

All of these fields are immutable. An unset disruption mode is treated as
`Single`, which matches the API default.

For a Pod target:

1. If `.spec.schedulingGroup` is not set, the unit is the Pod.
2. Otherwise the controller reads the Pod's PodGroup. If its mode is `All`,
   the unit is the PodGroup. If it is `Single`, the unit stays the Pod.
3. Starting with the parent of the PodGroup, the controller walks all CPG
   ancestors. Every ancestor with `All` becomes the unit, so the highest one
   wins.

For a PG or CPG target:

1. The unit is the whole referenced group or subtree, regardless of its own
   mode.
2. Starting with its parent, the same ancestor walk is applied.

This gives the following results:

| Requested target | Effective target |
| --- | --- |
| Pod without a PodGroup | That Pod |
| Pod in a `Single` PG with no `All` CPG ancestor | That Pod |
| Pod in an `All` PG with no `All` CPG ancestor | That PG |
| Pod in a `Single` or `All` PG with an `All` CPG ancestor | Highest `All` CPG ancestor |
| PG with no `All` CPG ancestor | That PG |
| PG with an `All` CPG ancestor | Highest `All` CPG ancestor |
| CPG with no `All` CPG ancestor | That CPG |
| CPG with an `All` CPG ancestor | Highest `All` CPG ancestor |

The highest-`All` rule matches collective preemption victim selection in
[KEP-6012]. KEP-6012 restricts Workload templates so that an `All` parent has
only `All` children. It also defines runtime hierarchy validation by
kube-scheduler, but not equivalent cross-object admission validation of PG/CPG
objects. Eviction resolution is therefore defined for every observed
combination: a `Single` ancestor does not stop traversal or hide a higher `All`
ancestor.

Resolution fails closed. The request fails with `EvictionInvalid`, and no
Eviction is created, when:

- the target or one of its ancestors is still missing after the same short
  wait that the base controller uses for a missing Pod;
- the UID of the target does not match;
- a PodGroup has a CPG parent, or the target is a CPG, and the
  `CompositePodGroup` feature gate is disabled in kube-controller-manager.

After a successful resolution the controller writes the kind, name, and UID of
the unit to `.status.effectiveTarget`. Evictions for Pods in PodGroups are
created only after the field is stored. For a Pod without a PodGroup the field
is left unset and the request is handled as in the base KEP. Later
reconciliations use the recorded unit and do not resolve it again.

### Eviction Fan-out

The members of a PG are the Pods that reference it in
`.spec.schedulingGroup.podGroupName` and were created no later than the
`EvictionRequest` (see [Membership](#membership)). The members of a CPG are the
members of all PodGroups below it.

The controller reconciles every non-terminal member Pod using the base
Pod-targeted eviction flow. Each member must have an active Eviction targeting
its Pod UID, and a Pod can have at most one active Eviction.

Before creating a member Eviction, the controller reuses an observed active
Eviction targeting the same Pod UID. Concurrent fan-out can create duplicate
Evictions, as it can for Pod-targeted requests. The base duplicate
reconciliation selects one Eviction to remain active and marks the others
`EvictionInvalid`, eventually leaving one active Eviction per Pod UID.

```text
Effective CPG
├── Child PG A: pod-a0, pod-a1
└── Nested CPG
    ├── Child PG B: pod-b0
    └── Child PG C: pod-c0

EvictionRequest (effective target: Effective CPG)
├── Eviction targeting pod-a0
├── Eviction targeting pod-a1
├── Eviction targeting pod-b0
└── Eviction targeting pod-c0
```

A Pod has at most one active Eviction, so requests with overlapping effective
targets can share that Eviction. A request **covers** an Eviction's Pod if the
Pod is the request's effective target or a member of its effective PG or CPG.
For each Eviction, the controller uses its covering requests instead of matching
only identical Pod targets when maintaining owner references and requester
labels, populating `Eviction.status.requesters`, and evaluating cancellation.

Examples:

- requests for different Pods in the same `All` subtree, or a Pod request and a
  group request with the same effective target, share all member Evictions;
- when a Pod request remains Pod-scoped and an enclosing PG request also covers
  that Pod, they share that Pod's Eviction, while only the PG request covers the
  group's other members;
- requests with disjoint effective targets share no Evictions.

### Responders and PodDisruptionBudgets

Each member Eviction uses the existing per-Pod responder lifecycle from
[KEP-4563]. If it reaches the imperative eviction responder, the normal Pod
eviction API evaluates that Pod's PDBs.

An `All` target selects the member Pods but does not coordinate their eviction.
There is no PG/CPG-level responder or PDB decision. Each member follows its own
per-Pod flow, so one member can be evicted while another is delayed by a
responder or blocked by a PDB selecting that Pod. Applications that need
group-wide preparation or coordinated termination must implement it through
their per-Pod responders.

### Completion, Failure, and Cancellation

For a request whose effective target is a PG or CPG, the controller computes
the aggregate conditions from all its members:

| State | Request conditions |
| --- | --- |
| The effective target cannot be resolved | `Failed=True`, reason `EvictionInvalid`. No Eviction is created. This is final |
| Some member is not evicted yet | `TargetEvicted=False` and `Failed=False`, reason `AwaitingEviction`. The message reports progress |
| Every member Pod is deleted or terminal and its Eviction has completed | `TargetEvicted=True`, reason `AllTargetsEvicted`, and `Failed=False`, reason `Succeeded`. This is final |
| The request is withdrawn and none of its members has an active Eviction, but some members are not evicted | `Failed=True`, reason `CanceledDueToNoRequesters` |

The controller waits for the base missing-Pod interval before completing an
empty group, allowing Pods created just before the request to appear in the
informer cache. A group that cannot be found fails instead of being treated as
empty.

A failed member Eviction does not fail the group request. The controller
retries that member following [KEP-4563] while an active covering request
remains.

Withdrawing one request does not cancel an Eviction covered by another request;
an Eviction is canceled only when no covering request has the `Eviction`
intent. A withdrawn request creates no new member Evictions. Restoring the
`Eviction` intent resumes eviction of the remaining members.

### Membership

The members of a group request are fixed by the creation time of the request:
a Pod is a member when it belongs to the recorded effective target and its
`metadata.creationTimestamp` is not later than the `metadata.creationTimestamp`
of the `EvictionRequest`.

- Pending and Running Pods are members. Terminal Pods count as evicted.
- A Pod that is created after the request is not a member. This includes the
  replacements that a workload controller creates for the evicted Pods, in the
  same PodGroup or under the same name. Evicting them needs a new request.
- No list of members is stored. After a controller restart, including one in
  the middle of the fan-out, the controller reads the recorded effective
  target, computes the same members, and continues with the existing
  Evictions.
- If the effective PG or CPG is deleted, the request completes from its
  existing member Evictions. The PodGroup protection finalizers keep a PG until
  it has no non-terminated Pods, and a CPG until it has no child groups, so a
  deleted group has no members left. If the effective target is gone before
  any Eviction was created, the request fails with `EvictionInvalid`, like a
  request for a Pod that is not found.

Membership is decided only by creation time. A Pod that joins the group after
the request for any reason is not evicted, so the request can report
`AllTargetsEvicted` while that Pod is running. Creation timestamps have
one-second precision and can differ between API servers, so a Pod created
within about a second of the request can fall on either side of the boundary.

Other membership models are discussed in
[Alternatives](#evict-the-live-members-of-the-group).

### Controller Changes

The eviction request controller is extended as follows:

- When `EvictionRequestWorkloadSupport` is enabled, it watches PodGroups;
  when `CompositePodGroup` is also enabled, it watches CompositePodGroups.
  It reuses the shared informers that the PodGroup protection controller
  already uses and gets RBAC permissions to get, list, and watch both
  resources.
- It keeps indexes of Pods by PodGroup, of PGs and CPGs by parent, and of
  EvictionRequests by effective target.
- It no longer fails requests and Evictions only because the Pod is in a
  PodGroup. Both checks stay in place when the feature gate is disabled.
- It resolves and records the effective target, creates the member Evictions,
  and computes the aggregate conditions as described above.
- It reconciles a group request when a member Pod is observed, becomes
  terminal, or is deleted, when a member Eviction changes, and when the PG or
  CPG changes.


### Test Plan

<!--
**Note:** *Not required until targeted at a release.*
The goal is to ensure that we don't accept enhancements with inadequate testing.

All code is expected to have adequate tests (eventually with coverage
expectations). Please adhere to the [Kubernetes testing guidelines][testing-guidelines]
when drafting this test plan.

[testing-guidelines]: https://git.k8s.io/community/contributors/devel/sig-testing/testing.md
-->

[x] I/we understand the owners of the involved components may require updates to
existing tests to make this code solid enough prior to committing the changes necessary
to implement this enhancement.

##### Prerequisite testing updates

<!--
Based on reviewers feedback describe what additional tests need to be added prior
implementing this enhancement to ensure the enhancements have also solid foundations.
-->

No prerequisite test refactoring is required.

##### Unit tests

<!--
In principle every added code should have complete unit test coverage, so providing
the exact set of tests will not bring additional value.
However, if complete unit test coverage is not possible, explain the reason of it
together with explanation why this is acceptable.
-->

<!--
Additionally, for Alpha try to enumerate the core package you will be touching
to implement this enhancement and provide the current unit coverage for those
in the form of:
- <package>: <date> - <current test coverage>
The data can be easily read from:
https://testgrid.k8s.io/sig-testing-canaries#ci-kubernetes-coverage-unit

This can inform certain test coverage improvements that we want to do before
extending the production code to implement this enhancement.
-->

- `k8s.io/kubernetes/pkg/controller/evictionrequest`: `2026-12-15` - `47.1%`.
  The eviction request controller: target resolution, membership, fan-out,
  aggregate conditions, and cancellation.
- `k8s.io/kubernetes/pkg/apis/lifecycle/validation`: `2026-12-15` - `98.0%`.
  Validation of the EvictionRequest API: new targets, `effectiveTarget`, and
  feature gate handling.
- `k8s.io/kubernetes/pkg/apis/core/validation`: `2026-12-15` - `87.2%`.
  Validation of Pods: `.spec.evictionResponders` together with
  `.spec.schedulingGroup`, including create-on/create-off success and failure
  and gate-off updates of objects created with the gate on.
- API serialization and conversion tests: round-trips for each new union member
  and `effectiveTarget` through the internal and every served external version,
  in JSON and protobuf where supported. Storage strategies for creates and
  updates exercise all relevant gate combinations.

##### Integration tests

<!--
Integration tests are contained in https://git.k8s.io/kubernetes/test/integration.
Integration tests allow control of the configuration parameters used to start the binaries under test.
This is different from e2e tests which do not allow configuration of parameters.
Doing this allows testing non-default options and multiple different and potentially conflicting command line options.
For more details, see https://github.com/kubernetes/community/blob/master/contributors/devel/sig-testing/testing-strategy.md

If integration tests are not necessary or useful, explain why.
-->

<!--
This question should be filled when targeting a release.
For Alpha, describe what tests will be added to ensure proper quality of the enhancement.

For Beta and GA, document that tests have been written,
have been executed regularly, and have been stable.
This can be done with:
- permalinks to the GitHub source code
- links to the periodic job (typically https://testgrid.k8s.io/sig-release-master-blocking#integration-master), filtered by the test name
- a search in the Kubernetes bug triage tool (https://storage.googleapis.com/k8s-triage/index.html)
-->

- Pod, PG, and CPG requests are resolved to the expected effective target and
  evict exactly the members of that target.
- Requests that share members, and withdrawal of one or all of them.
- Replacement Pods created during an eviction are not evicted. Deletion of the
  effective target, and a controller restart during the fan-out.
- Feature gate enablement and disablement with stored objects.

##### e2e tests

<!--
This question should be filled when targeting a release.
For Alpha, describe what tests will be added to ensure proper quality of the enhancement.

For Beta and GA, document that tests have been written,
have been executed regularly, and have been stable.
This can be done with:
- permalinks to the GitHub source code
- links to the periodic job (typically a job owned by the SIG responsible for the feature), filtered by the test name
- a search in the Kubernetes bug triage tool (https://storage.googleapis.com/k8s-triage/index.html)

We expect no non-infra related flakes in the last month as a GA graduation criteria.
If e2e tests are not necessary or useful, explain why.
-->

- A Pod request for a member of an `All` PodGroup evicts the whole group.
- A Pod request in a CPG hierarchy evicts only the subtree of the highest `All`
  ancestor.
- PG and CPG requests report the effective target and the aggregate conditions.
- Withdrawing a group request cancels the pending member Evictions.

### Graduation Criteria

<!--
**Note:** *Not required until targeted at a release.*

Define graduation milestones.

These may be defined in terms of API maturity, [feature gate] graduations, or as
something else. The KEP should keep this high-level with a focus on what
signals will be looked at to determine graduation.

Consider the following in developing the graduation criteria for this enhancement:
- [Maturity levels (`alpha`, `beta`, `stable`)][maturity-levels]
- [Feature gate][feature gate] lifecycle
- [Deprecation policy][deprecation-policy]

Clearly define what graduation means by either linking to the [API doc
definition](https://kubernetes.io/docs/concepts/overview/kubernetes-api/#api-versioning)
or by redefining what graduation means.

In general we try to use the same stages (alpha, beta, GA), regardless of how the
functionality is accessed.

[feature gate]: https://git.k8s.io/community/contributors/devel/sig-architecture/feature-gates.md
[maturity-levels]: https://git.k8s.io/community/contributors/devel/sig-architecture/api_changes.md#alpha-beta-and-stable-versions
[deprecation-policy]: https://kubernetes.io/docs/reference/using-api/deprecation-policy/

Below are some examples to consider, in addition to the aforementioned [maturity levels][maturity-levels].

#### Alpha

- Feature implemented behind a feature flag
- Initial e2e tests completed and enabled

#### Beta

- Gather feedback from developers and surveys
- Complete features A, B, C
- Additional tests are in Testgrid and linked in KEP
- More rigorous forms of testing—e.g., downgrade tests and scalability tests
- All functionality completed
- All security enforcement completed
- All monitoring requirements completed
- All testing requirements completed
- All known pre-release issues and gaps resolved

**Note:** Beta criteria must include all functional, security, monitoring, and testing requirements along with resolving all issues and gaps identified

#### GA

- N examples of real-world usage
- N installs
- Allowing time for feedback
- All issues and gaps identified as feedback during beta are resolved

**Note:** GA criteria must not include any functional, security, monitoring, or testing requirements.  Those must be beta requirements.

**Note:** Generally we also wait at least two releases between beta and
GA/stable, because there's no opportunity for user feedback, or even bug reports,
in back-to-back releases.

**For non-optional features moving to GA, the graduation criteria must include
[conformance tests].**

[conformance tests]: https://git.k8s.io/community/contributors/devel/sig-architecture/conformance-tests.md

#### Deprecation

<!--
- Announce deprecation and support policy of the existing flag
- Two versions passed since introducing the functionality that deprecates the flag (to address version skew)
- Address feedback on usage/changed behavior, provided on GitHub issues
- Deprecate the flag
-->

#### Alpha

- Feature gate disabled by default.
- `podGroup` and `compositePodGroup` targets, effective target resolution, and
  per-Pod fan-out implemented.
- Unit, enablement/disablement, integration, and e2e tests implemented and
  passing.

#### Beta

- Feature gate enabled by default. This requires the `EvictionRequestAPI` and
  `GenericWorkload` feature gates to be enabled by default.
- API review is complete, including the new union members, validation
  ratcheting, compatibility, and client behavior under version skew.
- Lossless internal/versioned conversions are demonstrated for all served API
  versions. Any new API version or storage-version migration follows the base
  EvictionRequest API graduation in [KEP-4563].
- E2e and integration tests are in Testgrid and linked in the KEP.
- Scalability tests cover large groups.
- Manual test of the upgrade->downgrade->upgrade path.
- At least one requester and one workload controller responder use the feature.
- Re-evaluate the membership model and the interaction of PDBs with `All`
  groups, based on feedback from SIG Scheduling and SIG Apps.
- Decide whether the eviction request controller should set the existing
  `DisruptionTarget` condition on a PodGroup selected for eviction. Supporting
  `EvictionRequests` would require defining its reason, owner, lifecycle, and
  consumers with SIG Scheduling and SIG Apps. The current design does not write
  PodGroup status.

#### GA

- Every bug report is fixed.
- E2e tests are graduated to conformance where applicable.
- Feature gate is locked to enabled.

#### Deprecation

Not applicable.

### Upgrade / Downgrade Strategy

<!--
If applicable, how will the component be upgraded and downgraded? Make sure
this is in the test plan.

Consider the following in developing an upgrade/downgrade strategy for this
enhancement:
- What changes (in invocations, configurations, API use, etc.) is an existing
  cluster required to make on upgrade, in order to maintain previous behavior?
- What changes (in invocations, configurations, API use, etc.) is an existing
  cluster required to make on upgrade, in order to make use of the enhancement?
-->

**Upgrade:** Upgrade and enable the required gates on all API servers before
using group targets; then upgrade kube-controller-manager.

**Downgrade:** Group-targeted requests should be withdrawn or deleted before a
downgrade or before the feature gate is disabled. kube-apiserver should be
downgraded last. Otherwise the remaining member Evictions of Pods in
PodGroups fail with `EvictionInvalid`, which is the behavior before this KEP.
Pods that were already evicted are not restored.

### Version Skew Strategy

<!--
If applicable, how will the component handle version skew with other
components? What are the guarantees? Make sure this is in the test plan.

Consider the following in developing a version skew strategy for this
enhancement:
- Does this enhancement involve coordinating behavior in the control plane and nodes?
- How does an n-3 kubelet or kube-proxy without this feature available behave when this feature is used?
- How does an n-1 kube-controller-manager or kube-scheduler without this feature available behave when this feature is used?
- Will any other components on the node change? For example, changes to CSI,
  CRI or CNI may require updating that component before the kubelet.
-->

If enabled on the apiserver but not in kube-controller-manager, then requests
with `podGroup` and `compositePodGroup` targets are accepted, but the
controller fails them with `EvictionInvalid`. Requests for Pods in PodGroups
keep failing as they do today.

If not enabled on the apiserver but enabled in kube-controller-manager, then
requests with the new targets cannot be created, and
`.status.effectiveTarget` is not stored. The controller creates Evictions only
after it sees the field stored, so no eviction of Pods in PodGroups starts.
Requests for such Pods stay pending and are retried with backoff, instead of
failing with `EvictionInvalid` as they do today.

## Production Readiness Review Questionnaire

<!--

Production readiness reviews are intended to ensure that features merging into
Kubernetes are observable, scalable and supportable; can be safely operated in
production environments, and can be disabled or rolled back in the event they
cause increased failures in production. See more in the PRR KEP at
https://git.k8s.io/enhancements/keps/sig-architecture/1194-prod-readiness.

The production readiness review questionnaire must be completed and approved
for the KEP to move to `implementable` status and be included in the release.

In some cases, the questions below should also have answers in `kep.yaml`. This
is to enable automation to verify the presence of the review, and to reduce review
burden and latency.

The KEP must have a approver from the
[`prod-readiness-approvers`](http://git.k8s.io/enhancements/OWNERS_ALIASES)
team. Please reach out on the
[#prod-readiness](https://kubernetes.slack.com/archives/CPNHUMN74) channel if
you need any help or guidance.
-->

### Feature Enablement and Rollback

<!--
This section must be completed when targeting alpha to a release.
-->

###### How can this feature be enabled / disabled in a live cluster?

<!--
Pick one of these and delete the rest.

Documentation is available on [feature gate lifecycle] and expectations, as
well as the [existing list] of feature gates.

[feature gate lifecycle]: https://git.k8s.io/community/contributors/devel/sig-architecture/feature-gates.md
[existing list]: https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/
-->

- [x] Feature gate (also fill in values in `kep.yaml`)
  - Feature gate name: `EvictionRequestWorkloadSupport`
  - Components depending on the feature gate: `kube-apiserver`,
    `kube-controller-manager`

The feature gate requires `EvictionRequestAPI` and `GenericWorkload`.
CPG targets and CPG ancestors also require `CompositePodGroup` and
`TopologyAwareWorkloadScheduling`, matching the dependencies of [KEP-6012].

###### Does enabling the feature change any default behavior?

<!--
Any change of default behavior may be surprising to users or break existing
automations, so be extremely careful here.
-->

Only for Pods in PodGroups. An `EvictionRequest` for such a Pod no longer
fails. It evicts the Pod, or the whole group when the `All` disruption mode
applies.

###### Can the feature be disabled once it has been enabled (i.e. can we roll back the enablement)?

<!--
Describe the consequences on existing workloads (e.g., if this is a runtime
feature, can it break the existing applications?).

Feature gates are typically disabled by setting the flag to `false` and
restarting the component. No other changes should be necessary to disable the
feature.

NOTE: Also set `disable-supported` to `true` or `false` in `kep.yaml`.
-->

Yes. Group evictions that are in progress stop: the member Evictions of Pods in
PodGroups fail with `EvictionInvalid`. Pods that were already evicted are not
restored. Stored requests with the new targets, and Pods that set both
`.spec.evictionResponders` and `.spec.schedulingGroup`, stay valid.

###### What happens if we reenable the feature if it was previously rolled back?

New requests are processed again. Requests that failed with `EvictionInvalid`
while the feature was disabled stay failed, as in the base KEP. The requester
has to create a new request.

###### Are there any tests for feature enablement/disablement?

<!--
The e2e framework does not currently support enabling or disabling feature
gates. However, unit tests in each component dealing with managing data, created
with and without the feature, are necessary. At the very least, think about
conversion tests if API types are being modified.

Additionally, for features that are introducing a new API field, unit tests that
are exercising the `switch` of feature gate itself (what happens if I disable a
feature gate after having objects written with the new field) are also critical.
You can take a look at one potential example of such test in:
https://github.com/kubernetes/kubernetes/pull/97058/files#diff-7826f7adbc1996a05ab52e3f5f02429e94b68ce6bce0dc534d1be636154fded3R246-R282
-->

Unit tests will cover API validation with the feature gate enabled and
disabled, including updates of objects that were stored while it was enabled.
An integration test will toggle the feature gate with a group request in
progress.

### Rollout, Upgrade and Rollback Planning

<!--
This section must be completed when targeting beta to a release.
-->

###### How can a rollout or rollback fail? Can it impact already running workloads?

<!--
Try to be as paranoid as possible - e.g., what if some components will restart
mid-rollout?

Be sure to consider highly-available clusters, where, for example,
feature flags will be enabled on some API servers and not others during the
rollout. Similarly, consider large clusters and how enablement/disablement
will rollout across nodes.
-->

During a rollout with mixed API servers, a request with a new target can be
rejected by one API server and accepted by another. A rollback during a group
eviction stops it and can leave the group partially evicted. Workloads that
are not targeted by an `EvictionRequest` are not affected.

###### What specific metrics should inform a rollback?

<!--
What signals should users be paying attention to when the feature is young
that might indicate a serious problem?
-->

- An increase of `evictionrequest_group_expansion_failures_total`.
- An unexpectedly high `evictionrequest_group_expansion_evictions_total`.
- An increase of
  `imperative_eviction_responder_controller_failed_evictions_total`.
- Large values of `workqueue_depth` and `workqueue_work_duration_seconds` of
  the eviction request controller.

###### Were upgrade and rollback tested? Was the upgrade->downgrade->upgrade path tested?

<!--
Describe manual testing that was done and the outcomes.
Longer term, we may want to require automated upgrade/rollback tests, but we
are missing a bunch of machinery and tooling and can't do that now.
-->

Not yet. A manual test will be performed before Beta.

###### Is the rollout accompanied by any deprecations and/or removals of features, APIs, fields of API types, flags, etc.?

<!--
Even if applying deprecation policies, they may still surprise some users.
-->

No.

### Monitoring Requirements

<!--
This section must be completed when targeting beta to a release.

For GA, this section is required: approvers should be able to confirm the
previous answers based on experience in the field.
-->

###### How can an operator determine if the feature is in use by workloads?

<!--
Ideally, this should be a metric. Operations against the Kubernetes API (e.g.,
checking if there are objects with field X set) may be a last resort. Avoid
logs or events for this purpose.
-->

`evictionrequest_group_expansion_evictions_total` is greater than zero, or
EvictionRequests exist with `.status.effectiveTarget.podGroup` or
`.status.effectiveTarget.compositePodGroup` set.

###### How can someone using this feature know that it is working for their instance?

<!--
For instance, if this is a pod-related feature, it should be possible to determine if the feature is functioning properly
for each individual pod.
Pick one more of these and delete the rest.
Please describe all items visible to end users below with sufficient detail so that they can verify correct enablement
and operation of this feature.
Recall that end users cannot usually observe component logs or access metrics.
-->

- [x] API .status
  - Condition name: `TargetEvicted` (reason `AllTargetsEvicted`) and `Failed`
    on the EvictionRequest, and the same conditions on each member Eviction.
  - Other field: `.status.effectiveTarget` on the EvictionRequest.

###### What are the reasonable SLOs (Service Level Objectives) for the enhancement?

<!--
This is your opportunity to define what "normal" quality of service looks like
for a feature.

It's impossible to provide comprehensive guidance, but at the very
high level (needs more precise definitions) those may be things like:
  - per-day percentage of API calls finishing with 5XX errors <= 1%
  - 99% percentile over day of absolute value from (job creation time minus expected
    job creation time) for cron job <= 10%
  - 99.9% of /health requests per day finish with 200 code

These goals will help you determine what you need to measure (SLIs) in the next
question.
-->

No new SLO. The existing API call latency SLOs apply. How long a group eviction
takes depends on the responders and PDBs of the member Pods.

###### What are the SLIs (Service Level Indicators) an operator can use to determine the health of the service?

<!--
Pick one more of these and delete the rest.
-->

- [x] Metrics
  - Metric name: `evictionrequest_group_expansion_evictions_total` (new)
    - Components exposing the metric: kube-controller-manager
    - Description: Evictions created for requests whose effective target is a
      PG or CPG, by the kind of the requested target.
  - Metric name: `evictionrequest_group_expansion_failures_total` (new)
    - Components exposing the metric: kube-controller-manager
    - Description: Requests whose effective target could not be resolved, by
      reason (target not found, UID mismatch, invalid hierarchy, feature
      disabled).
  - Metric name: `workqueue_depth`, `workqueue_queue_duration_seconds`,
    `workqueue_work_duration_seconds`, `workqueue_retries_total` of the
    eviction request controller (existing)
    - Components exposing the metric: kube-controller-manager
  - Metric name:
    `imperative_eviction_responder_controller_failed_evictions_total`
    (existing)
    - Components exposing the metric: kube-controller-manager

The new metrics do not have labels for namespace, object names, UIDs, or
requesters.

###### Are there any missing metrics that would be useful to have to improve observability of this feature?

<!--
Describe the metrics themselves and the reasons why they weren't added (e.g., cost,
implementation difficulties, etc.).
-->

A histogram of the time from request creation to the eviction of the last
member may be useful. It will be evaluated for Beta.

### Dependencies

<!--
This section must be completed when targeting beta to a release.
-->

###### Does this feature depend on any specific services running in the cluster?

<!--
Think about both cluster-level services (e.g. metrics-server) as well
as node-level agents (e.g. specific version of CRI). Focus on external or
optional services that are needed. For example, if this feature depends on
a cloud provider API, or upon an external software-defined storage or network
control plane.

For each of these, fill in the following—thinking about running existing user workloads
and creating new ones, as well as about cluster-level services (e.g. DNS):
  - [Dependency name]
    - Usage description:
      - Impact of its outage on the feature:
      - Impact of its degraded performance or high-error rates on the feature:
-->

No. It depends on the EvictionRequest API ([KEP-4563]) and on the PodGroup and
CompositePodGroup APIs ([KEP-4671], [KEP-6012]), which are served by
kube-apiserver.

### Scalability

<!--
For alpha, this section is encouraged: reviewers should consider these questions
and attempt to answer them.

For beta, this section is required: reviewers must answer these questions.

For GA, this section is required: approvers should be able to confirm the
previous answers based on experience in the field.
-->

###### Will enabling / using this feature result in any new API calls?

<!--
Describe them, providing:
  - API call type (e.g. PATCH pods)
  - estimated throughput
  - originating component(s) (e.g. Kubelet, Feature-X-controller)
Focusing mostly on:
  - components listing and/or watching resources they didn't before
  - API calls that may be triggered by changes of some Kubernetes resources
    (e.g. update of object X triggers new updates of object Y)
  - periodic API calls to reconcile state (e.g. periodic fetching state,
    heartbeats, leader election, etc.)
-->

Yes, from kube-controller-manager:

- List and watch of PodGroups and CompositePodGroups. The informers are shared
  with the PodGroup protection controller, so no new watches are opened when
  that controller runs.
- One Eviction create per member Pod, and the status updates of that Eviction.
  This is the same number of calls as one Pod-targeted request per member.
  If a second request covers the same Pods, it creates no new Evictions. The
  controller adds it as an owner of each existing one, which is one extra
  update per Eviction.
- One additional EvictionRequest status update to record the effective target,
  and status updates when the aggregate conditions change.

The calls go through the kube-controller-manager client, which is limited to
20 QPS with a burst of 30 by default, and are subject to API Priority and
Fairness.

###### Will enabling / using this feature result in introducing new API types?

<!--
Describe them, providing:
  - API type
  - Supported number of objects per cluster
  - Supported number of objects per namespace (for namespace-scoped objects)
-->

No.

###### Will enabling / using this feature result in any new calls to the cloud provider?

<!--
Describe them, providing:
  - Which API(s):
  - Estimated increase:
-->

No.

###### Will enabling / using this feature result in increasing size or count of the existing API objects?

<!--
Describe them, providing:
  - API type(s):
  - Estimated increase in size: (e.g., new annotation of size 32B)
  - Estimated amount of new objects: (e.g., new Object X for every existing Pod)
-->

Yes:

- EvictionRequest: one reference (name and UID) in `.status.effectiveTarget`.
- Eviction: one object per member Pod of an evicted group, with one owner
  reference per request that covers the Pod. They are garbage collected when
  the owning requests are deleted, as in the base KEP.

###### Will enabling / using this feature result in increasing time taken by any operations covered by existing SLIs/SLOs?

<!--
Look at the [existing SLIs/SLOs].

Think about adding additional work or introducing new steps in between
(e.g. need to do X to start a container), etc. Please describe the details.

[existing SLIs/SLOs]: https://git.k8s.io/community/sig-scalability/slos/slos.md#kubernetes-slisslos
-->

No.

###### Will enabling / using this feature result in non-negligible increase of resource usage (CPU, RAM, disk, IO, ...) in any components?

<!--
Things to keep in mind include: additional in-memory state, additional
non-trivial computations, excessive access to disks (including increased log
volume), significant amount of data sent and/or received over network, etc.
This through this both in small and large cases, again with respect to the
[supported limits].

[supported limits]: https://git.k8s.io/community//sig-scalability/configs-and-limits/thresholds.md
-->

kube-controller-manager keeps additional indexes for Pods, PodGroups,
CompositePodGroups, and `EvictionRequests`. The increase is expected to be small
and will be measured for large groups before Beta.

###### Can enabling / using this feature result in resource exhaustion of some node resources (PIDs, sockets, inodes, etc.)?

<!--
Focus not just on happy cases, but primarily on more pathological cases
(e.g. probes taking a minute instead of milliseconds, failed pods consuming resources, etc.).
If any of the resources can be exhausted, how this is mitigated with the existing limits
(e.g. pods per node) or new limits added by this KEP?

Are there any tests that were run/should be run to understand performance characteristics better
and validate the declared limits?
-->

No.

### Troubleshooting

<!--
This section must be completed when targeting beta to a release.

For GA, this section is required: approvers should be able to confirm the
previous answers based on experience in the field.

The Troubleshooting section currently serves the `Playbook` role. We may consider
splitting it into a dedicated `Playbook` document (potentially with some monitoring
details). For now, we leave it here.
-->

###### How does this feature react if the API server and/or etcd is unavailable?

Same as the base KEP. No request is resolved and no Eviction is created or
updated. When the API server is available again, the controller continues from
the recorded effective target and the existing Evictions.

###### What are other known failure modes?

<!--
For each of them, fill in the following information by copying the below template:
  - [Failure mode brief description]
    - Detection: How can it be detected via metrics? Stated another way:
      how can an operator troubleshoot without logging into a master or worker node?
    - Mitigations: What can be done to stop the bleeding, especially for already
      running user workloads?
    - Diagnostics: What are the useful log messages and their required logging
      levels that could help debug the issue?
      Not required until feature graduated to beta.
    - Testing: Are there any tests for failure mode? If not, describe why.
-->

- The target or one of its ancestors is missing or has a different UID.
  - Detection: `Failed=True` with reason `EvictionInvalid` on the request, and
    `evictionrequest_group_expansion_failures_total`.
  - Mitigations: fix the reference or the hierarchy and create a new request.
- A member is blocked by a PDB or a responder while other members are evicted.
  - Detection: the request stays in `AwaitingEviction`. The member Eviction
    shows the active responder and its message.
    `imperative_eviction_responder_controller_failed_evictions_total`
    increases when a PDB blocks the eviction.
  - Mitigations: fix the PDB or the responder, or withdraw the request.
- The feature gate is disabled during a group eviction.
  - Detection: member Evictions fail with `EvictionInvalid`.
  - Mitigations: enable the feature gate again and create a new request.

###### What steps should be taken if SLOs are not being met to determine the problem?

1. Check the conditions and `.status.effectiveTarget` of the EvictionRequest.
2. Check the member Evictions, their responders, and the PDBs of the Pods.
3. Check the PodGroup and CompositePodGroup parent references.
4. Check the metrics listed above and the `kube-controller-manager` logs.

## Implementation History

<!--
Major milestones in the lifecycle of a KEP should be tracked in this section.
Major milestones might include:
- the `Summary` and `Motivation` sections being merged, signaling SIG acceptance
- the `Proposal` section being merged, signaling agreement on a proposed design
- the date implementation started
- the first Kubernetes release where an initial version of the KEP was available
- the version of Kubernetes where the KEP graduated to general availability
- when the KEP was retired or superseded
-->

- 2026-11-02: Enhancement issue
  [#6487](https://github.com/kubernetes/enhancements/issues/6487) opened.
- 2026-12-15: Initial KEP.

## Drawbacks

<!--
Why should this KEP _not_ be implemented?
-->

- One request can create many `Evictions` and responder interactions.
- The relation between `EvictionRequest`s and `Eviction`s becomes many-to-many,
  which makes the controller more complex than the Pod-only one.
- A group can be observed partially evicted, which is harder to reason about
  for applications and operators.
- A request for a single Pod can evict more than the requester expects.
- The feature relies on the runtime `PG` and `CPG` hierarchy that workload
  controllers maintain.

## Alternatives

<!--
What other approaches did you consider, and why did you rule them out? These do
not need to be as detailed as the proposal, but should include enough
information to express the idea and why it was not acceptable.
-->

### Evict the live members of the group

Continuously evicting current members would also evict replacements. Since
workload controllers recreate evicted Pods in the same groups, the request
might never finish, which is unsuitable for node maintenance where replacements
are expected to run elsewhere.

### Store a snapshot of the members

Storing original member UIDs in `EvictionRequest.status` would avoid timestamp
ambiguity but would write a potentially large list before fan-out. The request
creation-time boundary provides restart-safe membership without that storage
and status-update overhead. A snapshot can be reconsidered if the boundary
proves too imprecise.


### Keep Pod-only targets

Requesters could list members and create one `EvictionRequest` per Pod, but this
duplicates hierarchy resolution in every requester and provides no aggregate
scope or status.

### Do not expand Pod targets

Keeping Pod targets Pod-specific would let requesters violate `All` and require
each requester to resolve group scope. Automatic widening follows workload-aware
preemption's treatment of a Pod victim.

### Add PG and CPG targets to Eviction as well

Group-targeted Evictions would require new responder and lifecycle semantics.
Keeping Evictions Pod-targeted reuses the base lifecycle and cross-Pod request
sharing, while `EvictionRequest` provides the aggregate view.


## Infrastructure Needed (Optional)

<!--
Use this section if you need things from the project/SIG. Examples include a
new subproject, repos requested, or GitHub details. Listing these here allows a
SIG to get the process for these resources started right away.
-->

None.

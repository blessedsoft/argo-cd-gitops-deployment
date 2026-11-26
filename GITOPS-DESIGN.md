# GitOps design

## Preventing direct production changes

Production cluster access is limited to the Argo CD service account and a small
platform-operations group. Engineers do not receive permissions to create,
update, or delete production workloads through the Kubernetes API, so `kubectl
apply` is not an available deployment path. The Git repository is the source of
truth: changes go through pull requests, required review, CI validation, and a
merge to the protected branch. Argo CD then reconciles that branch into the
cluster. Kubernetes audit logs and Git history provide separate records of who
requested and who performed each change.

The platform team should also enforce this with Kubernetes RBAC and identity
provider groups, rather than relying only on team convention. Read-only access
can be granted to developers for troubleshooting.

## Emergency hotfixes

An on-call engineer can use a time-limited, audited break-glass role when an
incident requires immediate action. The engineer records the incident, exact
commands, affected resources, and approver before making the smallest safe
change. The temporary access is revoked after the incident.

As soon as the service is stable, the same change is committed through the
normal pull-request process and synced by Argo CD. The incident review checks
for drift and verifies that the live state matches Git. The break-glass action
is an exception for recovery, not a replacement deployment workflow.

## Argo CD self-healing

The application enables automated sync with `selfHeal: true`. Argo CD watches
the desired state in Git and the live cluster state; if someone changes a
managed resource manually, Argo CD reapplies the Git version. With `prune: true`,
resources removed from Git are also removed from the cluster.

Self-healing may be disabled temporarily during a controlled migration, a
vendor/operator-managed resource transition, or an incident where automatic
reconciliation could interfere with recovery. That change requires an
incident or change record, an explicit owner, and re-enabling self-healing
afterward. It should not be disabled merely to make an unreviewed production
change persist.

## Argo CD RBAC

Argo CD SSO groups map to narrowly scoped roles. Developers receive read access
to all applications and sync permissions only for applications owned by their
team. Platform operators can manage applications and projects. A separate
break-glass group receives temporary administrative access only during an
approved incident.

In practice, each team gets an Argo CD `AppProject` that restricts its allowed
Git repositories, destination clusters/namespaces, and resource kinds. The
team's role grants `get`, `sync`, and (where needed) `override` only on
applications in that project, for example `team-a/*`; it does not grant
permissions on `team-b/*` or production administration. Project and RBAC
changes themselves require platform-team review and Git history.


## Evidence

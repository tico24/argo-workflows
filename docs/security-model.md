# Security Model

This page says what Argo Workflows protects, and what you must do as the operator.

Permission to create a Workflow is permission to create a Pod in that namespace, with any image, any spec and any ServiceAccount there.
Artifact keys and repository credentials that your users' Workflows use are theirs, so what those credentials can reach, those users can reach.

The behaviors on this page are by design.
If you can get round [workflow restrictions](workflow-restrictions.md), report it as a vulnerability.
A panic or a fatal error in the workflow controller or the Argo Server is still a vulnerability.
To report a vulnerability, see the [security policy](https://github.com/argoproj/argo-workflows/blob/main/SECURITY.md).

## A Workflow Can Run a Privileged or Arbitrary Pod

A Workflow author can run any image, set `podSpecPatch`, use `hostPath` or `hostNetwork`, or select any ServiceAccount in the namespace.

You must give permission to create Workflows only to users you would let create Pods in that namespace.
Use admission controls and RBAC to limit what those Pods can do, and [workflow restrictions](workflow-restrictions.md) to limit what users can submit.
See [user permissions](security.md#user-permissions).

## A Workflow Pod Can Read Its Token and Credentials

Code in a Workflow's containers can read the ServiceAccount token and credentials mounted in them.

You must give each ServiceAccount only the permissions its Workflows need.
See [workflow RBAC](workflow-rbac.md) and [workflow pod permissions](security.md#workflow-pod-permissions).

## Workflow Pods Run as Root by Default

You must set a security context if your Pods must not run as `root`.
See [workflow pod security context](workflow-pod-security-context.md).

## A Workflow Pod Can Send Requests to Internal Addresses

An HTTP template, or an HTTP or Git artifact that a Workflow's Pod fetches, can reach whatever that Pod can reach on the network.
A container with `curl` can do the same.

You must use network policies to limit what Workflow Pods can reach.
See [network security](security.md#network-security).

## An Artifact Key Can Reach Other Objects

A key that contains `../` can reach any object that the repository credentials allow, including through the Argo Server UI and API.

You must give users who need to be isolated separate credentials that can't reach each other's objects.
See [artifact repository security](configure-artifact-repository.md#security).

## `server` Auth Mode Is Insecure

In `server` [auth mode](argo-server-auth-mode.md), the Argo Server does not authenticate callers, and uses its own ServiceAccount for them.
Anyone who can reach it gets all the permissions of that ServiceAccount.

You must put an access control gateway, which authenticates and authorizes every request, in front of an Argo Server that uses this mode.
Otherwise, use `client` or `sso` mode.

## A Workflow Can Load the Controller

A Workflow author can write their own Workflow so that it uses a lot of CPU or memory in the workflow controller.

You must give permission to create Workflows and templates only to users you trust with that.
See [user permissions](security.md#user-permissions).

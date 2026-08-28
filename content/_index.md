---
title: "Source Gateway — Git and Object Storage for Kubernetes Workloads"
description: "Source Gateway is a pull-through cache and forward proxy for Git and object storage on Kubernetes."
layout: hextra-home
---

{{< hextra/hero-badge >}}
  Open Source, Apache 2.0 licensed
{{< /hextra/hero-badge >}}

{{< hextra/hero-headline style="margin-top: 1.5rem; margin-bottom: 0.5rem;" >}}
  Secure access to git & object storage for sandboxes
{{< /hextra/hero-headline >}}

{{< hextra/hero-subtitle style="font-size: 2rem; color: #4b5563; margin-bottom: 0.75rem;" >}}
  A pull-through cache & forward proxy for Kubernetes Pods & Agent Sandbox
{{< /hextra/hero-subtitle >}}

{{< hextra/hero-subtitle style="margin-bottom: 2.5rem; max-width: 50rem;" >}}
  Give Kubernetes workloads policy-controlled access to Git repositories and GCS or S3-compatible object storage using Kubernetes ServiceAccounts, without sharing credentials.
{{< /hextra/hero-subtitle >}}

{{< hextra/hero-button text="Get Started" link="/docs/getting-started" style="margin-bottom: 2rem;" >}}

{{< hextra/feature-grid >}}
  {{< hextra/feature-card
    title="Git Repository Proxy/Mirror"
    subtitle="Clone & fetch faster through a local git mirror, and restrict push based on policy."
  >}}
  {{< hextra/feature-card
    title="Object Storage Proxy/Mirror"
    subtitle="S3-compatible API with read caching & write policy for GCS or any S3-compatible upstreams."
  >}}
  {{< hextra/feature-card
    title="No Distributed Credentials"
    subtitle="Authenticate callers with Pod ServiceAccount tokens instead of upstream credentials."
  >}}
  {{< hextra/feature-card
    title="CEL Authorization"
    subtitle="Apply per-source policies to Git operations, branches, buckets, object keys using Common Expression Language (CEL)"
  >}}
  {{< hextra/feature-card
    title="Immediate Upstream Writes"
    subtitle="Git push or object storage PUT/DELETE writes synchronously to the authoritative Git or object storage upstream."
  >}}
  {{< hextra/feature-card
    title="Kubernetes Native"
    subtitle="Deploy with Helm and manage sources using Source Gateway's `GitRepository` and `ObjectStorageBucket` custom resources."
  >}}
{{< /hextra/feature-grid >}}

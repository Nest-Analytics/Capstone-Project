# Capstone Project

This is the last deliverable of the programme. Everything before this covered one thing at a time, Terraform on its own, Ansible on its own, a container on its own, Kubernetes on its own. This is the one project where all of it has to work together, end to end, in a single repository, with nothing built by hand along the way.

One path is required: **Kubernetes, provisioned by Terraform, deployed by ArgoCD.** This is not a menu. Every requirement below assumes this path.

---

## What "done" means

A fresh reviewer, given only this repository and no other context, should be able to read this README, run `terraform apply`, watch a pipeline build and push an image, watch ArgoCD deploy it with no further action from anyone, and then break something on purpose and watch the rest of the system respond correctly. If any of that requires a command not written down anywhere, it is not done.

---

## Repository structure

```
Capstone-Project/
├── .github/
│   └── workflows/
│       └── ci.yml
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── backend.hcl
├── infra/
│   ├── aks/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── network-policy.yaml
│   └── argocd/
│       └── application.yaml
├── Dockerfile
├── src/
└── README.md
```

Deviating from this is allowed if there is a genuine reason for it. Scattering files with no structure at all is not a genuine reason.

---

## Requirement 1: Terraform provisions everything

Nothing in this project is created by clicking through the Azure portal. If it exists, Terraform created it.

At minimum, this includes:

- A resource group
- An AKS cluster, with the monitoring add-on and network policy enabled at creation, not retrofitted afterward
- A container registry
- Whatever role assignment lets the cluster pull from that registry using its own managed identity, with no stored username or password anywhere

State is remote, using the pattern from the Terraform remote state material, not left as a local file on one laptop.

---

## Requirement 2: The application is containerized

A Dockerfile builds the application. Nothing about how it runs depends on anything installed on a server directly, the container carries what it needs.

---

## Requirement 3: CI builds, tests, and hands off, nothing more

A GitHub Actions workflow, authenticating with OIDC, does exactly the following on every push to main:

- Runs the actual test suite that already exists for this app
- Builds the image and pushes it to the registry, tagged with the commit SHA, not a floating tag like latest
- Commits the new image tag into `infra/aks/deployment.yaml` and pushes that commit

This workflow does not run `kubectl apply`, does not run `az aks` against the cluster, and does not deploy anything itself. If it touches the cluster directly, this requirement is not met, regardless of whether the pipeline works.

---

## Requirement 4: ArgoCD owns deployment entirely

ArgoCD is installed on the cluster and watches `infra/aks`. Automated sync is on, with both `selfHeal` and `prune` enabled.

The Application definition itself is committed to the repository, and it does not live inside the folder it manages.

Nobody applies the final state by hand at any point, including during initial setup, beyond the one time the Application object itself is applied to bootstrap ArgoCD's awareness of it.

---

## Requirement 5: Monitoring catches a real failure

Container Insights is enabled. At least one alert exists, and it has actually been proven to fire against a genuine failure in this specific deployment, not configured and left untested.

A screenshot of an alert existing with no evidence it has ever fired does not satisfy this requirement.

---

## Requirement 6: Nothing authenticates with a stored credential

No admin-enabled registry credentials anywhere, in this repository, in any secret, or in the Azure configuration itself. Every connection between one piece of this system and another uses a managed identity, scoped to exactly the role it needs and no more.

---

## Requirement 7: The network does not trust itself by default

Network policy enforcement is on. The default posture inside the cluster is deny. At least one deliberate exception exists, allowing specifically what needs to get through, and nothing else. This exception has to be proven, not just written, something that should be blocked and is still blocked after the exception is in place.

---

## Requirement 8: A one-page architecture diagram

One page, showing the full system: what Terraform creates, how CI and CD relate to each other and to the cluster, where monitoring sits, where the network boundary is. This is not a requirement any single week asked for directly. Being able to draw the whole shape of what was built is still a fair thing to expect by the end of this.

---

## Requirement 9: A live walkthrough

Not a recording of everything working. A live demonstration where something gets broken on purpose, a bad image tag, a policy that should block something, and the room watches the rest of the system respond, whether that is ArgoCD correcting drift, an alert firing, or a network policy actually blocking a request. Then it gets fixed, live, and the system is shown recovering.

This is the same demo-then-explain shape every session in this programme has used. This time, it is presented, not watched.

---

## How this gets marked

Each of the nine requirements above is assessed as met or not met, not partially. A pipeline that builds and tests correctly but also happens to run `kubectl apply` does not partially satisfy Requirement 3, it fails it, because the boundary itself was the requirement.

**A pass requires all nine.** This is deliberate. A capstone that lets individual pieces slide is not actually testing whether the whole system holds together, which is the entire point of doing this as one project instead of twelve separate ones.

**What is not accepted, regardless of how well everything else works:**

- Any manifest applied directly with kubectl outside of the one-time Application bootstrap
- A stored registry credential anywhere, even alongside a managed identity that also works
- An alert that exists but has never been shown to fire
- A network exception broad enough that something it should not allow still gets through
- A live walkthrough that only shows things working, with nothing broken and recovered
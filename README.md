# Sky-Splitter

A modular, offline-capable edge cloud that splits, survives, and re-merges — so your data never dies with the internet.

## Status

Architecture and Azure foundation scaffold. The repository does not yet contain a working CouchDB split/merge implementation. This branch adds infrastructure-as-code only; no Azure deployment has been run.

## Architecture

Two independently operating edge nodes should accept local writes during a network partition. When connectivity returns, replication resumes and the system verifies convergence while surfacing document conflicts for explicit resolution.

    Azure management and recovery plane
    +------------------------------------------+
    | Log Analytics workspace                  |
    | Recovery Services vault                  |
    | Private backup storage                   |
    +----------------------+-------------------+
                           |
                    private VNet
                           |
          +----------------+----------------+
          |                                 |
    +-----v--------+                  +-----v--------+
    | Edge node 1  |<-- CouchDB sync ->| Edge node 2  |
    | local writes |                  | local writes |
    +--------------+                  +--------------+

The initial Bicep template creates a VNet/subnet, deny-inbound NSG, backup storage account, Recovery Services vault, and Log Analytics workspace. It does not create CouchDB VMs, configure replication, onboard Azure Arc, or create backup policies.

## Azure foundation (not deployed)

Check that the intended subscription is active:

    az account show --query '{subscription:name, id:id, tenant:tenantId}' -o table
    az account list --output table

If no subscription is listed, stop. Do not deploy or incur charges until subscription and budget are confirmed.

Validate:

    az bicep build --file infra/azure/main.bicep

Preview only:

    az deployment group what-if --resource-group <resource-group> --template-file infra/azure/main.bicep

Deployment requires review of the what-if output, resource availability, access controls, and cost. Default storage redundancy is Standard_LRS. Monitoring ingestion, backup, storage, and compute can incur charges.

## Data consistency contract

Bidirectional CouchDB replication is asynchronous. It does not guarantee conflict-free merging when both nodes update the same document during a partition. The implementation must preserve both revisions, detect conflicts after reconnection, expose conflict metadata, apply a documented deterministic or human-approved resolution policy, and verify convergence.

Do not claim zero data loss until partition, crash, disk-loss, and restore tests demonstrate it.

## Roadmap

- [ ] CouchDB installation and systemd service for Ubuntu 24.04 ARM64.
- [ ] Two-node database bootstrap and continuous bidirectional replication.
- [ ] Safe, scoped partition/reconnect scripts.
- [ ] Automated split-write-merge and conflict verification tests.
- [ ] Azure compute deployment profile after the local prototype is proven.
- [ ] Azure Backup policies and restore drills.
- [ ] Azure Arc onboarding for Kubernetes edge clusters.
- [ ] K3s edge orchestration profile.
- [ ] Azure Site Recovery evaluation for supported workloads.

## Security baseline

- Never expose CouchDB port 5984 publicly.
- Keep administrative interfaces private.
- Store credentials outside source control.
- Scope partition tests to dedicated test interfaces and addresses.
- Review deployment previews before creating resources.

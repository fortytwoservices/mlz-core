# Governance

The `mlz-governance` role: management groups, Azure Policy and central management. It is built
on Microsoft's `Azure/avm-ptn-alz/azurerm` module and the Azure Landing Zones library, plus Fortytwo's
library and a per-customer rendering step.

## How it fits together

1. The customer's `governance.yaml`, at the governance repo's top, holds only what differs from Fortytwo's defaults
   (`governance/defaults.yaml`). A key that is neither one of governance's settings nor in the defaults
   is refused, so a mistyped key cannot leave its default in place unnoticed. Before v0.16.0 the file was
   `customer.yaml`; `mlz check` and `mlz install` refuse that name, with the command that renames it:
   `git mv customer.yaml governance.yaml`. It is not `_generated/governance.yaml`, governance's contract, which
   its pipeline writes into the platform and vending repos.
2. `python3 -m mlz governance` (`tools/mlz/governance.py`) merges the two, checks them, and writes the customer's part of
   the ALZ library: the management group tree, Fortytwo's archetype overrides and the tag policy
   assignments, plus `config.json` for Terraform. Management group IDs cannot be templated at plan time,
   which is why this step exists.
3. `governance/terraform` loads three libraries in order: Microsoft's (`platform/alz` 2026.10.0, a
   dependency of `governance/lib`), Fortytwo's (`governance/lib`), and the rendered one. It calls the ALZ
   module with telemetry off.
4. The top group, `<root>`, comes from the bootstrap (`docs/bootstrap.md`); governance marks it as
   existing and builds everything below it, so its pipeline never needs rights at the tenant root. Its display name
   and its place (`root_display_name`, `parent_management_group_id`) therefore change only when `mlz install
   bootstrap` runs again ([bootstrap](bootstrap.md#running-it-again)); the pipeline's plan of such a change shows only
   the ALZ module's `time_sleep`.

## Where a value comes from

`./mlz explain --repo .` in the governance repo shows every setting and where it comes from: `governance.yaml`
(naming the default it replaces), `governance/defaults.yaml`, or mlz-core's naming defaults; then the names worked
out for management's resources, and the check `mlz governance` makes. `--inputs` lists every input of the root's
two module calls, ALZ's and management's, with its class, value and source (`docs/reference/governance.md` has
them without the values).

## Module inputs mlz-core leaves alone

`governance.yaml`'s `advanced:` sets inputs of governance's two module calls that mlz-core does not set, each under
the call's name: `alz` (policy assignments to modify, management group role assignments, non-compliance messages,
...) and `management` (the workspace's retention and daily quota, its network access, Sentinel, a data collection
rule's options, ...). Anything mlz-core owns is refused with a message that names its owner: `docs/advanced.md`, and
the inputs it takes on `docs/reference/governance.md`.

```yaml
advanced:
  management:
    retention_in_days: 90
```

## What the defaults give (decided by the user, 30 October 2026)

| Topic | Default |
|---|---|
| Management group IDs | Kept from the old product: `<root>`, `-platform`, `-management`, `-connectivity`, `-identity`, `-landing-zones`, `-lz-corp`, `-lz-online`, `-sandboxes`, `-decommissioned`. The old `-unusedsub` is dropped: unused subscriptions go to Decommissioned |
| Optional groups | Off unless `governance.yaml` turns them on: `management_groups.security` (`-security` under Platform, for security tooling such as Sentinel) and `management_groups.local` (`-lz-local` under Landing Zones, for workloads on Azure Local clusters) |
| Sandboxes | The `-sandboxes` group is always there; sandbox subscriptions come from vending (`archetype: sandbox`) and get the region restriction. The tag rules apply there only with `tags.in_sandboxes: true`: whether sandbox users must tag what they create is the customer's cost-allocation choice (default off; vending still tags the sandbox subscription) |
| Data platform | Dropped for now: no `-lz-dataplatform` group, no Databricks policies |
| Allowed regions | norwayeast, norwaywest, westeurope, northeurope, swedencentral, for resources and resource groups in the landing zones |
| Tags | `Owner` and `CostCenter` required on landing zone resource groups (deny); `Owner`, `CostCenter`, `Environment`, `Workload` inherited from the resource group (modify). No `Location` tag. The deny uses Fortytwo's `Deny-RG-Without-Tag` (governance/lib), the built-in rule plus `tags.exempt_resource_groups`: groups that Azure services and policy deployments create without the customer's tags (NetworkWatcherRG, the Service Health alerts group, Defender export, AKS node groups, ...) |
| DDoS | Off: `Enable-DDoS-VNET` removed from connectivity and landing zones |
| Subnets without an NSG | Denied in landing zones (ALZ default kept) |
| Guest attestation | Not used: `Deploy-GuestAttest` removed from platform and landing zones |
| Log Analytics by policy | Not used (no longer in the ALZ library) |
| Corp | ALZ default, including public IPs denied on network cards |
| New ALZ assignments | Service health alerts and security benchmark monitoring kept (both at the root) |

Tag names are limited to 12 characters, because the assignment name (`Inherit-Tag-<tag>`) may be at
most 24.

## Central management and the platform subscriptions

- `az-tf-mlz-management` runs in this root: the Log Analytics workspace, the Azure Monitor Agent's
  identity and the three data collection rules, in `rg-acme-mgt-pd-nwe-01` in the management subscription:
  `log-acme-mgt-pd-nwe-01`, `id-acme-mgt-ama-pd-nwe-01`, `dcr-acme-mgt-changetracking-pd-nwe-01` and so on. The
  names come from `governance.yaml`'s naming template (`docs/naming.md`), worked out by `mlz governance` with
  `tools/mlz/names.py`, which every root's names come from. So `naming:` is checked on every run, section or
  not: a root ID that cannot be the customer's code (over four characters, or with a hyphen) needs `naming.org`.
- The ALZ policies get their IDs as defaults (`log_analytics_workspace_id`, the `ama_*` values,
  `resource_group_location`, `email_security_contact`). The IDs are built from the names, so they are known
  at plan time, and `policy_assignments_dependencies` assigns the policies after the resources exist.
- `security_contact` is Defender for Cloud's security contact (ALZ's `email_security_contact`). Service
  health alerts are separate: ALZ's `Deploy-SvcHealth-BuiltIn` sends them to each subscription's Owners
  (its default `actionGroupRoleIds`); a dedicated recipient is a later choice.
- `governance.yaml` names the platform subscriptions (`subscriptions.management`, `.connectivity`, and
  optionally `.identity` and `.security`); each one is placed in its management group.
- **Private Link DNS:** `Deploy-Private-DNS-Zones` points at the zones where the platform makes them,
  from the first run: the connectivity subscription, `rg-acme-dns-pd-nwe-01` (`tools/mlz/names.py`), the
  primary region. ALZ would give its identity Network Contributor on each zone, which fails while the zones
  do not exist yet (53 role assignments, met in the canary) and needed a second governance run after the
  platform's first. Instead it gets **Private DNS Zone Contributor on the connectivity subscription**, and
  no role on each zone: a narrower role, over every zone there. The zone parameters it leaves out are in
  `governance/terraform/private-dns-zone-parameters.json`, every one of the ALZ set's 57; check them again
  when the ALZ library changes.
- **Vending's rights:** with the bootstrap's contract (`bootstrap_contract_file`, `_generated/bootstrap.yaml`),
  governance gives vending's apply identity Owner and its plan identity Reader on Landing Zones,
  Sandboxes and Decommissioned, the groups it creates (a decommissioned landing zone's subscription moves to
  Decommissioned, and its stack still plans there). Without the contract, no such rights are granted.
- **Naming:** `governance.yaml`'s `naming:` section (the customer's code, the template, short names) is checked
  here, where it is written, and published in the contract as written (`docs/naming.md`).
- `contract` output: what platform and vending read, written as `_generated/governance.yaml` in their repos by `python3 -m mlz contract governance`.

## Tested

- 30 October 2026: 22 renderer unit tests; a read-only plan in the Fortytwo Labs sandbox under `ft42poc`;
  `Deny-RG-Without-Tag` created and deleted in the sandbox subscription, which is when Azure validates a
  policy rule.
- 2 November 2026, the canary (TCAF tenant, root `mlz`): applied end to end, with management, the
  platform subscriptions placed, and Private Link DNS left for the platform contract. A fresh plan then
  shows no changes. 24 renderer unit tests.

## Known gap

- **Security benchmark remediation.** The ALZ library cannot read one parameter inside
  `Deploy-MCSB2-Monitoring` (a user-assigned identity given as an ARM function), so the ALZ module cannot
  create the role assignments its deploy-if-not-exists parts need (alzlib warning, "External role
  assignment creation required"). Its audits work; its remediation of the Defender for SQL agent identity
  waits for those role assignments, to be added with the Defender plans.

## Later

- Default management group for new subscriptions, through the module's
  `management_group_hierarchy_settings` (ALZ suggests Sandboxes). Needs tenant-level rights.
- DDoS as an opt-in: a customer drops `Enable-DDoS-VNET` from `policy_assignments_to_remove` and supplies
  `ddos_protection_plan_id`.
- Migration from the old product: its tag assignment `Enforce-Mandatory-Tags` and policy set
  `Enforce-RSG-Tags` are replaced by the per-tag assignments, so a migrating customer's plan removes the
  old two. Its `-unusedsub` group is removed too: move any subscriptions in it to `-decommissioned` first,
  since Azure does not delete a management group that holds subscriptions.

## Operating notes

- **Renaming the monitoring agent's identity is blocked by design.** ALZ's `DenyAction-DeleteUAMIAMA`
  (on the Platform group) refuses deleting the identity it protects, and it is only pointed at the new
  name after the new identity exists, which Terraform creates after deleting the old one. To get past
  it, exempt the old identity alone from that assignment for a few hours, then apply again:
  `az policy exemption create --name tmp-rename-ama-identity --scope <old identity ID>
  --policy-assignment <the assignment's ID> --exemption-category Waiver --expires-on <in 3 hours>`.
  Met in the canary on 2 November 2026, when the region codes in names changed to Microsoft's.
- **Renaming management's resource group is blocked the same way, and deletes what is in it.** A change to the
  naming template that renames the group (dropping `{region}`, say) replaces it: Terraform deletes the old group, with
  the workspace and its logs, the monitoring agent's identity and the data collection rules, then makes the new one.
  `DenyAction-DeleteUAMIAMA` refuses that delete because of the identity inside, so exempt the old resource group
  from that assignment for a few hours before the apply, then apply:
  `az policy exemption create --name tmp-rename-management-group --scope /subscriptions/<management subscription ID>/resourceGroups/<old group name>
  --policy-assignment <the assignment's ID> --exemption-category Waiver --expires-on <in 3 hours>`.
  The exemption goes with the group. A governance plan that replaces the group points here in its summary. The log
  destination role is assignable in the management subscription, not the group, so it survives the rename. Before
  that fix (met on 26 November 2026), the next apply failed until
  `terraform state rm 'azapi_resource.workspace_destination_role[0]'`.

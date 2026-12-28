# Unreleased - 0.10.2

## Enhancements

1. Layer 7 load balancer backends now accept an instance OCID or a key in `target_id`. The module uses the private IP supplied in `instances_dependency` or reads the running instance's primary private IP from OCI. Existing `ip_address` configurations require no migration. [Issue #124](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/124)

## Fixes

1. Since 0.9.1, a VCN DNS resolver could lose existing tags when no tags were configured. The module now leaves defined and freeform tags unmanaged independently when the resolver, category and network defaults all omit that tag type. To clear a tag type explicitly, set its map to `{}` with no inherited values. [Tag inheritance](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/97) still gives network defaults precedence over category tags and category tags precedence over resolver tags.

# December 21, 2026 Release Notes - 0.10.1

## Fixes

1. Updating a VCN in place can now keep its DNS resolver association known during planning. This avoids unnecessary resolver and endpoint replacements when a tag or CIDR changes and the VCN ID stays the same.
2. The optional `zpr_dependency` input in the Networking and Network Load Balancer modules lets callers wait for ZPR security attributes and policies without delaying unrelated network lookups. Callers with a module-wide dependency on ZPR can pass the ZPR module reference through this input instead.
3. DRG route distribution statements now resolve `drg_attachment_key` for explicitly managed non-VCN attachments. Previously, using the attachment key for a remote peering connection could send a null attachment ID to OCI and fail during apply. If the key cannot be resolved and no attachment ID is supplied, Terraform reports the statement before submitting it to OCI. [Issue #127](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/127)

## Upgrade notes

Review any planned DNS endpoint deletion or replacement against the resolver’s current rules. If a rule still uses the endpoint, [switch forwarding before retiring it](./README.md#replacing-a-dns-forwarding-endpoint).

# December 16, 2026 Release Notes - 0.10.0

## Breaking changes

1. This change applies only to the `provisioned_networking_resources` module output. It omits these credential fields:
   - `ipsec_tunnels_management[*].shared_secret`
   - `dns_tsig_keys[*].secret`
   - `fast_connect_virtual_circuits.fast_connect_virtual_circuits[*].cross_connect_mappings[*].bgp_md5auth_key`

   The resource configuration still accepts all three credentials as inputs. Callers that read these fields from Terraform outputs must obtain the values from their credential source. Terraform state can still contain credential values.

# November 30, 2026 Release Notes - 0.9.2

## Breaking changes
1. Replace `dynamic_routing_gateways.*.default_drg_route_tables` from [PR 96](https://github.com/oci-landing-zones/terraform-oci-modules-networking/pull/96) with `drg_route_table_id` on each IPSec tunnel or private FastConnect circuit. Keep the same OCID or table key, known during planning; see the updated examples.
2. Former `default_route_table_assignments` management instances are recreated at new addresses without deleting the OCI attachments.

## Fixes
1. Route-table assignments apply only to the selected tunnel or circuit and support one apply with connection creation.
2. Attachment management follows parent connection replacement, preventing stale attachment IDs.

# October 23, 2026 Release Notes - 0.9.1

## Documentation
1. Documented Network Firewall security rule ordering limitations and Console or one-rule-per-apply workarounds in [Known Issues](./README.md#issue-112-security-rule-order), with a linked note in the firewall example. Policy changes require an unattached policy. No Terraform behavior changes.

## Fixes
1. [Issue 92](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/92): DNS steering policies preserve the configured display name and pass answer pools as strings, allowing valid configurations to plan and deploy. Attachments resolve the matching policy even when the policy and zone configuration keys differ. Existing zone-based resource keys are unchanged.
1. [Issue 119](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/119): Private NLBs accept the optional per-NLB `assigned_private_ipv4` input to select an unused IPv4 address in the NLB subnet. Omitted or null values retain automatic allocation.
1. [Issue 88](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/88): Requestor remote peering connections now infer the peer region when `peer_key` refers to an acceptor in the same module and `peer_region_name` is omitted. Explicit regions and external dependency precedence remain unchanged.
1. [Issue 90](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/90): DNS RRsets now use their zone's resolved view ID, allowing records in existing private views supplied by OCID or through `network_dependency.dns_private_views` without an invalid-index error. Module-created private views remain supported.
1. [Issue 97](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/97): VCN DNS resolvers now inherit defined and freeform tags from their network configuration and category. As with other networking resources, default tags override category tags, and category tags override resolver tags when keys overlap. Existing resolver tags can change on upgrade; review any policies that use these tags for access control.
1. [Issue 93](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/93): NLB configurations with reserved public IPs now read each reserved IP's OCID correctly instead of failing with an unsupported attribute error during planning. Inputs, resource addresses, and configurations without reserved IPs are unchanged.

## Upgrade notes
1. Review the plan for DNS resolver replacement when upgrading: VCN tag updates can defer the resolver-ID lookup and cause Terraform to reinitialize resolver management. The OCI provider clears attached views, forwarding rules, and tags before reapplying them to the same OCI resolver. Allow for temporary DNS configuration or tag-policy disruption; an interrupted apply can leave these properties cleared. Live validation covered tag inheritance with no attached views or forwarding rules; restoration of populated resolver configurations was not tested.
1. Setting or changing `assigned_private_ipv4` on an existing NLB requires replacement under the OCI provider. Review the replacement and traffic impact before applying. The standalone NLB provider minimum remains 6.23.0.
1. Review DNS resolver replacement actions before applying an upgrade. VCN tag updates, including the module version tag, can defer resolver discovery until apply and propose resolver replacement. This existing dependency behavior is outside the RRset fix; do not apply an unintended resolver replacement.


# October 13, 2026 Release Notes - 0.9.0

## Fixes
1. Configurations that combine L7 Load Balancers with VM/NLB firewall route targets no longer fail because completed DHCP and route-table metadata is unavailable during subnet provisioning. The public subnet configuration schema is unchanged.

## Updates
1. Route tables, customized default route tables, and subnet route-table attachments now complete in the internal `network-completion` module. Native OCI Network Firewalls and third-party firewall VMs behind private NLBs can be deployed with their routes in one Terraform apply.
2. Added the foundation-only `provisioned_networking_foundation_resources` output and the NLB `route_target_private_ips` output for acyclic same-stack orchestration.
3. Existing networking resource keys, public aggregate outputs, and per-resource ID outputs remain supported. Upgrades use 11 whole-resource state moves and require no orchestrator-level state moves.
4. NLB backend `ip_address` references support the `cis-compute-storage` secondary VNIC keys emitted as `<instance-key>.<secondary-vnic-key>`, including `PANF-1.INDOOR` and `PANF-1.OUTDOOR`.
5. NLB backend `target_id` accepts an OCID, `<instance-key>`, or `<instance-key>.<vnic-key>`. Existing aliases in `instances_dependency` retain precedence, including dotted aliases, even when `private_ips_dependency` contains the same key. Other keys resolve through `private_ips_dependency`. Secondary VNIC entries supplied to the NLB must contain canonical private-IP OCIDs rather than VNIC OCIDs. Literal OCIDs and existing `ip_address` lookups remain unchanged. Route-rule `network_entity_id` likewise accepts either an OCID or resource key. Existing rules containing both a literal OCID and `network_entity_key` retain their route-table partition and literal next hop.
6. [Issue 109](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/109): Network Firewall policy URL lists now support multiple URL patterns through the optional `patterns` list. Existing single `pattern` configurations continue to work. Each list requires `pattern` or a non-empty `patterns` list; a non-empty `patterns` list takes precedence when both are supplied.

## Deprecation notices
1. Route-rule `network_entity_key` is deprecated in the 0.9.0 development line and will be removed in the next major release. Replace it with `network_entity_id`, which accepts both literal OCIDs and resource keys.

## Upgrade notes
1. OCI provider 7.27.0 or later is required by the root module for Private Service Access. The standalone NLB module requires OCI provider 6.23.0 or later for backend-set instant failover TCP-reset support.
2. Existing deployments that replace literal firewall private-IP references with managed symbolic targets must use two separate plan/apply cycles:
   1. **Phase 1 — module upgrade:** upgrade the modules without changing any existing NLB backend selector or route target. Keep current `ip_address` values, symbolic instance keys and literal OCIDs in `target_id`, and literal private-IP OCIDs in route-rule `network_entity_id`. Require a plan with no backend, route-table, route-target, or attachment replacement, then apply it. This records the new Workloads private-IP lookups in state.
   2. **Phase 2 — symbolic migration:** replace selected private-IP backend references with keys that resolve to their canonical private-IP OCIDs, such as `<instance-key>.<vnic-key>` for secondary VNICs. Any alias already present in `instances_dependency` retains its target; keep a literal private-IP OCID if the corresponding key would select an instance instead. When desired, replace literal NLB private-IP route targets with the NLB key in `network_entity_id`. Require every symbolic value to resolve during planning to the exact existing private-IP OCID, every NLB backend and traffic-path route to be `no-op`, and no route target to be unknown before applying. Keep existing instance-OCID targets unchanged; changing them to private-IP targets changes the backend identity and requires replacement.

   Do not combine these phases for an existing deployment. Before Phase 1 has populated state, Terraform can defer the new private-IP lookups and conservatively plan backend replacement and unknown route updates. Literal `ip_address` and private-IP OCID configurations remain supported and do not have to be migrated. Keep the existing root networking module address and configuration keys. The Phase 1 plan should show state moves for ten route-table collections and one attachment collection, with no infrastructure replacement. Subnet associations continue to use `route_table_key`; without a key, the subnet retains its VCN default route table. A standalone subnet `route_table_id` does not change that association.
3. Subnets are created on the VCN default route table and completed through an attachment. Fresh deployments can have a short default-route interval; route-table reassignment and NLB/private-IP or firewall replacement can interrupt traffic.

# October 06, 2026 Release Notes - 0.8.5

## Fixes
1. [Issue 99](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/99): Reserved public IPs now receive only customer-provided freeform tags instead of automatically inheriting the module tag. This avoids an attempted tag update when importing an existing reserved public IP attached to a NAT gateway, which OCI rejects because public IPs assigned to NAT gateways cannot be updated.
2. [Issue 101](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/101): Importing a VCN DNS resolver by its OCID no longer proposes replacement solely because the OCI provider leaves the optional, replacement-triggering *scope* attribute absent from imported state. The module continues to configure resolvers with `scope = "PRIVATE"`, preserves the existing `PRIVATE` output value, and produces no infrastructure change for existing managed resolvers.
3. Subnet route-table attachments are managed separately from subnet creation to avoid Terraform cycles when subnets are destroyed and route tables updated.
4. New outputs for provisioned resources. The outputs refer to individual resource types separately and should be used as much as possible for avoiding Terraform cycles in downstream consuming modules.

# August 31, 2026 Release Notes - 0.8.4

## Fixes
1. [Issue 94](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/94): VCN and non-VCN DRG attachments can now resolve *drg_route_table_key* from externally managed route tables supplied through *network_dependency.drg_route_tables*. Locally managed route tables take precedence when the same key is present in both sources.

## Updates
1. Dynamic routing gateways can now assign a custom DRG route table to generated IPSec tunnel attachments and provisioned private FastConnect virtual circuit attachments through the optional `default_drg_route_tables` configuration, including when an IPSec connection and its DRG are in different compartments.
2. A default DRG route table selector accepts either the key of a route table declared under the same DRG or a valid DRG route table OCID, and rejects null, empty, malformed, or unresolved references before provisioning.
3. The [IPSec](./examples/edge-connectivity/ipsec-examples/generic-OCI-ipsec-bgp-vpn/) and [FastConnect](./examples/edge-connectivity/fast-connect-examples/generic-oci-fastconnect-partner/) examples now demonstrate default DRG route table assignments.

# June 30, 2026 Release Notes - 0.8.3

## Fixes
1. [Issue 84](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/84): Private Load Balancers can now use reserved private IPs through *reserved_ips_keys* resolved from *private_ips_dependency*.
2. NSG ingress and egress now both support `objectstorage`, `all-services` if these two are not matched, value is passed verbatim to OCI API as before

## Updates
1. [Issue 84](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/84): Reserved private IPs can now be created directly through ```network_configuration_categories.*.IPs.private_ips```
2. Changing a reserved IP on an existing Load Balancer remains subject to OCI/provider update behavior and may require Load Balancer replacement.

# April 17, 2026 Release Notes - 0.8.2

## Fixes
1. [Issue 69](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/69): Load Balancer backend sets can now be created with mixed SSL configurations.
2. [Issue 76](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/76): Module now outputs RPC region under *provisioned_remote_peering_connections's* *region_name* output attribute.
3. [Issue 77](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/77): Default route tables now support resolving compartments from *compartments_dependency* variable.
4. [Issue 78](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/78): Network Firewall Policy now utilizes correct decrypt profile attribute.

## Updates
1. Supported added for Private Service Access. Check [*private_service_access* in variables.tf](./variables.tf) and [PSA deployment example](./examples/private-service-access/).
1. [Issue 75](https://github.com/oci-landing-zones/terraform-oci-modules-networking/issues/75): Network Load Balancer module now supports health checks for DNS protocol. See [NLB module variables.tf](./modules/nlb/variables.tf).

# February 20, 2026 Release Notes - 0.8.1

## Updates
1. Shared secrets of IPSec tunnels can now refer to an OCI secret OCID, in addition to a literal value. The referred secret can be in ether base64 or plain text formats.
2. Clarification on network firewall policy updates on [README.md](./README.md): _"Note that a network firewall policy cannot be updated when attached to a firewall. To update a policy, attach another policy to the firewall, update the original policy and attach it back. This process requires two Terraform executions. See [Change a Firewall Policy](https://docs.oracle.com/en-us/Content/network-firewall/edit-policy.htm) for details."_

# February 10, 2026 Release Notes - 0.8.0

## Updates
1. CIS checks can be now be managed at the VCN level via new attribute *enable_cis_checks*. With this addition, CIS checks can be managed at the most global level (affecting all VCNs), at the category level (affecting all VCNs at that category), and now at the VCN level.
2. Add ZPR security_attributes in [L7 Load Balancers](./modules/l7_load_balancers).

## Fixes
1. Resolved issue with routing policies showing value of condition_language_version in [L7 Load Balancers](./modules/l7_load_balancers).
2. Resolved issue blocking reserved IPs usage by removing redundant reserved_public_ips variable in [L7 Load Balancers](./modules/l7_load_balancers).

# January 28, 2026 Release Notes - 0.7.9

## Fixes
1. Remove default URL path variable for Network Load Balancer Health Checker. URL path is only required for NLB Health Checkers using protocols HTTP or HTTPS.

# October 28, 2025 Release Notes - 0.7.8

## Fixes
1. Add network dependency to L7 Load Balancers.
2. Resolve issue blocking Remote Peering Connections from attaching to DRG.
3. Resolve issue affecting route rules targeting Local Peering Gateways.

# August 08, 2025 Release Notes - 0.7.7

## Fixes
1. Resolve missing DNS resolver IDs.
2. Ability to set up IPSEC Tunnels Phase 1 and 2 details.
3. Resolve private DNS Zone not being able to accept a compartment key.
4. Format code to adhere to Terraform standards.
5. Ability for NAT Gateway resource to support assigning a reserved IP using a logical key.

# June 12, 2025 Release Notes - 0.7.6

## Fixes
1. *cpe_traffic_selector* and *oracle_traffic_selector* are updated to *optional(list(string))* in [variables.tf](./variables.tf)
2. *oracle_traffic_selector* typo corrected in [ipsecs-tunnels-management.tf](./ipsecs-tunnels-management.tf)

## Updates
1. Steps to generate Self-Signed certificates for Load Balancers added in [README.md
(simple-no_vcn-oci-native-l7-lbaas-example)](./examples/simple-no_vcn-oci-native-l7-lbaas-example/README.md)  and [README.md (standard-vcn-oci-native-l7-lbaas-example)](./examples/standard-vcn-oci-native-l7-lbaas-example/README.md)

# April 29, 2025 Release Notes - 0.7.5

## Updates
1. Ability to attach an externally managed VCN to DRG. The externally managed VCN must be available in the *vcns* attribute of *network_dependency* variable. The key within the *vcns* attribute is to be referred in *network_configuration_categories.non_vcn_specific_gateways.dynamic_routing_gateways.drg_attachments.network_details.attached_resource_key* attribute of *network_configuration* variable.
2. Any leading and trailing spaces in *dns_label* attribute of *vcns* and *subnets* attributes are removed. The assigned value defaults to *display_name*, constrained to only alphanumeric characters truncated at 15th character.
3. Unrestricted ingress access from source 0.0.0.0/0 removed from default security list for all protocols. Both ingress and egress rules in the default security list are checked for compliance with CIS Benchmark 3.0.

## Fixes
1. Route table targets fixed according to the solution for graph cycle described in [Route tables graph cycle](./route-tables-graph-cycle-fix.md). The fixes relate to route table targets that refer to externally managed DRGs and externally managed private IPs.


# March 24, 2025 Release Notes - 0.7.4

## Updates
1. *is_preserve_source* attribute added to backend sets in [Network Load Balancer module](./modules/nlb/) When it is set to true (default), the Network Load Balancer preserves the source IP of the packet when it is forwarded to backends. Backends see the original source IP. However, setting it to false has not effect if *skip_source_dest_check* attribute is set to true at the Network Load Balancer level.


# February 12, 2025 Release Notes - 0.7.3

## Updates
1. Symmetric hashing support added for Network Load Balancers via *enable_symmetric_hashing* attribute.

## Fixes
1. *ip_mtu* attribute assignment fixed in [fast_connect_virtual_circuits.tf](./fast_connect_virtual_circuits.tf).
2. Condition check added for *drg_attachment_id* in [drg_route_distributions_statements.tf](./drg_route_distributions_statements.tf).


# December 04, 2024 Release Notes - 0.7.2

## Updates
1. ZPR (Zero Trust Packet Routing) security attributes can now be applied to Network Load Balancers. See *zpr_attributes* attribute in [example template](./modules/nlb/examples/vision/input.auto.tfvars.template) for details.
2. Redundant *dns_resolver* attribute removed from *network_configuration.vcns* attribute.
3. Attribute *vcn_route_type* added to *oci_core_drg_attachment* resource.
4. Attribute *dns_steering_policies* correctly spelled in [dns.tf](./dns.tf).


# November 04, 2024 Release Notes - 0.7.1

## Updates
1. ZPR (Zero Trust Packet Routing) security attributes can now be applied to VCNs. See *zpr_attributes* attribute under [Module Functioning](./README.md#functioning) for details.

# September 20, 2024 Release Notes - 0.7.0

## Updates
1. OCI Network Firewall refactored according to updates post Terraform OCI Provider 5.16.0 release. See [oci-network-firewall example](./examples/oci-network-firewall/).
2. Ability to inject externally managed existing private DNS views into managed DNS resolvers. See [dns-view-injection example](./examples/dns-view-injection/).

# August 28, 2024 Release Notes - 0.6.9

## Updates
1. All modules now require Terraform binary equal or greater than 1.3.0.
2. *cislz-terraform-module* tag renamed to *ocilz-terraform-module*.


# July 24, 2024 Release Notes - 0.6.8

## New
1. [VTAP module](./modules/vtap/)
    - New VTAP (Virtual Test Access Point) module available.
## Updates
1. Aligned [README.md](./README.md) structure to Oracle's GitHub organizations requirements.


# May 15, 2024 Release Notes - 0.6.7

## New
1. Support added for private DNS with the introduction of *dns_resolver* attribute for VCNs.
2. New modules for [WAF (Web Application Firewall)](./modules/waf/) and [WAA (Web Application Acceleration)](./modules/waa/).
2. Examples of network topologies for OKE deployments added. See [oke-examples](./examples/oke-examples/).


# April 16, 2024 Release Notes - 0.6.6

## Updates
1. Module now supports external dependencies on private IP addresses, DRG attachments, remote peering connections and local peering gateways. See [External Dependencies](./README.md#ext-dep) for details.
2. All dependency variables are now strongly typed, enhancing usage guidance.


# April 08, 2024 Release Notes - 0.6.5
## Additions
1. MVP module for Network Load Balancers.

## Updates
1. Module dependency on externally managed network resources enhanced, including improved examples and documentation.
2. Release tracking via freeform tags.

## Fixes
1. L7 load balancers module dependency on compartments.
2. IPV6 CIDR block data type changed from bool to string in L7 load balancers module.


# March 21, 2023 Release Notes - 0.1.0
## Added
1. [Initial Release](#0-1-0-initial)
### <a name="0-1-0-initial">Initial Release</a>
Module for networking.

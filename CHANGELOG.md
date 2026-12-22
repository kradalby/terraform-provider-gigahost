# Changelog

All notable changes to the Gigahost Terraform/OpenTofu provider are documented
here. The format follows [Keep a Changelog](https://keepachangelog.com/), and
the provider aims to follow semantic versioning. While the version is 0.x, a
minor release may break configuration; its entry says how to upgrade.

## 0.0.2

### Changes

- `gigahost_server_rdns` sets the PTR of the IPv6 address of an `ip_id`. Set `version = "ipv6"`; leaving it out keeps `ipv4`, and existing resources show no change. Import it with `SERVER_ID/IP_ID/ipv6`. [#35](https://github.com/kradalby/gigahost-go/pull/35)
- `ips[].reverse` on `gigahost_server` and the `gigahost_server` data source shows the PTR of IPv6 entries. Before, it was empty for them. [#35](https://github.com/kradalby/gigahost-go/pull/35)

## 0.0.1

Initial release. Works with OpenTofu and Terraform (plugin protocol 6).

### Resources

- Servers: `gigahost_server` (deploy, in-place OS reinstall, destroy),
  `gigahost_server_name`, `gigahost_server_ipv4`, `gigahost_server_rdns`,
  `gigahost_server_snapshot`
- DNS: `gigahost_dns_zone`, `gigahost_dns_record`, `gigahost_dns_redirect`,
  `gigahost_dns_nameservers`, `gigahost_dns_dnssec`,
  `gigahost_dns_external_ds_records`, `gigahost_dns_ptr_zone`
- Account: `gigahost_account_ssh_key`, `gigahost_account_api_key`
- BGP: `gigahost_bgp_asn`, `gigahost_bgp_session`

### Data sources

`gigahost_account`, `gigahost_bgp`, `gigahost_dns_records`, `gigahost_dns_zone`,
`gigahost_dns_zones`, `gigahost_isos`, `gigahost_operating_system`,
`gigahost_operating_systems`, `gigahost_region`, `gigahost_regions`,
`gigahost_server_catalog`, `gigahost_server`, `gigahost_server_size`,
`gigahost_server_sizes`, `gigahost_servers`, `gigahost_ssh_key`,
`gigahost_ssh_keys`

### Known limitations

- `gigahost_server` deploys `cloud` servers only; `metal` is not deployable.
- `gigahost_server_snapshot` creation fails: the API drops pending snapshots
  without a reason (upstream B26).
- Changing `os` on an existing `gigahost_server` times out: the API never
  finishes the reinstall (upstream B27).
- Some API behavior is worked around, or blocks a feature. See
  [upstream issues](https://github.com/kradalby/gigahost-go/blob/main/docs/upstream-issues.md).

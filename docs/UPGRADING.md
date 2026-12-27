# Upgrading `terraform-hetzner-server`

This module requires Terraform or OpenTofu `>= 1.7`, `hetznercloud/hcloud ~> 1.70` and `hashicorp/cloudinit ~> 2.4`.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the [documented inputs](../README.md#inputs). Terraform can silently discard
unknown properties when converting a value to an object.

Keep resource names and map keys stable. Changes to the image, location or user data can replace the server.
The upgrade and import steps have not been tested in a live Hetzner project.

## From v2.1 to v2.2

Existing inline networks need no changes. If you choose the `network_attachments` map for an existing
connection, [import the attachment](#taking-over-existing-resources) before applying the change.
Keep inline networks if the server needs private connectivity on first boot.

## From v1 to v2

### Check versions and inputs

| v1                                      | v2                                                                                            |
| --------------------------------------- | --------------------------------------------------------------------------------------------- |
| Engine `>= 1.0`                         | `>= 1.7`                                                                                      |
| `hetznercloud/hcloud ~> 1.49`           | `hetznercloud/hcloud ~> 1.70`                                                                 |
| `hashicorp/cloudinit ~> 2.3`            | `hashicorp/cloudinit ~> 2.4`                                                                  |
| `datacenter` output                     | Use `location`. The deprecated `datacenter` output always returns null.                       |
| `allow_deprecated_images`               | The provider ignores this flag. For image discovery, use `image_selector.include_deprecated`. |
| `networking = {}` for provider defaults | Omit `networking` or set it to null. An explicit object creates a public network block.       |
| Untyped `private_network`               | Use the declared object type. An empty object still means no attachment.                      |

Check both networking objects against the input types. Remove empty strings from `alias_ips`, which now defaults to `[]`.
You can keep one inline network in `private_network` or move it to `private_networks`. Use only one of them.

### Review the plan

The server keeps its address, `hcloud_server.current[0]`, under the same module call. No state move is required.
The default cloud-init payload preserves the v1 YAML, MIME metadata, gzip and base64 encoding.
Terraform still ignores changes to `ssh_keys` after creation. Public IP assignment, ISO, rescue, backups,
firewalls, labels, disk retention and graceful shutdown keep their v1 controls.

Expect refreshed image and server type lookups and a null `datacenter` if you expose it.
As in v1, there is no `backup_window` output. The placement group module now exports server IDs
through `servers`. The root adds `primary_disk_size`, `public_net`, `cloud_init_rendered`, its checksum
`cloud_init_id` and [other server attributes](../README.md#outputs).

Stop if the upgrade alone would replace the server, detach a network or remove a placement group you still need.

Check any call with `create_server = false` and `placement_group.enabled = true`. In v1 the group count
depended only on `placement_group.enabled`. In v2 this combination removes any group owned by the call.
To keep it, declare a separate [placement group module](../modules/placement-group) with the same name,
type and labels. For a server call named `server` and a new call named `placement_group`, add this block
to the calling root and check that the plan moves the group without recreating it.

```hcl
moved {
  from = module.server.module.placement_group[0]
  to   = module.placement_group
}
```

## Taking over existing resources

To switch an existing inline network to a separate attachment, rehearse the change in a disposable project first.
An inline block has no resource address for a `moved` block.

1. Back up state and record the server ID, network ID and assigned addresses for each attachment.
2. Remove the inline network inputs and add a matching `network_attachments` entry for each network. Do not apply yet.
3. Import each connection into `module.<name>.hcloud_server_network.current["<key>"]` using
   `<server_id>-<network_id>`. This example uses module `server` and key `backend`. Substitute your own IDs.

   ```sh
   terraform import 'module.server.hcloud_server_network.current["backend"]' 12345-67890
   ```

4. Review the plan. The imported attachments should stay in place. Stop if Terraform proposes to detach and
   reattach a network or replace the server. Check the server, network, subnet and IP against the existing connection.

See the [provider's import instructions](https://registry.terraform.io/providers/hetznercloud/hcloud/latest/docs/resources/server_network).

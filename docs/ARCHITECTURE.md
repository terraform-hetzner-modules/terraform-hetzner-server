# `terraform-hetzner-server` Architecture

One enabled call manages one server and optionally a placement group. Each separate network attachment
has a caller-supplied map key. A separate snapshot call identifies one point-in-time image of a server.

## Coverage

This section describes what the module owns, and the generated [root](SCHEMA.md) and
[snapshot](../modules/snapshot/docs/SCHEMA.md) reports list the provider fields.

### Managed resources

| Resource                 | Where           | Purpose                                                       |
| ------------------------ | --------------- | ------------------------------------------------------------- |
| `hcloud_server`          | Root            | Create the server with its boot image and initial networking. |
| `hcloud_server_network`  | Root            | Attach the server to a private network after creation.        |
| `hcloud_placement_group` | Placement group | Create a group for the server or for independent use.         |
| `hcloud_snapshot`        | Snapshot        | Capture a manual image independently of the server lifecycle. |

### Left out

- Hetzner removed data center endpoints. Placement uses locations supported by the selected server type.
- The server type lookup uses the same name as server creation. It has no separate numeric ID selector.
- Image discovery uses `with_selector` in place of the deprecated `selector`. The provider no longer honors `allow_deprecated_images` on servers.
- Delete and rebuild protection share one switch because the provider requires matching values.
- SSH key injection happens only at creation. Terraform ignores later changes to `ssh_keys` so that a key change cannot replace the server.
  Terraform requires a static lifecycle rule. The operating system owner manages subsequent access.
- Manual power, reboot and reset operations belong to server administration. This module manages the server's configuration.

## Boot and networking

The provider supplies the server type's architecture and supported locations. Temporary capacity does not
affect the location check. The explicit cloud-init switch keeps the number of data source instances known
even when the caller computes raw user data during apply.
Private networking needed during initialization must be inline. Separate attachments need the new server's ID,
so they cannot provide first-boot connectivity. The module rejects mixing the two approaches.

## Placement and snapshots

A server can reference an existing placement group or use one created with it. With `create_server = false`,
the module skips image and type lookups, returns null server attributes and creates no separate attachments.
Disabling server creation also removes the group managed by that call. Independent group and snapshot calls have their own lifecycles.
A snapshot captures the disk once. Later file changes do not refresh it.

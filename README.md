# QXRND - PocketMine-MP PM6

![Platform](https://img.shields.io/badge/platform-Minecraft%20Bedrock-55C2E6)
![API](https://img.shields.io/badge/API-6.0.0-2F81F7)
![Protocol](https://img.shields.io/badge/protocol-2168-6F42C1)
![Runtime](https://img.shields.io/badge/PHP-8.3-777BB4)

QXRND - PocketMine-MP PM6 is a downstream PocketMine-MP distribution targeting the PM6 server API and Minecraft Bedrock 1.26.44. It extends the PocketMine-MP ecosystem with a fixed Bedrock protocol target, QXRND release engineering, custom operational output, and a Pterodactyl-oriented PHAR distribution.

This repository is not an official upstream PocketMine-MP release. It is not affiliated with Mojang, Microsoft, or the PocketMine-MP maintainers.

## Release profile

| Component | Value |
|---|---|
| Distribution | QXRND - PocketMine-MP PM6 |
| PocketMine-MP API line | 6.0.0 |
| Bedrock network version | 1.26.44 |
| Bedrock protocol | 2168 |
| PHP runtime | PHP 8.3, x86_64 |
| Stable release | [`qxrnd-26.44`](https://github.com/QXRND/PocketMine-MP-PM6/releases/tag/qxrnd-26.44) |
| Distribution asset | [`PocketMine-MP.phar`](https://github.com/QXRND/PocketMine-MP-PM6/releases/download/qxrnd-26.44/PocketMine-MP.phar) |
| Author and maintainer | **DevPapo** |

## Upstream lineage and design boundaries

PM6 retains the PocketMine-MP server architecture and API conventions: plugin lifecycle, command registration, permission resolution, scheduler behavior, world management, RakNet transport, resource-pack negotiation, and the main server tick loop. QXRND changes are maintained as downstream distribution work and should not be interpreted as upstream guarantees.

The protocol and Bedrock data layer is pinned to protocol 2168 and the 1.26.44 network version. API-level compatibility and packet-level compatibility are separate concerns. Plugins that depend on internal packet classes, private serializer methods, NBT implementation details, or historical Bedrock identifiers require explicit integration testing.

## QXRND modifications

The PM6 distribution includes the following downstream functionality:

- Minecraft Bedrock 1.26.44 and protocol 2168 support.
- QXRND branding in server metadata, startup output, version information, and crash reports.
- English QXRND output for `/ver`, `/about`, and `/status`.
- Discord support in `/ver` and `/about`; `/status` intentionally omits the support link.
- Quick gamemode aliases: `/gma`, `/gmsp`, `/gmc`, and `/gms` for Adventure, Spectator, Creative, and Survival.
- Gamemode aliases using the normal `/gamemode` permission nodes rather than a separate permission namespace.
- Configurable `/say` prefix through `settings.say-prefix`, defaulting to `QXRND`.
- Minimal PHAR packaging to reduce temporary disk amplification during Pterodactyl extraction.
- A stable, release-pinned PHAR distribution named `PocketMine-MP.phar`.

## Runtime requirements

The published build requires a 64-bit Linux environment with PHP 8.3 and the extensions supplied by the PMMP-compatible PHP binary distribution. The QXRND Pterodactyl Egg is the recommended deployment path because it installs the expected runtime and invokes the PHAR through `bin/php7/bin/php`.

Online-mode deployments require outbound access for Xbox Live authentication and Bedrock key retrieval. UDP port exposure, firewall policy, DNS, filesystem permissions, and host-level resource limits remain operator responsibilities.

## Installation

Download the stable asset and execute it with the matching PHP runtime:

```bash
curl -fL -o PocketMine-MP.phar \
  https://github.com/QXRND/PocketMine-MP-PM6/releases/download/qxrnd-26.44/PocketMine-MP.phar
php8.3 PocketMine-MP.phar --no-wizard
```

For Pterodactyl, import [`egg-pmmp.json`](https://github.com/QXRND/PocketMine-MP-Egg/blob/main/egg-pmmp.json), select `PM6` in the `VERSION` variable, and use **Reinstall Server** when replacing an existing installation. The egg installs the PHP runtime and retrieves the PHAR from the fixed PM6 release URL.

## Configuration

The generated `pocketmine.yml` supports:

```yaml
settings:
  say-prefix: "QXRND"
```

The setting controls the prefix emitted by `/say`. Existing installations may require the key to be added manually under `settings`.

## Build and packaging

The repository includes its Composer dependency graph and the build configuration used to produce the distribution PHAR. A minimal distribution build can be invoked with:

```bash
composer install --no-interaction
RYXMC_MINIMAL_PHAR=1 composer run make-server --no-interaction
```

The build output is `PocketMine-MP.phar`. Minimal packaging excludes unnecessary historical Bedrock data to reduce extraction-time disk usage; it does not remove the data required by the target protocol.

## Plugin and protocol compatibility

PM6 accepts plugins declaring either the API 5.x.x or API 6.x.x compatibility line. API 6 plugins remain the native target. API 5 loading is provided as a QXRND compatibility bridge so that plugins with compatible public API usage can run without changing their metadata.

This bridge applies to plugin loadability validation; it does not recreate removed methods, changed event contracts, or private implementation details from API 5. Plugins that construct packets, register packet listeners, manipulate NBT, depend on internal classes, or assume a particular item/block registry require explicit integration testing. A plugin that loads successfully can still fail at runtime if it relies on an API 5 behavior removed or changed in API 6.

Production validation should cover authentication, resource-pack negotiation, inventory transactions, entity metadata, block-state translation, custom packet handlers, and world persistence.

## Release and update policy

PM6 is intentionally pinned by the Pterodactyl Egg to the stable release `qxrnd-26.44`. Small source or configuration changes are consolidated into the existing release asset instead of creating a new release for every change. If the PM6 protocol or API target changes, publish a deliberate new release and update the egg URL explicitly.

## Support and distribution links

| Resource | Link |
|---|---|
| Source repository | [QXRND/PocketMine-MP-PM6](https://github.com/QXRND/PocketMine-MP-PM6) |
| Stable release | [`qxrnd-26.44`](https://github.com/QXRND/PocketMine-MP-PM6/releases/tag/qxrnd-26.44) |
| Direct PHAR download | [`PocketMine-MP.phar`](https://github.com/QXRND/PocketMine-MP-PM6/releases/download/qxrnd-26.44/PocketMine-MP.phar) |
| Pterodactyl Egg | [QXRND/PocketMine-MP-Egg](https://github.com/QXRND/PocketMine-MP-Egg) |
| Technical support and invitation | [QXRND Discord](https://discord.gg/qhUXn72rGB) |
| Upstream lineage | [pmmp/PocketMine-MP](https://github.com/pmmp/PocketMine-MP) |

## Credits and legal notice

The QXRND downstream distribution, branding, release engineering, and compatibility work are maintained and published by **DevPapo**. PocketMine-MP is the upstream project from which this distribution is derived. Minecraft, Minecraft Bedrock, and related marks belong to their respective owners. This project is neither affiliated with nor endorsed by Mojang or Microsoft.

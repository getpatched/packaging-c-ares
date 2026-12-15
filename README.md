# GetPatched recipe: c-ares

GetPatched maintains selected security backports for distribution packages whose normal security support has ended. This repository contains public source recipes, target-specific patches and bounded regression inputs. It does not contain a forked copy of c-ares; builds fetch the pinned distribution source package and retain its packaging and existing patches.

Package CI tests the target distribution and architecture in Linux containers. The containers share the runner kernel. This recipe has no kernel-specific test matrix. [GetPatched support scope](https://github.com/getpatched/platform/blob/main/docs/project-policies.md#support-scope)

[Package manifest](package-manifest.json) · [Patch metadata](patches/metadata.json)

## Targets

| Target | Base source | GetPatched version | Runtime binary | Patch | State |
|---|---|---|---|---|---|
| Ubuntu 20.04 Focal, amd64 | `1.15.0-1ubuntu0.5` | `1.15.0-1ubuntu0.5+getpatched1` | `libc-ares2` | Expanded-name length bound | Hosted verification passed; sponsor flow pending; no binary published |

Ubuntu's advisory identifies the Focal public source as affected by CVE-2026-69184; the distribution's Focal fix is in ESM. Its legacy `ares_expand_name.c` parser already limits pointer hops to 50; the retired Trixie patch targeted a different parser and does not apply directly to Focal. The active Focal backport adds the RFC 1035 255-octet expanded wire-name limit. The hosted run built the exact Focal source, passed the installed parser regression and normal consumer checks, removed the target CVE finding from the package-aware scan, and passed the signed APT-client check: [run 41675590502](https://github.com/getpatched/platform/actions/runs/41675590502).

## Retired candidate: Debian 13 Trixie

GetPatched retired the Debian Trixie candidate after Debian published `1.34.9-1~deb13u1`, which fixes [CVE-2026-69184](https://security-tracker.debian.org/tracker/CVE-2026-69184) and [CVE-2026-69186](https://security-tracker.debian.org/tracker/CVE-2026-69186). The last GetPatched candidate used `1.34.5-1+deb13u1+getpatched2`; it is not release-eligible and no binary was published. Do not select or install this older candidate.

The historical `getpatched/debian-trixie` branch at `7e1837c55d189fad64e7e796ea2006735fb1de7c` is retained for provenance. Its patch bounded expanded DNS wire names and compression-pointer traversal in `ares_dns_name_parse()`. The exact-source run passed the package build and test suite, installed regressions, consumer checks, package-aware scan, and isolated signed APT-client check: [run 41681088396](https://github.com/getpatched/platform/actions/runs/41681088396). Its baseline probe accepted a bounded 1100-hop backward chain; the patched parser rejected it, while the retired target's unit tests preserved a valid 200-hop chain and the 255-octet boundary. Trivy 0.70.0 still reported CVE-2026-69184 on the custom Trixie runtime and development packages without a fixed version. The isolated build used a loopback-only resolver so the upstream timeout test was deterministic while network access remained disabled.

## Recipe structure

`package-manifest.json` indexes the active recipe targets by distribution, release and architecture. Each active target file pins its exact source descriptor and archives, hashes, output version, binary packages, applicable patches and release policy. `patches/metadata.json` records target-specific applicability, upstream provenance and regression expectations; Trixie records remain for the retired branch history. Focal's source metadata notes that signed Ubuntu source indexes and file hashes were verified, while source uploader signatures were not separately validated against a keyring.

The active Focal C probe checks a bounded overlong-name case and the valid 255-octet boundary. It does not attempt to measure resource exhaustion or exercise code execution. The retired Trixie C probe and unit tests remain on the historical branch for provenance; they reject a bounded 1100-hop backward pointer chain and expanded 256-octet name while preserving valid 200-hop chains and the 255-octet boundary.

## Sponsorship and licenses

[Package CI](https://github.com/getpatched/packaging-c-ares/actions/workflows/package-ci.yml) builds every configured target in the exact commit pushed to `getpatched/focal`. The workflow verifies installation through a temporary signed APT repository, runs the configured installed checks, and retains build inputs and paired scan evidence. Release verification and publication use the separate Platform workflow.

The active Focal candidate is configured as sponsor-first for 168 hours after sponsor publication. The sponsor entitlement, revocation and promotion flow is not yet validated, so it is not release-eligible and no production binary has been published. All recipe source and patches are public from day one. Every active individual GitHub Sponsors tier is intended to get early binary access; early binaries may be used privately and commercially, but redistribution is prohibited until public promotion. Access ends when GitHub reports sponsorship inactive. GetPatched-authored material is MIT-licensed; c-ares and distribution source notices remain in force. See `LICENSES/GETPATCHED-EARLY-ACCESS-1.2.md`, `LICENSES/upstream-LICENSE.md`, and `LICENSES/debian-source-copyright`.

Builds use each target's exact distribution source archives, not an upstream submodule. Target support is specific to distribution, release and architecture. Adding another release or arm64 requires its own source pin, patch applicability, build, installed regression, scan and APT test.

[![advertisement](https://ads.servead.net/i/f2b57619-be01-4c24-a39c-445947164546.svg)](https://ads.servead.net/c/f2b57619-be01-4c24-a39c-445947164546)

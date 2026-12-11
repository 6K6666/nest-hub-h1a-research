# Google Nest Hub H1A local-control research

The retail Google Nest Hub H1A still boots Fuchsia in our tests. The target is a local Home Assistant dashboard on its display, followed by a wake phrase such as “Hey Brutus” routed to Home Assistant or a local AI service.

No retail H1A in this project has booted a custom OS. We've confirmed one read-only Cast status exchange & checked Google's Astro U-Boot source. A demo-unit owner reports postmarketOS, but hasn't published the files or transcript needed to reproduce it.

Research snapshot: 2026-10-22. At the last read-only check, the retail Hub was in normal Fuchsia mode. That check sent no boot, unlock, flash, staging, slot-change, recovery, playback, or volume command.

## Current evidence

| Status | Finding | Limit |
| --- | --- | --- |
| Observed on retail hardware | A normal boot exposes Fuchsia over USB CDC networking. A read-only Cast `GET_STATUS` request succeeded. | This proves a status exchange. It doesn't prove local app control, a custom dashboard, or voice control. |
| Observed in earlier Fastboot reads | The unit reported board `astro-b4`, production build, and `vx-locked=yes`. It also printed `vx-unlockable=ephemeral`. | That value didn't unlock the unit or establish an unlock path. |
| Observed in earlier BootROM reads | Amlogic IDENTIFY reported that a password was required. Protected reads returned `BAD PASSWORD`. | No password was recovered or bypassed. |
| Source-backed | The public Astro U-Boot tag registers `zbi_boot` in Estelle's default boot environment. `main.c` calls `cli_loop` only under `CONFIG_CLI_ENABLED`; no inspected build file sets it, and board config sets `CONFIG_BOOTDELAY=-2`. | The source supports production inclusion, but we haven't acquired or hashed the installed retail binary. External build flags remain unknown. |
| Source-backed | Production Fastboot uses a fixed callback table, not a generic shell. Its normal boot path passes the preloaded image through `zircon_vboot_preloaded_img_load` before booting. | This is source evidence. No modified image was tested on retail hardware. |
| Not found | The project has no authentic retail H1A OTA, update manifest, ZBI, vbmeta, or product boot-argument dump. | The product-bundle search covers specific public snapshots. It doesn't rule out private or archived images. |
| Not found in one public snapshot | The Fuchsia product-bundle catalog for `33.20260913.4.1` lists nine bundles, with no `astro` or `estelle` entry. | This result covers that snapshot. It doesn't rule out private or archived images. |
| Reported, unverified | A Reddit user says a demo H1A booted postmarketOS from internal storage with its touchscreen & Wi-Fi working. | The public thread has no transcript, boot files, hashes, or repeatable procedure. Another commenter reported no retail success. |
| Observed on retail hardware (2026-12-11) | A retail H1A can be joined to a Wi-Fi network with **zero Google account involved**, via its own local, unauthenticated setup API (the same one the Home app uses for first-time pairing). Full reproducible method below. | This is a network-join method only. It doesn't bypass boot verification, doesn't grant shell/debug access, and the device remains functionally gated — see the next two rows. |
| Observed on retail hardware (2026-12-11, re-verified) | The sensitive local setup endpoints (`scan_results`, `configured_networks`, `connect_wifi`, `save_wifi`, `set_eureka_info`, `reboot`, …) are gated by **transport**, not by provisioning or account state: they return 403 over plain HTTP (port 8008) and succeed over TLS (port 8443). This holds with `wpa_configured: true`, `setup_state: 64`, `tos_accepted: true`, and the device still unclaimed, and is identical whether reached over the device's normal network address or the hidden USB debug link. (`eureka_info` itself is readable over both transports.) An earlier read suggested the API "locks back to 403s once Wi-Fi is saved"; on re-test that proved to be the transient Cast-service restart immediately after `save_wifi`, not a durable lock. Separately, deliberately unlinking an already-configured unit from its Google account (Home app → Remove device) produced zero change in API behavior. | Corrects an earlier conflation. The gate is neither "is Wi-Fi configured" nor "is an account linked" — it is simply "plain HTTP vs TLS." The full unauthenticated local-control surface stays reachable over TLS at any time, not only during the initial setup window. Account-link status and network-join status remain independent of each other and of this transport gate. |
| Observed on retail hardware (2026-12-11) | Once joined to Wi-Fi, an unclaimed H1A behaves like a fully normal Cast receiver for every layer *except* content rendering: it advertises itself over `_googlecast._tcp` mDNS, answers Cast protocol status/volume queries, and accepts media-load commands that populate a real `content_id` and reach a real player state (`PAUSED`, not `UNKNOWN`) — but nothing ever renders to the display, with or without audio, with or without a discovery-based vs. direct-IP cast path. The device's own on-device Assistant corroborates this independently: a pure-computation voice query ("what's 1+1") works with no login, while an explicit image request ("show me a picture of an elephant") gets an explicit "log into the Google Home app" response. | Confirms the account gate is narrowly scoped to visual content rendering specifically, not to network access, discovery, or protocol-level control, which all work fully unauthenticated. Doesn't identify the exact mechanism enforcing the gate (e.g., a server-side token check vs. an on-device compositor permission) — that would need further investigation, likely at the Fuchsia component level. |
| Observed on retail hardware (2026-12-11) | This unit's physical mic-mute control is a slider, not a button — the documented "hold the mic-mute button 15 seconds" reset method (attributed to the original Home Hub by at least one third-party guide) does not apply as described. The method that worked: hold both volume buttons simultaneously until the reset countdown appears, the same combo some sources document for the 2nd-gen Nest Hub. | Single-unit observation. Hardware revisions may vary; worth confirming on other H1A units before treating as universal. |

## The retail boot barrier

The retail bootloader is marked locked, & the normal Fastboot path validates its preloaded image. A 2021 H1A owner also reported that a custom recovery image failed the signed-descriptor hash check. No retail payload or successful unsigned boot has been demonstrated.

The `zbi_boot` handler is a lead, not a verified entry point. The source doesn't prove the installed binary contains it, a console can reach it, or it accepts an image without the verification used by normal Fastboot. Those are separate questions.

Google's firmware page lists versions & release notes. It doesn't provide a retail H1A image URL or package manifest. The checked Fuchsia product-bundle snapshot `33.20260913.4.1` lists nine bundles and contains no `astro` or `estelle` entry. An authentic retail update would let contributors inspect the signed system offline; it wouldn't make a modified image trusted by the Hub.

## The demo-unit report

The [Reddit post](https://www.reddit.com/r/homelab/comments/1wgepn7/i_turned_a_google_home_hub_h1a_demo_unit_into_a/) says its author used no hardware modifications and got postmarketOS, the touchscreen, and Wi-Fi working from internal storage. The post summary calls the entry mode “Amlogic recovery.” A later comment describes holding both volume buttons, entering Fastboot, running commands over USB, and bootstrapping code in RAM. The author says the display-script explanation is a guess.

Those accounts don't describe one reproducible boot chain. Other commenters asked for the Codex transcript, loader files, kernel, DTB, root filesystem, commands & hashes. A commenter who tried a retail H1A reported no success. Nothing in the thread establishes whether the demo unit used a different boot mode, provisioning, password state, or signed loader.

The thread establishes that a claim was made. It doesn't establish a working retail procedure.

## Zero-account local Wi-Fi provisioning, and the content-rendering gate

After a factory reset (volume-button combo — see evidence table), a retail H1A broadcasts its
own open setup Wi-Fi network, same as any Chromecast-family device. Joining that network gets
a client an address in the classic `192.168.255.x/29` scheme, with the device itself always at
`192.168.255.249`.

The device's local setup API is **fully open and unauthenticated over TLS on port 8443**. The
sensitive `/setup/*` endpoints are gated by transport, not by provisioning state: they return
403 over plain HTTP (port 8008) but succeed over TLS (port 8443), and — re-verified on
2026-12-11 — that remains true after Wi-Fi is saved (`wpa_configured: true`, `setup_state: 64`,
`tos_accepted: true`) and regardless of account-claim status (see the evidence table above).
The method below is written against the device's own setup hotspot, where it is most convenient
to run, but the same TLS endpoints stay reachable afterward over the device's normal network
address (and over the hidden USB debug link). This matches a reference
implementation for general Chromecast/Google Home devices
([gist](https://gist.github.com/1mm0rt41PC/78e134d43e5badf3cc999bdf33e1fdd5), forked from
`interfect/castanet.sh`) — not previously confirmed against an H1A specifically, as far as this
project found.

**Method** (all against `https://192.168.255.249:8443`, TLS cert ignored/self-signed):

1. `GET /setup/eureka_info` → JSON includes a bare-base64 `public_key` field (PKCS#1
   `RSAPublicKey` DER). Wrap it as `-----BEGIN RSA PUBLIC KEY-----...-----END RSA PUBLIC
   KEY-----`, then `openssl rsa -RSAPublicKey_in -in pkcs1.pem -pubout -out x509.pem` to get a
   standard `SubjectPublicKeyInfo` PEM.
2. `POST /setup/scan_wifi` (no body) to trigger a scan, then `GET /setup/scan_results` for the
   target network's exact `wpa_auth`/`wpa_cipher` integers — don't assume defaults; they vary
   per network and a wrong value here will likely cause a silent failure.
3. Encrypt the Wi-Fi password with **RSA PKCS#1 v1.5 padding** (not OAEP) against the converted
   key: `openssl pkeyutl -encrypt -pubin -inkey x509.pem -pkeyopt rsa_padding_mode:pkcs1`,
   base64-encode the ciphertext with no line wrapping.
4. `POST /setup/connect_wifi`, `Content-Type: application/json`:
   `{"ssid": "<ssid>", "wpa_auth": <int>, "wpa_cipher": <int>, "enc_passwd": "<base64>"}`.
5. **Immediately**, with no pause, `POST /setup/save_wifi`:
   `{"keep_hotspot_until_connected": true}`.

Step 5's timing matters and isn't mentioned in the reference gist: running steps 4 and 5 as two
separate manual actions (even a few seconds apart) causes the device to tear down its setup
hotspot as soon as step 4 succeeds, killing the connection before step 5's request lands. The
result is a device that briefly reports `connected: true` with the right IP, but
`wpa_configured: false` and a self-documenting counter —
**`"num_connected_wifi_not_saved": 1`** in `eureka_info` — before it silently reverts to
broadcasting its setup hotspot again within about a minute. Firing steps 4 and 5 back-to-back
(e.g. chained in one shell invocation) avoids this and produces a persisted connection:
`wpa_configured: true`, `connected: true`, confirmed stable on recheck.

### What this does and doesn't get you

Once joined this way, the device is functionally a normal, fully unauthenticated-at-every-
protocol-layer Cast receiver — mDNS-discoverable, responsive to Cast status/volume queries,
accepting of media-load commands — **except that nothing ever renders to the display**. Tested
with both a static image and a video, both by direct IP and via real mDNS discovery
(`catt scan` / `catt -d <name> cast <url>`): every attempt reaches a real player state
(`content_id` populated, `player_state: PAUSED`, never `UNKNOWN` for the image case) but
`is_stand_by` never leaves `true`, no video or audio output occurs, and the device reverts to
its native `EurekaIdleScreen`/`Idle` app shortly after. The device's own, unmodified on-device
Assistant corroborates this through a completely independent path: it answers pure-computation
voice queries normally with no account attached, but an explicit image request either gets a
spoken "log into the Google Home app" response, or — inconsistently — a verbal claim of success
with no actual on-screen change at all.

This project reads that as a deliberate, narrowly-scoped product boundary: Google appears to
gate the content-*rendering* step specifically behind genuine account linkage, independent of
network access, local API access, or protocol-level permissions, all of which remain fully
open. It is not a boot-chain or signature-verification barrier like the ones documented
elsewhere in this README — this is a live, running, otherwise-cooperative device that simply
won't put anything on its own screen until it has an owner.

## Earlier H1A attempts and the H2 distinction

In a [2021 LibreELEC thread](https://forum.libreelec.tv/thread/24581-hacking-the-google-nest-hub/?postID=161040) & a related [Reddit thread](https://www.reddit.com/r/googlehome/comments/puru6r/hacking_the_google_nest_hub_firmware/), owners described failed Fastboot unlocking, signature rejection of custom recovery, password-protected Amlogic USB access, and UART output without an interactive prompt. Those are user reports, not an audit of every boot path.

The public [`chipicopwn` project](https://github.com/frederic/chipicopwn) targets the second-generation Nest Hub, code-named Elaine. It isn't an H1A exploit and doesn't solve this boot chain.

## Open research tasks

1. Obtain the demo-unit author's full Codex transcript, exact host commands & tool versions, loader files and hashes, kernel/DTB/rootfs, and a statement about any eMMC writes.
2. Find an authentic retail H1A OTA or capture its genuine update metadata. A firmware version string isn't an image.
3. Compare an acquired retail bootloader binary with the public Astro U-Boot source. Check command inclusion, console reachability, and image verification separately.
4. Identify the retail OS consumer for `ZBI_BOOTLOADER_FILE`. Source exposes a Fastboot staging handler; this project hasn't found the H1A startup component that reads the staged file.
5. After an alternate boot is proven, test display, touch, Wi-Fi, microphone input, and wake-word handling as separate hardware tasks.

Keep retail tests read-only until a proposed step has a known effect, rollback, and independent review. Don't unlock, flash, stage files, alter boot slots, enter recovery, or issue undocumented OEM commands as part of this research.

## Contributing

Contributions should separate direct observation, upstream-source evidence, third-party reports, hypotheses, and unknowns. Include the device class (demo or retail), build, capture date, host OS, tool version, exact read-only command, and sanitized output. Remove serial numbers, MAC addresses, tokens, account identifiers, and private network details before opening an issue or pull request.

Don't upload proprietary firmware, private transcripts, or another person's files without permission. Link upstream sources & record hashes for artifacts that can be shared legally. See [CONTRIBUTING.md](CONTRIBUTING.md) for the evidence format.

## Sources

- [Astro U-Boot source tag for build 31.20260429.103.8712900](https://third-party-mirror.googlesource.com/u-boot/+/refs/tags/astro/31.20260429.103.8712900)
- [Estelle board configuration](https://third-party-mirror.googlesource.com/u-boot/+/refs/tags/astro/31.20260429.103.8712900/board/amlogic/configs/g12a_estelle_bx.h)
- [U-Boot main loop](https://third-party-mirror.googlesource.com/u-boot/+/refs/tags/astro/31.20260429.103.8712900/common/main.c)
- [U-Boot autoboot logic](https://third-party-mirror.googlesource.com/u-boot/+/refs/tags/astro/31.20260429.103.8712900/common/autoboot.c)
- [Astro Zircon boot command](https://third-party-mirror.googlesource.com/u-boot/+/refs/tags/astro/31.20260429.103.8712900/common/cmd_zircon.c)
- [Astro verified-boot path](https://third-party-mirror.googlesource.com/u-boot/+/refs/tags/astro/31.20260429.103.8712900/common/zircon-vboot.c)
- [Astro Fastboot command table](https://third-party-mirror.googlesource.com/u-boot/+/refs/tags/astro/31.20260429.103.8712900/drivers/usb/gadget/f_fastboot.c)
- [Astro U-Boot production and test build selection](https://third-party-mirror.googlesource.com/u-boot/+/refs/tags/astro/31.20260429.103.8712900/Makefile)
- [Fuchsia OTA guide](https://fuchsia.googlesource.com/fuchsia/+/89111e6e54b1051fc7fb01f45828761dd9d87b83/docs/concepts/packages/ota.md)
- [Fuchsia update-package contents](https://fuchsia.googlesource.com/fuchsia/+/89111e6e54b1051fc7fb01f45828761dd9d87b83/docs/concepts/packages/update_pkg.md)
- [Fuchsia product-bundle download documentation](https://fuchsia.googlesource.com/fuchsia.git/+/HEAD/docs/development/tools/ffx/workflows/start-the-fuchsia-emulator.md)
- [Fuchsia product-bundle catalog snapshot 33.20260913.4.1](https://chrome-infra-packages.appspot.com/p/fuchsia/development/product_bundles/v2/%2B/7NxIm079jlSH_IjIKpgqEQvuxjLHVqc9dIypMlmTADQC)
- [Google Nest firmware versions and release notes](https://support.google.com/googlehome/answer/7365257?hl=en)


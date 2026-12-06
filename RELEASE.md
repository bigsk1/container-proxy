# Releasing Container Proxy 1.1.2

Version 1.1.2 preserves Firefox’s existing proxy settings for requests without an enabled container assignment, updates development dependencies, and raises the desktop minimum to Firefox 153.

## Historical 1.1.1 validation recorded on October 24, 2026

- Node.js 24.22.1: clean installation with lifecycle scripts disabled, all 19 regression tests, strict source lint, dependency audit and packaging passed.
- The full npm audit reported zero known vulnerabilities, including development dependencies.
- actionlint validated the workflow. Hosted Actions execution remains a check after pushing the commit.
- The submission ZIP passed Mozilla validation with zero errors, notices and warnings. Its nine entries passed ZIP CRC checks and matched the 1.1.1 source bytes.
- Compared with the signed 1.1.0 XPI, only the manifest version changed. AMO submission, review and signing were pending at the time of local validation.

## Historical 1.1.0 validation recorded on October 1, 2026

- All 16 automated regression tests passed.
- Mozilla web-ext 10.7.0 reported zero errors, notices and warnings.
- The npm dependency audit reported zero known vulnerabilities; all packages are development dependencies.
- Browser UI checks covered first load, safe text rendering, editing/saving, cleared password fields and light/dark options pages.
- Firefox 157.0 installed the temporary add-on and loaded its popup successfully. A local HTTP proxy authenticated with exact credential whitespace. An unavailable assigned proxy did not send a direct request to a local destination.
- Forced MV3 background suspension restored the saved route on the first container request without opening the popup; the first reopened popup showed the saved assignment.
- The built archive contained exactly nine allowlisted files, each matching the 1.1.0 source. The local build was an unsigned submission artifact.

The real-browser checks used disposable credentials and a temporary Firefox profile. They covered a subset of the protocol and compatibility checks below.

## Prepare and test

Run the commands in README.md. Mozilla lint must report zero errors and warnings, and the dependency audit must report no known vulnerabilities. Review any dependency updates rather than applying audit fixes blindly.

The current lint and build commands use Mozilla’s addons-linter and JSZip directly, with the same nine-file source allowlist. They replace web-ext to remove its unpatched node-forge dependency; the recorded October 1 validation above describes the tooling used at that time.

Before publication, use a disposable profile on the latest Firefox 153 ESR patch and current Firefox stable for desktop. Run these checks on both browser versions.

1. Upgrade from 1.1.1 with saved proxy assignments. Confirm the first popup shows them and the first new container tab is routed immediately.
2. Verify HTTP, HTTPS and SOCKS5 with and without credentials, SOCKS4 where used, IPv4/IPv6 endpoints, remote DNS, and a real destination reporting the exit IP. For HTTPS proxy coverage, check the TLS 1.3 negotiation on the proxy side independently of the destination’s TLS connection.
3. Configure a browser-wide proxy and confirm that unassigned and paused containers use it. Stop an assigned proxy and confirm its container fails to connect.
4. Confirm an origin authentication challenge does not receive proxy credentials and genuine proxy authentication works. Incorrect credentials must stop retrying. Exercise two HTTP or HTTPS proxy accounts using distinct hostnames or ports, with one account assigned to each container.
5. Check pause/resume, editing/removing routes, new tabs, container deletion and a browser restart. Reload existing tabs after changes.
6. Export without credentials; inspect the JSON. Explicitly export with credentials only using disposable secrets. Import legacy and new backups into matching and mismatched container profiles; malformed files must leave all assignments unchanged.
7. Check first-click loading, a missing website permission, empty containers, keyboard navigation, dialog focus/Escape, and light/dark themes.

Keep backups and real proxy credentials out of the repository and release archive.

## Build and submit

The build command creates `web-ext-artifacts/container_proxy-1.1.2.zip` with these nine files.

- manifest.json
- proxy-config.js and background.js
- popup.html, popup.js and popup.css
- options.html and options.js
- icon.svg

The source is plain, readable JavaScript/CSS/HTML; npm tools are not shipped. Preserve extension ID container-proxy@bigsk1.com.

CI also builds this ZIP after tests, lint and the dependency audit succeed. Open **Actions → Extension checks → a successful run → Artifacts** to download `container_proxy-1.1.2.zip` from the commit you intend to release. The submission ZIP is retained for 30 days.

In the AMO developer dashboard, choose the **existing listing**, upload this ZIP as a new version, provide the 1.1.2 notes from CHANGELOG.md and link the privacy policy. In the reviewer notes, describe the routing fix, desktop Firefox minimum, and development dependency updates.

AMO performs its own validation, signing and review. Once approved, download the signed XPI and test installation and update. Then create the `v1.1.2` tag at the commit that built the submitted ZIP and publish a GitHub release with the signed XPI and the changelog notes.

## Store description notes

Use the current description from README.md. Remove claims that Firefox storage is encrypted by this extension, SOCKS encrypts proxy transport, connections are automatically tested, or every type of browser traffic is protected. Retain the existing listing URL; its slug containing 1.0.3 is independent of the uploaded version.

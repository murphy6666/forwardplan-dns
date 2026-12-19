# ForwardPlan — DNS Forwarding Change Planner

A browser-only runbook generator for DNS engineers and architects planning global forwarders or conditional forwarding on Windows Server DNS, Infoblox NIOS 9, BIND 9, and other resolvers.

ForwardPlan turns the design answers into a reviewable change package: intended behavior, a technical architecture design, pre-change capture, platform-specific configuration guidance, validation, rollback, and an engineer-grade test plan.

## What it helps with

- Make the forwarding scope and fail-open/fail-closed behavior explicit.
- Catch hosted-zone conflicts, unresolved replication/view/member scope, missing fallback decisions, and single-target risks before change.
- Map clients, resolver, target forwarders, UDP/TCP 53 paths, and fallback routes in an architecture diagram.
- Generate platform-aware examples and a tailored test matrix, including uncached route proof, representative clients, negative DNS answers, failover, recursion ACLs, DNSSEC, and larger responses over TCP.
- Copy the generated runbook as Markdown or print it to PDF.

The sample values are fictional. Replace every sample with approved environment-specific details.

## Quick start

1. Open [`site/index.html`](site/index.html) in a modern browser, or serve the `site/` folder with any static-file server.
2. Choose the DNS platform and forwarding scope, then enter target addresses and the intended fallback behavior.
3. Complete the view, replication, recursion, DNSSEC, test-name, client, and change-window details that apply to your design.
4. Select **Build runbook**. Review the decision gates and generated technical architecture before copying or printing the plan.

The page runs entirely in the browser. It has no backend, analytics, account, external JavaScript dependency, or resolver connection. Inputs are not sent to this repository or the hosted page. The runbook can contain internal topology and IP addresses; handle exported copies according to your organization's data policy.

## Architecture

The static site is a single HTML file in `site/`. Browser-side JavaScript renders the plan locally. GitHub Pages publishes that directory directly; the workflow does not build or upload the repository's documentation or workflow files as website assets.

The generated architecture design describes:

- Client-to-resolver and resolver-to-forwarder query paths.
- Local authoritative data, cache, and policy as possible answer sources.
- Conditional namespace routing or server-level forwarding.
- Root-hint/iterative fallback when selected, plus the fail-closed alternative.
- Configuration placement and applicable Windows AD, Infoblox view/member, or BIND view scope.
- Trust boundaries, recursion ACLs, forwarding-loop checks, privacy of client metadata, and DNSSEC validation assumptions.

ForwardPlan creates plans and example configuration. It does not connect to DNS infrastructure, inspect current resolver state, apply changes, or execute network tests. Review every generated command against your product version, effective configuration scope, and change controls.

## Publish with GitHub Pages

The included workflow publishes `site/` on each push to `main` and supports manual runs. Enable GitHub Pages for this repository with **GitHub Actions** as the build and deployment source. After the first successful workflow run, the site is available at the Pages URL shown in the repository's **Settings → Pages** screen.

## Technical references

- [Microsoft: configure, validate, and roll back DNS forwarding](https://learn.microsoft.com/en-us/windows-server/networking/dns/configure-dns-forwarding?tabs=dns-manager)
- [Microsoft: DNS forwarding behavior and resolution order](https://learn.microsoft.com/en-us/windows-server/networking/dns/forwarding)
- [Microsoft PowerShell: Add-DnsServerConditionalForwarderZone](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverconditionalforwarderzone?view=windowsserver2025-ps)
- [Infoblox NIOS 9: specifying forwarders](https://docs.infoblox.com/space/nios90/1468465491/Specifying+Forwarders)
- [Infoblox NIOS 9: configuring a forward-mapping zone](https://docs.infoblox.com/space/nios90/1432716320/Configuring+a+Forward-Mapping+Zone)
- [BIND 9: forwarding resolver configuration](https://bind9.readthedocs.io/en/stable/chapter3.html)
- [BIND 9: configuration reference](https://bind9.readthedocs.io/en/stable/reference.html)
- [RFC 7766: DNS transport over TCP](https://www.rfc-editor.org/rfc/rfc7766)
- [RFC 2308: negative caching of DNS queries](https://www.rfc-editor.org/rfc/rfc2308)
- [RFC 4033: DNS Security Extensions](https://www.rfc-editor.org/rfc/rfc4033)

## Future service ideas

The interface sketches an optional premium service concept for expert change review, architecture workshops, policy templates, and evidence packs. These services are not currently offered.

## License

No license has been selected or included yet. The repository is public for inspection, but its contents are not licensed for reuse. Add the maintainer's chosen license before accepting contributions or describing the project as open-source licensed.

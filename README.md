# ForwardPlan — DNS Forwarding Change Planner

A browser-only runbook generator for DNS engineers and architects planning global forwarders or conditional forwarding on Windows Server DNS, Infoblox NIOS 9, BIND 9, and other resolvers.

ForwardPlan turns the design answers into a reviewable change package: intended behavior, a technical architecture design, pre-change capture, platform-specific configuration guidance, validation, rollback, and an engineer-grade test plan.

## What it helps with

- Make the forwarding scope and fail-open/fail-closed behavior explicit.
- Catch hosted-zone conflicts, unresolved replication/view/member scope, missing fallback decisions, and single-target risks before change.
- Map clients, resolver, target forwarders, UDP/TCP 53 paths, and fallback routes in an architecture diagram.
- Generate platform-aware examples and a tailored test matrix, including uncached route proof, representative clients, negative DNS answers, failover, recursion ACLs, DNSSEC, and larger responses over TCP.
- Copy the generated runbook as Markdown or print it to PDF.
- Explain, under every intake field, what that answer changes in DNS traffic for the selected platform and forwarding pattern, and walk through the query path from client to response or fallback.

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
- A stage-by-stage query-flow walkthrough (client → resolver → local zones/cache/policy → forwarder → response or fallback) with the inputs that act at each stage.
- Configuration placement and applicable Windows AD, Infoblox view/member, or BIND view scope.
- Trust boundaries, recursion ACLs, forwarding-loop checks, privacy of client metadata, and DNSSEC validation assumptions.

ForwardPlan creates plans and example configuration. It does not connect to DNS infrastructure, inspect current resolver state, apply changes, or execute network tests. Review every generated command against your product version, effective configuration scope, and change controls.

## Intake fields and what they change in DNS traffic

Every field in the form carries a short explanation of its effect on DNS traffic, rewritten for the selected platform (Windows Server DNS, Infoblox NIOS, BIND 9, other/mixed) and forwarding pattern (conditional or global). A query-flow walkthrough at the top of the form — client → resolver → local zones/cache/policy → forwarder → response or fallback — shows which fields act at each stage; the generated runbook repeats it as a table.

### 1 · Platform and change intent

| Field | What it changes in DNS traffic |
| --- | --- |
| DNS platform | Selects the mechanism and failure semantics: Windows conditional forwarder zones and server-level forwarders with root hints; NIOS forward-mapping zones or Grid, member and view forwarders; BIND type forward zones or options/view forwarders; other products are described generically. |
| Exact platform version / build | No packet effect. Pins the behavior and syntax the runbook applies. |
| Forwarding pattern | **Conditional:** only queries for one namespace and names below it go to the targets; other names keep the existing path. **Global:** every query the resolver cannot answer from local zones or cache goes to the targets, after any matching conditional rule or delegation. |
| Change / ticket ID | No packet effect. Labels the change, evidence and rollback record. |
| Resolver / member name | The server or NIOS member that receives client queries and applies the rule; clients keep sending to it. AD-integrated Windows conditional forwarders also replicate to the chosen scope. |
| Namespace to forward (conditional) | The only namespace matched: the apex and every name beneath it go to the targets. A hosted zone at the same name blocks a Windows conditional forwarder; on NIOS the rule is a forward-mapping zone in one view. Not used for global forwarding. |
| Namespace purpose (conditional) | No packet effect. Sets disclosure and validation expectations, such as keeping private names out of public recursion. |
| Hosted zone at this name (conditional) | If an authoritative zone already exists at this name, local data answers and the forwarder is never used; on Windows it blocks creating the conditional forwarder. “Yes” stops the plan. |
| Delegation / view overlap (conditional) | A delegation, split-horizon view or more-specific policy can take precedence and send the same name elsewhere; resolve it before the change. |
| Global list operation (global) | **Replace** makes the listed targets the whole forwarder list; **append** keeps existing targets and adds the new ones. |

### 2 · Targets and fallback behavior

| Field | What it changes in DNS traffic |
| --- | --- |
| Forwarder IP addresses | The upstream next hop. Windows chooses from its active forwarder list (reordered by response time) and waits for a terminal answer from a conditional target; NIOS chooses among its forwarders and list order no longer affects selection; BIND sends queries to the listed servers. |
| Targets in independent failure domains? | No packet effect, but “No / same failure domain” is reported as a shared failure domain risk: all targets fail together and the list gives no independent redundancy. |
| If all targets fail | **Fail closed** returns SERVFAIL (Windows: omit `-UseRecursion`, or `-UseRootHint $false`; NIOS: Use Forwarders Only; BIND: `forward only`). **Alternate path** allows iterative/root resolution (Windows: `-UseRecursion` or `-UseRootHint $true`; NIOS: Use Forwarders Only cleared; BIND: `forward first`). |
| Permitted alternate path and disclosure rationale | No packet effect. Records who would receive queries on the alternate path and why that disclosure is acceptable; its text appears in the runbook. |
| Windows AD replication scope (Windows, conditional) | Local only, Domain, Forest, Legacy or Custom. Decides which DNS servers receive the conditional forwarder and therefore which servers start forwarding the namespace. |
| Custom directory partition name (Windows, conditional, Custom) | The AD application directory partition that stores the conditional forwarder; only DNS servers registered for it receive the rule. Required for Custom scope — the command is withheld without it. |
| Infoblox DNS view (NIOS) | Selects the client population whose queries match the rule; forwarders in another view do not apply. |
| NIOS configuration scope (NIOS) | Grid, member, DNS view or forward-mapping zone; narrower scopes override broader ones. |
| Serving members / NS group (NIOS) | Which appliances serve the zone or receive the setting. An unserved forward-mapping zone is not installed in `named.conf`, so queries can fall through to default resolution such as root hints. |
| Per-member override state (NIOS) | **None:** every serving member inherits the same forwarders and Use Forwarders Only state. **Present/planned** or **not checked:** a member can replace the inherited forwarders, so the effective path differs per member. |
| Include client IP/MAC and DNS-view metadata (NIOS) | **Ticked:** NIOS adds client source IP, MAC (same subnet only) and DNS-view name as EDNS0 options to outgoing recursive queries to forwarders, not to root-hint resolution, disclosing client identity and view to upstream targets. **Unticked:** only the DNS query is sent. |
| BIND view (BIND) | Limits the rule to clients matched by that view; queries in other views use that view's forwarders and options. |

### 3 · Security and expected behavior

| Field | What it changes in DNS traffic |
| --- | --- |
| Recursive access limited to trusted clients? | The recursion ACL decides who may ask the resolver at all; an open resolver forwards or resolves for any source. |
| DNSSEC validation requirement | Whether signed answers must be validated and where; a validating resolver returns SERVFAIL on failure. |
| Known-good uncached test name | The exact name validation queries use; it must be real, provisioned and uncached to prove the new path. |
| Record types to validate | Each type is a separate query and can be answered by different records (A/AAAA, SRV, TXT). |
| Expected answer / business behavior | The accepted records and failure behavior; becomes the validation and rollback pass criterion. |
| Representative client network(s) / site(s) | Client subnets or sites in scope; decides which resolver, view or rule matches and where test traffic must originate. |
| Trusted recursive client networks | Source networks allowed to recurse; clients outside should be refused, not forwarded. |
| Where is the recursion ACL enforced? | Whether an unauthorized source can reach the forwarding path at all. |
| Where is DNSSEC validated? | Which hop (resolver, forwarder, client) returns SERVFAIL on a bad signature and whether DNSSEC records must pass through. |
| Client ↔ resolver UDP/TCP 53 path | Whether both transports are open from clients; TCP matters for large or truncated answers. |
| Resolver ↔ forwarders UDP/TCP 53 path | Whether both transports are open to targets; a blocked transport can cause failure or fallback. |
| Resolver ↔ DNS hierarchy egress | Whether the resolver can reach root hints or iterative resolution; if blocked, `forward first` behaves like fail closed. |
| Negative-answer tests | Names/types that should return NXDOMAIN or NODATA, proving negative answers come from the right source. |

### 4 · Rollout and acceptance

| Field | What it changes in DNS traffic |
| --- | --- |
| Rollout strategy | No packet effect. Canary, staged or single window decides how many resolvers and clients move to the new path at each step. |
| Change date / time | No packet effect. Must match the approved window and observation period. |
| Timezone | No packet effect. Keeps the window and log timestamps unambiguous. |
| Acceptance threshold / SLO | No packet effect. Defines the measurable pass/fail threshold. |
| Observation period | No packet effect. How long to watch, covering cache TTLs and replication convergence. |
| Monitoring / decision owner | No packet effect. Who decides to continue or roll back. |
| Additional rollback triggers | No packet effect. Conditions that trigger restoring the previous state. |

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

ForwardPlan is released under the [MIT License](LICENSE).

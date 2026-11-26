---
layout: about
title: about
permalink: /
subtitle: Computer Science and Engineering student · Kyung Hee University

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>Suwon, Korea</p>

selected_papers: false
social: true

announcements:
  enabled: false

latest_posts:
  enabled: false
---

Computer Science and Engineering student at **Kyung Hee University**, interested in **LLM security** — multi-agent systems, RAG, MCP, and agent harnesses. I mostly build in **Go**.

#### Interests

- LLM / multi-agent system security
- RAG and MCP tool-calling security
- Agent harness security

#### Experience

- **[SPICS Lab](https://spicslab.kr/), Kyung Hee University** — Intern · 2026.09–

#### Education

- **Kyung Hee University** — B.S. Computer Science and Engineering · 2024–

#### Projects

- **[Liwonace Nexus](https://github.com/qixiangme/liwonace-nexus)** — [Liwonace](https://liwonace.co.kr/) · 2026 — On-premise MCP-based data search platform · Top-2 finalist, Corporate Designated Task (Liwonace), Open Source Developer Competition 2026 (MSIT/NIPA)
- **[Return Cloud Platform](https://github.com/KHU-RETURN/rcp-server)** — RETURN, KHU CSE student club · 2025– — Student cloud platform on OpenStack
- **[Attestamp](https://github.com/spicslab-kr/tee-blockchain)** — [SPICS Lab](https://spicslab.kr/), Kyung Hee University × [Datarmor](https://datarmor.ai/) · 2026 — Remote attestation for TEE workloads with an on-chain measurement registry
- Plus several side projects — see [projects](/projects/)

#### Security & Open Source

<div class="table-responsive">
<table class="table table-sm table-borderless">
<tr><th scope="row" style="width:16%;white-space:nowrap;font-weight:600;">Spring AI</th><td><a href="https://spring.io/security/cve-2026-59318"><b>CVE-2026-59318</b></a> — Unadvertised tool dispatch via prompt injection <span style="display:inline-block;font-size:0.72rem;font-weight:600;padding:0.1em 0.5em;border-radius:0.35em;vertical-align:0.12em;background:#d32f2f;color:#fff;">CVSS 9.8 Critical</span><br><span style="font-size:0.85rem;color:var(--global-text-color-light);">Credited reporter · Rated by <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-59318">NVD</a> · Covered by <a href="https://www.sonatype.com/blog/91-spring-cves-highlight-the-growing-ai-vulnerability-consumption-problem#:~:text=CVE%2D2026%2D59318%3A%20Spring%20AI%20Tool%20Calling%20Can%20Bypass%20Request%20Boundaries">Sonatype</a> · Aug 2026</span></td></tr>
<tr><th scope="row" style="width:16%;white-space:nowrap;font-weight:600;">Spring AI</th><td><b>MCP / local tool name collision</b><br><span style="font-size:0.85rem;color:var(--global-text-color-light);">Reported; warning added to the official docs in <a href="https://github.com/spring-projects/spring-ai/commit/fd3fd6ec700340b90c3d516be57c6e6c87dd7df1"><code>fd3fd6e</code></a> · Aug 2026</span></td></tr>
<tr><th scope="row" style="width:16%;white-space:nowrap;font-weight:600;">Spring AI</th><td><a href="https://spring.io/security/cve-2026-59336"><b>CVE-2026-59336</b></a> — SSRF via incomplete blocklist in Bedrock Converse media URLs <span style="display:inline-block;font-size:0.72rem;font-weight:600;padding:0.1em 0.5em;border-radius:0.35em;vertical-align:0.12em;background:#6c757d;color:#fff;">Low</span><br><span style="font-size:0.85rem;color:var(--global-text-color-light);">Credited reporter · Nov 2026</span></td></tr>
<tr><th scope="row" style="width:16%;white-space:nowrap;font-weight:600;">Spring AI</th><td><b>Fix Kotlin nullable fields in MCP tool input schema</b><br><span style="font-size:0.85rem;color:var(--global-text-color-light);">Merged into main in <a href="https://github.com/spring-projects/spring-ai/commit/01116e900576f81531469e8b314ede74db9c05c4"><code>01116e9</code></a> · May 2026</span></td></tr>
<tr><th scope="row" style="width:16%;white-space:nowrap;font-weight:600;">Cline</th><td><b>Checkpoint restore could silently drop user commits</b><br><span style="font-size:0.85rem;color:var(--global-text-color-light);">Reported in <a href="https://github.com/cline/cline/issues/13550">#13550</a> · Aug 2026</span></td></tr>
</table>
</div>

#### Publications

<div class="publications">
{% bibliography --group_by none --query @*[selected=true]* %}
</div>

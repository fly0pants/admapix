## Description: <br>
AdMapix helps agents search ad creatives, analyze apps, review rankings, estimate downloads and revenue, and produce market intelligence using AdMapix data services. <br>

This skill is ready for commercial/non-commercial use. <br>

## Publisher: <br>
[fly0pants](https://clawhub.ai/user/fly0pants) <br>

### License/Terms of Use: <br>
MIT-0 <br>


## Use Case: <br>
Marketing, product, and growth teams use this skill to query AdMapix for ad creative discovery, competitor app analysis, rankings, download and revenue estimates, and market reports. The skill supports both direct API lookups and deeper hosted research workflows when the required credentials are configured. <br>

### Deployment Geography for Use: <br>
Global <br>

## Known Risks and Mitigations: <br>
Risk: The skill requires sensitive AdMapix credentials for API access. <br>
Mitigation: Store credentials in the host platform's secret or configuration storage and avoid pasting API keys into chat, logs, links, or generated pages. <br>
Risk: Hosted Deep Research workflows can send analytics queries and credentials to AdMapix services and may create shareable report links. <br>
Mitigation: Use Deep Research only when hosted processing is acceptable, and avoid submitting confidential business plans or regulated data. <br>
Risk: Download and revenue outputs are third-party estimates rather than official app-store figures. <br>
Mitigation: Present estimated performance data with a clear disclaimer and avoid treating it as authoritative financial reporting. <br>


## Reference(s): <br>
- [AdMapix on ClawHub](https://clawhub.ai/fly0pants/admapix) <br>
- [fly0pants ClawHub profile](https://clawhub.ai/user/fly0pants) <br>
- [AdMapix website](https://www.admapix.com) <br>
- [AdMapix API service](https://api.admapix.com) <br>
- [AdMapix Deep Research service](https://deepresearch.admapix.com) <br>
- [Creative API reference](artifact/references/api-creative.md) <br>
- [Product API reference](artifact/references/api-product.md) <br>
- [Ranking API reference](artifact/references/api-ranking.md) <br>
- [Download and revenue API reference](artifact/references/api-download-revenue.md) <br>
- [Distribution API reference](artifact/references/api-distribution.md) <br>
- [Market API reference](artifact/references/api-market.md) <br>
- [Parameter mappings](artifact/references/param-mappings.md) <br>


## Skill Output: <br>
**Output Type(s):** [text, markdown, shell commands, configuration, guidance] <br>
**Output Format:** [Markdown summaries, tables, links, API-backed reports, and shell command examples] <br>
**Output Parameters:** [1D] <br>
**Other Properties Related to Output:** [May include third-party estimate disclaimers and links to generated AdMapix result or research pages.] <br>

## Skill Version(s): <br>
1.0.29 (source: server evidence and frontmatter) <br>

## Ethical Considerations: <br>
Users should evaluate whether this skill is appropriate for their environment, review any generated or modified files before relying on them, and apply their organization's safety, security, and compliance requirements before deployment. <br>

# Automated Open Redirect Hunting Pipeline

A practical automation approach using a single-line bash command to harvest, filter, and validate Open Redirect flaws across large scopes.

## The Concept
An open redirect happens when an application takes user input (usually a URL in a parameter) and uses it in a redirection header without validating it first. While it’s often considered a low or medium severity issue, attackers love it because it can be chained with OAuth flaws to steal tokens, or simply used to make phishing links look highly convincing.

## The Automation Workflow

The discovery process relies on chaining passive recon tools with active HTTP validation:

```bash
echo "target.com" | gau --subs | uro | grep "=" | qsreplace "http://example.com" | httpx -silent -location -mc 301,302,303,307,308 -random-agent | grep "http://example.com"
```

## Breakdown of the Chain
1. `gau --subs`: Collects historical endpoints from public archives for the root domain and all its subdomains.
2. `uro`: Eliminates duplicate paths and parameter structures to clean up the output and reduce scanning traffic.
3. `grep "="`: Isolates active query strings and URLs that actually contain parameters.
4. `qsreplace`: Overwrites parameter values instantly with the target test domain (http://example.com).
5. `httpx`: Probes the modified URLs, monitors 3xx redirection codes (301, 302, 303, 307, 308), and follows the location headers.
6. `grep`: Filters the final output to confirm if the destination matches the injected domain.

## Important Note on Automation
It is important to emphasize that this automated pipeline is purely a preliminary check. Just because an automated tool doesn't catch a flaw doesn't mean the application is 100% secure against Open Redirects.

## How to Protect
* Avoid using dynamic user input for destination routing.
* Implement a strict server-side whitelist for all allowed external domains.
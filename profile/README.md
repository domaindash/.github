<a href="https://domaindash.io"><img src="https://raw.githubusercontent.com/domaindash/.github/main/profile/header.webp" alt="Hear it in Slack. Fix it with Claude. A Slack alert says acmecorp.com is down, and Claude Code finds the setting that broke it." width="100%"></a>

[DomainDash](https://domaindash.io) is website monitoring for freelancers and small agencies. We check your clients' sites, and when something breaks we tell you what happened and what to do next, in plain English.

[Start free](https://domaindash.io) or [check a domain now](https://domaindash.io/check). You don't need a card for the first, or an account for the second.

## What we check

- **[Uptime and response time](https://domaindash.io/features/uptime-monitoring).** We load your site as often as every minute. On paid plans we confirm a problem from a second location before we alert you.
- **[SSL certificates](https://domaindash.io/features/ssl-monitoring).** We check expiry, issuer and chain every few hours, and alert you 7 days before a certificate expires.
- **[Domain and DNS](https://domaindash.io/features/domain-monitoring).** We remind you before a registration runs out, and tell you when a DNS record changes.

We alert you by email, Slack or text, and you choose what goes where. You can also publish a [status page](https://domaindash.io/features/status-pages) for your customers.

## Ask about your sites

Connect Claude, ChatGPT or your coding agent, and ask in your own words. Our open source skill teaches it the jobs you do each week: reviewing your sites, working out why one is down, and writing the client update.

```text
/plugin install domaindash --marketplace domaindash/skills
```

Not using Claude Code? The [skills repo](https://github.com/domaindash/skills) has instructions for other assistants. You need a trial, Pro or Business plan.

## See what changed before a site broke

Add our open source [GitHub Action](https://github.com/domaindash/deploy-action) to the workflow that deploys your site. If the site then goes down, slows down or shows the wrong content, the incident shows what changed just before it.

```yaml
- uses: domaindash/deploy-action@v1
  if: always()
  with:
    team: team_abc123
    sites: example.com
    status: ${{ steps.deploy.outcome }}
```

<a href="https://github.com/domaindash/deploy-action"><img src="https://raw.githubusercontent.com/domaindash/deploy-action/main/.github/assets/incident.png" alt="An open incident in DomainDash. Under &quot;What changed around then&quot; it says v1.18.0 was deployed 4 minutes before the first failed check, with the repo and commit." width="100%"></a>

There's no secret to store. The [setup steps](https://github.com/domaindash/deploy-action#set-it-up-in-two-minutes) cover approving your repo and the one permission the job needs. Or ask your coding assistant to "set up DomainDash deploy tracking for this project" once you've installed the skill. You can also get the action from the [GitHub Marketplace](https://github.com/marketplace/actions/domaindash-deploy-tracking). It needs a trial, Pro or Business plan.

## Get in touch

[Read the docs](https://docs.domaindash.io) or email [inbox@domaindash.io](mailto:inbox@domaindash.io). A person will reply.

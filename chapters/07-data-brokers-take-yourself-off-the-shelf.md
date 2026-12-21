# 7. Data brokers: take yourself off the shelf

Your home address, phone, relatives and income band are on sale for a few dollars. Removing them is tedious, repeatable work, which makes it the best job in this manual to hand to an agent.

**The case.** California launched DROP in January 2026 so residents could send one deletion request to over 600 registered brokers. Starting August 1, brokers must access DROP at least once every 45 days. A status update can take up to 90 days to appear. Save the request date and check back after the relevant window. [CalPrivacy processing guidance](https://privacy.ca.gov/2026/07/drop-data-broker-deletions-how-do-they-work/)

**Baseline**

1. California residents can submit a free request directly through [California DROP](https://privacy.ca.gov/DROP/).
2. Everyone else: opt out by hand at the people-search sites that rank highest for your name. Start with Spokeo, Whitepages, BeenVerified, Intelius, PeopleFinders, Radaris, TruePeopleSearch, FastPeopleSearch, Nuwber and MyLife.
3. Use a masked email for every opt-out. Never give a broker more data than it already shows.
4. Use Google's [Results about you](https://myactivity.google.com/results-about-you) tool to pull your address and phone out of search results.
5. Blur your house on Google Street View and Apple Look Around. Both have a "report a problem" request.
6. Re-check every 90 days. Listings come back.

**Buy or do it yourself?**

| Route | Cost | Good for |
| --- | --- | --- |
| Agent prompt [P4](../prompts/P4-data-broker-opt-out-sweep.md) | Your time to supervise | People who want control and a log |
| [f*ck Data Brokers](https://databrokers.dev/) | Free MIT-licensed local tool; optional paid managed service | Preparing registry-based requests through your own mailbox; no broker search or deletion proof |
| [EasyOptOuts](https://easyoptouts.com) | About $20 a year | Cheapest set-and-forget |
| [Optery](https://www.optery.com) | Free scan, paid removal tiers | Seeing proof screenshots |
| [DeleteMe](https://joindeleteme.com) | About $100+ a year | Family plans, human follow-up |

Independent testing has found these services only partly effective. Treat a service as a floor, and spot-check it with [P4](../prompts/P4-data-broker-opt-out-sweep.md) twice a year.

**Elevated**

1. Request your consumer file from [LexisNexis](https://consumer.risk.lexisnexis.com) and ask for a security freeze. Banks, insurers and landlords buy from it.
2. For other marketing brokers, check the current data-broker registry in your state and use each listed company’s official privacy request route.
3. Remove your address from voter-file resellers, property-record aggregators and old domain registrations.
4. Put property in a trust or LLC when you next buy or refinance, so your name is not on the public deed. Ask a lawyer in your state.

**High-risk**

1. Check whether your state runs an address confidentiality programme for people facing stalking or threats.
2. Opt out of face search at [PimEyes](https://pimeyes.com/en/opt-out-request-form) and ask Clearview AI for deletion if your state gives you that right.

**Agent prompts:** [P4](../prompts/P4-data-broker-opt-out-sweep.md) (broker opt-out sweep), [P11](../prompts/P11-the-stranger-test.md) (what a stranger can find in 30 minutes).

# Where to sell and buy Odoo modules in Europe

![Where to sell and buy Odoo modules in Europe](banner.png)

A plain comparison of the places where Odoo modules are sold, for developers who want to sell paid modules and for companies that buy them. Facts are linked to their source. Corrections are welcome as pull requests.

Last checked: December 2026.

## Selling

| | Odoo Apps | OCA | Artificers' Guild of Karakorum | Your own site |
|---|---|---|---|---|
| Commission | 30% kept by Odoo S.A. | free, open source only | 0% | payment provider only |
| Price rule | must be equal to or lower than anywhere else | n/a | none | none |
| Who handles VAT | Odoo S.A. sells to the customer | n/a | Polar, merchant of record | you, or a merchant of record you pick |
| Review before listing | technical checks by Odoo | peer review on GitHub | a person reviews every release, plus automated scans | none |
| Demo before purchase | no | runboat for many repos | live demo for some modules | whatever you build |
| Operator and hosting | Odoo S.A., Belgium | OCA, on GitHub | run from Italy, servers in Spain (EU) | yours |
| Audience | the largest | developers and partners | small, growing, invite-reviewed sellers | your own reach |

Sources: [Odoo Apps vendor guidelines](https://apps.odoo.com/apps/vendor-guidelines), [Odoo Apps FAQ](https://apps.odoo.com/apps/faq), [OCA](https://odoo-community.org/), [karakorum.dev/sell](https://karakorum.dev/sell/), [Polar fees](https://polar.sh/docs/merchant-of-record/fees).

### What the price rule means in practice

Odoo Apps requires your price there to be equal to or lower than everywhere else, including discounts. You cannot list at €100 on Odoo Apps and €70 on your own site to pass the commission saving to the buyer. Listing on several marketplaces is allowed; undercutting Odoo Apps is not.

### Odoo Online cannot install third-party modules

Customers on Odoo Online (the SaaS) cannot install paid third-party modules, except data modules ([FAQ](https://apps.odoo.com/apps/faq)). Your buyers are on Odoo.sh or on-premise. Say so on your product page to avoid refund requests.

## Buying

- **Odoo Apps**: biggest choice, quality varies a lot. Read the reviews, check the last update date and test on a copy of your database. Refunds follow [Odoo's refund policy](https://apps.odoo.com/apps/refund-policy).
- **OCA**: free and peer-reviewed, but you need someone to install and maintain it. Check that the module exists for your version.
![Live demo of a module on karakorum.dev](demo.jpg)

- **Artificers' Guild of Karakorum**: fewer modules, each release reviewed by a person; some have a live demo you can use before paying. Purchases include future versions. Payment by card through Polar or by bank transfer.
- **Directly from a partner**: fine when you know them. Ask for the source code, a licence in writing and who maintains it after go-live.

## Before you buy any module

1. Check it supports your exact series (17.0, 18.0, 19.0) and edition (Community or Enterprise).
2. Look at `depends` in the manifest: every dependency is something else to keep upgraded.
3. Install it on a copy of production, never on production first.
4. Ask what happens at the next major upgrade, and who pays for the port.

A release checklist for authors is in [odoo-module-release-checklist](https://github.com/rxxddy/odoo-module-release-checklist).

## Licence

Text under CC BY 4.0. Code under MIT.

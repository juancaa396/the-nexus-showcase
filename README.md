# The Nexus • Discord Bot Showcase

The Nexus is a custom Discord bot I built for JT PRIME. It helps staff manage a catalog, review drafts, and handle support and purchase requests.

## What I built

- **Catalog publishing.** A Discord form lets staff add a title, price, optional details, and a gallery of up to ten photos.
- **Draft review.** Staff can preview a card in a private channel and publish it to the catalog once it is ready.
- **Listing management.** Published listings can be updated in place. Account numbers stay reserved and are used to look up listings from purchase tickets.
- **Private tickets.** Members can open support or purchase requests through a Discord panel. The bot routes each ticket to the appropriate team.
- **Deployment and maintenance.** I migrated the bot from a local machine to a VPS and added security checks and automated tests for the catalog and ticket workflows.

## Recent improvements

- **Sold listings.** Marking a listing as sold archives it and updates the original announcement so followers can see the status change.
- **Ticket closure.** Open tickets close automatically when the requester leaves. For manual closures, the authorized operator can choose whether to keep a short summary.
- **Ticket safeguards.** Assignment is restricted to support staff. Closures get priority when opening requests are backed up, and new support logs have a limited retention period.

## Project milestones

| Version | Highlights |
| --- | --- |
| **v0.2.0** | Catalog forms, image galleries, private previews, editing, and automatic account numbering |
| **v0.2.1** | Stronger ticket privacy checks, tighter role permissions, and safer handling of catalog history |

This page is a project overview. The bot source, configuration, and deployment files are private.

---
name: find-content-for-a-deal
description: Pick the 3 to 5 best pieces of sales content for a deal. Use when the user describes a deal, a prospect or a buying situation and asks what to send, what would help, or which case study, deck or one-pager fits.
---

# Find the right content for a deal

Turns a deal description into a short list of the strongest assets from the company's Content Camel library, each with one line on why it fits, ready to share.

Uses the Content Camel connector. If its tools are not available, tell the user to connect Content Camel first (Customize → Connectors in Claude) and stop.

## Steps

1. **Read the deal.** From what the user wrote, note: the buyer's industry and size, who is buying (role), the deal stage, the problem they want solved, objections or competitors mentioned. If the description is one line, work with it; ask one question only if you cannot tell what the buyer cares about.

2. **Search from several angles.** Call `search_content` two to four times with different plain-words queries, for example the industry plus "case study", the problem being solved, the objection or competitor, the stage ("pricing", "security review", "implementation plan"). Use `limit` around 10.

3. **Choose 3 to 5.** Prefer, in order: proof from a similar customer, content that answers the stated problem or objection, content suited to the buyer's role and stage. Drop near-duplicates. If fewer than 3 fit, return fewer and say what is missing from the library.

4. **Present the list.** For each asset: its title, one line on why it fits this deal, and its share link. Order by how useful it is to send first. Base every "why" on the asset's title, description or snippet; do not invent results, numbers or customer names.

5. **Offer next steps.** Ask whether the user wants to:
   - send one asset as a tracked link for this prospect: `create_personalized_link` with the asset id and exactly one of the prospect's email, company name or a note;
   - put several on one prospect page: `create_prospect_site` with `source.assetIds`, `prospect.companyName` and an optional short `greeting`.
   Both create something in the user's Content Camel account, and Claude will ask the user to approve the call. Do not create anything before the user says which.

## Limits

- Only content the user can already see in Content Camel is searchable.
- The connector cannot upload, edit or delete content, or send messages. Content Camel does not email the buyer; the rep sends the link themselves.

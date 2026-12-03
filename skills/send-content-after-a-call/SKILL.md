---
name: send-content-after-a-call
description: Send a prospect the content promised on a sales call. Use when the user shares call notes or a transcript, or says things like "send them what I promised on the call", "follow up with the deck we talked about", or "put together what they asked for".
---

# Send content after a call

Turns a call into a prospect page the rep can send: find what was promised, pull it from the company's Content Camel library, build one page for the buyer with a short greeting, and hand back the link.

Uses the Content Camel connector. If its tools are not available, tell the user to connect Content Camel first (Customize → Connectors in Claude) and stop.

## Steps

1. **Read the call.** Use the notes or transcript the user gave you. If they gave neither, ask for them, or ask what the buyer wanted. Pull out:
   - the prospect company, and the person the page is for (name, role, email if stated);
   - every piece of content the rep promised or the buyer asked for ("the case study for grocery", "pricing", "the security overview");
   - the buyer's main concern, in their words, for the greeting.

2. **Show the list before searching.** One line per promised item. If the call is ambiguous about what was promised, ask rather than guess.

3. **Find each item.** For each promise, call `search_content` with plain words that describe it. Pick the best match by title and snippet. If nothing fits, say so plainly for that item; do not substitute something unrelated. When a promise is a question rather than a document ("what payback do customers see"), `ask_content` can answer it from the library and names the documents it used; those documents can go on the page.

4. **Confirm the picks.** Show the user the assets you chose, one line each with why it matches the promise, and anything you could not find. Let them add, drop or swap before anything is created.

5. **Write the greeting.** Two to four sentences addressed to the buyer: thank them for the call, name what they asked about, point to what is on the page. Plain and specific. No claims about the product that are not in the content itself. Show it to the user with the picks.

6. **Build the page.** Call `create_prospect_site` with:
   - `source.assetIds`: the chosen asset ids (or `source.collectionId` if the user wants a whole collection, or `source.templateSiteId` if they name a template from `list_site_templates`; exactly one source);
   - `prospect.companyName`, and `prospect.email` if known;
   - `greeting`: the greeting from step 5.
   This creates a new site in the user's Content Camel account. Claude will ask the user to approve the tool call; that approval is theirs to give.

7. **Return the link.** Give the share link from the result, the page title, and the list of what is on it. Mention they can edit the page in Content Camel before or after sending. Content Camel does not send email: the rep sends the link themselves.

8. **Offer the follow-up.** Ask whether they want to check later who opened it. When they do, call `my_shares` to find the link, then `share_engagement` with its id, and summarise visits, repeat visitors and the pages they spent time on.

## Limits

- Only content the user can already see in Content Camel is searchable.
- The connector cannot edit or delete a site after it is created, change content, or send messages. Point the user to the Content Camel app for those.
- If a tool returns an error (for example, no share domain set up yet), show the error's message and what it suggests; do not retry in a loop.

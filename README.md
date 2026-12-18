# Content Camel for Claude

Content Camel is a sales and buyer enablement platform: where a company keeps the content its sales team sends, such as decks, case studies, one-pagers and videos. Marketing curates it; reps share it as share links and prospect pages (deal rooms), and see who opened what. This repository holds the Content Camel connector and a Claude plugin that teaches Claude two everyday sales workflows, so you can ask for content in plain words, build a page for a buyer, and check who opened it without leaving your assistant.

You need a Content Camel account. Any plan works, including the free Solo plan. Sign in with the same login you use for the app (Google, SSO or password). Full setup guide: [contentcamel.io/help/ai-assistants](https://www.contentcamel.io/help/ai-assistants/).

## Connect in Claude

1. In Claude, open **Customize → Connectors**.
2. Find **Content Camel** and click **Connect**.
3. Sign in with your Content Camel account and approve the permissions.

Not listed for you yet? Choose **Add custom connector**, name it Content Camel and paste this address:

```
https://mcp.contentcamel.io/mcp
```

On Claude Team or Enterprise, members click Request and the Owner enables Content Camel; then each member connects and signs in.

### Install the plugin (connector plus skills)

The plugin adds the connector and two skills (below). In Claude Code:

```
/plugin marketplace add Content-Camel/content-camel-for-claude
/plugin install content-camel@content-camel-for-claude
```

Or load a local copy: `claude --plugin-dir ./content-camel-for-claude`. Run `/mcp` to sign in to Content Camel.

## Connect in ChatGPT

The ChatGPT directory listing is on its way. Until then, if your ChatGPT plan allows developer mode, add a custom connector in ChatGPT's settings with the same address, `https://mcp.contentcamel.io/mcp`, and sign in with your Content Camel account.

## Connect in Cursor and VS Code

Cursor, in `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "content-camel": {
      "url": "https://mcp.contentcamel.io/mcp"
    }
  }
}
```

VS Code, in `.vscode/mcp.json`:

```json
{
  "servers": {
    "content-camel": {
      "type": "http",
      "url": "https://mcp.contentcamel.io/mcp"
    }
  }
}
```

The editor opens a browser window to sign in the first time a tool runs. No API key is needed.

## The skills

- **Send content after a call.** Give Claude your call notes or transcript, or just say "send them what I promised on the call". Claude finds what was promised, searches your library, shows you its picks and a short greeting, builds a prospect page once you approve, returns the link, and offers to check later who opened it.
- **Find the right content for a deal.** Describe a deal and Claude returns the 3 to 5 best assets from your library, one line each on why they fit, with share links, and offers to send them as a share link or a prospect page.

## What the connector can do

Read tools only look; write tools create something new in your Content Camel account. Nothing is ever edited or deleted.

| Tool | What it does | Type |
|---|---|---|
| Search the content library | Finds decks, case studies and other content by topic, with share links | Read |
| Ask the content library a question | Answers from your company's content and names the documents used | Read |
| Open one piece of content | Title, description, tags and share link for one asset | Read |
| List collections | Your collections and how many pieces each holds | Read |
| Open a collection | The pieces inside one collection | Read |
| List site templates | The page templates your marketers set up | Read |
| List the links I've shared | Your share links, newest first | Read |
| See who opened a link I shared | Visits, repeat visitors, pages viewed and when | Read |
| Check my Content Camel connection | Which account you're signed in as and what it can do | Read |
| Create a prospect site | Builds a page for one prospect and returns its link | Write |
| Create a personalized share link | A share link to one asset for one prospect | Write |
| Analytics overview (admins) | Team-wide content, sites and sharing activity | Read |
| Content performance (admins) | Which content got the most views and shares | Read |
| Site engagement (admins) | Which sites got the most visits and engagement | Read |
| Rep performance (admins) | How each rep is sharing and what engagement it earns | Read |

## What the assistant can and cannot change

- It sees only what you can see in Content Camel, with the permissions you approve when you connect. Admin-only reports stay admin-only.
- It can create prospect pages and share links, and only when you ask. Claude asks you to approve each of these before it runs. Anything it creates shows up in Content Camel under your name, where you can edit or remove it.
- It cannot upload, edit or delete content, change or delete existing pages, change settings, or send email or messages. Content Camel does not email your buyer; you send the link yourself.

## This plugin does not watch or record anyone

The plugin and its connector record nothing about anyone. Links and pages made through Claude are ordinary Content Camel share links, the same as ones made in the app. Two read-only tools, "See who opened a link I shared" and the admin-only "Rep performance", show the signed-in user reports that already exist in their Content Camel account, with that user's own permissions. Claude never sends a link or contacts anyone.

## Data and privacy

This plugin contains no code that runs on your computer. It declares one connection, to Content Camel's server at `https://mcp.contentcamel.io/mcp`. When you use a Content Camel tool, Claude sends that server your request (for example, your search words, or the prospect name and greeting for a new page), signed in as you through OAuth. Nothing is sent anywhere else. You can disconnect at any time in Content Camel under **Settings → Use in Claude & ChatGPT**, or from the assistant's list of connectors.

- Privacy policy: [contentcamel.io/privacy](https://www.contentcamel.io/privacy/)
- Support: [contentcamel.io/support](https://www.contentcamel.io/support/)

## Try asking

1. Find our case studies with real results I could send to a grocery chain.
2. What payback can a customer expect from us? Answer from our content and tell me which documents you used.
3. Build a prospect page for Acme Foods from the "Late-stage deals" collection, with a short greeting for their VP of Operations, and give me the link.
4. Which links have I shared, and has anyone opened them?
5. Which of our content gets opened most?

## What's in this repository

- `.claude-plugin/plugin.json`, `.mcp.json`, `skills/`: the Claude plugin.
- `.claude-plugin/marketplace.json`: lets Claude Code install the plugin from this repository.
- `server.json`: the connector's entry in the official MCP registry (`io.contentcamel/content-camel`).

The Content Camel server itself is hosted by Content Camel and is not part of this repository. Licensed under MIT; see [LICENSE](LICENSE).

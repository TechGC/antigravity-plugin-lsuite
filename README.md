# Lloyd by The L Suite

Lloyd is The L Suite's AI co-pilot for in-house counsel. It is designed to help in-house legal professionals, and those working under their supervision, understand how L Suite peers have handled similar situations, research legal questions and prepare draft contract redlines. It starts from your own positions, adds intelligence from L Suite peers, and links to the dated community threads, shared documents and recorded sessions each point draws on.

Lloyd is available to active members of [The L Suite](https://www.lsuite.co/).

**Lloyd is a peer intelligence and drafting tool, not a lawyer or a law firm.** It surfaces how L Suite peers have handled similar issues to inform your decision-making, curates responses from relevant legal resources, and prepares draft redlines for your final review. Its outputs are not legal advice, and using Lloyd does not create an attorney-client relationship with The Suite, Inc. (“The Suite” d/b/a The L Suite) or with any L Suite member.

## What's included

### Skills

| Skill | What it does |
| --- | --- |
| `/get-started` | Say "Set up Lloyd". Checks the connection, builds your profile, sets up your two L Suite briefs (For My Work and Help My Peers), which are saved on your computer and run when you ask, and runs the first one. Afterwards say "run my brief now" or "are my briefs up to date". |
| `/member-context` | Your Lloyd profile: role, company, usual side, risk appetite and approval levels. Saved on your computer at `~/.lloyd/member-profile.md`. Say "show my Lloyd profile" or "forget my Lloyd profile". |
| `/in-house-answer` | Helps you work through a legal or legal-ops question the way a deputy GC briefs their GC: your position first, then how peers have handled it, then a summary of the relevant law and its status, with sources for you to verify. Also prepares a first-pass NDA review and a draft negotiation playbook. |
| `/redline` | Draft tracked-change markup of a .docx from your side: a few surgical edits, a short reason on each that the other side can accept, internal notes in separate comments, and a clean copy for sending. Handles their markup of your paper too. Needs Python 3 with lxml. |

A skill produces a draft for your review. Points that call for extra attention or a judgment call are flagged as **decision points**, and outputs end with **open questions to confirm**, each addressed to the person who owns the answer.

### Rules

`rules/AGENTS.md` is on while the plugin is enabled and instructs Lloyd as follows:
- Input and drafts only: Lloyd's responses and drafts are for you to review and act on. It is designed not to file, send or transfer anything to third parties, other than the posts and reports you approve (see below).
- Problem reports ask first: Lloyd shows you the report text and sends it only after you say yes.
- Posting asks you first: Lloyd can draft a question or reply for The L Suite community in the L Suite platform, but it shows you the text and where it will go, and posts only after you say yes.

These rules guide how the AI model behaves, but AI output may still be wrong or incomplete. Use your professional judgment and review every response, draft and post before you rely on it or approve it.

### MCP server

The plugin connects to the Lloyd MCP server at `https://api.techgc.co/api/mcp/lloyd/` (Streamable HTTP) and turns on nine tools: six that only read, and three that write.

**Read tools** (look things up; they change nothing):

| Tool | What it does |
| --- | --- |
| `get_started` | Set-up and the L Suite brief texts (rolling out; may not be on for every account yet). |
| `get_peer_insights` | A peer answer with sources, for in-house counsel. |
| `search_community` | Searches community threads, shared documents, event pages, recorded sessions and transcripts. |
| `read_source` | Reads the full text behind a result's link. |
| `read_document` | Reads a whole shared document. |
| `find_vendors` | Outside counsel, software and service-provider recommendations from The L Suite members. These are peer recommendations, not endorsements by The Suite. |

**Write tools** (send something out):

| Tool | What it does |
| --- | --- |
| `post_thread` | Posts a new question to your L Suite peer network, in your name. |
| `post_reply` | Posts a reply to an existing community thread, in your name. |
| `submit_feedback` | Sends the L Suite team a short report when a Lloyd tool fails or gives an unusable answer. Lloyd shows you the text and asks first, sends it only if you say yes, and is designed to leave out your confidential content. |

**Posting asks you first.** Posts go live within seconds, other members are emailed about them, and only the L Suite team can take one down. Lloyd finishes its response or redline first, then offers a post only when it helps the L Suite community (for example, when no peer answer was found). It shows you the proposed text, who it posts as and where it goes, and posts only after you reply "Publish post". It does not post on your behalf on its own, and it is designed to leave out confidential details, counterparty names and client data unless you wrote them into the text yourself. You are responsible for what you approve, and posts are subject to your L Suite membership terms.

**Problem reports ask first too.** If a Lloyd tool fails, Lloyd finishes your work, then shows you the short report it would send to the L Suite team and asks whether to send it. It sends only if you say yes. If you say no, nothing is sent to the L Suite team and the work carries on. The report is designed to leave out your confidential content.

**Your account needs posting turned on.** The two posting tools only show up if posting is switched on for your L Suite account. If it isn't, Lloyd works as before with the read tools, and can still draft a post for you to paste into the community yourself.

## Setup

1. Install the plugin.
   - **Antigravity app**: click **Plugins** in the left sidebar (Google's docs and older versions of the app call it **Customizations**), open the **Marketplace** tab, find **Lloyd by The L Suite** and click **Add**.
   - **Antigravity CLI**: `agy plugin install lloyd@antigravity-plugins-partners` once it is listed, or `agy plugin install <path-to-this-folder>` from a local copy.
2. Sign in to The L Suite. In the app, click **Authenticate** next to Lloyd under Plugins > Installed. In the Antigravity CLI, choose **Sign in** under `/plugin` > **Installed**, or run `/mcp` and choose **Authenticate**. See [Authentication](#authentication) below.
3. Start a chat and type **Set up Lloyd**.
4. For redlines, make sure Python 3 and lxml are available (`pip install lxml`).

### Good to know

- **Permission prompts.** The first time each Lloyd tool runs, Antigravity asks your permission. That is normal. Choose **Always allow in this conversation** if you don't want to be asked again in that chat. Lloyd's read tools only read from The L Suite. The posting and report tools ask your permission here too, on top of Lloyd asking you to approve the exact post or report.
- **Briefs run when you ask.** Antigravity has no scheduler today, so your two weekly briefs (For My Work and Help My Peers) are saved on your computer instead of running on their own. Say "run my brief now" or "run Help My Peers" whenever you want one. If your Antigravity gains a scheduling tool, Lloyd will use it.

## Authentication

Lloyd signs you in with your L Suite account in your browser. There is **no API key or token to paste**.

1. Usually, the first time Lloyd connects, Antigravity opens The L Suite sign-in page in your browser. Sign in with your L Suite account and approve access.
2. If that doesn't happen, or Lloyd shows **MCP error** or **Auth Needed**: go to **Plugins > Installed** (Customizations > Installed in Google's docs), open **Lloyd by The L Suite** (or use the **⋮** menu next to it), and under **MCP Servers** click **Authenticate** next to the Lloyd server (`lloyd_lsuite`). Sign in to The L Suite in your browser, copy the authorization code it shows, paste it into **Enter authorization code** and click **Submit**. Lloyd reconnects on its own.
3. In the Antigravity CLI, either run `/plugin`, open the **Installed** tab, select **Lloyd by The L Suite** and choose **Sign in**, or run `/mcp`, select the Lloyd server (`lloyd_lsuite`, marked `[Auth Needed]`) and choose **Authenticate**. Your browser opens The L Suite sign-in page.

- **Server name.** Antigravity puts the plugin name in front of a plugin's MCP server name. Lloyd's server is called `lsuite` in the plugin's configuration and shows up as `lloyd_lsuite` in Plugins > Installed, in `/mcp` and in permission prompts.
- **Membership.** Access requires an **active L Suite membership**. If sign-in works but Lloyd then refuses the connection, the account does not have an active membership.
- **Posting setting.** The two posting tools (new thread and reply) only appear if posting is turned on for your L Suite account. Ask The L Suite team to turn it on.
- **Staying signed in.** Antigravity remembers your sign-in, including across plugin updates, and refreshes it automatically. To switch accounts, sign out of The L Suite in your browser, then click **Authenticate** again and sign in with the other account.
- **Under the hood.** OAuth 2.1 with PKCE. Antigravity registers itself with The L Suite's sign-in server (braintrust.lsuite.co) automatically.

## Where things are saved

- Your profile: `~/.lloyd/member-profile.md`. Lloyd writes this file on your computer. The plugin does not upload it and has no tool that stores it on L Suite servers. Lloyd reads it in your Antigravity chats, so Google processes it as part of those conversations, and general details from it (such as your jurisdiction or side) can shape what Lloyd asks The L Suite. Say "forget my Lloyd profile" to delete it.
- Your briefs: if your Antigravity surface has no scheduling tool, the brief texts are saved as `~/.lloyd/briefs/for-my-work.md` and `~/.lloyd/briefs/help-my-peers.md` and run when you ask.
- Redlines: new files next to the original ("<name> - redline.docx" and "<name> - for sending.docx"). The original is never changed.

## Troubleshooting

| Symptom | What it means |
| --- | --- |
| **MCP error** next to Lloyd in Plugins > Installed | Lloyd needs you to sign in. Use **Authenticate** under MCP Servers (see Authentication). |
| "I can't reach Lloyd in this chat" | Turn the plugin on and sign in, then say "connected". Or say "continue without Lloyd". |
| Connected, then refused | The account is not an active L Suite member. |
| `Unknown tool` for `get_started` | Set-up is not yet on for your account. The other tools still work. |
| Lloyd offers a draft but can't post it | Posting is not turned on for your account. Paste the draft into the community yourself, or ask The L Suite team to turn posting on. |

## Support

Contact The L Suite team through [lsuite.co](https://www.lsuite.co/).

## Terms and legal notices

- **Not legal advice.** Lloyd and this plugin provide research and drafting support. Outputs are drafts for review by a qualified legal professional. They may be incomplete or out of date and are not legal advice. Check cited sources and the current status of any law before relying on it. You remain responsible for your own professional judgment.
- **Lloyd service terms.** Access to Lloyd and to L Suite community content is governed by your L Suite membership agreement and the terms that apply to your account, not by the plugin license.
- **Community content.** Peer insights, threads, documents and recordings you reach through Lloyd are shared by The L Suite or L Suite members for members' use. They remain subject to the confidentiality terms of your membership, so use and share them only as those terms allow.
- **Your data.** The Suite processes the requests you send to Lloyd under its Privacy Policy. Your Antigravity conversations, including any documents you open there, are processed by Google under Google's terms, not The Suite's.
- **Third-party software.** Antigravity is provided by Google. Python, lxml and other tools you install are provided by their owners under their own licenses.
- **Trademarks.** Lloyd, The L Suite, The Suite and the Lloyd logo are trademarks of The Suite, Inc. The plugin license does not grant any right to use them. See [NOTICE](NOTICE).

## License

The plugin files in this repository (skill instructions, rules and configuration) are licensed under the Apache License, Version 2.0 (Apache-2.0). The Lloyd logo is not licensed under the Apache License; all rights reserved. Copyright 2026 The Suite, Inc. See [LICENSE](LICENSE) for the license text and [NOTICE](NOTICE) for attribution and trademark terms.

The Apache license covers only these plugin files. It does not grant access to the Lloyd service, L Suite community content or your account, which require an active L Suite membership and are governed by your membership terms. The hosted Lloyd service is a commercial service.

Contributions to this repository are licensed under Apache-2.0, as provided in section 5 of the license.

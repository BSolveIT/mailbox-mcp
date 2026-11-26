# Mailbox MCP

**Give your AI access to the mailbox you already own.** Mailbox MCP is a hosted remote MCP server that connects Copilot in VS Code, Claude, ChatGPT, Cursor and any other MCP client to your real email, calendar and contacts. It works with Microsoft 365, Outlook.com and Hotmail, Gmail and Google Workspace, iCloud Mail, Yahoo Mail and any IMAP mailbox on your own domain.

Nothing is migrated and no copy of your mail is kept. Your AI works on the mailbox itself, and the mailbox looks exactly as if you had done the work yourself in Outlook or webmail: reading never marks a message as read, a sent message is filed in Sent once, a delete goes to Trash, and a draft lands in Drafts where your own mail program can open and edit it.

- Website: https://mailbox-mcp.com
- Server URL: `https://mcp.mailbox-mcp.com/db/mcp` (Streamable HTTP)
- MCP Registry name: `com.mailbox-mcp/mailbox-mcp`

This repository holds this description only. The server is hosted, so there is nothing to install or run.

## Connect it in VS Code

1. With Copilot selected, run **Chat: Open Customizations** from the Command Palette and select **MCP Servers**.
2. Select **Add Server (+)**, choose **HTTP**, enter `https://mcp.mailbox-mcp.com/db/mcp` and give it a server ID such as `workMail`.
3. Choose **Global**, then **Copilot Global**. To share it with one workspace instead, put it in `.mcp.json` at the workspace root:

```json
{
  "mcpServers": {
    "workMail": {
      "type": "http",
      "url": "https://mcp.mailbox-mcp.com/db/mcp",
      "tools": ["*"]
    }
  }
}
```

4. Sign in when VS Code asks. There is no API key or token to paste: VS Code registers itself through OAuth 2.1 and sends you to the Mailbox MCP sign-in, where you choose the mailbox and what Copilot may do with it.

Then ask for something only your mailbox can answer, such as "What came in from clients today, and who is still waiting on a reply from me?"

Full guide: https://mailbox-mcp.com/docs/vs-code/

## Other AI apps

The same server URL works in every MCP client that supports remote servers with OAuth. Step-by-step guides:

- Claude: https://mailbox-mcp.com/docs/claude-ai/
- Claude Code: https://mailbox-mcp.com/docs/claude-code/
- ChatGPT: https://mailbox-mcp.com/docs/chatgpt/
- Cursor: https://mailbox-mcp.com/docs/cursor/
- Every guide: https://mailbox-mcp.com/docs/

## What your AI can do with it

**Email.** Catch up on what came in, see who is waiting on a reply and which of your own emails nobody has answered, search across folders, and read a message or a whole thread. It can also send, reply and forward as you or any of your aliases. Drafts are saved as properly threaded replies for you to check first. It files, flags, archives and reports junk, and opens attachments: PDF, Word and spreadsheet files are read as text, and photos as pictures. After a send, it can check whether a message bounced or was opened.

**Calendar.** Read and search events, check free/busy, find meeting times, book and move your own time, invite people, answer or decline invitations, propose a new time, and set the out-of-office reply. Works with Microsoft 365 and Google calendars, and any CalDAV calendar.

**Contacts.** Find a contact, open a full card, and create, update or delete contacts. Works with Outlook contacts on Microsoft 365 and any CardDAV address book.

**Teams.** Shared mailboxes can be claimed, released and assigned between people, and a draft can be held for someone else's approval before it is sent.

A fully connected Microsoft 365 mailbox gets up to 69 tools. Calendar and contact tools appear only on a mailbox whose calendar or address book is connected. Every tool is listed at https://mailbox-mcp.com/tools/

## You stay in control

- **Permission levels per connection:** Read only, Draft and file, or Send and delete, chosen when you sign in and changeable at any time in the control panel.
- **OAuth 2.1** with dynamic client registration and PKCE. Mailbox passwords are envelope-encrypted on the server and are never given to the AI app.
- **No mail content is stored.** Each request reads the mailbox live.
- Microsoft 365 sign-in comes from a Microsoft verified publisher, and the company behind it holds Cyber Essentials certification.

Security: https://mailbox-mcp.com/security/ and privacy policy: https://mailbox-mcp.com/privacy/

## Pricing

Every mailbox can use it free, with 5 calls a day. Pro is £34.99 + VAT a mailbox a year, for 1,000 calls a day, with higher daily allowances available. Details: https://mailbox-mcp.com/pricing/

## Support

Email support@mailbox-mcp.com or use https://mailbox-mcp.com/support/

Mailbox MCP is a trading name of BSolve IT Limited, registered in England and Wales, company number 04607330.

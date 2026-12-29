# Zapi for Claude Code

Connects Claude Code to the WhatsApp Business numbers of your company on [Zapi](https://zapi.tec.br).
After installing, you can ask Claude Code things like "list my numbers", "what did customers ask today?"
or "send the approved order_ready template to this contact".

## What it does

The plugin adds a single remote MCP server, `https://zapi.tec.br/mcp`. It runs no local code, installs no
packages and stores nothing on your machine. Its tools let Claude:

- list your connected numbers and search their received and sent messages;
- send text messages, interactive messages with buttons, and approved templates;
- list and create message templates (Meta reviews new templates);
- list imported WhatsApp groups and search their messages;
- list, inspect, configure and disable webhook URLs (signing secrets stay in the Zapi dashboard).

Tools that send messages or change webhooks are marked as such, so Claude Code asks before using them.

## Install

```
/plugin marketplace add todasessascoisas/zapi-claude-plugin
/plugin install zapi@zapi
```

Then run `/mcp`, choose **zapi** and sign in. A browser window opens on Zapi, where you pick which
accounts Claude Code may use. You need a Zapi account with at least one connected number.

## Data and privacy

Claude Code talks directly to Zapi over HTTPS with an OAuth token you can revoke at any time under
**Meu acesso** in Zapi. Only the data your requests ask for is returned. See the
[privacy policy](https://zapi.tec.br/politica-de-privacidade) and [terms of use](https://zapi.tec.br/termos-de-uso).

## Support

Email suporte@zapi.tec.br (see https://zapi.tec.br/suporte). Requests about personal data go to privacidade@zapi.tec.br.

## License

The configuration files and text in this repository are under the [MIT license](LICENSE). The Zapi name and
logo, including `.claude-plugin/icon.png`, are trademarks of Todas Essas Coisas Tecnologia LTDA and are not
covered by that license.

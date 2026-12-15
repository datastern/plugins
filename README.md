# DataStern

The law in force, inside the AI assistant you already use. Ask in your own words: your assistant finds the exact provision, quotes it from the official text and links to the official source. DataStern hands your assistant source texts, not legal opinions.

DataStern is built for the law of the EU and its member states. Available today: **Austrian federal law** and the **state law of all nine Austrian states**, from the Rechtsinformationssystem (RIS), in the version in force today. What is available is listed on [datastern.eu/explore](https://www.datastern.eu/explore).

## Connect

DataStern is a remote MCP server. There is no software to install and no key to copy.

1. [Create a DataStern account](https://www.datastern.eu/sign-up). It is free during the beta.
2. Connect the law you need on its page in [Knowledge bases](https://www.datastern.eu/explore), for example Austrian federal law.
3. Add `https://www.datastern.eu/mcp` to your assistant (MCP, Streamable HTTP). It opens the browser and you sign in with your DataStern account (OAuth).

Step-by-step guides for Claude, ChatGPT, Mistral Vibe, Langdock and Antigravity: [datastern.eu/integrations](https://www.datastern.eu/integrations).

## Plugins in this repository

A plugin adds the server address and instructions for answering legal questions. It runs no code on your computer.

| Plugin    | For                                             | Folder                                                         |
| --------- | ----------------------------------------------- | -------------------------------------------------------------- |
| DataStern | Claude (claude.ai, Claude Desktop, Claude Code) | [plugins/claude/datastern](plugins/claude/datastern)           |
| DataStern | ChatGPT                                         | [plugins/chatgpt/datastern](plugins/chatgpt/datastern)         |
| DataStern | Antigravity                                     | [plugins/antigravity/datastern](plugins/antigravity/datastern) |

### Claude Code

```
/plugin marketplace add datastern/plugins
/plugin install datastern@datastern
```

On claude.ai and Claude Desktop, find DataStern in the Claude directory, or follow the [guide](https://www.datastern.eu/connect/claude).

### ChatGPT

DataStern isn't in ChatGPT's plugin directory yet. Add `https://www.datastern.eu/mcp` as a custom MCP server and sign in, as the [guide](https://www.datastern.eu/connect/chatgpt) shows. The folder [plugins/chatgpt/datastern](plugins/chatgpt/datastern) is the package for the directory listing.

### Antigravity

Add the folder [plugins/antigravity/datastern](plugins/antigravity/datastern) as a plugin in Antigravity, or add the server to its MCP configuration, as the [guide](https://www.datastern.eu/connect/antigravity) shows.

### Any other MCP client

Add `https://www.datastern.eu/mcp` as a remote MCP server (Streamable HTTP). The client needs to support sign-in with OAuth.

Each plugin's README says what it sends to DataStern and how to revoke access. See also the [privacy policy](https://www.datastern.eu/privacy).

## Licence

The files in this repository are licensed under the [Apache License 2.0](LICENSE), copyright 2026 DataStern. The licence covers these files only. It grants no right to use the DataStern name or logo, and no access to the DataStern service, which needs a DataStern account and is provided under its [terms](https://www.datastern.eu/terms).

The law texts DataStern serves come from the Rechtsinformationssystem des Bundes ([RIS](https://www.ris.bka.gv.at)), Bundeskanzleramt, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). DataStern converts them to plain text and splits them into provisions for search. The consolidated texts in RIS are for information; the authentic publication is the Bundesgesetzblatt.

Claude, ChatGPT, Mistral Vibe, Langdock and Antigravity are trademarks of their owners. DataStern is not affiliated with them.

DataStern provides source texts to help you, and you make the decision. Check the original text and date before relying on an answer. This isn't legal advice.

[Imprint](https://www.datastern.eu/imprint) · [Terms](https://www.datastern.eu/terms) · [Privacy](https://www.datastern.eu/privacy)

# DataStern for ChatGPT

Understand a legal question with ChatGPT, using the official text. DataStern gives ChatGPT the wording of the law in force today and a link to the original, so you can check each answer yourself. It currently holds Austrian federal law and the state law of all nine Austrian states (Länder) from the official Legal Information System (RIS).

## Use it

DataStern isn't in ChatGPT's plugin directory yet. Until it is, add it in ChatGPT as a custom MCP server with the address `https://www.datastern.eu/mcp`: open Plugins, choose Add, then Add custom MCP server, and sign in with your DataStern account when ChatGPT asks. The [step-by-step guide](https://www.datastern.eu/connect/chatgpt) shows each screen. Connect a knowledge base in [DataStern](https://www.datastern.eu/explore), then ask in your own words, for example "How many days of paid holiday does an employee in Austria get per year?" In a new chat, type @DataStern and pick it from the list, or ChatGPT may search the web instead.

The plugin has one skill, **legal-question**: it finds the provision in force, federal or state, and answers with the provision, its date and a link. All DataStern tools only read; they can't change anything in your account or anywhere else.

## Data

When ChatGPT uses DataStern, it sends your search words, or the act, provision and date, to `https://www.datastern.eu/mcp`. DataStern records each call for limits and usage, as described in its [privacy policy](https://www.datastern.eu/privacy). You can revoke access in your DataStern account at any time.

## Limits

DataStern provides source texts to help you, and you make the decision. Check the original text and date before relying on an answer. This isn't legal advice.

## Licence

The files in this plugin are licensed under the [Apache License 2.0](LICENSE), copyright 2026 DataStern. The licence covers these files only. It grants no right to use the DataStern name or logo, and no access to the DataStern service, which needs a DataStern account and is provided under its [terms](https://www.datastern.eu/terms). The law texts DataStern serves come from the Austrian Legal Information System (RIS) under CC BY 4.0.

## Support

Something not working? See the [guide](https://www.datastern.eu/connect/chatgpt) or write to the address in its [Support](https://www.datastern.eu/connect/chatgpt#support) section. Also see [terms](https://www.datastern.eu/terms) and [privacy](https://www.datastern.eu/privacy).

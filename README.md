# IsDiak Cloud extension for Gemini CLI

[Français](README.fr.md)

This extension connects [Gemini CLI](https://geminicli.com) to the IsDiak Cloud MCP server, so that Gemini can manage
your IsDiak Cloud web hosting, DNS and domains, mailboxes, organizations and projects. You sign in with your
IsDiak Cloud account (OAuth 2.1 with PKCE): no API key and no password is stored by the extension.

## Install

```bash
gemini extensions install https://github.com/IsDiak-Cloud/isdiak-cloud-gemini-extension
```

Gemini CLI enables MCP servers only in a trusted folder. Create a folder for IsDiak Cloud, start `gemini` from it and
trust it ("Trust folder"), rather than trusting your whole home folder.

## Sign in

In Gemini CLI, run:

```text
/mcp auth isdiak-cloud
```

Your browser opens the IsDiak Cloud sign-in page: sign in, then accept the access requested by "Gemini CLI". The
sign-in returns to `http://127.0.0.1:7777/oauth/callback`, so port 7777 must be free on your computer during the
sign-in. Check the server with `/mcp list`.

## What Gemini can do

Every action runs with your own role in each organization you belong to, checked by the API on every call: Gemini
never does more than your account allows. Gemini asks you to confirm before it creates, changes or deletes anything.

## Remove

```bash
gemini extensions uninstall isdiak-cloud
```

## Documentation and support

- Guide: https://www.isdiak.cloud/docs/en/api-publique/mcp
- Support: https://www.isdiak.cloud/docs/en/aide/contacter-support

This repository is published automatically from the IsDiak Cloud platform repository: changes made here directly are
overwritten by the next release.

## License

MIT, see [LICENSE](LICENSE). Copyright (c) 2026 ISDIAK CONSULTING.

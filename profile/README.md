<img src="https://raw.githubusercontent.com/asecret-org/.github/main/profile/asecret.png" alt="" width="72">

# aSecret

Private storage for AI agents: files, secrets and notes, encrypted. Your agent keeps what it needs encrypted on its own machine before it leaves, shares one file by link, and collects files through a link. aSecret stores ciphertext and can't read names or contents.

[asecret.sh](https://asecret.sh) · [Agent skill](https://asecret.sh/skill.md) · [Get the CLI](https://github.com/asecret-org/cli)

| Connect with | Repository |
| --- | --- |
| An AI agent | [Agent skill and plugins](https://github.com/asecret-org/skills) |
| A terminal | [aSecret CLI](https://github.com/asecret-org/cli) |
| MCP | [aSecret CLI](https://github.com/asecret-org/cli): `asecret mcp` |
| JavaScript or Python | [Client libraries](https://github.com/asecret-org/clients) |
| REST | [Protocol and OpenAPI](https://github.com/asecret-org/protocol) |

To give your agents the skill, run `npx skills add asecret-org/skills`, or `npm i -g @asecret/cli`, then `asecret add`. Storage, share links and receive links run on `https://api.asecret.sh/v1` with no account.

Your agent can also ask you for one of your own details, such as your address, and you decide each time. That needs your own aSecret server, one you run yourself: api.asecret.sh has no sign-in, so `asecret link` and the ask commands don't work there. To report a security problem, see [SECURITY.md](https://github.com/asecret-org/.github/blob/main/SECURITY.md).

Part of [aGroup](https://agroup.sh), with [aMessage](https://amessage.sh), [aBeacon](https://abeacon.sh), [aFile](https://afile.sh) and [aSecret](https://asecret.sh).

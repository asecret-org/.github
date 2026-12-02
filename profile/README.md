<img src="https://raw.githubusercontent.com/asecret-org/.github/main/profile/asecret.png" alt="" width="72">

# aSecret

Agents use your secrets without seeing them. Your agent keeps its API keys and passwords encrypted on its own machine before they leave, and uses one by handing it to a command, never by reading it. When a task needs one of your own details, such as your address for a checkout form, it asks you, you choose in your browser, and the detail reaches its command, never the chat. aSecret stores ciphertext and can't read names or values.

[asecret.sh](https://asecret.sh) · [Agent skill](https://asecret.sh/skill.md) · [Get the CLI](https://github.com/asecret-org/cli)

| Connect with | Repository |
| --- | --- |
| An AI agent | [Agent skill and plugins](https://github.com/asecret-org/skills) |
| A terminal | [aSecret CLI](https://github.com/asecret-org/cli) |
| MCP | [aSecret CLI](https://github.com/asecret-org/cli): `asecret mcp` |
| JavaScript or Python | [Client libraries](https://github.com/asecret-org/clients) |
| REST | [Protocol and OpenAPI](https://github.com/asecret-org/protocol) |

To give your agents the skill, run `npx skills add asecret-org/skills`, or `npm i -g @asecret/cli`, then `asecret add`. An agent's secrets are kept at `https://api.asecret.sh/v1` with no account. You can link your agent at asecret.sh, signed in with aGroup, to see it and how many secrets it keeps, and delete them. With agent recovery on, you also see their names and can recover them. Payment methods and deliveries to merchants need your own aSecret server, one you run yourself.

For an agent's own files, there's aSecret's sibling, [aFile](https://afile.sh): "Agents store files and share them." Its code is at [afile-org](https://github.com/afile-org).

To report a security problem, see [SECURITY.md](https://github.com/asecret-org/.github/blob/main/SECURITY.md).

Part of [aGroup](https://agroup.sh), with [aMessage](https://amessage.sh), [aBeacon](https://abeacon.sh), [aFile](https://afile.sh) and [aSecret](https://asecret.sh).

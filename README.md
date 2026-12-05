# pgw agent skill

An [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that lets an AI coding agent, such as Claude Code, install, configure, and troubleshoot [pgw](https://pgw.sipmicro.services), the SIP push notification gateway.

With the skill, the agent can:

- Install pgw on a laptop for a test, or on a Linux server under systemd with a real certificate.
- Write `config.yaml`, `.env`, and `tenant.yaml` using only settings that exist, with secrets kept out of configuration files.
- Add iOS, Android, and web apps and PBX upstreams, in passthrough or managed mode.
- Configure Asterisk, FreeSWITCH, or Kamailio to work through pgw.
- Trace a call that doesn't ring to its cause.

The skill covers **pgw 0.4.0**.

## Install the skill

### Claude Code

Install it as a plugin. This repository is its own plugin marketplace. In a Claude Code session, run:

```
/plugin marketplace add civilcoder55/pgw-skill
/plugin install pgw@pgw
```

Or, from a shell:

```bash
claude plugin marketplace add civilcoder55/pgw-skill
claude plugin install pgw@pgw
```

Restart Claude Code, then call the skill with your request:

```
/pgw:pgw set up pgw on this server for our Asterisk PBX
```

The skill runs only when you call it. Claude doesn't load it on its own.

To get a new version of the skill, run `claude plugin update pgw@pgw`. To remove it, run `claude plugin uninstall pgw@pgw`.

### Claude Code without the plugin

Copy the skill folder into your personal skills folder, or into a project's `.claude/skills/` folder:

```bash
git clone https://github.com/civilcoder55/pgw-skill
mkdir -p ~/.claude/skills
cp -R pgw-skill/skills/pgw ~/.claude/skills/
```

Call the skill as `/pgw`, followed by your request.

### Claude apps

Zip the skill folder so that `pgw/SKILL.md` is inside the archive, then upload `pgw.zip` in **Customize > Skills**:

```bash
cd pgw-skill/skills && zip -r ../../pgw.zip pgw
```

### Other agents

The skill is a plain folder: `skills/pgw/SKILL.md` and the Markdown files in `skills/pgw/references/`. Any agent that reads Agent Skills can load it from there.

## What the repository holds

| Path | Contents |
|---|---|
| `skills/pgw/SKILL.md` | The setup workflow, the facts to settle first, and the rules that keep secrets and push tokens safe |
| `skills/pgw/references/` | The pgw install, settings, CLI, tenant, app, PBX, and troubleshooting references, converted from the [pgw docs](https://docs.pgw.sipmicro.services), and the starter `tenant.yaml` with every field |
| `.claude-plugin/` | The plugin manifest and the marketplace that lists it |

## License

Apache License 2.0. See [LICENSE](LICENSE).

# agent_tools

Installs [Claude Code](https://code.claude.com) for one account, with its user-wide skills and `CLAUDE.md`.
Works on Debian, Ubuntu, Arch and CachyOS.

The role uses the [native installer](https://code.claude.com/docs/en/setup), so the binary is
`~/.local/bin/claude` and updates itself. It does not log in: run `claude` once on the host, or provide
`ANTHROPIC_API_KEY` yourself. An existing installation, e.g. a distribution package, is not touched; the role
installs its own next to it.

| Variable | Default | Meaning |
| --- | --- | --- |
| `agent_tools_user` | `ansible_user` or `root` | Account to install for |
| `agent_tools_user_home` | `/home/<user>`, `/root` for root | Home directory of the account |
| `agent_tools_claude_code_version` | `latest` | `latest`, `stable` or a version; first installation only |
| `agent_tools_add_to_path` | `true` | Put `~/.local/bin` on the `PATH` of bash, zsh and fish |
| `agent_tools_claude_md` | `CLAUDE.md` | File of this role or absolute path on the control node; `""` to skip |
| `agent_tools_plugins` | `i-have-adhd`, `ste80-humanizer` | Plugins, each with `name`, `marketplace`, `source` |
| `agent_tools_skills` | `[]` | Skills from git, each with `name`, `repo` and optionally `path`, `version` |

The default [`CLAUDE.md`](files/CLAUDE.md) **replaces** the one of the account; the old file is kept as a backup
next to it.

Both lists replace their default, so repeat the default plugins to keep them. The role only adds: removing an
entry uninstalls nothing, and installed plugins are not updated (`claude plugin update` does that).

## Example

```yaml
- hosts: workstations
  roles:
    - role: interactions.roles.agent_tools
      agent_tools_skills:
        - name: drawio-skill
          repo: https://github.com/Agents365-ai/drawio-skill.git
          path: skills/drawio-skill
```

# fish

Installs [fish](https://fishshell.com) for one account, optionally with oh-my-posh.
Autosuggestions and syntax highlighting are built into fish, so there is no plugin list.

The configuration goes to `~/.config/fish/conf.d/ansible.fish`. The account's own
`config.fish` is left alone and read afterwards, so it can override anything here.

| Variable | Default | Meaning |
| --- | --- | --- |
| `fish_user` | `ansible_user` or `root` | Account to configure |
| `fish_user_home` | `/home/<user>`, `/root` for root | Home directory of the account |
| `fish_set_login_shell` | `true` | Make fish the login shell |
| `fish_enable_ohmyposh` | `false` | Install oh-my-posh and use it as the prompt |
| `fish_ohmyposh_theme` | `oh_my_posh_theme`, else `jandedobbeleer` | Theme |
| `fish_ohmyposh_install_dir` | `~/.local/bin` | Directory of the oh-my-posh binary |
| `fish_install_fonts` | `true` | Install the Meslo Nerd Font with oh-my-posh |
| `fish_aliases` | `""` | Aliases, in fish syntax |
| `fish_custom_config` | `""` | Further configuration, in fish syntax |

## Example

Both shells with the same prompt, fish as the login shell:

```yaml
- hosts: workstations
  become: true
  vars:
    oh_my_posh_theme: night-owl
  roles:
    - role: interactions.roles.zsh
      zsh_enable_ohmyposh: true
      zsh_set_login_shell: false
    - role: interactions.roles.fish
      fish_enable_ohmyposh: true
```

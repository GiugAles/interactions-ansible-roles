# oh_my_posh

Installs [oh-my-posh](https://ohmyposh.dev) and the Meslo Nerd Font for one account.
It does not touch any shell configuration: the `zsh` and `fish` roles include it and
add the prompt to their own files.

| Variable | Default | Meaning |
| --- | --- | --- |
| `oh_my_posh_user` | `ansible_user` or `root` | Account to install it for |
| `oh_my_posh_user_home` | `/home/<user>`, `/root` for root | Home directory of the account |
| `oh_my_posh_install_dir` | `~/.local/bin` | Directory of the binary |
| `oh_my_posh_install_fonts` | `true` | Install the Meslo Nerd Font |

`oh_my_posh_theme` is not used here. It is the shared default of `zsh_ohmyposh_theme`
and `fish_ohmyposh_theme`, so one line in `group_vars` sets the theme of both shells.

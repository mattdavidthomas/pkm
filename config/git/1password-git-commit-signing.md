Generate signing snippet via 1Password -> Developer -> SSH Agent -> Keys/Select Signing Key -> Configure Git Commit Signing

Copy everything **except `[gpg "ssh"]`** line into `.gitconfig` (`~/.config` for global use)

If using on a remote host, set `ForwardAgent yes` in `~/.ssh/config`
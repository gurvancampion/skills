# Installing and configuring Himalaya

## Install

```bash
mkdir -p ~/.local/share/himalaya
curl -fsSL -o ~/.local/share/himalaya/install.sh https://raw.githubusercontent.com/pimalaya/himalaya/master/install.sh &&
PREFIX=~/.local sh ~/.local/share/himalaya/install.sh
```

Or `brew install himalaya`, or `cargo install himalaya --locked`.

## Accounts

The file is `~/.config/himalaya/config.toml`. One table for each account, and only one with `default = true`:

```toml
[accounts.work]
default = true
email = "you@example.com"
display-name = "Your Name"

imap.server = "imaps://imap.example.com:993"
imap.sasl.plain.username = "you@example.com"
imap.sasl.plain.password.command = "pass show email/work"

smtp.server = "smtps://smtp.example.com:465"
smtp.sasl.plain.username = "you@example.com"
smtp.sasl.plain.password.command = "pass show email/work"
```

- `password.command` runs a command that prints the password, such as a password manager. The user stores the password there themselves. Never ask for it in the chat, and do not write it into the file.
- For STARTTLS use `smtp://smtp.example.com:587` and add `smtp.starttls = true`.
- An unknown key stops Himalaya from starting. The error names the key and its line.
- Version 1 settings (`backend.type`, `message.send.backend`, `folder.aliases`) are refused. A version 2 file mostly works: see [MIGRATION.md](https://github.com/pimalaya/himalaya/blob/master/MIGRATION.md).

Check it with `himalaya account check -a work`, then `himalaya envelope list -a work -s 3`.

## Gmail

Gmail needs an app password when two-step verification is on: <https://myaccount.google.com/apppasswords>.

```toml
imap.server = "imaps://imap.gmail.com:993"
smtp.server = "smtps://smtp.gmail.com:465"

mailbox.alias.sent = "[Gmail]/Sent Mail"
mailbox.alias.drafts = "[Gmail]/Drafts"
mailbox.alias.trash = "[Gmail]/Trash"
message.send.save-copy = false
```

Gmail keeps a copy of each sent mail by itself, so `save-copy = false` avoids a second one. The names depend on the language of the account: take them from `himalaya mailbox list`.

## iCloud

`imaps://imap.mail.me.com:993`, and `smtp://smtp.mail.me.com:587` with `smtp.starttls = true`. It needs an app-specific password from <https://account.apple.com>, and `mailbox.alias.sent = "Sent Messages"`.

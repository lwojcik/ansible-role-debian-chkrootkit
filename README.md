# lwojcik.debian_chkrootkit

[![CircleCI](https://dl.circleci.com/status-badge/img/circleci/V1dwBRtheV4cbV1fcyMadH/5tj7nBZKm5Hd3QB3ELXWao/tree/main.svg?style=shield)](https://dl.circleci.com/status-badge/redirect/circleci/V1dwBRtheV4cbV1fcyMadH/5tj7nBZKm5Hd3QB3ELXWao/tree/main)

Debian already scans your system for rootkits every day with [chkrootkit](https://www.chkrootkit.org/) and mails you what changed. This role makes that work on a server with a minimal mail setup, and lets you choose the schedule, the recipient and the command that sends the report.

Supported and tested: Debian 13 (trixie), ansible-core 2.21 or newer.

## Install

In `requirements.yml`:

```yaml
roles:
  - name: lwojcik.debian_chkrootkit
    version: v0.3.0
```

Then `ansible-galaxy install -r requirements.yml`.

## Use

Run it with `become: true`. Run `baseline` once the server is set up, so that later reports show only what changed.

```yaml
- hosts: servers
  become: true
  tasks:
    - ansible.builtin.include_role:
        name: lwojcik.debian_chkrootkit
      vars:
        chkrootkit_alert_command: /usr/local/bin/notify
    - ansible.builtin.include_role:
        name: lwojcik.debian_chkrootkit
        tasks_from: ignore
      vars:
        chkrootkit_ignore_name: hosted
        chkrootkit_ignore_patterns:
          - "^Checking `inetd'"
    - ansible.builtin.include_role:
        name: lwojcik.debian_chkrootkit
        tasks_from: baseline
```

| Entry point | What it does                                                                                         |
| ----------- | ---------------------------------------------------------------------------------------------------- |
| `main`      | Installs chkrootkit, and sets the schedule and the report of Debian's daily scan.                    |
| `ignore`    | Hides named lists of output lines. Other playbooks can add their own, next to what causes them.      |
| `baseline`  | Runs the scan and accepts its output as the expected one. Run it again after changing what is hidden. |

To keep every list in one place, such as your group variables, give them all to one call with `chkrootkit_ignores`:

```yaml
chkrootkit_ignores:
  hosted: ["^Searching for suspicious files and dirs"]
  # An empty list removes a list that is no longer wanted.
  old_app: []
```

## Variables

| Variable                     | Default | Used by  | What it does                                                                                                                                                                                                  |
| ---------------------------- | ------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `chkrootkit_enabled`         | `true`  | all      | Set to `false` for servers that should not have chkrootkit. The role then does nothing on them.                                                                                                               |
| `chkrootkit_calendar`        | `""`    | `main`   | When the scan runs, as a [systemd calendar expression](https://www.freedesktop.org/software/systemd/man/latest/systemd.time.html#Calendar%20Events) such as `weekly`. Empty keeps Debian's daily schedule. |
| `chkrootkit_run_daily_opts`  | `""`    | `main`   | Options for chkrootkit in Debian's daily scan, such as `-q` to log warnings only. Empty keeps Debian's. Run `baseline` after changing it, because the output changes. |
| `chkrootkit_report_email`    | `root`  | `main`   | Who gets the report. Empty sends no mail, and the report stays in the journal.                                                                                                                                |
| `chkrootkit_alert_command`   | `""`    | `main`   | Command that gets the report instead of Debian's `mail`, such as `/usr/local/bin/notify`. Empty keeps `mail`.                                                                                                 |
| `chkrootkit_private_tmp`     | `true`  | `main`   | Gives the scan its own `/tmp`. Debian's unit makes the file system read-only, which stops mail commands such as msmtp that buffer the message in `/tmp`. Set to `false` if yours does not need it.            |
| `chkrootkit_ignore_name`     | `""`    | `ignore` | Names a list, so it can be replaced or removed later. Letters, digits, `_` and `-`.                                                                                                                           |
| `chkrootkit_ignore_patterns` | `[]`    | `ignore` | Extended regular expressions; lines of output that match one are hidden. `[]` removes the list.                                                                                                               |
| `chkrootkit_ignores`         | `{}`    | `ignore` | Several lists at once, each name with its patterns (see the example above). Give this, `chkrootkit_ignore_name`, or both.                                                                                     |

## Reports

Debian's scan compares its output with the expected one in `/var/log/chkrootkit/log.expected`. Without that file every report is the whole output, which is a good way to see what chkrootkit finds. After you have read it, run `baseline`, and from then on you hear only about differences.

The report goes to `chkrootkit_report_email`, through `mail`, or through `chkrootkit_alert_command`, which is called the same way:

```
<command> -s <subject> <recipient>      (report on stdin)
```

If there is nothing new, there is no message. A scan that fails shows up in `systemctl --failed`.

chkrootkit is known for false positives. Read what it says before you act on it; `ignore` hides lines you have decided are harmless.

## License

MIT

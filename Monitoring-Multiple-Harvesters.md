# Harvester running on MacOS / Linux

> Scroll further down for harvesters running on Windows

You can run multiple instances of `chiadog` on a single machine and monitor all your harvesters remotely. The logs on
remote machines are accessed through SSH, so you'll have to setup ssh-key based authentication with your harvesters.

### Setting up SSH keys

This step only takes a minute, follow Github's guide
on [Generating a new SSH key](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
. If you specify password for your key, you'll also need to follow the second step in the guide and add your SSH key to
the ssh-agent. The ssh-agent should remember and manage your password because `chiadog` doesn't know it.

### Copy SSH key to all machines running a harvester

On Linux you can use [ssh-copy-id](https://linux.die.net/man/1/ssh-copy-id):

```
ssh-copy-id <user>@<ip_address>
```

which will take your default SSH key, or specify it explicitly:

```
ssh-copy-id -i "~/.ssh/id_ed25519" <user>@<ip_address>
```

Try to SSH with the key to make sure it works. You'll be also prompted to add the fingerprint which is required before
proceeding.

```
ssh -i "~/.ssh/id_ed25519" <user>@<ip_address>
```

### Prepare configs for each harvester

1. Open `config.yaml` in your editor and enable`network_log_consumer`.
    - Make sure that `file_log_consumer` is disabled (or delete that section)
    - Configure `remote_user` for your remote harvester machine
    - Configure `remote_host` for your remote harvester machine
    - Double check that `remote_file_path` exists on the remote machine

2. Copy `config.yaml` into multiple configs for each remote harvester, e.g.:

- `cp config.yaml config-harvester-1.yaml`
- `cp config.yaml config-harvester-2.yaml`
- `cp config.yaml config-harvester-3.yaml`

3. Adjust the `remote_user` and `remote_host` for each machine.
    - You can also specify different `notification_title_prefix` so that you can more easily distinguish between
      notification from each of your harvesters.

4. Start `chiadog` for each harvester in a separate terminal. I recommend [tmux](https://github.com/tmux/tmux)
   as it allows you to split your terminal in multiple windows and have a cockpit-like overview.

```
. ./venv/bin/activate
python3 main.py --config config-harvester-1.yaml
```

```
. ./venv/bin/activate
python3 main.py --config config-harvester-2.yaml
```

```
. ./venv/bin/activate
python3 main.py --config config-harvester-3.yaml
```


# Harvester running on Windows

TBD
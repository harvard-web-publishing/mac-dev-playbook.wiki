# Setting up a new Mac

If you are setting up a new macOS computer, then start here. For more information, see the project's README or the other pages in this wiki.

If you are updating a not-new macOS computer, then ...
- You can skip the first five steps under "First time".
- If you have installed `brew` and used that to install `pip3`, then you can try using that instead of `/usr/bin/pip3`, but I have not tested that approach.
- In Step 10, make sure to comment-out any apps that are already installed. (Examples: Slack, Firefox, Chrome.) If they are not managed with Homebrew, and not commented out, then the playbook will fail. See [Issue #7](/harvard-web-publishing/mac-dev-playbook/issues/7).

## First time

Use
[Mac Development Ansible Playbook](https://github.com/harvard-web-publishing/mac-dev-playbook)
(this repository) to install development tools.

1. It comes partially charged (72% for me) so plug it in.
1. Connect to wifi (or ethernet).
1. Open Terminal.app.
1. Type a command like `git` or `python3`. Follow the prompts to install
   developer tools.
1. Make directories for Git repositories. Suit yourself, but something like
   - `mkdir ~/repos`
   - `mkdir -p ~/Sites/Harvard`
1. Clone
   [https://github.com/harvard-web-publishing/mac-dev-playbook](https://github.com/harvard-web-publishing/mac-dev-playbook).
   - `cd ~/repos` (or another directory)
   - `git clone https://github.com/harvard-web-publishing/mac-dev-playbook`
   - `cd mac-dev-playbook`
1. The upstream README says to do this step, but I am not sure it is needed:
   - `sudo /usr/bin/pip3 install --upgrade pip`
1. Install Ansible:
   - `export PATH="$HOME/Library/Python/3.9/bin:/opt/homebrew/bin:$PATH"`
   - `/usr/bin/pip3 install ansible`.
1. Download Ansible roles:
   - `ansible-galaxy install -r requirements.yml`

   Some roles are installed in `roles/` in the current directory. Others are
   installed under `~/.ansible/`.
1. (Optional) Edit `default.config.yml` to install more or less.
1. Run the playbook:
   - `ansible-playbook main.yml --ask-become-pass`
   - Enter your password at the prompt.

## Making changes

Repeat the last two steps. Ansible is designed to be idempotent. If you do not
make any changes, then running a playbook twice should have the same effect as
running it once.

If you want to be cautious, then comment out anything you do not understand and
run the playbook. You can always un-comment things later and run the playbook
again.

## Installing DDev

Reference: https://ddev.readthedocs.io/en/stable/users/install/docker-installation/#macos

[Colima](https://github.com/abiosoft/colima) is a free, open-source option.
According to the terms of service for Docker Desktop, we have to pay for a
subscription if we want to use it. (Working for an educational institution is
not enough to qualify as "educational use".)

1. Do not comment out `ddev/ddev` nor `ngrok/ngrok` from the `homebrew_taps`list.
1. Do not comment out `colima`, `ddev`, nor `nss` from the
   `homebrew_installed_packages`list.
1. Do not comment out `ngrok` from the `homebrew_cask_apps`list.
1. Run the playbook again if you have made changes.
1. Install a local CA: `mkcert -install`
1. Start `colima` as recommended by the DDev docs:
   - `limactl create --name=default --vm-type=vz --mount-type=virtiofs --mount-writable --memory=6 --cpus=4 --disk=100 template://docker`
   - `docker context create lima-default --docker "host=unix://$HOME/.lima/default/sock/docker.sock"`
   - `docker context use lima-default`
   - `limactl start`

To do: install the config file with the recommended DDev settings as part of the
playbook.

To do: the `vm-type` and `mount-type` in the config file are different from the
DDev recommendations. Maybe I did something wrong, or maybe things have changed
and the DDev docs need to be updated.

To do: set up autostart with `brew services start colima`?

If you want to use `ddev share`, then you need an account on https://ngrok.com.
The local component is installed with Homebrew (unless you comment it out in
`default.config.yml`). Log in to your account to find your token and then

```
ngrok config add-authtoken <token>
```

## Password manager

Install your preferred password manager. Maybe we should not try to automate
this.

But maybe we can configure browsers to turn off their own password managers.

## SSH keys

Running the playbook will create an SSH key pair in `~/.ssh` (unless you comment
out `configure_ssh: true`).

Assuming you have installed the `gh` utility for GitHub, you can now upload the
public key:

```
gh auth login --git-protocol=ssh --web
```

and follow the prompts.

Similarly, if you have installed the `glab` utility for GitLab,

```
glab auth login --hostname gitlab.com
# Follow the prompts.
glab ssh-key add ~/.ssh/id_rsa.pub --title "Harvard MBP"
```

# Matthew's Configuration Files

## New System Installation Steps

1. Install git and clone this repo:

    ```bash
    sudo apt update && sudo apt install --yes git
    git clone https://github.com/bielsnohr/configs.git
    ```

2. Run dotbot to put configuration files in place:

    ```bash
    cd configs && ./install
    ```

3. Install ansible:

    ```bash
    sudo apt update && sudo apt install --yes python3-pip pipx
    pipx ensurepath
    pipx install --include-deps ansible
    ```

4. Launch a new terminal for path changes and new configs to take effect.

5. Run ansible playbook:

    ```bash
    # Add `--check` argument to see what the effects will be before actually
    # executing them
    ansible-playbook --ask-become-pass --verbose playbook.yml
    ```

If the default terminal application isn't set by installing terminator as part
of the above, then it can manually be set through this interactive command:

```bash
update-alternatives --config x-terminal-emulator
```

### SSH Keys

The best balance between security and convenience on Ubuntu appears to be to
let the built in `Passwords and Keys` application (also called `seahorse`) to
manage things. It will link the SSH key to the session login and therefore
unlock the key when you login to the machine, meaning you won't have to
repeatedly enter a passphrase when connecting by ssh or using git.

Open the `Passwords and Keys` GUI and under the `SSH Keys` folder, click the
button to add a new one. Be sure to add a passphrase and save that to KeePass
for good measure.

Upon the first time the key is used, you will be prompted to enter the
passphrase. The should be the one and only time you need to do this, as long as
you click the check box "Automatically unlock this key upon login" (or
something to that effect).

Copy the public key to GitHub, GitLab, etc.

### Syncthing

There doesn't seem to be a good ansible role for this available, so just
manually go through the steps at <https://apt.syncthing.net/>. To get
auto-start working, see the `Makefile`.

TODO there appears to be a GNOME indicator for syncthing, but it doesn't pick up that it is already
running with my current setup. This is probably because I need to add it as a service like
[on the syncthing autostart page](https://docs.syncthing.net/users/autostart.html#using-systemd).

### AppImages

KeePassXC and Obsidian rely on AppImages. The Ansible install step will install
the `appimaged` service that integrates AppImages into the system, such as being available from the
general search.

AppImageUpdate should also be installed to keep the AppImages on the system updated.
These updates need to be done manually.
Notably, for KeePassXC the browser integration will probably break on update
because it relies on the exact path to the binary.
You might need to go to the configuration file that Firefox uses and edit the KeePassXC path
therein:
`.mozilla/native-messaging-hosts/org.keepassxc.keepassxc_browser.json`

### Obsidian

Download the AppImage from the website to `~/Applications`.

### KeePassXC

Download the AppImage from the website to `~/Applications`.

### Font

The fish prompt and other programming tools use patched / extended fonts that
require some glyphs not usually in system fonts. It doesn't appear to be easy
to automatically install these, so manually do it with the following:

```bash
mkdir -p ~/Downloads/fonts/Meslo
cd ~/Downloads/fonts/Meslo
curl -OL https://github.com/ryanoasis/nerd-fonts/releases/latest/download/Meslo.tar.xz
tar -xvJf Meslo.tar.xz
```

Then, click on `MesloLGSNerdFontMono-Regular.ttf` and `Install`.

Finally, rebuild the font cache: `fc-cache -f -v`. And probably restart any app you are using that
might depend on the fonts.

### Android Studio

Download tar file from <https://www.jetbrains.com/toolbox-app/> to
`~/Applications/`. Extract it and then run the executable (it is an AppImage).
This should auto-add the executable to relevant locations and make a desktop
entry.

### GSConnect / KDEConnect

To allow my Android phone to control this machine, install the GNOME shell
extension [GSConnect](https://extensions.gnome.org/extension/1319/gsconnect/).
Simply click flick the "switch" to on.
The local host manager, `chrome-gnome-shell`, should have been installed by
the Ansible step.
Then, from the KDE Connect Android app, link with this device.
If you run into trouble, consult
[the wiki for the extension](https://github.com/GSConnect/gnome-shell-extension-gsconnect/wiki/Installation#standard).

### Local LLMs

To run some LLM models locally, `ollama` is installed through the ansisble
playbook. This will set up a service that runs in the background, but it first
needs a model to actually serve. Run the following to pull a model down:

```bash
ollama pull MODEL_NAME:TAG
```

Currently, I am using the following models
with success:

1. `deepseek-r1:7b`: quite slow to execute on a machine without a GPU, but
   gives nice explanations.
2. `llama3.2:3b`: more compact and runs quicker. Probably better for coding
   stuff?

### Docker Sandbox for Coding Harness

1. Docker `sbx` will be installed with ansible.
2. `sbx login` to authenticate with Docker Hub.
3. Ensure you have access to the inference cluster domains.
   Either be on VPN for all network traffic,
   or if using a split VPN tunnel ensure the inference domain is resolved and routed.
4. Set details for port forwarding under `inference-tunnel` in `.ssh_config`.
5. Set sbx to allow connection to host port: for example `sbx policy allow network localhost:8001`
6. Create `opencode` config, critically replacing any reference to `localhost` or `127.0.0.1` with `host.docker.internal`. For example:

  ```json
  {
  "$schema": "https://opencode.ai/config.json",
  "permission": "allow",
  "enabled_providers": ["local"],
  "model": "local/qwen3.8.27b",
  "small_model": "local/qwen3.8.27b",
  "provider": {
      "local": {
      "name": "Local worker",
      "npm": "@ai-sdk/openai-compatible",
      "options": {
          "baseURL": "http://host.docker.internal:8001/v1",
          "apiKey": "{env:OPENAI_API_KEY}"
      },
      "models": {
          "qwen3.8.27b": {
          "name": "Qwen 3.8 27B",
          "tool_call": true,
          "limit": {
              "context": 262144,
              "output": 32768
          }
          }
      }
      }
  }
  }
  ```
7. Run the fish helper function `oc` which will set up the ssh tunnel and launch opencode in a
   sandbox. Pass any environment variables that might be needed in the sandbox, like setting the
   `uv` virtual environment path so it doesn't clobber your projects venv.

### Firefox Progressive Web Apps (PWAs)

The FirefoxPWA extension allows for certain webpages to be run like they are local apps.
The following steps will ensure that each web app (which should run in its own profile) has a
standard set of extensions to work with my setup (e.g. password manager).

1. Create an app for any website. Make sure to select "create a new profile" from one of the drop downs.
2. Find the profile ID from the profile tab of the extension.
3. Open the dummy web app and install the following extensions: keepassxc, ublock origin, noscript
   (probably not necessary).
4. Click the KeePassXC extension and connect it to the native app, giving it a name like
   "firefoxpwa".
5. Close the dummy web app.
6. Copy the web apps profile to a template location:
   
   ```bash
   cp -r ~/.local/share/firefoxpwa/profiles/<ID> ~/.local/share/firefoxpwa/template
   ```

   Then delete any lock related files:

   ```bash
   find . -name "*lock*" -type f -delete
   ```
7. Set that folder as the "default template location" under the settings cog of the extension's
   pop-up.
8. When creating new app, use "Create a new profile automatically" which will use the template from above.

## Work Setup

See the separate [work setup](./work_setup.md) document.

## Updating

This should be as simple as:

```bash
git submodule update --remote {vim/Vundle.vim, dotbot}
```

The submodules should be configured to follow the relevant branches of their respective remotes.

## Troubleshooting

### Zotero apt update failures

If you run into apt and software updates failing because of the following:

```text
Err:15 https://zotero.retorque.re/file/apt-package-archive ./ InRelease        
  The HTTP server sent an invalid Content-Range header Bad header data [IP: 172.67.136.194 443]
...
W: Failed to fetch https://zotero.retorque.re/file/apt-package-archive/./InRelease  The HTTP server sent an invalid Content-Range header Bad header data [IP: 172.67.136.194 443]
W: Some index files failed to download. They have been ignored, or old ones used instead.
```

Run these commands to clear out junk related to the Zotero apt repo:

```bash
sudo rm -rf /var/lib/apt/lists/partial/*
sudo apt-get clean
sudo apt-get -o Acquire::http::No-Cache=true -o Acquire::http::Pipeline-Depth=0 update
```

Source: <https://github.com/retorquere/zotero-deb/issues/118>

## Ubuntu Release Upgrade

### 24 -> 26

Run `sudo do-release-upgrade --allow-third-party`.

Then, follow steps above for a fresh install. Because of system Python changes, you will need to run
`pipx reinstall-all` instead of `pipx install`.

Firefox will probably get replaced by the snap version.
Re-running the playbook (`--tags firefox` is enough) fixes this:
the PPA source is re-pointed at the new release and the apt pin forces the deb back in.

Network configuration also got reset for some reason,
so had to re-authenticate.

There was also a manual transfer of source `.list` to `.sources` file type for the 3rd party software sources I use.

It also appears that the installation of VS Code has changed, so I have added a proper `vscode.yaml`
ansible task.

## TODO

- [ ] I have started my own personalised setup for using OpenCode in a Docker Sandbox with various
  agents; consider how this might be integrated here or whether it is better as a submodule or just
  separate; currently under `~/workspace/sandboxed-opencode/`
  - In the same vein, I have created a shared skill for documentation generation. Source is
    `~/Default Project/diataxis-docs/` but then the zip file has been put in `~/.config/opencode/skills/diataxis-docs`
- [ ] Look into using https://github.com/PeterMosmans/ansible-role-customize-gnome for setting
  various Gnome configs and notably this would enable extensions to sync
- [ ] Consider if something like `chezmoi` is better than `dotbot`. It seems to be the most popular
  dotfile manager at the moment.
- [ ] Figure out how to update `appimaged` properly
  - I believe something like `soar` might fit the bill
- [ ] Add instructions for ProtonVPN if it proves useful: <https://protonvpn.com/support/official-linux-vpn-ubuntu/>
- [ ] Move AppImage setup to ansible
- [ ] automatically add key shortcut for Keepass autocomplete


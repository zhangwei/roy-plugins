---
name: macos-security-cleanup
description: This skill should be used when the user asks to "clean up my Mac", "audit background items", "review launchd jobs", "check Mac security", "清理一下 Mac", "检查 Mac 的安全设置", or wants to review privacy permissions, root certificates, firewall rules, open ports or leftovers from uninstalled apps on macOS.
---

# macOS security & background cleanup audit

Run this audit in rounds. In each round, give the user one block of commands to paste, then read the output and sort each finding into one of three groups: keep, clean up, or ask the user. Reply in the user's language.

## Ground rules

- **Don't run the commands yourself.** Give each round's commands to the user to paste into their own terminal, even if you have a shell tool. Never run `sudo` or system-changing commands, and never try to get around a permission prompt.
- **Check whether the Mac is managed before suggesting any change.** Run `sudo profiles status -type enrollment` first. If MDM enrollment is `Yes`, or Round 2 lists configuration profiles, the Mac is managed by an employer or school: keep anything from the MDM agent, endpoint security or VPN software, and send the user to their IT team instead of changing it.
- **One change at a time, read-only first.** Before each command that changes the system, run a read-only check, say what the command changes, and give the command that undoes it. Never touch `com.apple.*` items or anything under `/System`.
- **The user's shell is fish.** Write commands for fish:
  - If any wildcard in a fish command matches nothing, fish aborts the whole command. That includes `ls a* b*` when only one of the patterns matches. Use `ls <dir> | grep -i <pattern>` instead of globs that might not match.
  - fish globs have no `[a-z]` character classes. Use `~/.*` instead.
  - Use `(cmd)` or `$(cmd)` for command substitution and `set` for variables. Write `for ...; end` loops, and use `test -z "$p"; and ...`.
- **Move, don't delete.** Use `mv <file> ~/Desktop/` (with `sudo` if needed) so every change can be undone. Tell the user they can delete the Desktop copies after a few days without problems. Files moved with `sudo` are owned by root and need `sudo rm -rf` later.
- **Confirm an app is uninstalled before removing its leftovers:**
  ```fish
  ls /Applications | grep -i <name>
  mdfind "kMDItemCFBundleIdentifier == '<bundle.id>'"
  ```
  If the app is still installed, keep its updater or helper.
- **Never run a bulk delete script before checking its dry-run output.** If the dry run flags system paths such as `/usr/sbin/cupsd` as missing, the parsing is wrong.
- **Never print secrets.** Check only whether credential files exist. Never `cat` them, print environment variables, or read passwords, private keys or secure notes from the keychain. Listing and exporting certificates is fine. If a credential file exists, name it and let the user open it.
- Tell the user about anything that needs a person in front of the Mac, such as System Settings toggles or Keychain Access, rather than looking for a workaround.

## Round 1 — launchd plists & loaded jobs

```fish
ls -l ~/Library/LaunchAgents /Library/LaunchAgents /Library/LaunchDaemons
launchctl list | grep -v -e com.apple -e 'application\.'
sudo launchctl list | grep -v com.apple
sudo launchctl print-disabled system | grep -v com.apple
launchctl print-disabled gui/(id -u) | grep -v com.apple
```

How to read the output:

- `application.<bundle-id>.*` entries are GUI apps that are currently open. They are not background items.
- `*.ShipIt` entries with PID `-` are Electron updaters that only run during an update. They are harmless.
- Keystone plists of 181 bytes, from Google or Chromium forks, are stubs that disable the legacy Keystone updater. Ignore them.
- A status of `-15` on a running job means it was SIGTERMed at some point. Ignore it if the job has a PID now.
- A pile of versioned stale labels (`<prefix>.vNN`) can be cleared. List them first and check that every line belongs to that app:
  ```fish
  launchctl list | awk '/<prefix>/ {print $3}'
  ```
  If the list is right, run the same pipeline with `| xargs -n1 launchctl remove` added. Without a plist file behind them, they would also go away on reboot, so a reboot is the safer choice when in doubt.
- `print-disabled` only lists override records. They stay after an app is uninstalled. `enabled` there does not mean the job is running. Never treat this list as a cleanup list.
- To inspect an unknown job, extract only the keys you need: `plutil -extract ProgramArguments.0 raw -o - <plist> 2>/dev/null | string match -v '*No value at that key path*'; or plutil -extract Program raw -o - <plist>` for the executable (some plists have only `Program`; plutil prints this error on stdout, hence the filter), `plutil -extract RunAtLoad raw -o - <plist>`, and `plutil -extract KeepAlive json -o - <plist>` (`KeepAlive` is often a dictionary, which `raw` reduces to its key names). `No value at that key path` means the key isn't set, not that the job is broken; most plists have no `RunAtLoad`. Don't print the whole plist or every argument, because `EnvironmentVariables` and arguments such as `--token` can hold secrets. If you need the arguments, ask the user to replace token-like values with `<redacted>` before pasting. Find the binary with `ps -p <pid> -o comm=` or `pgrep -l <name>`, which print the executable without its arguments.
- Two daemons from the same app sharing one socket point to a stale process. Compare `ps -o pid,ppid,lstart -p A,B`. Quitting and reopening the app, or a reboot, usually clears it. Only if that fails, stop the older one with `kill <pid>` (never `kill -9`).

How to stop a job:

- `launchctl bootout gui/(id -u) <plist>` stops a user agent. `sudo launchctl bootout system <plist>` stops a daemon. Both last only until the next reboot or login. To make it permanent, also move the plist out of its folder. Record each label and plist path, so the wrap-up can list how to restore them.
- `Boot-out failed: 5: Input/output error` means the job was already booted out. Ignore it.
- To restore a job: `sudo launchctl bootstrap system <plist>`, or `launchctl bootstrap gui/(id -u) <plist>` for a user agent.
- For MacPorts symlinks (shown with `@`), use `sudo port unload <port>`. This disables the job but leaves the symlink in place. Check with `sudo launchctl print-disabled system | grep <label>`. The symlink may be removed after that, because the original stays under `/opt/local/etc`.
- A Mac rarely needs local servers such as `org.macports.slapd` (OpenLDAP) to start at boot. Flag them.

## Round 2 — other autostart locations

```fish
osascript -e 'tell application "System Events" to get the name of every login item'
sudo sfltool dumpbtm | grep -E "^\s+(Name|Developer Name|Disposition|Identifier):" | grep -v -i apple
ls -l /Library/PrivilegedHelperTools
systemextensionsctl list
kmutil showloaded --list-only 2>/dev/null | grep -v com.apple
crontab -l 2>&1; sudo crontab -l 2>&1
ls /Library/Audio/Plug-Ins/HAL "/Library/Input Methods"
ls /Library/StartupItems 2>&1; sudo defaults read com.apple.loginwindow LoginHook 2>&1
sudo profiles list 2>&1
```

How to read the output:

- App-bundled helpers registered through SMAppService appear only in `sfltool dumpbtm` and in System Settings under "Allow in the Background". Parent entries marked `disabled` are normal.
- Two places often keep leftovers after an app is uninstalled: `PrivilegedHelperTools` (Docker, TextMate, old Office licensingV2, Zoom helpers) and the HAL audio plugins folder (`eqMac.driver` and similar). After moving a HAL driver, run `sudo killall coreaudiod`, which cuts audio for one or two seconds.
- `[terminated waiting to uninstall on reboot]` system extensions clear after a reboot.
- `activated waiting for user` driver extensions are waiting for approval in System Settings → Login Items & Extensions → Driver Extensions. Approve only if the user uses that device's software.
- If any configuration profile appears, treat it as high priority. A profile can set proxies and certificates.

## Round 3 — privacy permissions (TCC)

System-wide permissions (reading the database needs a terminal with Full Disk Access):

```fish
sudo sqlite3 "/Library/Application Support/com.apple.TCC/TCC.db" "select service, client from access where auth_value = 2 and service in ('kTCCServiceSystemPolicyAllFiles','kTCCServiceAccessibility','kTCCServiceListenEvent','kTCCServiceScreenCapture','kTCCServicePostEvent') order by service, client;"
```

Per-user permissions: run the same query on `~/Library/Application Support/com.apple.TCC/TCC.db` with the services `kTCCServiceCamera`, `kTCCServiceMicrophone`, `kTCCServiceAppleEvents` and `kTCCServiceSystemPolicy{Desktop,Documents,Downloads}Folder`.

How to read the output:

- Only `auth_value = 2` (allowed) matters. A value of `0` means denied.
- Give the highest priority to:
  - **interpreter paths**, such as a Python inside a venv or uv. Any script run with that interpreter inherits the permission.
  - **computer-use agents** that hold both Accessibility and Screen Recording.
  - **several cleaner apps** that all have Full Disk Access.
- Check whether each app is still installed with a `mdfind` loop over the bundle IDs.

Removing a permission:

- `sudo tccutil reset <Service> <bundle.id>` works only while the app is still installed. For an uninstalled app it fails with `OSStatus -10814`, and the app no longer appears in System Settings either.
- Leftover permissions for uninstalled apps are bound to that app's code signature, so they are low risk. Leave them. Resetting a whole service with `sudo tccutil reset Accessibility` (or `SystemPolicyAllFiles`) removes the permission from every app, including ones the user relies on, so suggest it only if the user asks and has the list of apps to grant again.
- Permissions granted to a path, such as an interpreter, can only be removed in System Settings → Privacy & Security, with the − button.
- PostEvent has no page in System Settings. Leave its leftover permissions.
- Never edit the system TCC.db directly. SIP protects it, and editing it can desync tccd.

## Round 4 — network, certificates, security switches

```fish
scutil --dns | grep nameserver | sort -u
scutil --proxy
grep -v -e '^#' -e '^$' /etc/hosts
scutil --nc list
security find-certificate -a /Library/Keychains/System.keychain | grep '"labl"'
security dump-trust-settings -d
fdesetup status; csrutil status; spctl --status
/usr/libexec/ApplicationFirewall/socketfilterfw --getglobalstate
/usr/libexec/ApplicationFirewall/socketfilterfw --getstealthmode
sudo systemsetup -getremotelogin
ssh-keygen -lf ~/.ssh/authorized_keys 2>/dev/null
sudo lsof -nP -iTCP -sTCP:LISTEN | grep -v -e "127.0.0.1" -e "\[::1\]"
```

How to read the output:

- **DNS:** a `127.0.0.1` nameserver is fine if it is scoped to a domain resolver. Check with `scutil --dns | grep -B4 127.0.0.1` (a container runtime may use it for its own `.local` domain). It is a leftover only if it is the default resolver and nothing listens on port 53 (`sudo lsof -nP -iUDP:53`). Record the current value with `networksetup -getdnsservers <Service>` first, then reset it with `sudo networksetup -setdnsservers <Service> Empty`. To undo, set the recorded servers again. `100.100.100.100` is Tailscale MagicDNS.
- **Certificates:** in `dump-trust-settings`, a certificate with `Number of trust settings : 0` is trusted as a root for **all purposes**. Treat custom roots (self-signed CAs, k3s CAs, old mkcert CAs from other usernames) as removal candidates, except roots installed by a configuration profile, which belong to IT. Back each one up first with `security find-certificate -c "<name>" -p /Library/Keychains/System.keychain > ~/Desktop/<name>.pem`, then delete it in Keychain Access. After deleting an mkcert CA, run `mkcert -install` again if it is still needed. Legitimate commercial roots can stay.
- **FileVault off** is the most important finding. Explain the two choices: an iCloud-based unlock, or a recovery key kept in a password manager. Defer to any company policy.
- **Listening ports:**
  - Flag dev services bound to `*`, such as a container Postgres on 5432. Fix them by binding to `127.0.0.1`, or with `sudo /usr/libexec/ApplicationFirewall/socketfilterfw --blockapp <App.app>`, which keeps localhost access working. Undo it with `--unblockapp <App.app>`.
  - `remoted`, `rapportd` and `sharingd` are Apple Continuity services.
  - mDNSResponder on `*:53` together with an InternetSharing process usually means a VM's shared NAT.
  - Alfred on a high port is Alfred Remote. Turn it off in Alfred's settings if unused.
- **Tailscale:** check `/Applications/Tailscale.app/Contents/MacOS/Tailscale serve status` and `... funnel status`. `(tailnet only)` is fine. Funnel means the port is open to the public internet.

## Round 5 — firewall allow list

`socketfilterfw` is not on PATH, so always use `/usr/libexec/ApplicationFirewall/socketfilterfw`. Its `--listapps` output puts a **trailing space** after each path, so always pipe through `string trim`.

Dry run:

```fish
for p in (/usr/libexec/ApplicationFirewall/socketfilterfw --listapps | string replace -rf '^\d+ : (/.*)$' '$1' | string trim)
    test -e "$p"; or echo "missing: $p"
end
```

If the dry-run list looks right, save the current list first with `/usr/libexec/ApplicationFirewall/socketfilterfw --listapps > ~/Desktop/firewall-apps-before.txt`, then run the same loop with `sudo /usr/libexec/ApplicationFirewall/socketfilterfw --remove "$p"` in place of `echo`. Paths containing old version numbers belong to apps that have since updated. They are safe to remove, and the app will ask again if it needs incoming connections.

Entries listed by bundle ID, such as `com.jetbrains.*`, cannot be removed by path. Check them with `mdfind`, then remove them in System Settings → Network → Firewall → Options. Turn on stealth mode with `sudo /usr/libexec/ApplicationFirewall/socketfilterfw --setstealthmode on`.

## Round 6 — disk leftovers & plaintext secrets

```fish
du -sh ~/Library/Application\ Support/* 2>/dev/null | sort -rh | head -20
du -sh ~/Library/Containers/* 2>/dev/null | sort -rh | head -15
du -sh ~/.* 2>/dev/null | sort -rh | head -20
for f in ~/.netrc ~/.npmrc ~/.aws/credentials ~/.docker/config.json ~/.git-credentials ~/.config/gh/hosts.yml ~/.kube/config ~/.config/gcloud/application_default_credentials.json
    if test -e "$f"
        stat -f '%Sp %Su %N' "$f"
    end
end
```

How to read the output: compare the directories against the installed apps. Each listed file may hold tokens in plain text. Report only that it exists and do not open it. Anything other than `-rw-------` owned by the user should be tightened with `chmod 600 <file>`. Suggest a keychain-backed helper instead, such as `git config --global credential.helper osxkeychain` for Git. Caches such as `~/.cache` and `~/Library/Caches` can be cleared, but only with the user's go-ahead: quit the app first and move its cache folder to the Desktop rather than deleting it. Prefer the tool's own command, such as `npm cache clean --force`, which only removes npm's cache. Agent or app data folders may hold API keys, so ask the user to check before deleting them. Browser extensions cannot be audited from the shell, so ask the user to review them in each browser.

## Wrap-up

End with a short summary in five parts:

- what was stopped
- what was moved to the Desktop, and how to put each item back. Tell the user to check the Desktop copies after a few days and delete them in Finder; if a root-owned copy needs `sudo rm -rf`, give the exact full path, never a wildcard or variable
- how to restore each stopped job, from the labels and plist paths recorded in Round 1
- what was changed in the network or firewall settings
- what is left for the user to do: FileVault, certificate decisions, browser extensions, and leftover permissions to remove in System Settings

Recommend a reboot to finish uninstalling system extensions and to confirm that disabled jobs stay off.

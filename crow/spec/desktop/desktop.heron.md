# Desktop {#desktop}

The desktop app is the shell in a window of its own. It runs a Sparrow hub on the computer
and does what a browser page can't: sign in through the system browser, keep sign-ins in the
system keychain, open local ports and update itself.

<rule id="local_hub" refs="system.desktop_app">
<must>run a Sparrow hub on loopback while the app runs, publish its description where local programs look for it, so that local services can join it, and remove that description when the app ends</must>
</rule>

<rule id="user_links" refs="system.desktop_app">
<must>mount each remote hub a person signed in to into the local hub as that person: sign in at the remote hub as an ordinary web client with the person's token and list the facets the person may see there as `<id>/<facet>`</must>
<then>the remote hub sees only the person's own permissions and can't call into the computer</then>
</rule>

<rule id="one_origin" refs="system.desktop_app">
<must>serve the web modules of every mounted hub through the local hub, so that the window loads them from one origin</must>
</rule>

<rule id="connect_links" refs="system.desktop_app">
<must>add a hub from a `sparrow://connect` link, refusing a link that doesn't parse, and follow the hub's discovery of its address only when it stays on HTTPS and on the same host</must>
</rule>

<rule id="browser_sign_in" refs="system.desktop_app">
<must>sign in to a hub's identity provider in the system browser with PKCE and a loopback callback on `127.0.0.1`, and ask the person to sign in again only when the provider's refusal of a token is permanent, and retry a token request while the provider or the network fails</must>
</rule>

<rule id="sign_ins_sealed" refs="system.desktop_app">
<must>seal every token and secret of the app's configuration with the system keychain, write the configuration file with mode 0600 where no keychain exists, and keep the sealed values it can't open without a keychain unchanged rather than erase them</must>
<then>a start without a keychain doesn't sign the person out of hubs sealed on an earlier start</then>
</rule>

<rule id="local_forwards" refs="system.desktop_app">
<must>forward a port on the computer's loopback to a byte-stream method a facet offers, such as a host's port forward, open the system's handler on it, such as a browser or a remote desktop client, and stop the forward when the call that started it ends</must>
</rule>

<rule id="forwards_as_the_person" refs="system.desktop_app">
<must>carry the context of the call that started a forward on every connection it makes, so that the hub checks the window's principal as well as the app's node</must>
</rule>

<rule id="checked_updates" refs="system.desktop_app">
<must>check for a new version at start and every six hours, download it only when its release's `SHA256SUMS` passes the signature check and the download matches it, refuse a release with a bad signature, warn about one without a signature, and install it when the app quits</must>
</rule>

<rule id="install_server" refs="system.desktop_app">
<must>install Rookery, Magpie or both on a server named as `root@HOST` from the desktop: run the project's own CLI on this computer over SSH with the person's key, take the CLI from that project's newest release and check it against the release's `SHA256SUMS` and their signature, show the CLI's `--plan` before anything changes, stream the install, and add the hub the install prints to Crow; for both, install Rookery first, add and sign in to its hub, then install Magpie joining it, giving Magpie's install the signed-in administrator's hub token in a file that the desktop removes afterwards, never on a command line</must>
<then>a person installs a server and connects its hub without a shell on it</then>
</rule>

<rule id="manage_magpie_server" refs="system.desktop_app">
<must>show Magpie's server in Settings under the hub's heading: the version it runs, the newest release and the last check, upgrading by itself, an upgrade with its progress and its rolled-back or failed state, and its backups newest first with `Back up now` and `Restore` that confirms the backup's name and the restart</must>
<then>an administrator upgrades, backs up and restores Magpie from Crow</then>
</rule>

<rule id="move_magpie_server" refs="system.desktop_app">
<when>a person moves Magpie to another server</when>
<must>walk a backup on the old server, an install on the new one, and a restore there, carrying the backup from one to the other through magpie.server's `download_backup` and `upload_backup`, never asking the person to copy a file</must>
<then>a move doesn't need a shell on either server</then>
</rule>

<rule id="quit_guard" refs="system.desktop_app">
<must>quit on Ctrl+Q (Cmd+Q on macOS) only when it is held for a second, and say so when it is let go sooner</must>
</rule>

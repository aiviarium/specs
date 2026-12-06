# Console pages {#pages}

Rookery's console pages draw what they show from the Rookery facets the hub offers and act
through the method each names. A page shows what the server reports rather than a copy it keeps.

## Roll-outs {#rollouts}

<rule id="rollout_flow" refs={[system.console, console.rookery_without_private_api]}>
<must>offer a roll-out as a flow that starts from every nest and workstation host, or from the hosts a person picks, with how many apply at a time (one to four) and whether to stop at the first failure, show the chosen hosts, the batch and the failure choice for review, warn which chosen hosts are offline now, and start it with `rookery.hosts` `rollout`</must>
<then>a person applies a profile to many hosts without repeating the dialog for each</then>
</rule>

<rule id="rollout_progress" refs={[system.console, quiet_ui]}>
<must>follow the started roll-out's job with `rookery.jobs` `Jobs.watch`, show its state, its log and its failure when it ends badly, offer the job when the flow closes while it still runs, and only offer hosts the caller manages whose profile applies</must>
</rule>

## Server and its upgrade {#server}

<rule id="server_release" refs={[system.console, console.rookery_without_private_api]}>
<must>show the server's version and system, the newest release with its notes and when it was checked, whether an upgrade can run, what stops it with the plugins each blocker concerns, and an automatic-upgrade switch, reading `rookery.server` `status`, checking the source with `checkRelease` and changing the switch with `setAutoUpgrade`</must>
</rule>

<rule id="server_upgrade" refs={[system.console, console.rookery_without_private_api]}>
<must>offer a manager an upgrade to the newest release with `rookery.server` `upgrade`, require a second confirmation to go ahead despite blockers, poll the server every few seconds and when the hub returns while an upgrade runs, and show the last upgrade's versions, its state in words for running, restarting, done, rolled back and failed, its failure or rollback message and its log from `rookery.jobs` `Jobs.watch`; a state the console doesn't know counts as failed</must>
</rule>

<rule id="web_build" refs={[system.console, console.rookery_without_private_api]}>
<must>show the web build the hub serves, its source, a build fetched but not accepted with whether its checksum was verified, and the versions the server keeps, reading `rookery.web` `status`; offer a manager Crow's own release through `set_source`, `check` and `accept`, checking the source with `check`, uploading an archive with `upload`, serving a kept version with `use` and removing the source with `remove_source`, and say when the server doesn't keep web builds</must>
</rule>

## Services {#services}

<rule id="services_list" refs={[system.console, navigation.one_nav_tree]}>
<must>list the services the caller may view as a collection filtered by host and state, each with its image, state, deployed revision against the latest and when it changed, reading `rookery.services` `Services.list` every few seconds while shown, and offer New service from the collection, with the flow listing only hosts that have Docker</must>
</rule>

<rule id="service_new" refs={[system.console, console.rookery_without_private_api]}>
<must>make a service as a flow that picks a name and a host running Docker, then its image, ports, volumes and environment, shows the spec for review, and either stores it with `rookery.services` `Services.create` or stores and deploys it with `Deploys.deploy`; it validates each step's fields before moving on, makes a new named volume first with `Volumes.create`, and follows the deploy's job</must>
</rule>

<rule id="service_actions" refs={[system.console, quiet_ui]}>
<must>offer deploy, start, stop, restart, rename and remove on a service, calling `rookery.services` `Deploys.deploy` for the latest revision, `Deploys.start`, `Deploys.stop` and `Deploys.restart`, `Services.update` to rename and `Services.remove` to remove it, and disable an action for a caller without `manage` or when the service is already in that state</must>
</rule>

<rule id="service_overview" refs={[system.console, console.rookery_without_private_api]}>
<must>show a service's host, image, deployed and latest revisions, its containers with state, health and published ports, and the volumes it mounts, reading `Services.get` and `Deploys.status` every few seconds, offer a deploy when the latest revision isn't deployed, and let a person refresh or copy a published address</must>
</rule>

<rule id="service_settings" refs={[system.console, console.rookery_without_private_api]}>
<must>edit a service's spec in sections for its name, image and entrypoint, ports, volumes, environment, files, runtime and Compose file, show each problem at its field, make new named volumes with `Volumes.create`, save a new revision with `Services.put` and rename it with `Services.update` when the name changed, then offer to deploy the saved revision</must>
<then>a half-typed port or path never reaches the server</then>
</rule>

<rule id="service_secrets" refs={[system.console, quiet_ui]}>
<must>offer environment variables whose value is a secret's name, list those names from `rookery.secrets` `Secrets.list` and set a new secret with `Secrets.set`, and never show a secret's value again after it is given</must>
</rule>

<rule id="service_revisions" refs={[system.console, console.rookery_without_private_api]}>
<must>list a service's revisions newest first with the deployed and latest marks, who saved each and what changed, reading `Services.get` and `Services.revisions`, and deploy a newer revision with `Deploys.deploy` or roll back to an earlier one with `Deploys.rollback` after a confirmation, following the job</must>
</rule>

<rule id="service_logs" refs={[system.console, quiet_ui]}>
<must>stream a service's container logs from `Deploys.logs`, from the last 100, 200, 1000 or 5000 lines, following new lines or reading once, showing which container a line came from when there is more than one, and let a person read again</must>
</rule>

<rule id="service_terminal" refs={[system.console, console.rookery_without_private_api]}>
<must>open a shell in one of a service's running containers through `Deploys.terminal`, then open and close the host terminal with the host's `Sessions.open` and `Sessions.close`, asking which container when several run, and close the shell when the page goes</must>
</rule>

## Volumes {#volumes}

<rule id="volumes_list" refs={[system.console, navigation.one_nav_tree]}>
<must>list a host's volumes with their size when measured, owner, the services that use them and whether they are kept, reading `rookery.services` `Volumes.list` and naming the services from `Services.list`, and say a host without Docker has none instead of failing</must>
</rule>

<rule id="volumes_actions" refs={[system.console, quiet_ui]}>
<must>offer making a volume with `Volumes.create` only when the host has Docker, measuring sizes by reading again with sizes, keeping or releasing a volume with `Volumes.update`, removing one with `Volumes.remove` after confirmation unless a service or container mounts it, and pruning orphaned volumes with `Volumes.prune`, asking before the real pass and saying when none are orphaned or how many went</must>
</rule>

## Remote desktop {#remotedesktop}

<rule id="remote_desktop_view" refs={[system.console, console.rookery_without_private_api]}>
<must>find the host's declared port whose protocol is VNC with `rookery.host` `ports`, connect the viewer through `Network.connect`, read the shared desktop's password from the agent's home with `Files.read` before asking for it, show whether the desktop is disconnected, connecting, connected, waiting for the password, reconnecting or failed, and offer connect, disconnect, Ctrl+Alt+Del, paste, copy, scaling, full window, and a reconnect or password prompt when needed</must>
</rule>

<rule id="remote_desktop_details" refs={[system.console, console.rookery_without_private_api]}>
<must>show the host's remote desktop details, its RDP port and declared ports read with `rookery.host` `ports`, the username in the agent's credential file read with `Files.read`, the command that starts the desktop and the command that forwards a declared port, and when no VNC port is declared offer adding the shared desktop to the host's profile with `rookery.profiles` `put` and applying it with `rookery.hosts` `apply`, or opening the profile; adding refuses a managed host, which takes no features</must>
</rule>

## Plugins {#plugins}

<rule id="plugin_sources" refs={[system.console, console.rookery_without_private_api]}>
<must>list a plugin source's location, kind, what it follows, the release or commit it is at, whether a newer one is there and the plugins it contains, reading `rookery.plugins` `Sources.list`; offer adding a source with `Sources.add`, checking one or all with `Sources.check`, accepting a newer release or commit with `Sources.accept`, switching a git source between releases and its default branch with `Sources.set`, editing trusted keys with `Sources.trust` and removing it with `Sources.remove`, but neither remove nor trust a built-in source</must>
</rule>

<rule id="plugin_install" refs={[system.console, console.rookery_without_private_api]}>
<must>install plugins from a source as a flow that picks which ones, reviews each with `Plugins.review`, shows its identity, requires, licence, signer, permissions and what it brings, refuses to go on when a review is refused, and installs with `Plugins.install` or accepts a newer commit with `Sources.accept`, following the job</must>
</rule>

<rule id="plugins_installed" refs={[system.console, console.rookery_without_private_api]}>
<must>list the installed plugins with their version, state, what they provide and when they changed, reading `Plugins.list`, offer enabling or disabling one with `Plugins.setEnabled`, and uninstall one with `Plugins.uninstall` after confirmation, saying its facets and provisioners go while what it made on hosts stays, and that Rookery refuses while a profile lists one of its features</must>
</rule>

<rule id="plugin_page" refs={[system.console, quiet_ui]}>
<must>show a plugin's state, id, version, commit, published facets, installation time, what it may do, what it brings and its problem when it has one, with the same enable, disable and uninstall actions</must>
</rule>

## Profile {#profile}

<rule id="profile_editor" refs={[system.console, console.rookery_without_private_api]}>
<must>show a host's current profile and revision, its type and its features with the catalogue's settings and values, reading `Profiles.get` and `Profiles.catalogue`, let a person check the draft with `Profiles.check` and show its problems at their fields, and save a new revision with `Profiles.put` only when it checks; it disables saving and applying for a caller without `manage`, and recommends the features the chosen host type recommends</must>
</rule>

<rule id="profile_apply" refs={[system.console, quiet_ui]}>
<must>offer to apply a saved revision with `rookery.hosts` `apply` or leave it for later, apply it at once when the person already asked, follow the job and show its progress and log, say whether the revision was applied, and give a way to the job when the dialog closes while it still runs</must>
</rule>

## Mesh {#mesh}

<rule id="mesh_overview" refs={[system.console, console.rookery_without_private_api]}>
<must>show the mesh's network, how many machines hold a valid certificate, how many are blocked until they expire, and each certificate authority's name, role, whether it signs, its expiry and its fingerprint, reading `rookery.mesh` `Ca.status` and `Ca.certificates`</must>
</rule>

<rule id="mesh_members" refs={[system.console, quiet_ui]}>
<must>list the certificates that make up the mesh's members with their overlay address, host or person, groups and expiry, hide revoked ones behind a toggle, and revoke one with `Ca.revoke` naming its fingerprint after asking why, saying the machine leaves the mesh at once until it is enrolled again</must>
</rule>

<rule id="mesh_invites" refs={[system.console, console.rookery_without_private_api]}>
<must>list the open invites for people's machines with who each is for, its kind, uses left, expiry and who made it, reading `Invites.list`, make one with `Invites.invite`, and withdraw one with `Invites.revoke` after confirmation</must>
</rule>

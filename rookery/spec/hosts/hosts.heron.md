# Hosts and their daemon {#hosts}

<term id="host_type" aliases={["host type"]}>
What a host is for: `managed`, a server Rookery applies; `nest`, a host where machines are
made; or `workstation`, a machine people and agents work on, with a desktop.
</term>

<term id="agent_account" aliases={["agent account"]}>
The host's account that agents and members work as: `agent` unless the host was joined with
another, or a workstation's apply names one.
</term>

<rule id="typed_operations" refs="system.host_daemon">
<must>offer a host's built-in operations as typed methods of `rookery.host@1`: status, power, package upgrades, sessions, files, units, logs, processes, network and apply</must>
</rule>

<rule id="host_stats" refs="system.host_daemon">
<must>answer the load averages, CPU use, memory, swap, mounted filesystems, network interfaces, GPUs and systemd unit counts it reads now, with when it read them and how long since boot, when `rookery.host` is asked for `stats`, which needs `use`</must>
</rule>

<rule id="host_exec" refs="system.host_daemon">
<must>run a program to its end as the [agent account](#hosts.hosts.agent_account) with the arguments, folder, environment and standard input a call gives, and answer its exit status, standard output and error cut to what one message holds, whether that cut them and whether its timeout ended it, when `rookery.host` is asked for `exec`, which needs `use`; it refuses an empty command, and a timeout it is given over an hour is cut to an hour</must>
</rule>

<rule id="host_exec_privileged" refs="system.host_daemon">
<must>run a program to its end as the account a call names, such as root, as `exec` does, when `rookery.host` is asked for `exec_privileged`, which needs `manage`, and refuse an account the host has not got</must>
</rule>

<rule id="host_open_privileged" refs="system.host_daemon">
<must>open a terminal or a process as the account a call names, such as root, when `rookery.host` is asked for `open_privileged`, which needs `manage`, and refuse an account the host has not got</must>
</rule>

<rule id="host_list_all" refs="system.host_daemon">
<must>list every session on the host, of every account and owner, when `rookery.host` is asked for `list_all`, which needs `manage`</must>
</rule>

<rule id="host_watch_only" refs="system.host_daemon">
<must>answer the sessions a call names that exist and the caller may use, then each change of those alone, until the call ends, when `rookery.host` is asked for `watch_only`, which needs `use`, and refuse a call that names none</must>
</rule>

<rule id="host_update_rookeryd" refs="system.host_daemon">
<must>fetch the server's build for the host's system from `rookery.release`, check its SHA-256, put it in place of the program in one rename and have systemd restart the daemon after the call is answered, when `rookery.host` is asked for `update_rookeryd`, which needs `manage`, leaving the host unchanged when it already runs that build unless the call forces it; it refuses a daemon in single mode, an update already under way and a system the server holds no build for</must>
</rule>

<rule id="host_listeners" refs="system.host_daemon">
<must>answer the sockets listening on the host, each with its address, port, protocol and the program that holds it when known, when `rookery.host` is asked for `listeners`, which needs `use`</must>
</rule>

<rule id="host_lsp_servers" refs="system.host_daemon">
<must>answer the language servers the host offers, the built-in ones and those its configuration declares, each with its languages, file extensions, root markers and whether it is installed for the [agent account](#hosts.hosts.agent_account), when `rookery.host` is asked for `servers`, which needs `use`</must>
</rule>

<rule id="host_files_as" refs="system.host_daemon">
<must>act as the account a call names, `root`, `agent`, `operator` or a person's account, within that account's roots, in the `rookery.host` file methods `stat_as`, `list_as`, `read_as`, `write_as`, `remove_as` and `rename_as`, which need `manage`, writing what it makes as that account and refusing an account the host has not got</must>
</rule>

<rule id="power_refused" refs="system.host_daemon">
<while>sessions run on the host</while>
<must>refuse to reboot, power off or suspend it unless the call forces it</must>
</rule>

<rule id="files_as_agent" refs="system.host_daemon">
<must>act on files as the [agent account](#hosts.hosts.agent_account), with its home as the root, and act as root or another account of the host only in the methods that require `manage`</must>
</rule>

<rule id="host_files" refs="system.host_daemon">
<must>keep on the host only its identity, name, hub URL and pin, its link credential, its mesh files and its own record of the last apply, and take nothing else as configuration</must>
</rule>

<rule id="record_rebuilds" refs="system.host_daemon">
<when>it starts</when>
<must>publish the facets of its last successful apply again from its own record, without the server</must>
</rule>

<rule id="host_names" refs="system.server">
<must>let a host's name change while its [id](#topology.host_id) never does, and show a machine under its host's current name</must>
</rule>

<rule id="remove_host" refs="system.server">
<must>remove a host as a job, destroying its machine too only when asked, and leaving the machine without a host otherwise</must>
</rule>

<rule id="older_hosts_link" refs="system.server">
<must>keep publishing the earlier, compatible documents of the interfaces hosts implement, so a host whose daemon predates an additive change still links, and fail only the methods it lacks</must>
</rule>

<rule id="quarantined_facets_daemon" refs="system.host_daemon">
<when>the hub quarantines one or more of the host's facets</when>
<must>keep the host's link active, continue serving its remaining facets and log and report the quarantined facets with their reasons</must>
</rule>

<rule id="quarantined_facets" refs="system.server">
<when>the hub's watch reports quarantined facets for a host</when>
<must>keep the host's state online and carry each quarantined facet with its reason in `rookery.hosts` (`Hosts.list`, `Hosts.get`, `Hosts.getByName`, `Hosts.watch`)</must>
</rule>

<rule id="hosts_ssh_key" refs="system.server">
<must>make the server's SSH key the first time it is asked for and answer its public half as an `authorized_keys` line and its SHA-256 fingerprint when `rookery.hosts` is asked for `ssh_key`, which needs `manage`, refusing with a failed precondition when the server has no state directory to keep it in</must>
</rule>

<rule id="hosts_rollout" refs="system.server">
<must>apply the hosts a call names, or every host that can be applied, as one job, only those of the types it names, at most four at a time and stopping at the first failure when asked, each host as a job of its own, when `rookery.hosts` is asked for `rollout`, which needs `manage`, and refuse more than four at a time or an id no host has</must>
</rule>

<rule id="hosts_update_rookeryd" refs="system.server">
<must>update the named hosts, or every online host the caller manages that is behind, to the server's build as one job, four at a time, waiting until each host answers on the new build, when `rookery.hosts` is asked for `update_rookeryd`, which needs `manage` on each host and replaces a host that already runs the build only when the call forces it; it refuses when the server offers no build and when no host it would update is behind</must>
</rule>

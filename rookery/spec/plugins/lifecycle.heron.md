# Install, upgrade and uninstall {#lifecycle}

<rule id="review_first" refs="system.server">
<must>evaluate a plugin before installing it and return its manifest and definition with their digest, and install or accept only the digest that was reviewed, evaluating again in the job</must>
</rule>

<rule id="sandbox" refs="system.plugin_runtime">
<must>evaluate a definition with no network, files, processes or environment, importing only the SDK and the plugin's own files, within 10 seconds and 512 MB, and stop it when either runs out</must>
</rule>

<rule id="sandbox_jail" refs="system.plugin_runtime">
<must>run each evaluation in an operating-system jail of its own where the host provides one: no privileges, separate mount, process and network namespaces, only the runtime, the sandbox's own files and a read-only copy of the plugin's folder visible, and a private temporary directory; where it provides none, evaluate with the worker's checks alone and log a warning once</must>
</rule>

<rule id="sandbox_links" refs="system.plugin_runtime">
<must>refuse a link in the plugin's folder that resolves outside it, before any of its files is read</must>
</rule>

<rule id="stored_definition" refs="system.server">
<must>keep the exact definition installed, with its version, source and commit, and read that stored definition for profiles, catalogues, clients and every apply</must>
</rule>

<rule id="profile_migration" refs="system.server">
<when>a newer commit of a plugin is accepted</when>
<must>check every profile that lists one of its features against the new definition, carry values that no longer fit over with the plugin's migration into a new profile revision, and refuse the upgrade where it has none</must>
</rule>

<rule id="uninstall" refs="system.server">
<must>refuse to uninstall a plugin while a profile lists one of its features, and otherwise remove its grants, record and published interface documents and fail its waiting jobs</must>
</rule>

<rule id="published_interfaces" refs="system.server">
<must>publish an installed and enabled plugin's interface documents to the hub so feature services may claim them and clients may look them up, keep publishing the interface documents of every version an upgrade brought while it remains installed and enabled, and remove them when the plugin is disabled or uninstalled</must>
<then>hosts still running an earlier feature service stay valid after a plugin upgrade until apply updates them</then>
</rule>

<rule id="rookery_plugins_plugins_methods" refs="system.server">
<must>offer each `Plugins` method of `rookery.plugins` as its declaration gives it: `get` at `use` answers one installed plugin; `install` at `manage` installs reviewed plugins from a source at its commit, as a job; `list` at `use` answers the installed plugins; `review` at `manage` evaluates plugins of a source in the sandbox and shows what installing them would accept; `set_enabled` at `manage` turns a plugin on or off; `uninstall` at `manage` removes a plugin and its grants, and fails its waiting jobs, as a job</must>
</rule>

<rule id="rookery_plugins_sources_methods" refs="system.server">
<must>offer each `Sources` method of `rookery.plugins` as its declaration gives it: `accept` at `manage` moves a source to a newer commit and updates its installed plugins as reviewed, as a job; `add` at `manage` adds a source and reads it, as a job; `check` at `manage` reads sources again for newer commits, as a job; `list` at `use` answers the plugin sources, with the commit each is pinned to and any newer one seen; `remove` at `manage` removes a source no installed plugin comes from; `set` at `manage` changes whether a git source follows a ref or its releases, in place, and reads it again, as a job; `trust` at `manage` replaces the keys a source trusts</must>
</rule>

# Provisioners and machines {#machines}

<term id="provisioner">
A facet of the nest that offers it, implementing `rookery.provisioner@1`: containers or
virtual machines on an engine the nest runs.
</term>

<rule id="typed_create" refs="system.host_daemon">
<must>take a machine kind's create arguments as the input struct of a create method the provisioner facet adds, so a capability is a method that exists</must>
</rule>

<rule id="arguments_checked" refs="system.hub">
<must>check a machine's create arguments against the provisioner facet's struct before the job starts</must>
</rule>

<rule id="provisioners_not_registry" refs="system.server">
<must>list provisioners from the hub's facets that implement the interface, with the caller's level, and store only machines and the facet that holds each</must>
</rule>

<rule id="machine_joins" refs="system.host_daemon">
<must>give a new machine the nest's own program and a one-time invite through the engine's API, have it join, and apply its profile</must>
</rule>

<rule id="endpoints_streamed" refs="system.host_daemon">
<must>dial a machine's endpoints itself and hand them to the caller as byte streams through the hub</must>
</rule>

<rule id="machine_destroy" refs="system.server">
<must>destroy a machine through the provisioner that made it and forget it, removing its host too when it has one, as a job, when `rookery.machines` is asked for `destroy`, which needs `manage` on it; a machine that is gone already is a success, and a machine with a job running is refused</must>
</rule>

<rule id="machine_set_power" refs="system.server">
<must>start or stop a machine through the provisioner that made it, as a job, when `rookery.machines` is asked for `set_power`, which needs `use` on it, and refuse a machine with a job running</must>
</rule>

<rule id="machine_refresh" refs="system.server">
<must>ask the provisioner what a machine is doing now and store its state, address and endpoints, when `rookery.machines` is asked for `refresh`, which needs `view` on it; a machine with no engine id is answered unchanged</must>
</rule>

<rule id="machine_exec" refs="system.server">
<must>run a command in a machine as root through its engine for at most two minutes and answer its exit status, standard output and standard error, when `rookery.machines` is asked for `exec`, which needs `manage` on it; it refuses an empty command and a provisioner that is not at the hub</must>
</rule>

<rule id="provisioners_at_hub" refs="system.server">
<must>list the facets at the hub that implement `rookery.provisioner` and that the caller may view, each with its type, host, own name and description, how many machines it made and the caller's level on it, and answer for `check` whether one named facet's engine can be used now, when `rookery.provisioners` is asked, which needs `use`; a facet the caller may not view, or the hub has not got, is not found</must>
</rule>

<rule id="rookery_machines_machines_methods" refs="system.server">
<must>offer each `Machines` method of `rookery.machines` as its declaration gives it: `connect` at `use` answers a byte stream to one of a machine's endpoints, dialed from its nest; `create` at `use` makes a machine with a provisioner, as a job; `get` at `use` answers one machine; `list` at `use` answers the machines the caller may view; `logs` at `use` answers a machine's console or log: its last lines, then what follows</must>
</rule>

<rule id="rookery_provisioner_provisioner_methods" refs="system.host_daemon">
<must>offer each `Provisioner` method of `rookery.provisioner` as its declaration gives it: `bootstrap` at `use` pushes the rookery binary into a new machine through the engine and runs rookery host join; `describe` at `use` answers what the provisioner is; `destroy` at `use` destroys a machine; `exec` at `use` runs a command in a machine and streams its output; `list` at `use` answers every machine the engine holds with these labels; `logs` at `use` answers a machine's console or log: its last lines, then what follows; `set_power` at `use` starts or stops a machine; `status` at `use` answers what a machine is doing now, with its address and endpoints</must>
</rule>

<rule id="rookery_provisioners_provisioners_methods" refs="system.server">
<must>offer each `Provisioners` method of `rookery.provisioners` as its declaration gives it: `list` at `use` answers the provisioner facets at the hub the caller may view</must>
</rule>

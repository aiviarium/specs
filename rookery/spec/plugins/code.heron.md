# Server and client code {#code}

<rule id="worker_per_plugin" refs="system.plugin_runtime">
<must>run each third-party plugin's server code in a process of its own, with an emptied environment, apart from the others' and from the server's, and keep a built-in host half as a worker until documents move to Magpie</must>
<then>a plugin's crash ends only its own process</then>
</rule>

<rule id="doctable_token" refs="system.plugin_runtime">
<must>answer `rookery.doctable` only for the built-in documents, by a token made at each start and given to that worker alone, and refuse a call without it with permission denied</must>
</rule>

<rule id="tokens_per_call" refs="system.plugin_runtime">
<must>give each call of a plugin's server code a token carrying the plugin's permissions, and answer a facet those permissions don't grant with permission denied</must>
</rule>

<rule id="plugin_facets" refs="system.server">
<must>publish a plugin's facets under `rookery.p.<plugin>`, and accept no name outside that prefix</must>
</rule>

<rule id="job_kinds_prefixed" refs="system.plugin_runtime">
<must>let a plugin register job kinds only under its own id</must>
</rule>

<rule id="client_modules" refs="system.server">
<must>publish a plugin's client code as a web module of its own, `rookery.p.<plugin>.client`, built from that plugin's code alone</must>
</rule>

<rule id="without_runtime" refs="system.server">
<while>the plugin runtime can't run</while>
<must>run without plugins' code and live documents, and say so</must>
</rule>

<rule id="server_code_restarts" refs="system.plugin_runtime">
<when>a plugin's server code ends by itself</when>
<must>start it again after a wait that grows with each end, count the ends of the last ten minutes in the plugin's `restarts` that `rookery.plugins` answers, and fail the plugin, with the cause, when it ends a sixth time within them</must>
<then>a plugin that crashes now and then keeps working, one that keeps crashing stops and says why, and a client sees which plugins are unsteady</then>
</rule>

<rule id="ext_activate" refs="system.plugin_runtime">
<must>start a plugin's server half in a worker of its own, or start it again, with the plugin's folder, manifest and own token, and answer once its facets are published when `rookery.ext` is asked for `activate`, which needs `use`; a manifest that does not read is refused</must>
</rule>

<rule id="ext_deactivate" refs="system.plugin_runtime">
<must>stop a plugin's server half after its cleanup when `rookery.ext` is asked for `deactivate`, which needs `use`; one that is not running is no error</must>
</rule>

<rule id="ext_job" refs="system.plugin_runtime">
<must>run one attempt of a job of a kind the plugin handles with the attempt's parameters and token, and answer its result, when `rookery.ext` is asked for `job`, which needs `use`; a kind the plugin does not handle is not found</must>
</rule>

<rule id="ext_status" refs="system.plugin_runtime">
<must>answer the plugins the host runs, each with the facets it publishes, when `rookery.ext` is asked for `status`, which needs `use`</must>
</rule>

<rule id="exthost_log" refs="system.plugin_runtime">
<must>write a line to the server's log with the plugin it came from, its level and its text when the extension host reports it with `log` on `rookery.exthost`</must>
</rule>

<rule id="exthost_job_progress" refs="system.plugin_runtime">
<must>record how far the job of the call's token is when the extension host reports it with `job_progress` on `rookery.exthost`, and refuse a token that is no job's</must>
</rule>

<rule id="exthost_job_log" refs="system.plugin_runtime">
<must>write a line to the log of the job of the call's token when the extension host reports it with `job_log` on `rookery.exthost`, and refuse a token that is no job's</must>
</rule>

<rule id="exthost_exited" refs="system.plugin_runtime">
<must>revoke the tokens of a plugin whose worker ended by itself, log the end with its reason, and let the server start it again by the rule that counts its restarts, when the extension host reports it with `exited` on `rookery.exthost`</must>
</rule>

<rule id="exthost_handle" refs="system.plugin_runtime">
<must>run the jobs of a kind in the server half of the plugin the call's token names, from now until it stops, and refuse a kind outside the plugin's own id and a plugin without the permission to run jobs, when the extension host asks with `handle` on `rookery.exthost`</must>
</rule>

<rule id="exthost_unhandle" refs="system.plugin_runtime">
<must>stop running the jobs of a kind the token's plugin handles, leaving its queued jobs waiting, when the extension host asks with `unhandle` on `rookery.exthost`, and treat a kind it does not handle as done</must>
</rule>

<rule id="rookery_plugin_sandbox_methods" refs="system.plugin_runtime">
<must>offer each `Sandbox` method of `rookery.plugin` as its declaration gives it: `evaluate` at `use` evaluates plugin.ts and answers its definition, with the platform parts it still declares; `migrate` at `use` calls plugin.ts's migrate on a feature's config value and answers the new value</must>
</rule>

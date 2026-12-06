# What a provider says and does {#contract}

<rule id="provider_listing" refs={[system.provider, any_agent_cli]}>
<must>answer `parrot.agents` `Providers.list` with each provider, its id, its name, its version where it found one, its status and, when it isn't `ready`, a detail that says why in a sentence a person can act on, and with its models, efforts, modes and commands and the defaults of the three settings</must>
</rule>

<rule id="provider_status" refs={[system.provider, any_agent_cli]}>
<must>give a provider the status `ready` when its CLI is installed and signed in, `missing` when it isn't installed or isn't on the service's path, `signedOut` when it is installed but not signed in, `unsupported` when its version is outside the range the provider covers and `error` when checking failed</must>
</rule>

<rule id="provider_account_reported" refs={[system.provider, any_agent_cli]}>
<must>report with each provider from `parrot.agents` `Providers.list` the `credential` its CLI is signed in with, `account` or `api_key`, when the provider is `ready` and the service can tell; the `owner` who signed in to an account through the service, only while the `credential` is `account` and the CLI's own status still reports the identity it reported at that sign-in; and the `automation` its terms allow for unattended sessions, `account_with_consent` where they allow a subscription, and absent where only an API key may run unattended</must>
<then>a client shows whose account a session runs on, and what an unattended session may run on, before it starts one</then>
</rule>

<rule id="limits_from_the_cli" refs={[system.provider, any_agent_cli]}>
<must>report a provider's subscription limits only as its CLI reports them, in its own output, events or commands, keep the latest per window, and report none for an API key</must>
<then>limits never need a provider's private endpoint or a credential the CLI holds</then>
</rule>

<rule id="limit_warnings" refs={[system.provider, any_agent_cli]}>
<must>tell a running session once when a window of its provider's limits reaches 80 percent, once at 90 percent and once when it is reached, with when it resets, and never switch accounts or retry by itself because of a limit</must>
</rule>

<rule id="approval_rules_from_cli" refs={[system.provider, any_agent_cli]}>
<must>offer to allow for the session or always only what the CLI itself proposes for the request, and pass the choice back through the CLI's own answer, so that the rule is kept where the CLI keeps its rules</must>
<then>a rule a person allows in Crow is the same rule the CLI would have written, and nothing bypasses the CLI's permissions</then>
</rule>

<rule id="approval_changed_command" refs={[system.provider, any_agent_cli]}>
<while>the CLI takes a changed command in its answer to an approval</while>
<must>let a person change the command before allowing it, and run the changed one only</must>
</rule>

<rule id="mcp_from_cli" refs={[system.provider, any_agent_cli]}>
<must>report a session's MCP servers, their state and tools only as its CLI reports them, and enable, disable or reconnect a server only through the CLI's own requests or configuration</must>
<then>Parrot keeps no registry of its own beside the CLI's, and a server set up in the CLI shows in Crow as it is</then>
</rule>

<rule id="context_from_cli" refs={[system.provider, any_agent_cli]}>
<must>report what fills a session's context window only as its CLI reports it, and never estimate a count or a breakdown itself</must>
</rule>

<rule id="compact_through_cli" refs={[system.provider, any_agent_cli]}>
<must>compact a session's context only through the CLI's own command or request</must>
</rule>

<rule id="instructions_as_the_cli_reads_them" refs={[system.provider, any_agent_cli]}>
<must>list only the instruction files a CLI's own documentation says it reads, in its order, and never a file it does not read</must>
<then>a client shows the same rules, skills, commands and agents the CLI will load, and offers to create only a file that CLI reads</then>
</rule>

<rule id="status_from_the_cli" refs={[system.provider, any_agent_cli]}>
<must>take whether a CLI is signed in from the CLI's own status command, and never from a key variable in the environment, and never by calling the model provider with a key</must>
<then>the service doesn't use a credential on its own, and a provider is `ready` only when the CLI says it can work</then>
</rule>

<rule id="probe_starts_no_server" refs={[system.provider, any_agent_cli]}>
<must_not>start a server of a CLI for a check of its status</must_not>
<instead>read the status from short commands, and start a server for what only it knows at most once, and for a session</instead>
</rule>

<rule id="prompt_checked" refs={[system.provider, any_agent_cli]}>
<must>refuse a prompt the CLI cannot take, such as an attachment of a kind it does not read, with `invalid_argument` and a sentence that says what the CLI takes, before a session starts or an item, a queue entry or a turn is made for it</must>
<then>a refused prompt leaves no trace, and no file is sent to a model as noise</then>
</rule>

<rule id="status_rechecked" refs={[system.provider, any_agent_cli]}>
<must>ask a CLI again after five minutes, and sooner, after 30 seconds, when it was missing or didn't answer</must>
<then>a CLI installed meanwhile shows up without restarting the service, and a slow check doesn't repeat on every call</then>
</rule>

<rule id="provider_features" refs={[system.provider, any_agent_cli]}>
<must>give a provider only the features its CLI has, from `steer`, `interrupt`, `resume`, `attach`, `follow`, `images`, `files`, `liveModel`, `liveEffort`, `liveMode`, `usage`, `mcp`, `context`, `compact` and `instructions`</must>
</rule>

<rule id="provider_commands" refs={[system.provider, any_agent_cli]}>
<must>list the slash commands and skills the CLI offers, as far as it reports them before a session, each as a command or a skill</must>
</rule>

<rule id="provider_reports_not_owns" refs={[system.provider, any_agent_cli]}>
<must>leave to the runtime the ids, turns, queue, requests, sequence numbers, store and watchers, and have a provider start a CLI for a session, report what the CLI does as items, requests and turns, answer requests, interrupt, apply settings and end the CLI</must>
</rule>

<rule id="cli_own_process_group" refs={[system.provider, agents_where_code_is]}>
<must>run each CLI in the session's folder in a process group of its own, so that ending it ends what it started</must>
</rule>

<rule id="provider_tests_without_models" refs={[system.provider, any_agent_cli]}>
<must_not>need a real model to be tested</must_not>
<instead>test a provider against fake CLIs that speak the CLI's protocol</instead>
</rule>

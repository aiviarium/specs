# Providers and accounts {#providers}

Crow shows which coding agents a machine can run, signs them in, and says whose account a
session uses, all from the machine's Parrot service and the agents it reports.

## The provider list and its health {#provider_health}

<rule id="provider_list" refs={[system.agents_ui, agents.agent_sessions]}>
<must>read each machine's agents with `parrot.agents` `Providers.list` the first time they are asked for, again on request and when the hub connection returns, remember a failed read with its error while keeping the last list, and offer only an agent whose status is ready when a new session picks one</must>
</rule>

<rule id="provider_health_source" refs={[system.agents_ui, agents.agent_sessions]}>
<must>add a Parrot source to the shell's health page that lists each machine's service version and whether it answers, and each agent CLI with its version, state and what it is signed in with, reading `Providers.list`; it reports a service that doesn't answer and a CLI in error or unsupported as errors, a signed-out CLI and a compatibility problem as warnings, and keeps the tables it read</must>
</rule>

## Signing in {#signin}

<rule id="provider_sign_in" refs={[system.agents_ui, quiet_ui]}>
<must>open `parrot.agents` `Providers.signIn` as a stream when the dialog opens and cancel it when the dialog closes, let a person pick one of several methods first, show each step's text, a page link only when it is an HTTP or HTTPS address, a code to enter and a field for the code or API key, send what the person gives with `Providers.answerSignIn`, keep an earlier step's page and code visible while a later step needs a pasted code, and end with the agent's status; it never keeps, shows again or logs what was pasted, and takes an API key in a password field</must>
</rule>

<rule id="provider_sign_in_override" refs={[system.agents_ui, quiet_ui]}>
<must>offer to sign in over another person's account only after the service refuses with a failed precondition, name whose account it would replace, and send the sign-in again with the replace choice; and sign an agent out with `Providers.signOut` after confirmation, saying everyone using the host loses it until it is signed in again</must>
</rule>

## Accounts and limits {#accounts}

<rule id="agent_account" refs={[system.agents_ui, agents.agent_sessions]}>
<must>treat an agent as running on a person's account when its credential is anything but an API key, or when a sign-in recorded its owner, name that account as the person's own or by its owner's name, and show that only the owner runs sessions on it</must>
</rule>

<rule id="unattended_session" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer an unattended session freely when the agent runs on an API key, allow it on a subscription only when the service's terms allow its owner's own work and the person is that owner, block it otherwise, and state the provider's terms in the warning before a subscription is chosen for unattended work</must>
</rule>

<rule id="output_rate" refs={[system.agents_ui, agents.agent_sessions]}>
<must>show a session's output rate in tokens per second as the difference between the output totals `parrot.agents` `Sessions.watch` reports over time, join readings closer than half a second, keep 30 of them, start again when the total goes back, and show the latest and peak rates while there are readings</must>
</rule>

## Agents on a host {#host_agents}

<rule id="host_agents" refs={[system.agents_ui, agents.agent_sessions]}>
<must>list the agents a host's profile installs and the agents its Parrot service finds that are there, but not a missing agent nobody asked for, with each one's status, version and whether it is signed in with an API key or whose account it uses, reading `Providers.list`</must>
</rule>

<rule id="host_agents_edit" refs={[system.agents_ui, quiet_ui]}>
<must>add an agent by adding it to the `parrot/agents` feature's configuration in the host's profile, checking the draft with `Profiles.check` and saving it with `Profiles.put`, remove one the same way after confirmation, apply the new revision with `rookery.hosts` `apply`, and offer Start a session for a ready agent, Sign in or Sign out through the provider methods, and Install for an enabled agent the service reports missing; only a caller with `manage` changes the list, and a managed host takes no agents</must>
</rule>

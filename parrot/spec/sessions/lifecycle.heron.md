# Starting, stopping and resuming {#lifecycle}

A [session](#principles.session) has an id, a provider, a [workspace](#principles.workspace), a
title, labels, a state and the sequence number of its last change.

<rule id="start_runs_the_cli" refs={[system.runtime, durable_sessions]}>
<must>start the provider's CLI in the session's folder while it handles `parrot.agents` `Sessions.start`, with the model, effort, mode, labels and first prompt the call gives, and fail the call and leave no session behind when the CLI can't start</must>
<then>a session that exists has had a CLI, and a client learns at once that a provider doesn't work</then>
</rule>

<rule id="start_preconditions" refs={[system.runtime, durable_sessions]}>
<must>refuse to start a session in a folder that doesn't exist, and in a provider that isn't `ready`</must>
</rule>

<rule id="states" refs={[system.runtime, durable_sessions]}>
<must>give a session one state: `starting` while its CLI starts, `idle` while it waits for a prompt, `running` during a turn, `waiting` while a turn waits for an answer to a request, `stopped` while no CLI runs it, `lost` when its CLI ended without saying why, and `unknown` when nothing better is known</must>
</rule>

<rule id="workspace_reported" refs={[system.runtime, durable_sessions]}>
<must>report a session's workspace as its folder, the root of its checkout, its branch and commit, and whether the folder is a linked worktree, and report only the folder when it is in no checkout</must>
</rule>

<rule id="titles_and_labels" refs={[system.runtime, durable_sessions]}>
<must>take a session's title from the call that starts it, or from its first prompt when the call gives none, keep the labels a client sets as they are, and let a client replace the title and all the labels later</must>
<then>a client can scope sessions to a project with a label</then>
</rule>

<rule id="list_filters" refs={[system.runtime, durable_sessions]}>
<must>answer `parrot.agents` `Sessions.list` with sessions newest change first, and narrow them by the folder they are in or under, by the checkout they belong to, by labels they all carry, by provider, by state and by a limit</must>
</rule>

<rule id="session_get" refs={[system.runtime, durable_sessions]}>
<must>answer `parrot.agents` `Sessions.get` with one session by its id, as it is now, and fail with `not_found` when no session has that id</must>
</rule>

<rule id="stop_keeps_history" refs={[system.runtime, durable_sessions]}>
<must>on `parrot.agents` `Sessions.stop`, end the session's CLI and keep the session with its history, and start the CLI again when a prompt comes, resuming the provider's record where the provider can</must>
</rule>

<rule id="clis_end_with_service" refs={[system.runtime, durable_sessions]}>
<must>start each CLI in a process group of its own, and where the system has a signal that ends a process when its parent does, ask for it</must>
<then>a service that crashes doesn't leave agents running, and stopping a CLI also stops what it started</then>
</rule>

<rule id="remove_forgets" refs={[system.runtime, durable_sessions]}>
<must>on `parrot.agents` `Sessions.remove`, stop the session and forget it, and leave the provider's own record of it alone, so that nothing still under way, such as a refresh of its checkout, brings it back or announces it</must>
</rule>

<rule id="turn_checkpoints" refs={[system.runtime, durable_sessions]}>
<must>take a `rookery.vcs` checkpoint of the session's repository at the start and the end of every turn, named for the session and the turn, without failing or holding up the turn when a checkpoint cannot be taken</must>
<then>a client sees what the session's files held before and after each turn</then>
</rule>

<rule id="session_checkpoints" refs={[system.runtime, durable_sessions]}>
<must>answer `parrot.agents` `Sessions.checkpoints` with each turn's start and end commits, the turn's id, oldest first, and mark a checkpoint taken for a rewind with turn 0 and a rewind flag</must>
</rule>

<rule id="rewind_files" refs={[system.runtime, durable_sessions]}>
<must>on `parrot.agents` `Sessions.rewind`, record a rewind checkpoint first, then put the session's files back to the start checkpoint of the turn named, or to a checkpoint it names from the list, leaving the conversation alone, and fail with `failed_precondition` while a turn runs and `not_found` when that turn or checkpoint isn't there</must>
</rule>

<rule id="remove_checkpoints" refs={[system.runtime, durable_sessions]}>
<must>on `parrot.agents` `Sessions.remove`, delete the session's checkpoints as well, best effort</must>
</rule>

<rule id="configure_live_or_later" refs={[system.runtime, one_contract]}>
<must>on `parrot.agents` `Sessions.configure`, apply a new model, effort or mode to the running CLI when the provider has the matching live feature, and at the CLI's next start when it hasn't</must>
</rule>

<rule id="ids_stay" refs={[system.runtime, durable_sessions]}>
<must>keep a session's id, its items' ids and its turns' ids the same for as long as the session exists, including when its CLI runs again</must>
</rule>

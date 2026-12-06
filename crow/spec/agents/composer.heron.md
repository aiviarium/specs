# Composer, steering, queueing and requests {#composer}

A session's chat composer configures the running agent, sends or steers prompts while work
is in flight, manages queued messages and displays approvals and questions inline.

<rule id="composer_input_and_chips" refs={[system.kit, phones_first]}>
<must>send on Enter, insert a newline on Shift+Enter, strip pasted rich markup to plain text, treat inline command or mention chips as atomic tokens (keeping the caret outside chips and removing a whole chip on one Backspace), and anchor trigger menus as popovers on desktop and full-width sheets above the composer on phones</must>
</rule>

<rule id="paste_chips" refs={[system.kit, phones_first]}>
<must>turn a plain-text paste over a set number of lines or characters into one Pasted text chip holding the text, expand it on click or Enter or Space, and paste inline with Mod+Shift+V</must>
<then>the sent prompt includes the chip's whole text</then>
</rule>

<rule id="prompt_recall_and_search" refs={[system.agents_ui, agents.agent_sessions]}>
<must>recall earlier prompts with ArrowUp and ArrowDown from the field's start and end, and open a Ctrl+R search list that filters the earlier prompts, moves with the arrow keys, puts one back with Enter and closes with Escape</must>
<then>Ctrl+R again moves to the next older match</then>
</rule>

<rule id="send_the_other_way" refs={[system.agents_ui, agents.agent_sessions]}>
<while>a turn runs</while>
<must>send to the other of queue and steer on Mod+Enter, queue from interrupt, and the chosen way when the other isn't offered; name the chord and the other way in the delivery selector</must>
</rule>

<rule id="command_argument_hints" refs={[system.kit, agents.agent_sessions]}>
<must>show a command's argument hint as muted ghost text after one command chip and spaces, outside the value and hidden from assistive technology, and read it through the field's description</must>
</rule>

<rule id="draft_stash" refs={[system.kit, phones_first]}>
<must>stash the composer's value, chips included, on Ctrl+S or Cmd+S, show a Draft stashed pill with Restore, return the stash after the next send, and swap the stash with the field on Restore</must>
<then>leave the browser's save dialog alone except while focus is in the composer, and let an app keep one stash per session</then>
</rule>

<rule id="session_mentions" refs={[system.agents_ui, agents.agent_sessions]}>
<must>group other sessions on the same machine and workspace in the `@` menu newest first (at most 20), and when a picked session is sent add its last 40 items' last assistant text, cut at 16 KiB, to the prompt as context</must>
<then>a history read that fails is a warning and doesn't block the prompt</then>
</rule>

<rule id="stop_and_clear_queue" refs={[system.agents_ui, agents.agent_sessions]}>
<while>a turn runs and prompts wait in the queue</while>
<must>offer Stop and clear the queue in the queue's menu, confirm with the number of prompts, then interrupt and take out each queued prompt in order</must>
</rule>

<rule id="cite_selection" refs={[system.agents_ui, agents.agent_sessions]}>
<while>a selection in the transcript isn't empty</while>
<must>add its text as a chip holding it on Ctrl+L or Cmd+L, and leave the keystroke alone when the selection is empty or outside the transcript</must>
<then>the prompt includes the selection</then>
</rule>

<rule id="changes_mention" refs={[system.agents_ui, agents.agent_sessions]}>
<while>the session works in a repository</while>
<must>offer the working copy's uncommitted changes in the `@` menu, and when sent add the changed files and branch to the prompt as context</must>
<then>a status read that fails is a warning and doesn't block the prompt</then>
</rule>

<rule id="send_key" refs={[system.kit, phones_first]}>
<must>let a person choose Enter or Mod+Enter to send, with Mod+Shift+Enter sending the other way under Mod+Enter; a phone always inserts a newline on Enter and sends from the button</must>
</rule>

<rule id="agent_commands_menu" refs={[system.agents_ui, agents.agent_sessions]}>
<must>populate the composer's `/` trigger menu from the active agent provider's declared commands and skills so a prompt starting with `/name` invokes the chosen command or skill</must>
</rule>

<rule id="chat_commands" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer `/copy` and `/export` in the composer's `/` menu, copying the conversation as Markdown or saving it as a Markdown file as the chat's menu does, without sending anything to the agent, and leave the agent's own commands of those names out of the menu</must>
</rule>

<rule id="shell_commands" refs={[system.agents_ui, agents.agent_sessions]}>
<must>run a message that starts with `!` as a shell command in the session's terminal, as Run in terminal does, without sending it to the agent, and say in a toast when the machine has no terminals</must>
<then>files attached stay attached for the next message</then>
</rule>

<rule id="session_configuration_choices" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer model, effort (filtered to what the chosen model supports) and mode selectors in the composer whenever the provider has multiple choices, applying changes through session configuration and showing an informational toast if the provider applies a non-live change only when the agent restarts</must>
</rule>

<rule id="steer_queue_and_interrupt" refs={[system.agents_ui, agents.agent_sessions]}>
<while>an agent turn is running</while>
<must>offer a Stop control to interrupt the turn and a delivery selector listing the provider's supported modes (Steer first when supported, Queue, and Interrupt when supported), and leave the choice to the service until provider capabilities load</must>
</rule>

<rule id="queue_management_and_pause" refs={[system.agents_ui, agents.agent_sessions]}>
<must>mark queued user prompts with a Queued indicator and a Take out of the queue action, and display a composer notice whenever interrupting a turn pauses pending queued messages</must>
</rule>

<rule id="answering_agent_requests" refs={[system.agents_ui, agents.agent_sessions]}>
<must>present open agent requests at the end of the transcript in oldest-first order: approvals as an approval card showing the affected command, paths or host with Allow once, Allow for longer, Deny and any extra provider choices; questions as a form supporting single-select, multi-select and free text; text input and sign-in prompts with codes and web-only links; and a free-text fallback for unknown request kinds</must>
</rule>

<rule id="composer_path_drop" refs={[system.agents_ui, agents.agent_sessions]}>
<must>take a file or folder dragged from the Files tab into the composer as an @ mention of it</must>
</rule>

<rule id="composer_cite" refs={[system.agents_ui, agents.agent_sessions]}>
<must>cite the selected text of a file, diff, terminal or the transcript in the composer on Mod+L, labelled with its file and lines where known</must>
</rule>

<rule id="composer_outbox" refs={[system.agents_ui, agents.agent_sessions]}>
<must>keep a message sent while the hub can't be reached in an outbox on the device, show it as waiting in the conversation with Cancel and Send now, and send it in order once the connection is back</must>
</rule>

<rule id="composer_optimistic_send" refs={[system.agents_ui, agents.agent_sessions]}>
<must>show a sent message in the conversation at once, marked as sending, until the session's own copy of it arrives or the send fails</must>
</rule>

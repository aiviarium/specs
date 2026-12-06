# Agent sessions and transcripts {#sessions}

Parrot runs coding agents on each machine and exposes them through facets implementing
`parrot.agents`. Crow discovers every machine's facet automatically and draws their
sessions and live conversations.

<rule id="mount_across_agent_facets" refs={[system.agents_ui, agents.agent_sessions]}>
<must>mount once under the `parrot.agents` namespace while any machine advertises a `parrot.agents` facet, discovering machines on the hub and refreshing when hub facets change</must>
</rule>

<rule id="global_and_project_agent_lists" refs={[system.agents_ui, navigation.one_nav_tree]}>
<must>register an inline root Agents collection listing sessions across all machines (with a badge counting sessions waiting for a person's answer), a project-scoped Agents collection (`browse` [purpose](#navigation.nodes.purpose)) filtering sessions by their `project` label, and a full-bleed Chat page per session showing its machine, workspace path and branch or worktree in the page head</must>
</rule>

<rule id="start_session_dialog" refs={[system.agents_ui, agents.agent_sessions]}>
<must>provide a New session dialog (opening at most once even when a sessions list renders in multiple panes) to pick machine, absolute folder path, ready agent provider, compatible model, effort, mode and an optional opening prompt, remembering last choices per device, defaulting to known project or machine folders, tagging project-started sessions with the project's label and opening the chat immediately</must>
</rule>

<rule id="start_in_background" refs={[system.agents_ui, agents.agent_sessions]}>
<must>start the session in the background on Mod+Shift+Enter in the first message of the start dialog, or with Start in background once a first message is typed; the dialog remains open with the same machine, folder, agent and settings, the message is cleared and focused, and a toast confirms the start and opens the session</must>
<then>Mod+Enter still starts the session and opens it</then>
</rule>

<rule id="starter_prompts" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer starter prompts under an empty first message in the start dialog, each filling the message when chosen without starting the session</must>
</rule>

<rule id="start_custom_model" refs={[system.agents_ui, agents.agent_sessions]}>
<must>accept a model id the provider doesn't list in the start dialog, sending it as typed and saying it isn't in the provider's list</must>
</rule>

<rule id="agent_switcher" refs={[system.agents_ui, agents.agent_sessions]}>
<must>open a switcher on Mod+J listing agent sessions in attention order (needs you, failed, working, unread, then newest) under Needs you, Working and Recent, at most 30, and open one with Enter or Mod+1 to Mod+9</must>
</rule>

<rule id="session_directory_and_actions" refs={[system.agents_ui, quiet_ui]}>
<must>keep the sessions list live across machines via a reconnecting watch, and reconnect at once when the device comes back online or the page becomes visible, mark only sessions that are active or waiting on a person (leaving idle sessions unmarked), and offer Rename, Stop and Remove in each session's menu</must>
</rule>

<rule id="session_row_stats" refs={[system.agents_ui, agents.agent_sessions]}>
<must>show on each session row the lines added and removed in its folder's uncommitted changes</must>
</rule>

<rule id="chat_inspector" refs={[system.agents_ui, quiet_ui]}>
<must>draw a session's chat beside an inspector with Changes, Files and Terminal tabs when the host offers a checkout, version control and terminals, where Changes lists the working copy's files against HEAD with their kind and added and removed counts, reloading when a turn ends and on Refresh, Files lazily lists the checkout's folders and shows a chosen file read-only with a way to open it in the editor, and Terminal joins the session's terminal, and offer a page action that toggles the inspector</must>
</rule>

<rule id="changes_sources" refs={[system.agents_ui, quiet_ui]}>
<must>let the Changes tab show the working copy's uncommitted changes or one of the last 20 commits of the current branch, picked from a select in its head, reading a commit's changes against its first parent</must>
<then>the tab reloads after a turn ends only while it shows the uncommitted changes</then>
</rule>

<rule id="changes_viewed" refs={[system.agents_ui, quiet_ui]}>
<must>offer Viewed on each changed file's header, folding a viewed file and counting viewed files in the tab's head, and keep the marks on the device per checkout and source, where a file whose patch changed since it was marked shows as not viewed again</must>
</rule>

<rule id="changes_filter" refs={[system.agents_ui, quiet_ui]}>
<must>filter the Changes tab's files by a text that their path contains, ignoring case</must>
</rule>

<rule id="changes_branch" refs={[system.agents_ui, quiet_ui]}>
<must>offer the branch's changes as a source of the Changes tab when the checkout is on a branch other than its default branch, showing the working copy against the merge base of HEAD and the default branch from `Repository.mergeBase`, and reloading after a turn ends</must>
<then>a checkout on its default branch, or a host without the method, offers the uncommitted changes and the commits alone</then>
</rule>

<rule id="changes_discard" refs={[system.agents_ui, quiet_ui]}>
<must>offer Discard on each file of the uncommitted changes, which after a confirmation puts the file back as it is at HEAD with `WorkingCopy.discard`, deleting it when it is untracked, and reloads the tab</must>
</rule>

<rule id="changes_hunks" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer Revert on each hunk of an uncommitted file's diff, which takes that hunk back in the working copy and offers Undo, and Stage when the repository stages changes, which stages that hunk alone</must>
<then>a hunk that no longer applies doesn't change anything and the diff reloads</then>
</rule>

<rule id="changes_stats" refs={[system.agents_ui, agents.agent_sessions]}>
<must>show the lines added and removed for each file and in total for the shown changes</must>
</rule>

<rule id="changes_comments" refs={[system.agents_ui, agents.agent_sessions]}>
<must>let the person comment on selected lines of a diff in the Changes tab, keep the comments with the session until sent, and send them to the agent as one review with each comment's file, lines and excerpt</must>
</rule>

<rule id="changes_find" refs={[system.agents_ui, agents.agent_sessions]}>
<must>find text in the Changes tab's diffs, showing only files that hold it, highlighting each match, and stepping through them with Enter and Shift+Enter</must>
</rule>

<rule id="subagents_tab" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer a Subagents tab in the chat's inspector listing the session's subagents with their status, steps and duration, revealing one in the conversation when chosen and opening its own session where it has one</must>
</rule>

<rule id="side_chats" refs={[system.agents_ui, agents.agent_sessions]}>
<must>start side chats from a session's inspector, as sessions in the same folder with the same agent that are told not to change files, list them there, and keep them out of the sessions lists</must>
</rule>

<rule id="terminal_to_chat" refs={[system.agents_ui, agents.agent_sessions]}>
<must>put a terminal's selection, or its last lines when nothing is selected, into the composer from the terminal's Add to chat, and cite a terminal selection on Mod+L</must>
</rule>

<rule id="terminal_tabs" refs={[system.agents_ui, agents.agent_sessions]}>
<must>show a session's terminals as tabs in its Terminal tab, opening another in the session's folder and closing one from its tab</must>
</rule>

<rule id="open_in_editor" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer, on the desktop app for a session on the same computer, to open its folder or a file from its Files tab in an installed editor or the file manager, remembering the editor last used</must>
</rule>

<rule id="live_transcript_and_follow" refs={[system.agents_ui, agents.agent_sessions]}>
<must>stream a session's turns, items and requests live (resuming from the last seen sequence number on reconnect), auto-following the bottom while the reader is near the end (pausing when scrolled up and resuming on returning to the bottom), and displaying agent errors when a stopped session failed</must>
</rule>

<rule id="transcript_rendering_and_safety" refs={[system.agents_ui, agents.agent_sessions]}>
<must>render user prompts, safe Markdown responses (permitting only web and mail links and never injecting raw HTML), collapsible tool steps that reveal output on press, changed files as diffs, and any unknown future item kind as a generic step</must>
</rule>

<rule id="rich_replies" refs={[system.agents_ui, agents.agent_sessions]}>
<must>open a reply's `file:line` references inside the session's folder in the host's editor at the line, show data images and load a web image only when the reader asks for it, draw Mermaid fences at a strict security level with their source a click away, render `$…$`, `$$…$$` and `math` fences with KaTeX without trusted commands, and draw plans as cards with progress and step states</must>
<then>a reference outside the session's folder, or climbing out of it, stays text, and Mermaid and KaTeX load only with a block that needs them</then>
</rule>

<rule id="plan_review" refs={[system.agents_ui, agents.agent_sessions]}>
<must>draw a proposed plan's open approval in its card, with Start answering the request's allow choice and Revise answering the other choice with the text a person writes, and leave that request out of the requests list while the plan is in the transcript</must>
<then>the card shows an accepted plan as Accepted and a revised one as Revised with no controls, and both answers are busy until they settle</then>
</rule>

<rule id="html_preview" refs={[system.agents_ui, agents.agent_sessions]}>
<must>show HTML and SVG fences as source until a person asks to preview them, then draw them in a frame sandboxed only with `allow-scripts`, with no referrer, a policy that allows inline script and style and only data images and fonts, and a fixed 320 or 640 px height</must>
<then>the policy is the first thing in the frame's document, and the frame doesn't load anything from the network</then>
</rule>

<rule id="chart_renders" refs={[system.agents_ui, agents.agent_sessions]}>
<must>draw `vega-lite` fences as SVG charts with Vega's expression interpreter rather than generated code, a loader that refuses every URL and file, no action menu, and the page's light or dark theme, with their source a click away</must>
<then>a fence that isn't valid JSON, names data by URL or fails to draw shows its source with "Couldn't draw this chart", and Vega loads only with a block that needs it</then>
</rule>

<rule id="run_snippets" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer Run in terminal on shell snippets when the session's machine has terminals, running the fence's whole text (a console's `$ ` and `# ` lines without their prompt) in the session's terminal, opening one when there is none, and bringing the terminal into view</must>
<then>a failure is said in a toast</then>
</rule>

<rule id="approval_feedback" refs={[system.agents_ui, quiet_ui]}>
<must>offer a denial with feedback in an approval's chevron menu, sending the text with the deny choice, and when an approval's command may be edited show it in a monospace field marked Edited when it differs, sending the command with the allow choice only when it changed</must>
</rule>

<rule id="turn_timers" refs={[system.agents_ui, agents.agent_sessions]}>
<must>time each turn as "Working for" while it runs and "Worked for" once it ends, and time each reasoning step as "Thought for"</must>
</rule>

<rule id="folded_step_runs" refs={[system.agents_ui, quiet_ui]}>
<must>fold two or more finished steps under one summary row that counts their failures and expands to the steps</must>
</rule>

<rule id="message_bars" refs={[system.agents_ui, quiet_ui]}>
<must>give each prompt and ended reply a bar with Copy and the time, and each ended reply its model, usage and stop when it wasn't a normal end; show the bar only on hover or focus, except always on the last reply and on touch</must>
</rule>

<rule id="zen_mode" refs={[system.agents_ui, phones_first]}>
<must>offer a zen mode that hides tool steps and changed files while keeping prose, notes and reply bars, remembered per device</must>
</rule>

<rule id="transcript_export" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer copying and downloading the transcript as Markdown, leaving out queued prompts and reasoning text</must>
</rule>

<rule id="jump_to_latest" refs={[system.agents_ui, agents.agent_sessions]}>
<must>while the reader is scrolled away from the end, show Jump to latest with a mark when new replies arrive, and make End jump there</must>
</rule>

<rule id="session_terminal" refs={[system.agents_ui, agents.agent_sessions]}>
<must>find the session's terminal among the host's sessions with `rookery.host` `Sessions.list` as the newest running terminal labelled with the session, join it with `Sessions.attach` as a viewer who types, show its title and the program's status word, offer to open a terminal in the session's workspace with `Terminals.run` and the session's label when there is none, join again after a dropped stream while the terminal still runs, and say when it ended with a way to find another</must>
</rule>

<rule id="terminal_servers" refs={[system.agents_ui, agents.agent_sessions]}>
<must>show the local server addresses a session's terminal printed as links in its head, opening them in the browser for a session on the same computer</must>
</rule>

<rule id="cli_handoff" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer, for an idle Claude Code or Codex session, to continue it in its own CLI in a new terminal of the session, resumed on the same conversation, and show above the composer while that terminal runs</must>
</rule>

<rule id="project_scripts" refs={[system.agents_ui, agents.agent_sessions]}>
<must>keep named scripts per project, run one in a new terminal of the session from its Terminal tab, add, edit and remove them there, and run the ones marked for setup when a session starts in a new worktree</must>
</rule>

<rule id="terminal_split" refs={[system.agents_ui, agents.agent_sessions]}>
<must>split a session's Terminal tab into two terminals side by side, choosing a tab into the focused one</must>
</rule>

<rule id="terminal_fix" refs={[system.agents_ui, agents.agent_sessions]}>
<must>send a terminal's selection, or its last lines, to the session's agent with a request to fix what failed, from the terminal's Fix with the agent</must>
</rule>

<rule id="session_checkout" refs={[system.agents_ui, agents.agent_sessions]}>
<must>show the branch or worktree a session works in and how many paths changed, reading `rookery.vcs` `Repository.info` and `WorkingCopy.status` through the host's provider and falling back to the branch the session started on, badge a checkout that is a worktree, and read it again after a turn ends</must>
</rule>

<rule id="session_worktree" refs={[system.agents_ui, agents.agent_sessions]}>
<must>when a checkout's provider advertises branches or worktrees, offer to start a session on a new branch with `WorkingCopy.createBranch` or in a new worktree with `WorkingCopy.addWorktree`; the worktree's folder defaults beside the checkout and is named for the branch, the person can type another absolute path, and the session starts in the worktree so the original checkout is left as it was</must>
</rule>

<rule id="loading_skeletons" refs={[system.agents_ui]}>
<must>show the sessions list, a chat's transcript and the inspector's Changes and Files tabs as skeletons of their layout while their first data loads</must>
</rule>

<rule id="batched_updates" refs={[system.agents_ui]}>
<must>apply a session's streamed updates to the view at most once per frame, and draw a Changes list of more than 200 files windowed</must>
</rule>

<rule id="rewind_files" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer, on a user message of a session whose host keeps checkpoints, to rewind the session's files to before it after a confirmation, with an undo</must>
<then>the conversation stays as it is</then>
</rule>

<rule id="start_machine_load" refs={[system.agents_ui, agents.agent_sessions]}>
<must>show each machine's CPU and memory use and its active sessions in the machine picker of the start dialog, read while the dialog is open</must>
</rule>

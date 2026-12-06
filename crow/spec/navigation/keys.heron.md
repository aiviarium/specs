# Keyboard ownership and command palette {#keys}

Keyboard shortcuts follow strict ownership boundaries so editors, text inputs and menus
never fight shell chrome, and one command palette opens every destination, item, page
action and command.

<term id="esc_stack" aliases={["Esc stack"]}>
The ordered stack of dismissible shell layers (menus, dialogs, panels, side segments and
edit modes) where pressing Escape closes only the newest layer.
</term>

<rule id="fields_take_keys_first" refs={[system.shell, navigation.one_nav_tree]}>
<while>focus is inside a text field, select control or rich editable surface</while>
<must>leave typing, editing and navigation shortcuts to the field, except a shell command whose binding opts into fields, such as Ctrl/Cmd+K for the palette</must>
</rule>

<rule id="claimed_events_ignored" refs={[system.shell, navigation.one_nav_tree]}>
<must>listen for shell shortcuts after content handlers in the bubble phase and ignore any key event that content already handled, that belongs to an input composition, or that arrives while a menu, sheet, dialog or flow is open</must>
</rule>

<rule id="escape_closes_top_layer_only" refs={[system.shell, navigation.one_nav_tree]}>
<when>the person presses Escape</when>
<must>close only the newest active layer on the [Esc stack](#navigation.keys.esc_stack) and stop the key there so closing a menu or panel never also moves back</must>
</rule>

<rule id="standard_shell_shortcuts" refs={[system.shell, navigation.one_nav_tree]}>
<must>bind Ctrl/Cmd+[ and ] (plus Alt+Left/Right and mouse back/forward buttons) to history, Ctrl/Cmd+1 through 9 to the current [level](#navigation.nodes.level)'s pages, Ctrl/Cmd+B and Ctrl/Cmd+Alt+B to toggle the left and right side bars, Ctrl/Cmd+Shift+P and Ctrl/Cmd+K to the palette, and workbench tab and group shortcuts (split, new tab, close tab, switch tab and focus group)</must>
</rule>

<rule id="keybindings_dispatch" refs={[system.shell, navigation.one_nav_tree]}>
<must>dispatch each command's shortcut from one document listener in list order, skipping events content already claimed, an open layer or an input method composition; run a command in a text field only when it opts into fields, and let hub preference overrides replace or remove its binding</must>
<then>the first matching command in list order runs</then>
</rule>

<rule id="region_focus" refs={[system.shell, navigation.one_nav_tree]}>
<must>move focus to the next region on F6 and the previous on Shift+F6, among the side bar, the head bar, the page, the inspector and the composer where shown, returning to the element last focused in that region</must>
</rule>

<rule id="shortcuts_page" refs={[system.shell, navigation.one_nav_tree]}>
<must>offer a Keyboard shortcuts settings page grouping commands by their group, showing each binding as a chord chip that records the next chord (Escape cancels and Backspace removes it), with Reset to default and Remove shortcut, a search field, and a warning on a binding shared with another command</must>
</rule>

<rule id="shortcuts_sheet" refs={[system.shell, navigation.one_nav_tree]}>
<must>offer a read-only Keyboard shortcuts sheet bound to Mod+/ with the same groups and bindings in two columns</must>
</rule>

<rule id="pane_scoped_find" refs={[system.shell, navigation.one_nav_tree]}>
<when>the person presses Ctrl/Cmd+F in the workbench</when>
<must>open or focus the search field of the focused pane, falling back to the pane under the pointer or the last interacted pane, and leaving the key alone if no searchable pane applies</must>
</rule>

<rule id="palette_go_and_search" refs={[system.shell, navigation.one_nav_tree]}>
<must>list all reachable navigation destinations (matched by label and keywords) in the command palette's default mode, and once text is typed also search navigable items across root collections and collections on the active stack</must>
</rule>

<rule id="palette_commands_and_switcher" refs={[system.shell, navigation.one_nav_tree]}>
<must>switch the command palette to actions with `>` (module commands, current page actions, available panels and shell actions) and to a quick switcher of the current [level](#navigation.nodes.level)'s pages with `:` showing their number shortcuts</must>
</rule>

<rule id="palette_on_phone" refs={[system.shell, phones_first]}>
<when>opened on a [phone](#principles.phone_viewport)</when>
<must>present the command palette full screen with a visible Cancel control</must>
</rule>

<rule id="go_to_file" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer Go to file on Mod+P while a session whose machine has version control is shown, listing the files of its checkout from `Repository.files` in a palette ranked as the command palette ranks, and open a picked file in the host's editor as a reply's file reference does</must>
<then>a list that stopped at its limit says so in the palette's placeholder, and a machine without version control doesn't offer Go to file</then>
</rule>

<rule id="find_in_files" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer Find in files on Mod+Shift+F while such a session is shown, searching its working copy with `Repository.search` 250 ms after typing stops, listing each match as its path and line with the line's text, and open a picked match in the host's editor at its line</must>
<then>an answer to an older query is dropped, and a failed search shows its reason as the palette's only row</then>
</rule>

<rule id="find_in_chat" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer Find in the chat on Mod+F while a session's chat is shown, highlighting every case-insensitive match of the typed text in the transcript's shown text, with the count, the current match scrolled into view, Enter and Shift+Enter for the next and the previous, and Escape closing the bar and clearing the highlights</must>
</rule>

<rule id="session_setting_keys" refs={[system.agents_ui, agents.agent_sessions]}>
<must>offer Switch model on Mod+Shift+M and Switch effort on Mod+Shift+E while a session is shown, each listing the choices of the session's agent in a palette with the current one marked and favourite models first, and change the session's setting with `Sessions.configure` when one is picked</must>
<then>an agent with only one choice leaves both keys alone</then>
</rule>

<rule id="cycle_mode_key" refs={[system.agents_ui, agents.agent_sessions]}>
<must>move the session to its agent's next mode, wrapping after the last, on Shift+Tab while focus is in the session's composer</must>
<then>Shift+Tab elsewhere moves focus back as usual, and an agent with only one mode leaves Shift+Tab alone</then>
</rule>

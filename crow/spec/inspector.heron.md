# Inspector {#inspector}

The inspector is a page's second pane at the end, holding tool tabs that belong to what the page shows: a
checkout's changes and files, a terminal, and, in time, a preview, change requests, subagents and side chats.

<rule id="inspector_tabs" refs={[system.kit, quiet_ui]}>
<must>draw a page's main content and a collapsible inspector at its end and keep the open tabs, the active tab and the size on the device, drawing each open tab with its label, icon and optional badge, closing a tab from its own close control, adding a tab that is closed from a plus menu, reopening the last of the last ten closed tabs with Ctrl+Shift+T while focus is inside the inspector, and promoting a tab to the main view on Ctrl/Cmd+click when the caller offers it</must>
</rule>

<rule id="inspector_split" refs={[system.kit, quiet_ui]}>
<must>split the inspector into at most two stacked groups, each with its own tab strip and active tab, ending split mode when either group has no tabs, and keep the split's size on the device</must>
</rule>

<rule id="inspector_phone_sheet" refs={[system.kit, phones_first]}>
<must>on a phone, draw an open inspector as a full-height sheet over the page rather than a side pane, with the same tabs and strip, and leave it closed until the person asks for it</must>
</rule>

<rule id="inspector_keeps_content" refs={[system.kit, quiet_ui]}>
<must>keep the page's main content mounted while the inspector opens, closes or splits</must>
<then>a draft, a scroll position or a focused field in the page is kept when the inspector is toggled</then>
</rule>

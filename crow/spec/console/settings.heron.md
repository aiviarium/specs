# Settings {#settings}

Crow combines device-local app settings and Magpie's layered hub settings inside one
Settings subject without creating separate settings screens per host or project.

<rule id="app_vs_hub_settings" refs={[system.shell, console.rookery_without_private_api]}>
<must>group device-only app settings (Appearance, Hubs, Servers and Sign-in) under This app (keeping their values on the local device and never sending them to the hub) and place Magpie's settings categories, Notifications, Plugins, Plugin sources and About under Hub</must>
</rule>

<rule id="dynamic_settings_categories" refs={[system.console, console.rookery_without_private_api]}>
<must>register one Settings page per Magpie settings category with every setting's title and key indexed as searchable keywords, refreshing categories when opened so newly installed plugins' settings appear without a reload</must>
</rule>

<rule id="scope_follows_workspace" refs={[system.console, navigation.one_nav_tree]}>
<when>a person opens Settings from inside a host or project [workspace](#navigation.nodes.workspace)</when>
<must>pre-select that workspace's scope in the settings page head's level picker, list only settings writable or applicable at the chosen level, and keep the selected level as the person moves between settings pages</must>
</rule>

<rule id="setting_row_controls" refs={[system.console, quiet_ui]}>
<must>show each setting's resolved source layer and modified marker, save switches and choices immediately while offering Save and Discard for edited text, support filtering to "Only changed here", and provide Reset, Lock (where permitted) and Copy in each setting's menu</must>
</rule>

<rule id="app_setting_help" refs={[system.console, quiet_ui]}>
<must>give every setting on the device's Appearance page a one-line description of what it does under its label, and include each hub setting's description in what Settings search matches</must>
</rule>

<rule id="app_setting_reset" refs={[system.console, quiet_ui]}>
<must>mark an Appearance setting that differs from its default and offer a Reset control beside its label that sets it back, and offer Reset appearance for the whole page, which keeps the theme and offers Undo in a toast</must>
</rule>

<rule id="slider_values" refs={[system.console, quiet_ui]}>
<must>let a slider's shown value be typed, committing on Enter or when focus leaves, clamped to its range and step, with Escape restoring the shown value, and reset a slider that has a default on double-click</must>
</rule>

# Desktop tools for agents {#desktop_tools}

A workstation's shared desktop is steered by agents through `box desktop` and `box mcp`, the same
tools on the command line and as MCP tools, behind one lock.

<rule id="desktop_lock" refs="system.host_daemon">
<must>hold one lock file in the runtime directory, or in `/tmp/rookery-UID` where that is not writable, for as long as a tool acts on the desktop, so two callers never act on it at once, and end a program it runs after 20 seconds</must>
<rationale>`wait_change` holds the lock for each screenshot only, so it never keeps others out while it waits</rationale>
</rule>

<rule id="desktop_tools" refs="system.host_daemon">
<must>offer the tools `screenshot`, `click`, `double_click`, `drag`, `move`, `mouse_down`, `mouse_up`, `type`, `key`, `hold_key`, `release_key`, `scroll`, `clipboard`, `windows`, `focus`, `wait_change`, `tree` and `click_element`, check each argument against its range and refuse an unknown one, and let a person pause the tools that act on the desktop, which then refuse until it is resumed</must>
<then>`windows` answers each window's `id`, `desktop`, `pid`, `x`, `y`, `w`, `h` and `title`; `wait_change` takes screenshots every 500 ms, whole or of a region, until their SHA-256 differs from the first or its timeout passes, and answers whether it changed and after how many milliseconds</then>
</rule>

<rule id="desktop_screenshot" refs="system.host_daemon">
<must>answer a screenshot as a PNG of the whole screen, of one window, or of one region, drawn with a labelled grid every N screen pixels when asked, and shrunk to a target width when asked, with its width, height and scale</must>
<then>the scale is the screen pixels per image pixel, 1 when the image is not shrunk, so an agent multiplies a point of the image by it; a grid's labels are screen coordinates, whatever the scale</then>
</rule>

<rule id="desktop_tree" refs="system.host_daemon">
<must>answer `tree` as the AT-SPI tree of the session, or of one window, as JSON elements with `role`, `name`, `states`, `bounds`, `actions`, `path` and `children`, at most 12 levels deep and 2000 elements, marked `truncated` when cut, and let `click_element` run the first action of the element at a path, or click the centre of its bounds when it has none</must>
<then>a path is the child indexes from the desktop root, such as `0/3/1`; the session starts with accessibility on, so applications started in it appear</then>
</rule>

<rule id="desktop_mcp" refs="system.command_line">
<must>serve the same tools as an MCP server on standard input and output, as newline-delimited JSON-RPC 2.0 that answers `initialize`, `ping`, `tools/list` and `tools/call` and takes `notifications/initialized`, with a screenshot as an image content block followed by its size and scale as text, and a tool's failure as an error result</must>
</rule>

<rule id="desktop_env" refs="system.command_line">
<must>start `box desktop` and `box mcp` again through `agent-env` once, so the display, its Xauthority and the session bus are set, from any shell of the agent</must>
<rationale>a variable it sets for the second start stops a third</rationale>
</rule>

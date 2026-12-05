# Health {#health}

A hub's Health view says what is wrong with everything the hub runs, from what its
integrations read, so that finding a fault doesn't take a server shell.

<rule id="health_sources" refs={[system.shell, quiet_ui]}>
<must>draw a Health view among the hub's own pages that reads at once every health source the mounted integrations offer under the capability `crow.health:<facet>` of the facet they mount for, shows each source's findings with errors before warnings, then the tables it read, and says when no integration offers a source</must>
<then>the cause of a failure reads before what follows from it, whichever integration knows it</then>
</rule>

<rule id="health_source_errors" refs={[system.shell]}>
<must>show a source that can't be read with the error that stopped it in its place, keep showing the other sources, and list the page's own calls that failed lately, newest first</must>
</rule>

<rule id="health_bundle" refs={[system.shell]}>
<must>collect a diagnostics bundle as JSON on request, holding the app's and the session's versions, the page's recent failed calls, the facets and schema state and what each source read, with the value of every key that may name a secret replaced</must>
<then>the bundle can go to whoever helps, and no secret goes with it</then>
</rule>

<rule id="rookery_health" refs={[system.console, console.rookery_without_private_api]}>
<must>offer, for each mounted `rookery.console` facet, a health source with each host's link, its daemon's and terminal holder's versions and its quarantined facets, the plugins with their restarts, the server's version and upgrade, the failed jobs, and the warnings and errors the server logged ([its health](#rookery.setup.health)), and show what an older server has when it lacks problems or restarts</must>
<then>the health view lists the findings `rookery health` prints</then>
</rule>

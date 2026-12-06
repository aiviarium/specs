# A mirror of the sessions on the server {#mirror}

<rule id="mirror_when_magpie" refs={[system.store, sessions.durable_sessions]}>
<while>the host's hub offers Magpie's apps, data and access interfaces to the service</while>
<must>keep one row per session in a collection of the host node's own namespace, with its provider, title, folder, state, labels, times, the principal that started it and its searchable text, and write a change within seconds</must>
<then>a client lists and searches the sessions of a host that is off</then>
</rule>

<rule id="mirror_grants_creator" refs={[system.store, sessions.durable_sessions]}>
<must>grant the principal that started a session view on its row, and nobody else</must>
<then>a session's text is visible on the server to the person whose session it is, as on the host</then>
</rule>

<rule id="mirror_resyncs" refs={[system.store, sessions.durable_sessions]}>
<must>bring the mirror up to date whenever Magpie becomes reachable again: write every session changed since its row, and delete the rows of sessions the host no longer has</must>
</rule>

<rule id="mirror_optional" refs={[system.store, sessions.durable_sessions]}>
<while>the hub offers no Magpie</while>
<must>work as before, and say once in its log that it keeps no mirror</must>
</rule>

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

<rule id="inbox_notices" refs={[system.store, sessions.durable_sessions]}>
<must>tell the principal that started a session, in their Magpie inbox when the hub offers Magpie's notifications interface, when its agent goes from no request to one waiting (once per request), when its error appears or changes (once per message), and when a turn that ran two minutes or more ends without one (once per turn), titled with the session and what happened, with a link to the session and the session in the data; without the interface, send nothing and say once in its log</must>
<then>a person hears of an agent that needs them, failed or finished while they are away from the terminal</then>
</rule>

<rule id="inbox_answers" refs={[system.store, sessions.durable_sessions]}>
<must>offer an approval's choices that allow or deny it once as the answers of its inbox notice, and, when the hub offers Magpie's events interface, answer the request with the choice the person who started the session gives there, recorded as theirs</must>
<then>an answer to a request that is already closed changes nothing, and without the events interface the notices offer no answers</then>
</rule>

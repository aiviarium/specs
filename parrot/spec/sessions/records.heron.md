# Records and attaching {#records}

Agent CLIs keep their own [records](#principles.record) of sessions, such as transcripts. A
provider with the `attach` feature can read them.

<rule id="discover_records" refs={[system.provider, durable_sessions]}>
<must>answer `parrot.agents` `Sessions.discover` with the records of every provider with the `attach` feature, newest first, with the provider's own id for it, the folder and title it has, when it last changed and the session it is attached as when it is attached, and narrow the list by provider, folder and a limit</must>
</rule>

<rule id="attach_a_record" refs={[system.provider, durable_sessions]}>
<must>on `parrot.agents` `Sessions.attach`, make a record a session whose origin is `external` and whose history is read from the record, marking those items with the source `transcript`, and answer the same session when the same record is attached again</must>
</rule>

<rule id="follow_while_unowned" refs={[system.provider, durable_sessions]}>
<while>no CLI of the service runs an attached session and its provider has the `follow` feature</while>
<must>follow the record as it grows and report what it gains as the session's items and turns</must>
<then>a CLI running in a terminal of the host shows up as it works</then>
</rule>

<rule id="prompt_takes_over" refs={[system.provider, durable_sessions]}>
<must>stop following an attached session when a prompt comes for it, and resume it in a CLI of the service</must>
</rule>

<rule id="search_sessions" refs={[system.store, durable_sessions]}>
<must>answer `parrot.agents` `Sessions.search` with the sessions whose title or item text has every word of the query, words matched by prefix and without regard to case, the best match first, each with the matching item and a passage of about twenty words around the match, after the query's provider, folder and label conditions</must>
</rule>

<rule id="usage_report" refs={[system.store, durable_sessions]}>
<must>answer `parrot.agents` `Sessions.usage` with the turns that ended in the time given added up by hour or by day in UTC and by provider and model, the earliest period first, a cost only over turns that had one, and refuse an empty time or more than 2,000 periods</must>
</rule>

<rule id="turn_model" refs={[system.provider, durable_sessions]}>
<must>record on each turn the model the session had when the turn started</must>
</rule>

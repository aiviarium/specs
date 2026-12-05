# Jobs {#jobs}

Rookery keeps jobs for its own long work and for its features and plugins, in `rookery.jobs`.
A job may name a subject, the resource it acts on, such as `host://<id>`.

<rule id="jobs_seen" refs="system.server">
<must>show a job to the principal that made it, to a caller with `view` on its subject and to administrators, and answer any other caller as if the job didn't exist</must>
</rule>

<rule id="jobs_controlled" refs="system.server">
<must>let the principal that made a job, a caller with `manage` on its subject and administrators cancel it or retry it, and record the caller as the maker of the retry</must>
</rule>

<rule id="jobs_enqueued" refs="system.server">
<must>enqueue a job with its kind, its typed parameters, a subject, a time to run it at, an idempotency key and at most 1000 attempts, take the caller as its maker, accept only a kind under the caller's own prefix and a subject on which the caller has `use`, and answer the job's id</must>
</rule>

<rule id="no_leases" refs="system.server">
<must>answer the calls of the interface's `Leases` service as unimplemented, since Rookery keeps no leases</must>
</rule>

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

<rule id="rookery_jobs_jobs_methods" refs="system.server">
<must>offer each `Jobs` method of `rookery.jobs` as its declaration gives it: `cancel` at `use` cancels a job: a queued one at once, a running one at its next check; `enqueue` at `use` starts a job of a kind; `get` at `use` answers one job; `list` at `use` answers the jobs the caller may see, newest first; `log` at `use` answers a part of a job's log after a seq; `retry` at `use` runs a failed or cancelled job again with the same parameters, as a new job; `watch` at `use` answers a job's state, then its log and progress as they come, until it ends or the caller ends the call</must>
</rule>

<rule id="rookery_jobs_leases_methods" refs="system.server">
<must>offer each `Leases` method of `rookery.jobs` as its declaration gives it: `acquire` at `use` takes a lease that is free or lapsed, with a new fence; `inspect` at `use` answers who holds a lease, at which fence, until when; `release` at `use` gives up a lease the caller holds; `renew` at `use` extends a lease the caller holds at its fence</must>
</rule>

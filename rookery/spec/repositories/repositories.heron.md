# Repositories {#repositories}

The interface `rookery.vcs` reads and changes repositories. A provider implements it: each
host's daemon does for the Git checkouts on that host, as the facet `host.<id>.vcs`, and a
plugin may do it for another system. A repository is named by its locator; for Git it is the
absolute path of a working copy's top folder.

<rule id="provider_abilities" refs="system.host_daemon">
<must>list, in the answer about a repository, the abilities its provider has beyond reading, from working copy, staging, local commits, server commits, locks, sparse workspaces, stacks, rewriting history, branches, merges, tags and linked working copies, and refuse a call that needs an ability the provider lacks</must>
<then>a client offers what the system holds and draws no Git concept onto one that lacks it</then>
</rule>

<rule id="reading" refs="system.host_daemon">
<must>answer a repository's default branch, branches, tags, log, a revision, a diff between revisions, the index or the working copy, a folder of a revision and a file of it, and page a log with a cursor so that a branch that moves doesn't shift the pages</must>
</rule>

<rule id="diff_bounded" refs="system.host_daemon">
<must>bound the patch text of one diff at the size the caller asks for, or at the provider's default when it asks for none, and mark binary files rather than send their bytes as text</must>
</rule>

<rule id="drafts_marked" refs="system.host_daemon">
<must>mark as a draft each commit or change that no remote holds yet, such as an unpushed commit</must>
</rule>

<rule id="changing" refs="system.host_daemon">
<must>report a working copy's status, stage and unstage paths, commit the staged changes or only the paths a call names, push, switch, create and delete branches, merge one branch onto another, amend, lock and unlock files and set a sparse workspace's paths, each as its abilities allow</must>
</rule>

<rule id="merge_off_the_working_copy" refs="system.host_daemon">
<must>merge onto a branch that the working copy is not on without touching the working copy's files</must>
</rule>

<rule id="linked_working_copies" refs="system.host_daemon">
<must>list, add and remove linked working copies, each usable as a repository of its own, and refuse to remove one with uncommitted changes unless the call forces it</must>
</rule>

<rule id="host_repositories" refs="system.host_daemon">
<must>serve on a host only the working copies inside the [agent account](#hosts.hosts.agent_account)'s file roots, run its version control as that account, at `use` on the host, and refuse a locator, or a linked working copy's path, that is relative or outside those roots</must>
</rule>

<rule id="arguments_not_options" refs="system.host_daemon">
<must_not>let a revision, a branch name or a path a caller sends reach the version control command as an option</must_not>
<instead>pass revisions as resolved ids, check branch names, and pass paths as literal paths after the end of the options</instead>
</rule>

<rule id="no_prompts" refs="system.host_daemon">
<must>run version control without credential prompts, so that a call fails rather than hangs, and give a commit the daemon's own identity when the account has none</must>
</rule>

<rule id="credentials_stay" refs="system.host_daemon">
<must_not>return the credentials in a remote's URL</must_not>
<instead>answer a remote's web address without them</instead>
</rule>

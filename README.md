# apple-mail-multi-instance-experiment.
Experiment to test if Apple Mail can run as multiple isolated instances for different domains, each domain with several email accounts. Documented attempts with Automator wrappers, Terminal, and restarts. Goal: explore whether Mail can be forced into separate containers/bundle IDs to support true multi-domain operation.

Apple Mail Multi-Instance Experiment
Goal

Test whether Apple Mail on macOS can be run as multiple isolated instances, each dedicated to a specific domain. In this model, each domain instance could manage several email accounts belonging to that domain, while staying separate from other domains.

Motivation

Apple Mail today supports multiple accounts, but all of them share the same system preference set (com.apple.mail). This creates problems when trying to keep domains cleanly separated — for example, running one instance for domain1 (with several accounts under that domain) and another for domain2 (with its own accounts).

True multi-domain instances would allow:

Clear separation of accounts, identities, and settings.

Reduced risk of cross-contamination between work, foundation, and personal domains.

A cleaner mental model — launch Mail-domain1.app and know you’re only working inside that domain’s accounts.

What I Tried

Created Automator “Applications” (Mail-domain1.app, Mail-domain2.app) that launched Mail.

Verified bundles contained the Automator Application Stub.

Launched via Terminal (open -a "Mail-domain1").

After restart, wrappers failed silently.

Findings

All wrappers collapse into the same binary: /System/Applications/Mail.app.

Apple Mail relies on a single system preference domain, so multiple isolated instances are not possible under current architecture.

Conclusion

To achieve true multi-domain operation (each domain with several accounts), Apple Mail’s architecture would need to change — either allowing multiple containers per app or providing a built-in profiles/instances feature.

Open Question

Could this be hacked by:

Cloning Mail with a new bundle ID (e.g. com.apple.mail.domain1)?

Forcing separate user containers?

Using VM/container isolation?

Despite these limitations, I still like Apple Mail — for me, it represents the Zen of email clients: simple, reliable, and uncluttered. That’s exactly why I explored whether it could stretch into true multi-domain operation.

Lessons Learned from Recovery

During testing, Apple Mail refused to launch after symlink and rename experiments. The recovery process showed:

Apple Mail is container-bound – it requires ~/Library/Mail and ~/Library/Containers/com.apple.mail with those exact names.

Symlinks don’t work – macOS sandboxing rejects them, even if Finder shows them as valid.

Data stays safe – mail archives in ~/Library/Mail-* weren’t lost, just inaccessible until the container was rebuilt.

Fix – removing the bad symlink (rm ~/Library/Containers/com.apple.mail) let macOS rebuild a valid container, restoring Mail.

Architecture limit – proves again that true multi-domain, multi-instance Mail isn’t possible without Apple changing the system architecture.

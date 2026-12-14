# UCSD OnBase Admin Tools - Feedback

This is the public intake home for UCSD OnBase Admin Tools: the WPF portal,
the DIP import engine, the Active Directory tools, and the DIP mover. The
source repository is private, so this repository holds the issue forms and
the triage labels, not the code.

## Report a problem or suggest a change

- **Have a GitHub account?** [Open an issue](https://github.com/rjboudreau/UCSD-OnBase-Admin-Tools-Feedback/issues/new/choose).
  The forms ask for the version, steps, and area, and an assistant triages the
  report within a few hours with labels and one assessment comment.
- **No GitHub account?** Email [rjboudreau@ucsd.edu](mailto:rjboudreau@ucsd.edu).
  Start the subject with `OnBase problem:` or `OnBase suggestion:` so it
  joins the same queue.

The in-app Feedback button offers both paths: it files the report here through
the GitHub CLI, or it prepares an Outlook email draft.

## Keep public issues clean

Do not put passwords, SFTP credentials, OnBase document content, student data,
or internal host names in a public issue. When in doubt, email instead. An
issue that leaks a secret is edited by the owner, and the reporter is asked to
rotate the value.

## What happens next

Triage applies `area/*` and `priority/*` labels, marks the issue `triaged`,
and posts one comment covering what is confirmed, what is missing, and the next
step. A report that needs a decision waits for the owner; nothing is scheduled
or changed automatically from an issue.

## Security

Do not open an issue for a security problem. Email
[rjboudreau@ucsd.edu](mailto:rjboudreau@ucsd.edu) with `security` in the
subject and the details. You will get a direct reply.

## Updates

Installed copies check a separate public update feed, not this repository:
[UCSD-OnBase-Admin-Tools-Updates](https://github.com/rjboudreau/UCSD-OnBase-Admin-Tools-Updates).

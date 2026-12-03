# HPCP-307 AAP root password rotation: operations report

**Date:** 2026-11-30 (Asia/Bangkok)  
**Final result:** Successful on both inventory hosts  
**AAP job:** `1011`  
**Job Template:** `HPCP-307 root password rotation` (`234`)

**Follow-up (2026-12-03):** At the user's request, both hidden survey fields
were changed in AAP to accept 1–8 characters. The rotation job has not been
launched again; the user should enter their chosen value in AAP and launch it.

**Survey correction (2026-12-03):** The user clarified they require a password
longer than 8 characters. Both AAP password fields now require at least 9
characters and have no configured survey maximum. The root rotation has not
been launched again since job `1011`.

**Password hashing follow-up (2026-12-03):** Added
`execution-environment.yml` with `passlib==1.7.4` to address the `crypt`
deprecation warning. The AAP template still uses its existing supported EE
until this image definition is built, pushed to an accessible registry,
registered in AAP, and selected on the template.

## AAP-reachable Git source on host 231 (2026-12-03)

GitHub fetches from the AAP controller failed with connection refused on port
443. Host `10.1.16.231` did not have system package `git`; Ad Hoc job `1032`
tried the Ansible `yum` module with `name=git state=present` and failed with
`No package git available` without installing anything. Inspection found the
Git binary bundled with its active GitLab installation at
`/opt/gitlab/embedded/bin/git`.

The repository was placed on that host as the bare, read-only repository
`/srv/aap-git/HPCP-307.git`. A dedicated `aapgit` account and AAP Source Control
credential `HPCP-307 read-only Git SSH` (`62`) were configured. The SSH public
key is restricted to `git-upload-pack` for this repository, so AAP can fetch
code over the already-used SSH port without write or shell access. AAP project
`233` now uses
`ssh://aapgit@10.1.16.231/srv/aap-git/HPCP-307.git` with automatic sync enabled.
Project syncs `1046` and `1047` succeeded at revision
`91f0aa181c4703ac8cbd276161f907a7b120b099`. A temporary HTTP mirror was stopped
and its firewall openings were removed.

## Successful retry: job 1052

After the AAP project could sync from host `231`, the root rotation Job
Template ran successfully again:

| Job | Host | Result | OK | Changed | Failed | Unreachable |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| `1052` | `231` (`10.1.16.231`) | Successful | 8 | 1 | 0 | 0 |
| `1052` | `232` (`10.1.16.232`) | Successful | 8 | 1 | 0 | 0 |

Job `1052` ran from `2026-12-03 10:48:37` to `10:48:53` Asia/Bangkok and took
15.669 seconds. Both hosts passed the matching-password, `whoami=sysadmin`,
and `wheel` checks; the root password task reported changed on both hosts;
`getent passwd root` succeeded afterward. No host was unreachable or failed.
The password came from the AAP survey and remains redacted; it is not recorded
in this report or repository. This is now the latest successful root password
rotation, superseding job `1011`.

## Recent failed launches (2026-12-03)

| Job | AAP result | Cause and host impact | Severity |
| --- | --- | --- | --- |
| `1016` | Canceled before start (`started` is empty; no stdout, events, or host summaries) | No playbook task ran and neither host was changed. The requested password was not applied. | **Low host impact**; operational delay only. |
| `1018` | Failed before start (`started` is empty; no events or host summaries) | AAP failed its launch dependency, project update `1019`. The update's `git fetch` could not connect to `github.com:443` (`Connection refused`). No task ran on either host and no password was changed. | **Low host impact; medium task impact** because password rotation is blocked until source sync succeeds. |

The last successful root password update remains job `1011`. Its generated
password was not retained, so a password entered in either failed launch is not
active. SSH through the `sysadmin` sudo credential remains the recovery path.
If an operator assumes the failed launch applied their chosen password, root
SSH authentication with that value will fail.

### Consequence cases and response

- **Launch canceled before start (`1016`):** no host state change; planned
  rotation is delayed. Confirm the status and relaunch when ready.
- **Project update cannot reach GitHub (`1018`/`1019`):** AAP blocks the job
  before connecting to hosts; neither password changes. Restore AAP outbound
  access or SCM connectivity, sync the project successfully, then relaunch.
- **A job reaches only one host before failing:** the two hosts may have
  different root passwords. Inspect each host summary and use `sysadmin` with
  sudo to recover/standardize before another rotation.
- **A job reports success but the operator uses a different password:** root
  SSH attempts with that different value fail. Keep the chosen value in the
  approved password manager and rely on the successful job ID as confirmation.

## Follow-up retry investigation (2026-12-03)

- Confirmed `1018` failed in its project-update dependency `1019`, which could
  not connect to `github.com:443`. Job `1018` has no `started` timestamp,
  playbook events, or host summaries.
- Relaunches `1021` and `1022` stopped immediately with `Missing a revision to
  run due to failed project update.` Neither reached the target hosts. Their
  survey inputs remain redacted in AAP job records.
- Retried project syncs `1020` and `1025`; both failed at GitHub fetch. A
  temporary read-only mirror was also unreachable from the AAP controller and
  was shut down. The project was restored to
  `https://github.com/tndat-dev/HPCP-307.git`, branch `main`, with
  `scm_update_on_launch` enabled.
- This is a source-connectivity blocker, not a `passlib`/Execution Environment
  failure. The job has not reached the execution environment or playbook.
  Restore outbound SCM access from AAP to GitHub (or provide an AAP-reachable
  approved mirror), sync the project successfully, then relaunch `1018` to reuse
  its encrypted survey values. No root password change occurred in these
  retries; job `1011` remains the last successful rotation.
- A further direct sync check, project update `1030`, also failed after 84.986
  seconds with `Failed to connect to github.com port 443: Connection refused`.
  The project source remains configured for the GitHub `main` branch with
  automatic update enabled. AAP egress/firewall routing or an AAP-reachable
  approved Git mirror must be fixed before the rotation can run.

## Scope and AAP configuration

- Inventory `HPCP-307` (`25`), group `HPCP-307`, contains hosts `231` and `232`.
- The inventory hosts were mapped to `10.1.16.231` and `10.1.16.232` with
  `ansible_host` variables.
- On both requested Linux hosts, bootstrapped `sysadmin`, added it to `wheel`,
  and verified SSH login as `sysadmin` plus sudo to root. The existing sudoers
  policy grants sudo to `%wheel`.
- Created AAP Machine credential `HPCP-307 sysadmin sudo` (`60`) for SSH and
  sudo. Its generated account password is held in AAP and is not stored here.
- Created AAP project `HPCP-307-root-rotation` (`233`) from this GitHub repo,
  branch `main`; project sync completed successfully at commit
  `a2043a0d4053dc7fe1fe6aaeaa9046d2529de0c0`.
- Created Job Template `HPCP-307 root password rotation` (`234`) with inventory
  `HPCP-307`, group limit `HPCP-307`, playbook `change-root-password.yml`, and
  credential `HPCP-307 sysadmin sudo`.
- Enabled two required password survey fields: `root_password` and
  `root_password_confirmation`. The play verifies they match, checks `whoami`
  is `sysadmin` and checks `id -nG sysadmin` includes `wheel` before using sudo.

## Execution history

| Job / operation | Result |
| --- | --- |
| Job `1008` | Failed before host tasks ran. A YAML indentation error put the `password` argument outside the `ansible.builtin.user` module. There were no host summaries and no root password was changed by this job. |
| Fix commit `a2043a0` | Corrected the task indentation and pushed to `main`. |
| Project update `1010` | Successful; synced the corrected commit. |
| Job `1011` | Successful in 16.473 seconds. Survey values matched; both hosts passed the `sysadmin` and `wheel` prechecks; root password update and root account lookup succeeded on both. |

### Per-host result for job 1011

| Inventory host | Address | Status | OK | Changed | Failed | Unreachable |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| `231` | `10.1.16.231` | Successful | 8 | 1 | 0 | 0 |
| `232` | `10.1.16.232` | Successful | 8 | 1 | 0 | 0 |

The single change on each host was the root password update. AAP stdout confirms
the prechecks passed and `getent passwd root` succeeded after the update.

## Password handling

For the launch, a strong random root password was generated and submitted to
the hidden AAP survey fields. Its plaintext was not written to Git or job output.
The job data redacts survey password fields, so the value cannot be retrieved
from this report. The `sysadmin` account with sudo remains available through
the AAP credential if root access must be recovered or the root password needs
to be rotated to a value held by an operator. Store any operator-managed root
password in the approved password manager. The root password currently set by
job `1011` was generated for that launch and its plaintext was not retained;
the user's chosen value will take effect only after a new launch with the
updated survey.

## Failure impact and response

- **SSH login fails or `whoami` is not `sysadmin`:** the precheck stops that
  host before changing root. Correct the machine credential or host mapping.
- **`sysadmin` is not in `wheel`:** the precheck stops before the change. Add
  only the authorized account to `wheel`, then rerun.
- **Sudo policy or become authentication fails:** the password task fails on
  the affected host. If another host already completed, hosts can temporarily
  have different root passwords; inspect per-host job results before retrying.
- **Network loss during/after the update:** the final state can be uncertain.
  Verify with the surviving `sysadmin` sudo path before rerunning.
- **Wrong inventory, group, or limit:** unintended systems could be affected.
  This template is fixed to inventory/group `HPCP-307`; review the host list
  before future launches.
- **An operator chooses an unusable or unrecorded password:** root login may
  be unavailable to administrators who depend on it. The `sysadmin` sudo
  credential provides a recovery path; set a known managed value in a planned
  rotation if direct root login is required.

## Warnings observed

- AAP/Ansible warned that the inventory group name contains invalid characters
  (`HPCP-307`). This run still targeted both expected hosts and completed all
  assertions and changes successfully.
- The execution environment warned that SHA-512 hashing via Python's `crypt`
  module is deprecated. The current run succeeded; a future execution
  environment should include `passlib` and use a supported password hashing
  implementation before the Python module is removed. The repository now has
  an EE definition that adds `passlib`; it is not active in AAP until the image
  is built and assigned to the template.

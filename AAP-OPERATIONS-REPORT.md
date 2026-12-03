# HPCP-307 AAP root password rotation: operations report

**Last updated:** 2026-12-03 (Asia/Bangkok)  
**Current outcome:** Job 1052 successfully changed root passwords on both hosts  
**AAP Job Template:** HPCP-307 root password rotation (ID 234)

## Summary

AAP connects to the Linux hosts as sysadmin, confirms the login identity and wheel membership, then uses sudo to change root's password. Job 1052 completed successfully on hosts 231 and 232. The password submitted in the hidden AAP survey is now the root password on both hosts; its value is intentionally omitted from this file and from Git.

AAP project syncs from a read-only Git repository hosted on 10.1.16.231 over SSH. The project last synced successfully at revision 860e78de77eb0e79d1131894b886cc3ce28e9893. Project sync on launch is enabled.

## Scope and AAP configuration

- Inventory HPCP-307 (ID 25), group HPCP-307, contains hosts 231 and 232.
- Inventory variables map host 231 to 10.1.16.231 and host 232 to 10.1.16.232.
- AAP Machine credential HPCP-307 sysadmin sudo (ID 60) logs in as sysadmin and supplies sudo authentication.
- Both hosts have sysadmin in wheel. SSH as sysadmin and sudo to root were verified.
- Job Template HPCP-307 root password rotation (ID 234) uses inventory HPCP-307, group limit HPCP-307, and playbook change-root-password.yml.
- The required hidden survey fields are root_password and root_password_confirmation. Each requires at least 9 characters, with no survey maximum. The playbook checks that values match.
- Before changing anything, the playbook checks whoami is sysadmin and verifies id -nG sysadmin includes wheel. It uses sudo for the root update and post-update account lookup.
- AAP project HPCP-307-root-rotation (ID 233) uses SSH source ssh://aapgit@10.1.16.231/srv/aap-git/HPCP-307.git and the restricted Source Control credential HPCP-307 read-only Git SSH (ID 62).

## Process and execution history

### 1. Bootstrap the AAP login account

The inventory initially had host credentials that logged in as root, which did not meet the task requirement. Using the supplied root access for the two authorized hosts, sysadmin was created on each host, added to wheel, and verified for SSH and sudo access. AAP credential ID 60 was created for the account. Its generated password is stored in AAP and is not included here.

### 2. Add the playbook and create the AAP template

The repository received change-root-password.yml and setup guidance. The playbook uses Ansible's user module with a SHA-512 password hash and suppresses output for password-related tasks. Project ID 233 and Job Template ID 234 were created and connected to inventory HPCP-307.

### 3. Correct the initial playbook error

Job 1008 failed while parsing YAML: the password argument was indented outside the user module. It failed before running host tasks; no host summary was produced and no password changed. Commit a2043a0 fixed the indentation. Project update 1010 synced that revision.

### 4. First successful rotation

Job 1011 completed successfully on both hosts in 16.473 seconds. Each host had 8 successful tasks, 1 changed task, 0 failures, and 0 unreachable hosts. At that time, the survey received a randomly generated password; the plaintext was not retained. This job was later superseded by job 1052.

### 5. Correct the survey length rule

The survey was briefly configured for 1 to 8 characters after a misunderstanding. The user clarified the requirement was greater than 8 characters. Both survey fields were changed to require at least 9 characters and have no maximum. This is the current survey configuration.

### 6. Diagnose and resolve project sync failures

Jobs 1016 and 1018 did not change either host. Job 1016 was canceled before it started. Job 1018 failed before playbook execution because its project-update dependency could not connect to github.com on port 443. Relaunches 1021 and 1022 stopped with “Missing a revision to run due to failed project update.” These failures were not caused by the playbook or passlib.

The host had no system Git package available from its enabled DNF repositories. Ad Hoc job 1032 attempted the Ansible yum module with name=git state=present and failed with “No package git available”; it installed nothing. Inspection found the Git executable bundled with the active GitLab installation at /opt/gitlab/embedded/bin/git.

The repository was staged on host 231 as the bare, read-only repository /srv/aap-git/HPCP-307.git. A dedicated aapgit account was created with an SSH key restricted to git-upload-pack for this repository. AAP received the matching private key in Source Control credential ID 62. This uses SSH port 22 and gives the key no shell or write access.

A temporary HTTP mirror and firewall rules were tested, then disabled and removed. AAP project 233 was switched to the restricted SSH source on host 231. Project syncs 1046 and 1047 succeeded at revision 91f0aa181c4703ac8cbd276161f907a7b120b099. After the report update, mirror refresh job 1054 and project sync 1055 advanced the source to revision 860e78de77eb0e79d1131894b886cc3ce28e9893.

### 7. Latest successful root rotation

Job 1052 ran using the password entered in the AAP survey. It used playbook revision 91f0aa181c4703ac8cbd276161f907a7b120b099 and completed in 15.669 seconds.

| Inventory host | Address | Result | OK | Changed | Failed | Unreachable |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 231 | 10.1.16.231 | Successful | 8 | 1 | 0 | 0 |
| 232 | 10.1.16.232 | Successful | 8 | 1 | 0 | 0 |

Both hosts passed the survey match, sysadmin identity, and wheel membership checks. The root password task reported changed on both; getent passwd root succeeded afterward. The password itself remains redacted in AAP and is not recorded in this report. It is the value to use for root SSH login if root SSH is allowed by host policy.

## Failure impact and response

| Failure case | Consequence | Severity / response |
| --- | --- | --- |
| SSH credential fails or whoami is not sysadmin | The precheck stops before changing root on that host. | Low host impact; fix the credential or host mapping, then rerun. |
| sysadmin is not in wheel | The precheck stops before the password task. | Low host impact; correct authorized group membership and rerun. |
| Sudo/become fails | The affected host does not complete the update. If another host already changed, the two hosts may have different root passwords. | Medium operational impact; inspect per-host summaries and standardize through sysadmin sudo. |
| Project cannot sync | The job fails before reaching hosts; root passwords stay unchanged. | Low host impact, medium task impact; restore SCM connectivity and verify a successful project sync before launch. |
| Network loss during or after the password task | The host's final password state may be uncertain. | Medium to high operational impact; verify through sysadmin sudo before retrying. |
| Wrong inventory, group, or limit | Unintended hosts could receive the password change. | High impact; review the fixed HPCP-307 target and host list before launch. |
| Password entered is not the value later used for SSH | SSH authentication with the other value fails. | Operational access impact; use the exact survey value and store it in the approved password manager. |
| One host succeeds and the other fails | Host root passwords diverge. | Medium to high operational impact; inspect both host summaries and recover through sysadmin sudo. |

## Warnings and follow-up

- Ansible warned that the inventory group name HPCP-307 contains invalid characters. Job 1052 still targeted both intended hosts and all prechecks passed.
- Job 1052 warned that the SHA-512 password hash used Python's crypt module, which is deprecated. The repository contains execution-environment.yml adding passlib==1.7.4. That custom EE has not been built, published, registered, or assigned to the template; job 1052 used the default supported EE. The warning therefore remains until the custom EE is deployed.
- The AAP project currently syncs from the host 231 mirror. Commits pushed to GitHub do not automatically update that mirror; refresh the bare repo and sync project 233 after future code changes, or restore AAP's outbound GitHub access.


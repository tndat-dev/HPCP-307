# HPCP-307 root password rotation

Ansible Automation Platform playbook for changing the root password on the
`HPCP-307` inventory group. The play refuses to proceed unless the SSH login is
exactly `sysadmin` and `sysadmin` belongs to `wheel`; it then uses `sudo` for the
root account update.

## AAP setup

1. Create an AAP Project for this repository and sync its default branch.
2. Create/use a Machine credential with username `sysadmin`, that user's SSH
   password or private key, and the sudo/become password when required. Do not
   use the existing per-host credentials that log in as `root`.
3. Create a Job Template using inventory `HPCP-307`, this project, playbook
   `change-root-password.yml`, and the `sysadmin` Machine credential. Enable
   privilege escalation only if required by your AAP setup; the playbook scopes
   `become` to the password update and verification tasks.
4. Add required survey questions named `root_password` and
   `root_password_confirmation`, both with the **Password** answer type, then
   set each field to allow 1–8 characters. Launch the template and enter the
   same value in both. The playbook checks they match and suppresses task
   output. Do not save either value in this repo or expose it as a plain-text
   extra variable. Short passwords are easier to guess; follow the environment's
   password policy if it requires a longer value.

## Password hashing execution environment

`change-root-password.yml` uses Ansible's `password_hash('sha512')` filter.
Ansible prefers `passlib`; without it, the filter falls back to Python's
deprecated `crypt` module. The repository includes
[`execution-environment.yml`](execution-environment.yml), based on the RHEL 9
supported EE currently used by this AAP instance, with `passlib==1.7.4` added.

Adding the definition does not change the EE already selected by the Job
Template. To use it, build and publish a custom image with Ansible Builder and
Podman or Docker, register that image as an Execution Environment in AAP, then
assign it to the `HPCP-307 root password rotation` template. The build host
needs access to the Red Hat base image and the destination container registry.
For example, after configuring registry access:

```sh
ansible-builder build --file execution-environment.yml \
  --tag <registry>/hpcp-307-ee:passlib
podman push <registry>/hpcp-307-ee:passlib
```

Use the same image tag when creating the AAP Execution Environment. Confirm the
template points to that EE before relying on `passlib` in a job.

The password update is a high-impact operation: a wrong password can lock out
administrators who rely on root login, while a partial run can leave different
hosts with different root passwords. A failed `whoami`/wheel precheck aborts
before changes. SSH/authentication or sudo failures also prevent the update on
the affected host. A connection loss after the update may leave the result
uncertain; verify host-by-host through an approved admin access path before
retrying. A wrong inventory/limit can affect unintended systems, so keep the
template fixed to `HPCP-307` and review the launch host list.

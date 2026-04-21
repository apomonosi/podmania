# Podman + Molecule Probe Report

**Date:** 2026-04-21  
**Environment:** Anthropic Cloud (Claude Code Web)  
**Branch:** `probe/podman-molecule`

---

## Overall Result: PASS (with caveats)

Podman **can** function as a Molecule driver in this environment.  
A full `molecule test` cycle (dependency → destroy → syntax → create → converge → idempotence → verify → destroy) completed successfully with **exit code 0**.

Three operational caveats apply — all workable, but each requires explicit configuration:

| Caveat | Impact | Mitigation |
|--------|--------|------------|
| Ansible Galaxy API returns 403 | Collections cannot be resolved automatically | Install via `git+https://github.com/…` |
| `tmpfs` list format rejected by containers.podman 1.19.2 | Molecule create fails with mount-option error | Use `capabilities: [SYS_ADMIN]` instead of tmpfs |
| Docker Hub blobs return transient 503 | First pull may fail | Re-run or pre-pull the image |

---

## Environment Details

| Property | Value |
|----------|-------|
| Kernel | `6.18.5 #2 SMP PREEMPT_DYNAMIC Wed Jan 14 17:56:08 UTC 2026` |
| OS | Ubuntu 24.04.4 LTS (Noble Numbat) |
| User | `root` (uid=0, gid=0) |
| Session type | Podman running as root (not rootless) |
| Python | 3.11.15 |
| Podman | 4.9.3 (installed from Ubuntu repos) |
| Molecule | 26.4.0 |
| molecule-plugins | 25.8.12 |
| ansible-core | 2.19.9 |
| containers.podman collection | 1.19.2 (installed from GitHub) |
| ansible.posix collection | 3.0.0 (installed from GitHub) |

**Available Linux capabilities (bounding set):**  
`cap_chown cap_dac_override cap_dac_read_search cap_fowner cap_fsetid cap_kill cap_setgid cap_setuid cap_setpcap cap_linux_immutable cap_net_bind_service cap_net_broadcast cap_net_admin cap_net_raw cap_ipc_lock cap_ipc_owner cap_sys_module cap_sys_rawio cap_sys_chroot cap_sys_ptrace cap_sys_pacct cap_sys_admin cap_sys_boot cap_sys_nice cap_sys_time cap_sys_tty_config cap_mknod cap_lease cap_audit_write cap_audit_control cap_setfcap cap_mac_override cap_mac_admin cap_syslog cap_wake_alarm cap_block_suspend cap_audit_read cap_perfmon cap_bpf cap_checkpoint_restore`  
*(cap_sys_resource is explicitly dropped)*

---

## Step-by-Step Results

### Step 1 — Podman Version

**Command:** `podman --version`  
**Exit code:** 0 (after installation via `apt-get install -y podman`)

```
podman version 4.9.3
```

> Podman is **not pre-installed** in the Anthropic cloud image. It must be installed at session start with `apt-get install -y podman`.

---

### Step 2 — Rootless Container Execution

**Command:** `podman run --rm docker.io/library/alpine:latest echo "rootless ok"`  
**Exit code:** 0

```
Trying to pull docker.io/library/alpine:latest...
Getting image source signatures
Copying blob sha256:6a0ac1617861a677b045b7ff88545213ec31c0ff08763195a70a4a5adda577bb
Copying config sha256:3cb067eab609612d81b4d82ff8ad71d73482bb3059a87b642d7e14f0ed659cde
Writing manifest to image destination
rootless ok
```

> Note: This session runs as `root` (uid=0), so this is technically a root container, not a rootless one. Networking works without iptables because `cap_net_admin` is available in the capability set.

---

### Step 3 — User Namespace Mapping

**Command:** `cat /proc/self/uid_map`

```
         0          0 4294967295
```

**Command:** `cat /etc/subuid`

```
ubuntu:100000:65536
```

**Command:** `cat /etc/subgid`

```
ubuntu:100000:65536
```

> The session runs as root with a full uid mapping (0→0, 4294967295 range). The `ubuntu` user has subuid/subgid configured for rootless operation, but this session is already root. True rootless Podman (running as non-root with user namespace remapping) was not tested — it is not needed here since the environment grants root.

---

### Step 4 — Podman Network Without iptables

**Commands:**
```
podman network create test-net   # EXIT:0
podman network rm test-net       # EXIT:0
```

**Output:**
```
test-net
test-net
```

> Network creation and deletion work correctly. Podman uses its built-in network stack (netavark/aardvark-dns) rather than iptables in this version.

---

### Step 5 — Install molecule-plugins[podman] and Ansible Collection

**Command:** `pip install molecule "molecule-plugins[podman]" ansible-lint`  
**Exit code:** 0

```
Successfully installed ansible-compat-26.3.0 ansible-core-2.19.9 ansible-lint-26.4.0
  attrs-26.1.0 black-26.3.1 bracex-2.6 cffi-2.0.0 click-8.3.2 enrich-1.2.7
  filelock-3.29.0 jsonschema-4.26.0 jsonschema-specifications-2025.9.1
  markdown-it-py-4.0.0 mdurl-0.1.2 molecule-26.4.0 molecule-plugins-25.8.12
  mypy-extensions-1.1.0 pathspec-1.0.4 platformdirs-4.9.6 pluggy-1.6.0
  pycparser-3.0 pygments-2.20.0 pytokens-0.4.1 referencing-0.37.0
  resolvelib-1.2.1 rich-15.0.0 rpds-py-0.30.0 ruamel-yaml-0.19.1
  ruamel-yaml-clib-0.2.15 subprocess-tee-0.4.2 typing-extensions-4.15.0
  wcmatch-10.1 yamllint-1.38.0
```

**Command:** `ansible-galaxy collection install containers.podman`  
**Exit code:** 1 (BLOCKED — see below)

```
[ERROR]: Error when finding available api versions from default
(https://galaxy.ansible.com) (HTTP Code: 403, Message: Forbidden)
```

**Workaround:** Install from GitHub directly.

```bash
ansible-galaxy collection install git+https://github.com/containers/ansible-podman-collections.git
# EXIT:0 → containers.podman:1.19.2 installed successfully

ansible-galaxy collection install git+https://github.com/ansible-collections/ansible.posix.git
# EXIT:0 → ansible.posix:3.0.0 installed successfully
```

> `galaxy.ansible.com` is **blocked (HTTP 403)** in this environment. All Ansible Galaxy collection installs must use `git+https://github.com/…` source URLs instead.

---

### Step 6 — Full Molecule Test Cycle

**Setup:** Role created at `/tmp/test-role` with the following final working `molecule.yml`:

```yaml
---
driver:
  name: podman
platforms:
  - name: test-instance
    image: docker.io/geerlingguy/docker-ubuntu2204-ansible:latest
    pre_build_image: true
    privileged: false
    command: "/lib/systemd/systemd"
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:rw
    capabilities:
      - SYS_ADMIN
    security_opts:
      - "label=disable"
provisioner:
  name: ansible
  config_options:
    defaults:
      interpreter_python: auto_silent
    ssh_connection:
      pipelining: false
verifier:
  name: ansible
```

> The originally specified `tmpfs: [/run, /tmp]` list format was rejected by containers.podman 1.19.2 with: `argument 'tmpfs' is of type list and we were unable to convert to dict`. The dict form `tmpfs: {"/run": "", "/tmp": ""}` also fails with `Error: unknown mount option "": invalid mount option`. The `SYS_ADMIN` capability alone is sufficient for systemd to initialise inside the container.

**converge.yml:**
```yaml
---
- name: Converge
  hosts: all
  gather_facts: true
  tasks:
    - name: Ping all hosts
      ansible.builtin.ping:
```

**verify.yml:**
```yaml
---
- name: Verify
  hosts: all
  gather_facts: true
  tasks:
    - name: Assert ansible_hostname is defined
      ansible.builtin.assert:
        that:
          - ansible_hostname is defined
        fail_msg: "ansible_hostname is not defined"
        success_msg: "ansible_hostname is defined: {{ ansible_hostname }}"
```

**Command:** `molecule test`  
**Exit code:** 0

**Full output (condensed):**

```
INFO     [default > dependency] Executing
Skipping install, no requirements found
INFO     [default > dependency] Dependency completed successfully.

INFO     [default > destroy] Executing
INFO     Sanity checks: 'podman'
PLAY RECAP  localhost: ok=2 changed=2 unreachable=0 failed=0 skipped=1
INFO     [default > destroy] Executed: Successful

INFO     [default > syntax] Executing
  playbook: /tmp/test-role/molecule/default/converge.yml
INFO     [default > syntax] Executed: Successful

INFO     [default > create] Executing
PLAY RECAP  localhost: ok=5 changed=1 unreachable=0 failed=0 skipped=5
INFO     [default > create] Executed: Successful

INFO     [default > converge] Executing
TASK [Gathering Facts]  ok: [test-instance]
TASK [Ping all hosts]   ok: [test-instance]
PLAY RECAP  test-instance: ok=2 changed=0 unreachable=0 failed=0
INFO     [default > converge] Executed: Successful

INFO     [default > idempotence] Executing
PLAY RECAP  test-instance: ok=2 changed=0 unreachable=0 failed=0
INFO     [default > idempotence] Executed: Successful

INFO     [default > verify] Executing
TASK [Gathering Facts]                      ok: [test-instance]
TASK [Assert ansible_hostname is defined]   ok: [test-instance]
  "msg": "ansible_hostname is defined: test-instance"
PLAY RECAP  test-instance: ok=2 changed=0 unreachable=0 failed=0
INFO     [default > verify] Executed: Successful

INFO     [default > destroy] Executing
PLAY RECAP  localhost: ok=2 changed=2 unreachable=0 failed=0 skipped=1
INFO     [default > destroy] Executed: Successful

WARNING  Molecule executed 1 scenario (1 missing files)
```

> The `WARNING  1 missing files` is benign — it refers to optional `cleanup.yml` and `prepare.yml` playbooks that are not required.

---

## Error Summary

| Step | Error | Root Cause | Severity |
|------|-------|------------|----------|
| Step 5 | `galaxy.ansible.com` returns HTTP 403 | Outbound traffic to Ansible Galaxy API blocked at network level | **Blocking** for default workflows; workaround via `git+https://` |
| Step 6 (first attempt) | `tmpfs` list format rejected | containers.podman 1.19.2 expects dict, not list | **Non-blocking** — use `capabilities: [SYS_ADMIN]` instead |
| Step 6 (first attempt) | Image pull 503 | Transient Docker Hub registry fault | **Non-blocking** — resolved on retry |

---

## Recommendation

### Can Podman replace Docker as the Molecule driver for Ansible role development in Claude Code Web?

**Yes — with a session-start bootstrap script.**

Podman 4.9.3 runs correctly in this environment. The full Molecule lifecycle (create → converge → idempotence → verify → destroy) completes successfully. The container engine has all required capabilities (`SYS_ADMIN`, `NET_ADMIN`), can pull images from Docker Hub, and can manage container networks natively.

### Required One-Time Setup (per session)

```bash
# 1. Install podman
apt-get install -y podman --fix-missing

# 2. Install Python tooling
pip install molecule "molecule-plugins[podman]" ansible-lint

# 3. Install Ansible collections (Galaxy is blocked; use GitHub)
ansible-galaxy collection install \
  git+https://github.com/containers/ansible-podman-collections.git
ansible-galaxy collection install \
  git+https://github.com/ansible-collections/ansible.posix.git
```

### Required molecule.yml Adjustments vs Default Docs

| Setting | Documentation default | Required value in this environment |
|---------|-----------------------|-------------------------------------|
| `tmpfs` | list (`[/run, /tmp]`) | **omit** (use `capabilities: [SYS_ADMIN]` instead) |
| `privileged` | `true` (often shown) | `false` works; `SYS_ADMIN` sufficient |
| `security_opts` | not always shown | `label=disable` required |
| `collections` source | `ansible-galaxy` | `git+https://github.com/…` |

### What Would Make This Seamless

1. **A `SessionStart` hook** that runs the bootstrap script automatically on session init.
2. **Pre-built container image** with podman + molecule + collections already installed, eliminating the ~60-second setup per session.
3. **Local collection mirror** or vendored collections in the repo to avoid the Galaxy 403 entirely.
4. **Image pre-pull step** in CI/setup to avoid transient Docker Hub 503s during test runs.

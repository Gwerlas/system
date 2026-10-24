Development guide
=================

| **Important**
|
| The GitHub repository exist only because Ansible Galaxy support only GitHub.
| Please, do your merge requests on [Gitlab][].

Requirements
------------

Install and configure :

- docker
- libvirt
- python3-jmespath
- molecule
- molecule-plugins
- ansible-lint
- [j2lint][] 1.3.0 — the Jinja linter the `j2lint` CI job runs
- [markdownlint-cli2][] — the Markdown linter the `markdownlint` job runs

`.claude/settings.json` ships a Claude Code hook that runs `ansible-lint` on
every edited YAML file and `j2lint` on every edited template, each skipped when
the tool is missing.

Distributions that follow PEP 668 (Gentoo, recent Debian and Fedora) refuse
`pip install` into the system or user site. Use a dedicated virtualenv — the
hook looks for `j2lint` in `PATH` first, then falls back to this exact path:

```sh
python3 -m venv ~/.local/share/j2lint-venv
~/.local/share/j2lint-venv/bin/pip install j2lint==1.3.0
```

The container scenarios boot a real systemd in each guest, and every one of
them eats a handful of inotify instances *from your own user quota*. A run
that exhausts it loses its last containers at startup, exit 255 and no log, so
raise the limit before running them:

```sh
sudo sysctl -w fs.inotify.max_user_instances=1024
```

Some tests use a web proxy, if you don't have one, install
Squid locally with at least :

- localnet allowed
- 3128/tcp port granted to the libvirt zone

Run tests
---------

Scenarios come in two flavours: the container ones run on the
`gwerlas/ansible-guest-*` images (fast, but the role disables hosts, firewall,
time, sshd, sudo and reboot management when it detects a container), the others
boot a libvirt VM per platform.

Four scenarios run in containers, as the `ansible` user — the whole role with
its default values, the gathered facts, the package managers configuration
alone, and the whole role again under `--check` :

```sh
molecule test -s containers
molecule test -s containers-facts
molecule test -s pkg-mgrs-only
molecule test -s containers-check
```

Those four are the ones the CI runs, since they need no VM. `pkg-mgrs-only`
qualifies because it only imports the `package-managers` task file: no service
manager, no clock, no reboot, so none of the role's `not in_container` guards
skip anything it exercises.

`containers-check` sets `check_mode: true` on its plays, because
`molecule converge -- --check` reaches the driver's `create.yml` as well: no
instance is created and every host comes back `UNREACHABLE`. It plays the role
on instances that never ran it, which is what finds a read that depends on a
task `--check` skipped. Its verification asserts that nothing was written. Its
plays carry `molecule-idempotence-notest`, since a check-mode run reports every
task that would have acted and the idempotence step expects `changed=0`.

A container never reaches the reboot detection, which the role guards with
`not in_container`, so the scenario plays `tasks_from: reboot` on its own. It
can only do so on RedHat like: Arch Linux has no kernel image in a container to
read, and Gentoo no emerge log.

`MOLECULE_CONTAINERS_BACKEND=podman,docker` names the driver preference; set
it to switch between the two.

The VM scenarios run as the `molecule` user, one instance per platform:

```sh
molecule test                 # the role's defaults, on every supported distro
molecule test -s servers      # server profile: hosts, users, groups, sshd
molecule test -s desktops     # desktop profile
molecule test -s chrony       # one clock service each, with ntp and timesync
```

One platform at a time is `molecule test -p <platform>`, and neither of the
two techniques that look equivalent works. `-- --limit <host>` reaches the
*playbooks*, the driver's own `create.yml` included: no instance is created,
and the converge then fails `UNREACHABLE ... exited with result 125` against
whatever the previous run left behind — a driver problem wearing a role bug's
failure. Trimming `platforms:` in a `molecule.yml` is the other one, and
`MOLECULE_MEMORY` / `MOLECULE_VCPUS` below are now the only reason left to
open that file for a single run.

The cache refresh tasks carry `molecule-idempotence-notest`, so the second run
keeps the index the first one left. A mirror publishing mid-scenario would
otherwise move the versions the `state: latest` tasks see. That freeze is a
property of the test, and never a reason to raise `system_packages_cache_age`:
bending the production default is what let a stale index reach an install.

What the pipeline does not cover
--------------------------------

Shared GitLab runners expose no `/dev/kvm`, and the project has no runner of
its own, so **no libvirt scenario ever runs in CI**. A green pipeline says the
role is sound on everything a container can exercise, and says nothing at all
about the rest:

| Area                                            | Covered by CI          | Tested by                       |
| ----------------------------------------------- | ---------------------- | ------------------------------- |
| Task syntax and idioms                          | yes, `ansible-lint`    | ansible-lint                    |
| Templates compile                               | yes, `j2lint`          | j2lint                          |
| Package managers, packages, users, CA, sudo     | yes, container jobs    | the container scenarios         |
| The role under `--check`, on a fresh host       | yes, container job     | `containers-check`              |
| Bare-metal facts (`not in_container` block)     | no                     | `facts`                         |
| sshd configuration and host keys                | no                     | `servers`                       |
| Storage, LVM, extra disks                       | no                     | `servers`, `default`            |
| Network interface configuration                 | no                     | `servers`, `facts`              |
| Reboot handling                                 | no                     | `reboot-only`                   |
| Arch and Gentoo reboot paths under `--check`    | no                     | nothing                         |
| Clock and time synchronisation                  | no                     | `chrony`, `ntp`, `timesync`     |
| Portage kernel and its handlers                 | no                     | `default` on gentoo             |
| System upgrade (`system_packages_upgrade`)      | no                     | `future`                        |
| `system_profile` resolution                     | yes, container jobs    | `containers-facts`              |
| Desktop profiles, once installed                | no                     | `desktops`, `gnome`             |

Every "no" row is somewhere a defect has already shipped through a green
pipeline. So when a change touches one, run the matching scenario on a
workstation before merging and say so in the merge request: reviewing it
against the pipeline alone is reviewing nothing.

Running those scenarios in CI was considered and turned down ([issue #5][]):
it needs either a self-hosted runner, executing contributor code from forks on
a personal machine, or a paid cloud runner with nested virtualisation.

### When each job runs

`workflow:` only decides whether a pipeline exists — on a branch or a tag.
Each job then declares what it depends on:

| Job                | Runs when                                |
| ------------------ | ---------------------------------------- |
| `ansible-lint`     | any of the role's YAML changed           |
| `j2lint`           | a `templates/**/*.j2` changed            |
| `markdownlint`     | a `*.md` or the linter config changed    |
| the container jobs | the role's code or its scenarios changed |

Two consequences are worth knowing before you read a pipeline:

- everything is compared against `main`, and against the **branch as a whole**,
  not the latest push. A branch that touches the role's code runs the scenarios
  on each of its pushes, documentation-only commits included. Only a branch that
  never touches anything but documentation comes down to `markdownlint` alone;
- on `main` and on tags, every job runs unconditionally.

Why the rules are written the way they are — why `compare_to` is spelled out,
why `workflow:` keeps a path list of its own, why every job but `import` is
`interruptible` — is commented in `.gitlab-ci.yml`, next to the lines concerned.

### Pipelines on a fork

A merge request from a fork runs its pipeline in the fork, on the fork's own
repository and runner minutes: `workflow:` matches branches and tags, never
`merge_request_event`.

`compare_to: refs/heads/main` therefore resolves against the *fork's* `main`,
from the merge base: a branch cut from a `main` left behind compares only your
own commits, and one synced with this project while that `main` stays behind
qualifies every job — wasteful, never wrong.

A fork with no `main` at all is the case with no signal: the rules report
`rules:changes:compare_to is not a valid ref`, and `workflow:` creates no
pipeline while saying nothing. `compare_to` expands CI/CD variables, so
`$CI_DEFAULT_BRANCH` is the fix on hand.

libvirt connection and storage pool
-----------------------------------

Scenarios that drive libvirt via its API (e.g. `facts`) honour four environment
variables, with sensible defaults when unset:

| Variable               | Default              | Purpose                         |
| ---------------------- | -------------------- | ------------------------------- |
| `LIBVIRT_DEFAULT_URI`  | `qemu:///system`     | libvirt connection URI          |
| `LIBVIRT_DEFAULT_POOL` | `default`            | name of the storage pool to use |
| `MOLECULE_MEMORY`      | the platform's value | GB of RAM per VM                |
| `MOLECULE_VCPUS`       | the platform's value | vCPUs per VM                    |

`LIBVIRT_DEFAULT_URI` is the standard libvirt env var; `LIBVIRT_DEFAULT_POOL`
is local to this project but follows the same naming convention. Both are
forwarded into the molecule container by the wrapper (any `LIBVIRT_*` env var
is passed through).

`MOLECULE_MEMORY` and `MOLECULE_VCPUS` override what the scenario asks for,
which is what you want when a run compiles rather than installs. They apply to
every platform of the run, so pair them with `-p`: `default` creates twelve
VMs, and twelve times twenty-four gigabytes is not a number a workstation has.

```sh
MOLECULE_MEMORY=24 MOLECULE_VCPUS=12 molecule test -s future -p gentoo
```

Recommended setup if the system pool sits on a small partition: create a
dedicated pool on a larger filesystem and point molecule at it. For example:

```sh
install -d -m 2775 -g qemu $HOME/.local/share/molecule/images
virsh -c qemu:///system pool-define-as molecule dir --target $HOME/.local/share/molecule/images
virsh -c qemu:///system pool-autostart molecule
virsh -c qemu:///system pool-start molecule

export LIBVIRT_DEFAULT_POOL=molecule
molecule test -s facts
```

The directory must be reachable by the `qemu` user (group `qemu` + setgid
parent works, provided your user is in `qemu`).

The pool also caches the cloud images the VMs are cloned from, one per
platform, as `molecule-image-<platform>-<id>.qcow2`. `<id>` fingerprints the
`Last-Modified` and `Content-Length` served for the image URL, read with a
`HEAD` before every create: most platforms track a rolling `latest/` or
`current/` URL whose file name never changes, so the name alone cannot say
whether the cache is still the published image. A republished image gets a new
fingerprint, hence a new volume, and the one it supersedes is deleted on the
same run. `destroy` removes one thing more, the base image of any platform
`platforms.yml` no longer declares.

Both sweeps only ever touch `molecule-image-*` volumes — `LIBVIRT_DEFAULT_POOL`
may well be your own `default` pool, and nothing else in it belongs to molecule.

`qemu:///session` is currently *not* supported by these scenarios: session
mode has no built-in `default` network, and `virsh net-dhcp-leases` would not
find any lease. If you want to view VMs in a GUI without switching to session
mode, point GNOME Boxes (>=41) at `qemu:///system` or use `virt-manager`,
which lists both URIs side by side.

Develop / Debug
---------------

A failing run destroys its instances; `--destroy never` keeps them. Read its
help line — "the destroy strategy used at the conclusion of a Molecule run" —
as covering both destroy steps of the sequence, not only the trailing one:
that is what makes a second `test` land on the instances the first one left.

```sh
molecule test -s <scenario> --destroy never
molecule login -s <scenario> -h <instance>   # change things by hand
molecule converge -s <scenario>              # re-apply after an edit
molecule destroy -s <scenario>               # when you are done
```

Prefer it to running `create` / `converge` / `verify` by hand. `molecule test
--help` prints the sequence those three leave out, idempotence included, and
this role's defects live there.

Adding a new distribution or version
------------------------------------

The list of officially supported platforms lives in [`molecule/shared/platforms.yml`][platforms].
It is the single source of truth for both Molecule (cloud image URL per platform)
and Galaxy (`galaxy_info.platforms` in `meta/main.yml`).

After editing `molecule/shared/platforms.yml`, run the sync script to refresh
`meta/main.yml`:

```sh
python3 scripts/sync-meta-platforms.py
```

Each scenario's `molecule.yml` then picks a subset of those platforms by name
(plus any `groups` / `memory` override); the cloud image URL is resolved at
runtime by `create.yml` via a `lookup` on it. `molecule/shared/` also hosts
the `create.yml` / `destroy.yml` playbooks each VM scenario symlinks, and the
`collections.yml` they need on top of the role's own `requirements.yml` —
molecule installs it at its `dependency` step, and the `ansible-lint` job
before linting. Molecule ignores the directory
as a scenario because it carries no `molecule.yml`.

Supported does not mean current: a platform stays in the list as long as we
can still test it, whatever its upstream end of life. What we cannot do is
guarantee one whose packages are no longer reachable, and that is where an
entry leaves both files at once. A release past its end of life usually keeps
its packages on an archive mirror rather than losing them, and reaching them
there is the test baseline's job — a scenario's own `prepare.yml` — not the
role's.

Container scenarios don't go through `platforms.yml`: their `molecule.yml`,
held by `molecule/containers/` and symlinked from the two others, names a
`gwerlas/ansible-guest-*` image and tag directly, and the containers driver
brings its own create / destroy playbooks. Keep both lists in step — a platform
is only really supported once it passes in a VM *and* in a container.

Target properties: `vars/` files and issue labels
------------------------------------------------

`tasks/facts.yml` reads a handful of properties off the target — package
manager, service manager, OS family, distribution, major version, release —
and loads `vars/<value>.yml` for each one it finds, from the least specific to
the most. The last file loaded wins.

So a value lives in the file named after the property it is *actually* true
of, and the narrowest one that still covers every target it applies to.
Something true of every pacman system belongs in `pacman.yml`, not copied into
`archlinux-like.yml`; something true of Gentoo's package manager belongs in
`portage.yml`, and something true of Gentoo hosts whatever their tooling in
`gentoo-like.yml`. Because the cascade runs from least to most specific,
refining a value at a narrower level is deliberate — `debian-like.yml` can set
a default that `ubuntu-jammy.yml` overrides. What to avoid is setting the same
value at two levels by accident: the wider one is then silently dead.

The axis is a property of the **target**, never of this repository's own
layout.

Issue labels follow the same rule, one step wider: an issue carries what it is
true *of*. For the role's behaviour that is a property of the managed host —
`pacman` for something in the pacman layer, `gentoo` for what is true of a
Gentoo host. For the project's own machinery it is the
thing impacted, which is why `ci` and `molecule` exist. What an issue never
carries is the directory it happens to touch: there is deliberately no
`package-managers` label, because `tasks/package-managers/` is a property of
this repository and not of anything the role acts on. An issue true of every
target — `tasks/package-managers.yml` carrying no tag, say — carries no
dimension label at all, and that absence is the correct answer rather than an
oversight. On top of that, one label for the kind: `bug`, `feature` or
`tech-debt`.

Labels are created on demand and never in advance, so the list only ever
holds what some issue actually needed. Creating one takes project permissions
a contributor does not have, and no bot does it today: if none of the existing
labels fits, say so in the issue and a maintainer will add it.

Variable names
--------------

`system_` is the role's public surface: what an inventory sets, what
`meta/argument_specs.yml` declares (an entry point's options too, such as the
`system_user` that `users/linger` takes), what `README.md` and `docs/` document,
and the facts `docs/facts.md` lists for a playbook to read back. Everything else
the role defines for itself carries `_system_` — a `vars/` entry, a fact, a
register, a `loop_var`, a variable handed to an included file — and the leading
underscore is the whole message: the role computed it, nothing outside sets it.
A Jinja `{% set %}` lives and dies inside its template, and stays bare.

Where the name is a choice rather than a prefix, it says what the variable
holds. A loop over Portage's directories iterates `_system_portage_dir`, not
`system_dir`; a map of package names is `_system_package_names`, not a
`_system_packages` one letter away from the public `system_packages`.

A register says what is read out of it — the default zone a `firewall-cmd` call
prints is `_system_default_zone` — and is never `result`. One that only feeds a
`changed_when:` or an `until:` carries a task result and no data of its own, so
it names the action it reports on instead: an `etc-update` run registers
`_system_etc_update`.

Much of the role predates this rule: `vars/` entries, registers and loop
variables still go bare, or carry a `system_` that promises nothing. They are
renamed when a change reaches them, never in a sweep of their own. A bare name
met in a task is legacy, not precedent — rename the ones your change touches,
and name the new ones by the rule.

`ansible-lint` asks for the prefix on every key of `defaults/` and `vars/`, a
private one included — "Variables names from within roles should use
`role_name_` as a prefix. Underlines are accepted before the prefix."
([var-naming][var-naming]) — so `_system_` satisfies it. The rule stays silent
in this repository because the role is the root of it, leaving no
`roles/<name>/` above the file for the linter to read the role name from. It
does not stay silent for whoever installs the role under `~/.ansible/roles/`, so
lint the layout they get, built from what a tag ships:

```sh
mkdir -p /tmp/lint/roles/system
git archive HEAD | tar -x -C /tmp/lint/roles/system
cp -a .config /tmp/lint/
cd /tmp/lint && ansible-lint
```

It still reports the legacy names. What a change owes is a count that goes down,
never up.

Editing tasks
-------------

`yamllint` and `ansible-lint` leave four habits to the author: two about how a
value is written rather than what it means, one about what a run prints, one
about what `--check` does.

**A scalar wherever the module coerces one.** A parameter declared
`type: list, elements: str` accepts a bare string and wraps it itself, so a
single value is written as one:

```yaml
community.general.portage:
  package: dev-vcs/git
```

The list-of-one form reads as a multi-package call nobody trimmed.

**Quotes only where YAML needs them.** `dev-vcs/git`, `~amd64`, `chrony` and
file paths are plain scalars and stay bare. Quote when the parser would
otherwise take the value for something else: a string shaped like a boolean or
a number (`"yes"`, `"123"`), a value opening on `%`, `*`, `&`, `?` or `:`, one
holding a `#` or a colon followed by a space, and a Jinja expression that
starts the value — `"{{ var }}"`, which YAML reads as a flow mapping without
them.

**A label on every loop over mappings.** Without one, Ansible prints each item
whole — a user with all its keys, a firewall rule with every option it sets —
and the run reads as a dump. `loop_control.label` names the item by what
identifies it, the key a reader would look for:

```yaml
loop_control:
  loop_var: _system_netiface
  label: "{{ _system_netiface.name }}"
```

A loop over scalars prints them already and needs none. A label is not
`no_log`: a secret in the item still needs that. Most loops predate the habit;
label the ones your change touches.

**A command that reads says so under `--check`.** `command` and `shell` declare
no check-mode support, so `--check` skips them and whatever they registered is
missing the keys a later task reads. A command that only reads carries
`check_mode: false`, and `changed_when: false` unless its change is the answer
the task exists to give — the reboot detection notifies its handler through it.
A command that acts carries neither, and `--check` skips it. Modules that
gather through their own interface — `stat`, `package_facts`, `service_facts` —
run normally and need nothing.

A read can also depend on what a skipped task would have written. Guard it on
that rather than let it fail: `needs-update` runs only when its script exists,
which under `--check` on a fresh host it does not. The promise behind all of
this is the collection's:
[a scenario converges in check mode before converging for real][check-mode].

Editing templates
-----------------

No CI job renders the role's templates: the container scenarios skip the tasks
that use them (`manage_sshd` resolves to false in a container, and so on), and
`ansible-lint` does not read `.j2` files. The `j2lint` job is what lints them,
and it is one command locally:

```sh
j2lint templates/ --ignore jinja-statements-indentation
```

`jinja-statements-indentation` is ignored for the whole role.
`single-statement-per-line` is *not*: a template that has to build one
configuration line out of inline conditionals opts out for itself, with this
comment on its first line:

```jinja
{# j2lint: disable=single-statement-per-line -#}
```

The `-#}` matters: without it the comment leaves a blank first line in the
rendered file. Prefer this per-file opt-out to a new global ignore, so the rule
keeps applying to the templates that don't need the exception.

Linting only proves a template *compiles*. Whether it renders the right thing
is covered by the libvirt scenarios (`servers` for sshd), which run on a
workstation, so review a template change by rendering it rather than by
trusting the pipeline.

Editing documentation
---------------------

### Markdown conventions

`markdownlint` checks every `*.md`. The conventions this role follows — setext
headings for levels 1 and 2, dashes for bullets, 80 columns for prose with
tables and code blocks exempt — are recorded, with their rationale, in
`.markdownlint.yaml`. To run it locally:

```sh
markdownlint-cli2 "**/*.md"
```

It fixes much of what it finds on its own with `--fix` — bullets, indentation,
blank lines, bare URLs. What it cannot fix is line length, which is on you.

A line whose overflow contains no space is not reported: a long URL or a
reference-style link definition has nothing to wrap on. That is also the way
out when a link makes a sentence overflow — move the URL to a `[name]:`
definition at the end of the file rather than splitting the link across two
lines.

### Where a rationale lives

Every artifact starts empty: a sentence earns its place when its absence would
cost the reader something precise, not when a home can be found for it. A
reason then lives in exactly one of these, the others pointing at it:

| Home                     | What it holds                                       |
| ------------------------ | --------------------------------------------------- |
| Code comment             | what this line does, and under which rule           |
| `CONTRIBUTING` / `docs/` | what the reader has to be able to predict or do     |
| Commit message           | what changes, and why it is right                   |
| Issue / merge request    | how we know: what was run, measured, tried, dropped |
| Upstream documentation   | the rule itself, whenever the rule is not ours      |

Write in that order, narrowest first. A merge request is written **against**
its commits, not from the same head of context: after one opening sentence
naming what it does, it holds only what the diff and the commit messages do not
already say. A one-line pointer beats a restatement every time.

Two boundaries, two tests, both by deletion.

**A comment summarises, it does not narrate.** Remove everything written in the
past tense — when it was observed, what was measured, which false trail was
followed. What is left is the rule.

**A commit is knowable without running anything.** Remove from the merge
request every sentence that would already be true had the work never run: it
belongs to the commit. Remove from the commit every sentence that only became
true by running something: it belongs to the merge request.

**Cite upstream, never re-derive it.** When the reason is a third-party tool's
behaviour — Portage, apt, systemd, dracut, sshd, Jinja — quote one sentence,
give the URL, stop. A reconstruction of your own goes stale the day upstream
changes its mind, and reads as this role's opinion when it is an external
constraint.

Writing verify playbooks
------------------------

`with_fileglob` does not sort: it returns whatever order the filesystem gives,
which differs between a long-lived checkout and a fresh clone or a worktree.
Never index its results positionally — pick the entry you want by name, the way
`molecule/servers/verify.yml` matches each SSH host key fixture to its key type.
Otherwise the scenario passes on your machine and fails on everyone else's.

Submit your changes
-------------------

Merge request in [Gitlab][].

Everything that lands in the repository or in GitLab is written in English —
code, comments, commit messages, `README.md`, this file, `docs/`, and the title
and body of every issue and merge request. A conversation held in another
language stops at the artifact.

A change comes with its tests and its documentation, in the same commit. A new
variable, or a change in behaviour, is not finished until:

- a molecule scenario exercises it — an existing one where it fits, `servers`
  for anything sshd, `default` for the role's own defaults;
- the user-facing half is written in `README.md` or under `docs/`: what the
  variable does, its default, an example;
- the reasoning a future maintainer will need — an upstream constraint, a
  Portage quirk, why two tasks must run in that order — goes in a code comment
  or in this file, not in the user documentation.

Keeping the three together is what makes a commit reviewable on its own: a
change that arrives without its test looks finished when it is not, and one
that arrives without its reason forces the next reader to guess.

The issue is referenced from the commit body, and only from there. `Closes #14`
if the commit settles the whole ticket; a bare `#14` if it settles one of the
three things the ticket asks for, so the other two stay visible. Neither
`README.md` nor `docs/` ever carries an issue number — a user can do nothing
with it, and it goes stale the day the issue closes. The exception is a
decision a contributor may want to reopen, linked from this file the way
[issue #5][] is above.

Tagging a release
-----------------

A tag publishes. The `import` job pushes the role to Ansible Galaxy and runs
on a protected tag and nowhere else, so the number you pick is the only thing
telling users what upgrading will cost them.

What users install is not the repository either. Galaxy only records the tag
and serves GitHub's archive of it, which `git archive` builds, so every path
marked `export-ignore` in [`.gitattributes`][gitattributes] stays out of it:
Molecule, CI, linter and editor settings, this guide. A new file that only
serves development belongs in that list; check what a tag would ship with
`git archive HEAD | tar t`.

What that number answers is not what the work *was*, it is what the contract
*does*. Intuition reaches for "we only fixed things, so it is a patch", and
that is the wrong test. The right one:

> Does someone who upgrades without editing a single variable get the same
> result as before?

**Yes** — a defect stops happening and nothing a user can name changed shape:
patch. **No** — a default's value or its type changed, a variable means
something new, a documented variable or profile appeared, output someone might
read moved: minor. A branch answers "no" as a whole, so it is a minor even
when every commit in it is a fix.

`system_manage_sshd` moving to `auto` in `0.21.0` is the case worth
remembering: no new feature, and still a minor, because a boolean became a
truthy string for anyone testing that variable from their own playbook.

While the role is at `0.x` there is no major: a breaking change rides in a
minor, and every contract change gets its line in the release notes. That line
is what a user has instead of a version number that would have warned them.

<!-- Links section -->
[check-mode]: https://gitlab.com/yoanncolin/ansible/collections/system/-/blob/main/CONTRIBUTING.md
[gitattributes]: .gitattributes
[Gitlab]: https://gitlab.com/yoanncolin/ansible/roles/system/-/merge_requests
[issue #5]: https://gitlab.com/yoanncolin/ansible/roles/system/-/issues/5
[j2lint]: https://github.com/aristanetworks/j2lint
[markdownlint-cli2]: https://github.com/DavidAnson/markdownlint-cli2
[platforms]: molecule/shared/platforms.yml
[var-naming]: https://docs.ansible.com/projects/lint/rules/var-naming/

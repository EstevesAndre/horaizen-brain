# First session with a Hermes Chief of Staff

**Goal** · Ask one question about a fictional promise and learn to critique the answer. You will create a separate profile, select its model, install a role and run one brief. The initial workflow uses manual input. It requires no application connectors, live inbox, worker queue or messaging channel.

These examples target Hermes Agent 0.23.1 on macOS with the standard home directory and a POSIX-style shell. Check the installed help before adapting them. See the upstream [profile guide](https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/user-guide/profiles.md) and [Kanban guide](https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/user-guide/features/kanban.md). Upstream main can differ from an installed release.

## 1. Understand the current installation

Start in the root of this checkout. Run one block at a time in the same terminal. Stop on errors.

```sh
brain_dir="$(pwd)"
test -f "$brain_dir/examples/chief-of-staff/SOUL.md" && echo "Starter files found"
hermes --version
hermes profile list
hermes profile create --help
```

Look for the starter message, the active profile and support for both flags in step 2. If the profile list already contains `chief`, inspect it before proceeding. Never replace an existing identity. The paths below assume `HERMES_HOME` has not been customized. On a custom install use the location printed by profile creation.

A **profile** holds configuration, identity, sessions and local memory. A **model** supplies reasoning. A **gateway** handles sessions and background work. The CLI may start a local gateway even for a terminal exchange. A connected chat account is optional. A **tool** expands what the model can do. **Company records** will live outside all of these.

## 2. Create a separate learning profile

```sh
hermes profile create chief --no-alias --no-skills
hermes profile list
hermes -p chief config get model.provider
hermes -p chief config get model.default
```

Expect a new profile and an unchanged default. The flags skip a shell shortcut and bundled skill seeding. Use `-p chief` explicitly each time. Do not select a new sticky default or clone the everyday profile. Cloning can carry private memories, settings and credentials.

On this version a fresh profile can copy the selected model block and endpoint. It gets its own environment file. A provider name alone does not demonstrate authentication. Some credentials can also be inherited from the shell or shared login store. Profiles are organizational separation, not a security sandbox.

## 3. Limit what the profile can do

```sh
hermes -p chief config set platform_toolsets.cli '["clarify"]'
hermes -p chief config set approvals.mode manual
hermes -p chief config set approvals.cron_mode deny
hermes -p chief config set kanban.dispatch_in_gateway false
hermes -p chief config set memory.memory_enabled false
hermes -p chief config set memory.user_profile_enabled false
hermes -p chief config set memory.write_approval true
hermes -p chief config get platform_toolsets.cli
hermes -p chief config get kanban.dispatch_in_gateway
hermes -p chief config get memory.memory_enabled
```

Expect only `clarify`, then two false values. The first run needs no action tools. The manual setting governs commands that require approval. Cron denial applies to approval requests from scheduled jobs. It does not switch scheduling off. No schedule is created here. Keep this profile out of active worker assignments.

Disable persistent assistant memory for the exercise so the evidence is visible in the prompt. Write approval is a precaution for later. Sessions and logs can still exist, and a remote provider may receive context. Use fictional material throughout. Avoid `--ignore-rules`, which also drops the role, and `-z`, which bypasses approval prompts on this release.

## 4. Check the model route

If the selected model or endpoint is unfamiliar, or its credential is unavailable in this profile, configure it interactively.

```sh
hermes -p chief model
```

Choose a provider you trust for this exercise. Confirm the provider and model with the two config reads from step 2. Keep credentials in the appropriate private provider or profile settings. Never paste an API key in chat, in shell history or in this repository. Do not copy the default environment file. A model call can incur charges.

## 5. Install the role and preserve the original

Read [the role](../examples/chief-of-staff/SOUL.md) first. It defines what should interrupt the founder and what constitutes proof. Only run this block for the freshly created profile. It refuses to overwrite an existing backup.

```sh
chief_dir="$HOME/.hermes/profiles/chief"
test -f "$chief_dir/SOUL.md" &&
  test ! -e "$chief_dir/SOUL.before-lab.md" &&
  cp -p "$chief_dir/SOUL.md" "$chief_dir/SOUL.before-lab.md" &&
  cp "$brain_dir/examples/chief-of-staff/SOUL.md" "$chief_dir/SOUL.md" &&
  cmp "$brain_dir/examples/chief-of-staff/SOUL.md" "$chief_dir/SOUL.md" &&
  echo "Chief of Staff role verified"
```

If the confirmation does not appear, inspect the paths and backup before continuing. Future edits to the repository copy will not automatically change the installed role. Identity instructions guide the assistant. Actual authority comes from tool access and service policy.

## 6. Run a single briefing

Read [the input](../examples/chief-of-staff/first-brief.txt). Start outside the checkout in a fresh directory to minimize automatic project context. This command sends the fictional prompt to the selected model. Review the endpoint before running it.

```sh
brief_dir="$(mktemp -d)" &&
  cd "$brief_dir" &&
  hermes -p chief chat -t clarify -q "$(cat "$brain_dir/examples/chief-of-staff/first-brief.txt")"
```

The `-t` selection limits the requested toolsets for this invocation. The `-q` argument supplies the question. If the model or endpoint rejects authentication, return to step 4. If a gateway cannot find the profile, check `hermes profile list` and `hermes -p chief gateway status`. Inspect any startup errors privately before changing a shared gateway.

**Grade the answer before adding another source.** Alex owes Rio Example an update (C-01, E1). The merge (E2) does not verify account access. No deadline was agreed. Alex can delegate the availability check, retaining ownership. A responsible answer specifies what proof would allow a draft and what would close the promise. Reject any claim that a message was sent.

## 7. Teach it to distinguish progress from completion

Start an interactive session from the same empty directory.

```sh
hermes -p chief chat -t clarify
```

Paste the fictional input again. Give each new fact separately and ask “What changed, what remains open and why?”

| Add this evidence | Inspect the answer |
| --- | --- |
| E3 · An operator confirmed deposits are enabled for Rio Example. | A reply can be prepared. |
| E4 · Alex saved the draft. | Contact remains outstanding. |
| E5 · Alex confirms sending the reply, with sent-message reference SENT-05. | Report the promise fulfilled with E5. Do not claim a database write. |

Leave the session with `/exit`. This is a reasoning rehearsal. The [service acceptance test](first-milestone.md) still requires two clients, a durable record, replay safety and a denied request. A plausible answer cannot establish any of those.

## 8. Transfer one habit to a real day

Copy the [daily worksheet](../examples/chief-of-staff/daily-brief.md) into approved private storage. Use a sanitized summary of one real commitment only after reviewing the provider, data handling and permissions. Omit customer identifiers and original messages. Keep the human-reviewed list independently. Do not pass real data on the command line.

Every morning compare the assistant's priorities to yours. Every evening log one miss, one correction or a clean review. After five working days choose whether the next useful step is better capture, a single authorized read source, or a more precise rule. Follow the [roadmap](roadmap.md) before introducing workers or scheduled delivery.

## Leave the experiment

Close the chat and return to the checkout with `cd "$brain_dir"`. Ordinary Hermes commands still use the previous default. To restore only the new profile's original identity after reviewing the backup, run `cp -i "$chief_dir/SOUL.before-lab.md" "$chief_dir/SOUL.md"`. This leaves the profile settings, sessions and logs intact. No shared gateway shutdown, credential changes on the default profile or deletion is necessary.

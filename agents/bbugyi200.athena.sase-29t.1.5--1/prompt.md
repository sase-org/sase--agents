#fork:sase-29t.1.5
%model:opus
%effort:high

%macros_enabled:false
# Gate answered

**Decision:** Limit workers to 0.75x on athena, apollo and hypnos

| | |
| --- | --- |
| **Outcome** | ANSWERED — Switch all three machines |
| **Answered via** | tui |
| **Opened** | 2027-01-01T04:31:44Z |
| **Answered** | 2027-01-01T10:49:48Z |
| **Commands** | 1 of 1 completed |
| **Gate** | custom/custom-bc6a9127-437d-42e3-a92b-42ac07d40f8e |

## Results

### switch — `commands/machines`

```json
{
  "machines": [
    {
      "after": {
        "has_latest_role_code": true,
        "has_roles": true,
        "limit": 32,
        "local_changes": [],
        "override": null,
        "projects": {
          "bob-cli": {
            "capacity": "0.75x",
            "capacity_file": "/home/bryan/.config/sase/sase.yml",
            "ok": true,
            "units": 24.0,
            "weight": 4.0,
            "weight_source": "project"
          },
          "dev": {
            "capacity": "0.75x",
            "capacity_file": "/home/bryan/.config/sase/sase.yml",
            "ok": true,
            "units": 24.0,
            "weight": 4.0,
            "weight_source": "project"
          },
          "sase": {
            "capacity": "0.75x",
            "capacity_file": "/home/bryan/.config/sase/sase.yml",
            "ok": true,
            "units": 24.0,
            "weight": 4.0,
            "weight_source": "project"
          }
        },
        "queued": 0,
        "reachable": true,
        "sase": "v0.19.0-1172-gd83d32f3b5",
        "units_in_use": 4.0
      },
      "before": {
        "has_latest_role_code": true,
        "has_roles": true,
        "limit": 32,
        "local_changes": [],
        "override": null,
        "projects": {
          "bob-cli": {
            "capacity": null,
            "capacity_file": null,
            "ok": false,
            "units": 32,
            "weight": 4.0,
            "weight_source": "project"
          },
          "dev": {
            "capacity": null,
            "capacity_file": null,
            "ok": false,
            "units": 32,
            "weight": 4.0,
            "weight_source": "project"
          },
          "sase": {
            "capacity": null,
            "capacity_file": null,
            "ok": false,
            "units": 32,
            "weight": 4.0,
            "weight_source": "project"
          }
        },
        "queued": 0,
        "reachable": true,
        "sase": "v0.19.0-1172-gd83d32f3b5",
        "units_in_use": 4.0
      },
      "chezmoi_exit": 0,
      "machine": "athena",
      "result": "switched"
    },
    {
      "after": {
        "has_latest_role_code": true,
        "has_roles": true,
        "limit": 20,
        "local_changes": [],
        "override": null,
        "projects": {
          "bob-cli": {
            "capacity": "0.75x",
            "capacity_file": "/home/bryan/.config/sase/sase.yml",
            "ok": true,
            "units": 15.0,
            "weight": 4.0,
            "weight_source": "project"
          },
          "dev": {
            "capacity": "0.75x",
            "capacity_file": "/home/bryan/.config/sase/sase.yml",
            "ok": true,
            "units": 15.0,
            "weight": 4.0,
            "weight_source": "project"
          },
          "sase": {
            "capacity": "0.75x",
            "capacity_file": "/home/bryan/.config/sase/sase.yml",
            "ok": true,
            "units": 15.0,
            "weight": 4.0,
            "weight_source": "project"
          }
        },
        "queued": 1,
        "reachable": true,
        "sase": "v0.19.0-1172-gd83d32f3b5",
        "units_in_use": 12.0
      },
      "before": {
        "has_latest_role_code": true,
        "has_roles": true,
        "limit": 20,
        "local_changes": [],
        "override": null,
        "projects": {
          "bob-cli": {
            "capacity": null,
            "capacity_file": null,
            "ok": false,
            "units": 20,
            "weight": 4.0,
            "weight_source": "project"
          },
          "dev": {
            "capacity": null,
            "capacity_file": null,
            "ok": false,
            "units": 20,
            "weight": 4.0,
            "weight_source": "project"
          },
          "sase": {
            "capacity": null,
            "capacity_file": null,
            "ok": false,
            "units": 20,
            "weight": 4.0,
          
… 2414 characters elided …
```

## Your next action

Finish phase bead sase-29t.1.5 (epic phase `switch`, steps 4 and 5). The gate's apply step has run `chezmoi update -a --force` on athena, apollo and hypnos; its results are below. Read the bead first. Never close the parent epic. Never edit the vault.

1. Read each machine's `result`. `switched` means all three projects show worker weight 4 from the project and capacity 0.75x from the user file. For `skipped` or `check_failed`, find the reason (read-only, over ssh). If a machine was skipped for a cause Bryan can fix, such as an offline Mac or a missing `sase update`, stage the same gate again with `/sase_gate` (`sase gate show` has the script; it is safe to run again) and leave the bead open. If `before.has_latest_role_code` is false anywhere, tell Bryan to run `sase update` there: a viewer without commit 7cb1bc9c28 rejects remote rows that carry a role grant.
2. Run `sase agent load -r` on each machine. Look for a coder started after the switch that holds 4 units with no typed budget and a worker limit of 24 (athena), 15 (apollo) or 4 (hypnos). Where none has started, say so plainly.
3. Make one real `sase role request` on athena. You are probably a worker already, so your own request would only reply "Already enough". Look for a light agent that asked after the switch (`role_grant` in `sase agent list -j`). If there is none, ask for one small light agent through `/sase_run` whose prompt makes the request. Grants to `1px--1` and `toobig-el.cli_work_task.0` before the switch show the path works, but do not count as this check.
4. List the queued and waiting agents that still carry a typed limit (`queue_capacity` in `sase agent list -j`), on athena and apollo. A typed limit above 24 on athena or 15 on apollo beats the new one; before the switch that was only dev-55.1.5 and dev-55.1.land, at 28. The athena routines with `wait_runners: 0.5x` stay as they are.
5. Give Bryan this read-only command, which lists open tasks whose prompt has a fixed `%q:N`. Plain `bob query` cannot search inside a task's sase block, so it reads the blocks the query points to:

```bash
bob query --format json --tasks 'not done' 2>/dev/null | python3 -c '
import json, pathlib, re, sys
for t in json.load(sys.stdin)["result"]["tasks"]:
    lines = (pathlib.Path.home() / "bob" / t["path"]).read_text().split("\n")
    end = min(t["childLineNumbers"] or [t["lineNumber"] + 15])
    block = "\n".join(lines[t["lineNumber"] : end])
    for q in re.findall(r"%q(?:ueue)?(?::|\((?:c(?:apacity)?=)?)\d+(?![\d.]*[x/\d])[^\s]*", block):
        print("{}:{}  {}  {}".format(t["path"], t["lineNumber"] + 1, q, t["descriptionWithoutTags"][:60]))
'
```

6. When every machine is switched and checked, run `sase bead epic-symbols sase-29t.1.5`, then close only this bead with `sase bead close sase-29t.1.5 --note "<what you verified>"`, and finish through `/sase_final`.
%macros_enabled:true
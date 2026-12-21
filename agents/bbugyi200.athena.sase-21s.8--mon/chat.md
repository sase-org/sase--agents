# Chat History - ace-run (sase-21s.8--mon)

- **TIMESTAMP:** 2026-12-21 14:10:18 EST
- **MODEL:** grok/grok-4.6
- **AGENT:** sase-21s.8--mon

## Prompt

sase monitor start --command 'ssh apollo /home/bryan/.local/share/sase-21s8-measure/wrapper.sh' --reason 'Matched cache-off vs cache-on research fan-out on Apollo for sase-21s.8'

## Response

sase: running unwrapped (no profile (monitor.tool_wrap is verify))
[2026-12-21T19:08:51Z] sase-21s.8 wrapper start
[2026-12-21T19:08:52Z] wrote /home/bryan/.local/share/sase-21s8-measure/snapshot-pre-update.txt
label=pre-update
utc=2026-12-21T19:08:51Z
hostname=apollo
PATH=/home/bryan/.cargo/bin:/home/bryan/go/bin:/home/bryan/.local/bin:/usr/bin:/bin
which sase=/home/bryan/.local/bin/sase
which just=/home/bryan/.cargo/bin/just
which chezmoi=/home/bryan/go/bin/chezmoi
which python=/home/bryan/.local/share/uv/tools/sase/bin/python
git version 2.43.0
git 1:2.43.0-1ubuntu7.5
Filesystem        1B-blocks         Used   Available Use% Mounted on
/dev/vda1      206900281344 180880695296 26002808832  88% /
--- sase version ---
{
  "packages": [
    {
      "code_directory": "/home/bryan/projects/github/sase-org/sase/src/sase",
      "display_version": "0.19.0+778.gdef619b3e",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.19.0",
      "git": {
        "commit": "def619b3eba042286f23700e2fa4f50012857224",
        "dirty": false,
        "distance": 778,
        "root": "/home/bryan/projects/github/sase-org/sase",
        "short_commit": "def619b3e",
        "tag": "v0.19.0"
      },
      "import_module": "sase",
      "import_path": "/home/bryan/projects/github/sase-org/sase/src/sase",
      "install_type": "editable",
      "name": "sase",
      "plugin_signals": [],
      "role": "host",
      "source_root": "/home/bryan/projects/github/sase-org/sase",
      "source_version": "0.19.0",
      "warnings": []
    },
    {
      "code_directory": "/home/bryan/projects/github/sase-org/sase-core",
      "display_version": "0.46.14",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.46.14",
      "git": {
        "commit": "8281196d768b0c223cb788e009bfb3e5c7a6d5d7",
        "dirty": false,
        "distance": 0,
        "root": "/home/bryan/projects/github/sase-org/sase-core",
        "short_commit": "8281196d7",
        "tag": "v0.46.14"
      },
      "import_module": "sase_core_rs",
      "import_path": "/home/bryan/projects/github/sase-org/sase-core/crates/sase_core_py/python/sase_core_rs",
      "install_type": "editable",
      "name": "sase-core-rs",
      "plugin_signals": [],
      "role": "core",
      "source_root": "/home/bryan/projects/github/sase-org/sase-core",
      "source_version": "0.46.14",
      "warnings": []
    },
    {
      "code_directory": "/home/bryan/projects/github/bobs-org/sase-bob/src/bob_sase",
      "display_version": "0.1.0+untagged.ge9a771665",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.1.0",
      "git": {
        "commit": "e9a77166536391afdb23470bfd3267fb559cdea2",
        "dirty": false,
        "distance": null,
        "root": "/home/bryan/projects/github/bobs-org/sase-bob",
        "short_commit": "e9a771665",
        "tag": null
      },
      "import_module": "bob_sase",
      "import_path": "/home/bryan/projects/github/bobs-org/sase-bob/src/bob_sase",
      "install_type": "editable",
      "name": "sase-bob",
      "plugin_signals": [
        "distribution_name:sase-bob",
        "entry_point:sase_commands:bob=bob_sase.cli",
        "entry_point:sase_config:bob_sase=bob_sase",
        "entry_point:sase_macros:bob_sase=bob_sase",
        "entry_point:sase_plugin_manifest:bob_sase=bob_sase",
        "entry_point:sase_task_types:bob=bob_sase.task_types:BOB_TASK_TYPES"
      ],
      "role": "plugin",
      "source_root": "/home/bryan/projects/github/sase-org/sase-bob",
      "source_version": "0.1.0",
      "warnings": []
    },
    {
      "code_directory": "/home/bryan/projects/github/sase-org/sase-github/src/sase_github",
      "display_version": "0.2.26",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.2.26",
      "git": {
        "commit": "412a3b8fd79b6182bbcfed98f7fc8abb7ca167f7",
        "dirty": false,
        "distance": 0,
        "root": "/home/bryan/projects/github/sase-org/sase-github",
        "short_commit": "412a3b8fd",
        "tag": "v0.2.26"
      },
      "import_module": "sase_github",
      "import_path": "/home/bryan/projects/github/sase-org/sase-github/src/sase_github",
      "install_type": "editable",
      "name": "sase-github",
      "plugin_signals": [
        "distribution_name:sase-github",
        "entry_point:sase_config:sase_github=sase_github",
        "entry_point:sase_macros:sase_github=sase_github",
        "entry_point:sase_task_types:github=sase_github.task_types:GITHUB_TASK_TYPES",
        "entry_point:sase_vcs:github=sase_github.plugin:GitHubPlugin",
        "entry_point:sase_workspace:github=sase_github.workspace_plugin:GitHubWorkspacePlugin",
        "entry_point:sase_xprompts:sase_github=sase_github"
      ],
      "role": "plugin",
      "source_root": "/home/bryan/projects/github/sase-org/sase-github",
      "source_version": "0.2.26",
      "warnings": []
    },
    {
      "code_directory": "/home/bryan/projects/github/sase-org/sase-listen/src/sase_listen",
      "display_version": "0.1.1+7.g8335b5e82",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.1.1",
      "git": {
        "commit": "8335b5e82c96e4f6033dedd4c37dd0ddd33db871",
        "dirty": false,
        "distance": 7,
        "root": "/home/bryan/projects/github/sase-org/sase-listen",
        "short_commit": "8335b5e82",
        "tag": "v0.1.1"
      },
      "import_module": "sase_listen",
      "import_path": "/home/bryan/projects/github/sase-org/sase-listen/src/sase_listen",
      "install_type": "editable",
      "name": "sase-listen",
      "plugin_signals": [
        "console_script:sase-listen=sase_listen.cli:main",
        "distribution_name:sase-listen",
        "entry_point:sase_commands:listen=sase_listen.sase_command"
      ],
      "role": "plugin",
      "source_root": "/home/bryan/projects/github/sase-org/sase-listen",
      "source_version": "0.1.1",
      "warnings": []
    },
    {
      "code_directory": "/home/bryan/projects/github/sase-org/sase-research-artifacts/src/sase_research_artifacts",
      "display_version": "0.3.1+26.g6d1b34cef",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.3.1",
      "git": {
        "commit": "6d1b34cef48a53d95a0b25e1ee0e8e187fa92a0f",
        "dirty": false,
        "distance": 26,
        "root": "/home/bryan/projects/github/sase-org/sase-research-artifacts",
        "short_commit": "6d1b34cef",
        "tag": "v0.3.1"
      },
      "import_module": "sase_research_artifacts",
      "import_path": "/home/bryan/projects/github/sase-org/sase-research-artifacts/src/sase_research_artifacts",
      "install_type": "editable",
      "name": "sase-research-artifacts",
      "plugin_signals": [
        "distribution_name:sase-research-artifacts",
        "entry_point:sase_artifact_refs:research=sase_research_artifacts.provider:RESEARCH_REF_PROVIDER",
        "entry_point:sase_config:sase_research_artifacts=sase_research_artifacts",
        "entry_point:sase_file_hooks:research-highlights=sase_research_artifacts.provider:RESEARCH_HIGHLIGHTS_HOOK",
        "entry_point:sase_macros:sase_research_artifacts=sase_research_artifacts",
        "entry_point:sase_xprompts:sase_research_artifacts=sase_research_artifacts"
      ],
      "role": "plugin",
      "source_root": "/home/bryan/projects/github/sase-org/sase-research-artifacts",
      "source_version": "0.3.1",
      "warnings": []
    },
    {
      "code_directory": "/home/bryan/projects/github/sase-org/sase-telegram/src/sase_telegram",
      "display_version": "0.4.33",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.4.33",
      "git": {
        "commit": "8faefc3590f4bbea5c7f575d66fc6cbfd305f9bd",
        "dirty": false,
        "distance": 0,
        "root": "/home/bryan/projects/github/sase-org/sase-telegram",
        "short_commit": "8faefc359",
        "tag": "v0.4.33"
      },
      "import_module": "sase_telegram",
      "import_path": "/home/bryan/projects/github/sase-org/sase-telegram/src/sase_telegram",
      "install_type": "editable",
      "name": "sase-telegram",
      "plugin_signals": [
        "console_script:sase_chop_tg_inbound=sase_telegram.scripts:inbound_main",
        "console_script:sase_chop_tg_outbound=sase_telegram.scripts:outbound_main",
        "console_script:sase_job_tg_inbound=sase_telegram.scripts:inbound_main",
        "console_script:sase_job_tg_outbound=sase_telegram.scripts:outbound_main",
        "distribution_name:sase-telegram",
        "entry_point:sase_config:sase_telegram=sase_telegram"
      ],
      "role": "plugin",
      "source_root": "/home/bryan/projects/github/sase-org/sase-telegram",
      "source_version": "0.4.33",
      "warnings": []
    }
  ],
  "runtime": {
    "executable": "/home/bryan/.local/bin/sase",
    "python_executable": "/home/bryan/.local/share/uv/tools/sase/bin/python",
    "python_version": "3.14.4"
  },
  "schema_version": 1
}
--- sase HEAD ---
def619b3eba042286f23700e2fa4f50012857224
## [32mmaster[m...[31morigin/master[m
research_sha_is_ancestor=0
--- workspace config ---
workspace:
  cleanup_ttl_days: 14
  git_mirror_cache: true
  git_mirror_cache_idle_ttl_days: 7
  git_mirror_cache_max_bytes: 21474836480
  held_claim_ttl_days: 14
  project_key: ''
  repo_clone_min_free_bytes: 21474836480
  root: xdg-state
  share_git_objects: true
--- config layers ---
--- default [loaded] ---
  path: (built-in)
  list_strategy: concatenate
  keys: memory, is_sase_managed, use_chezmoi, commit_hooks, file_hooks, plugins, default_linked_repos, repos, dispatch, max_running_agents, max_agent_pipe_chain, runner_slots, agent_scope, agent_scope_teardown, agent_auto_restart, agent_hijack, escalation, agent_hold_default_ttl, agent_hold_max_ttl, agent_hold_confirm_capture_threshold, agent_names, procs, footprint, tool_runs, service, disk, managed_tmp, markdown, pager, artifacts, update, chat_install, telegram, tmux_agent, mobile_gateway, ace, monitor, axe, llm_provider, commit, finalizers, vcs_provider, vcs_repo_completion, vcs_ref_completion, telemetry, sdd, goals, workspace, bead, gate, autonomy, external_mirror, macro_aliases, macros

--- plugin:bob_sase [loaded] ---
  path: (built-in)
  list_strategy: concatenate
  keys: bob_sase, axe

--- plugin:sase_github [loaded] ---
  path: (built-in)
  list_strategy: concatenate

--- plugin:sase_research_artifacts [loaded] ---
  path: (built-in)
  list_strategy: concatenate
  keys: llm_provider, ace

--- plugin:sase_telegram [loaded] ---
  path: (built-in)
  list_strategy: concatenate
  keys: service

--- user [loaded] ---
  path: /home/bryan/.config/sase/sase.yml
  list_strategy: replace
  keys: timezone, use_chezmoi, escalation, artifacts, artifact_refs, bob_sase, commit_hooks, file_hooks, github_orgs, repos, ace, llm_provider, macros

--- overlay:sase_apollo.yml [loaded] ---
  path: /home/bryan/.config/sase/sase_apollo.yml
  list_strategy: concatenate
  keys: id, memory, service, workspace

--- local [not found] ---
  path: /home/bryan/sase/sase.yml
  list_strategy: concatenate

--- live mirror ---
NO_LIVE_MIRROR
--- memory ---
               total        used        free      shared  buff/cache   available
Mem:            31Gi       5.7Gi       5.0Gi       6.0Mi        21Gi        25Gi
Swap:             0B          0B          0B
--- load ---
 19:08:52 up 73 days,  6:14,  4 users,  load average: 2.27, 1.96, 3.30
[2026-12-21T19:08:53Z] skipping sase update: def619b3eba042286f23700e2fa4f50012857224 already on HEAD and not behind origin/master
[2026-12-21T19:08:55Z] wrote /home/bryan/.local/share/sase-21s8-measure/snapshot-post-update.txt
label=post-update
utc=2026-12-21T19:08:53Z
hostname=apollo
PATH=/home/bryan/.cargo/bin:/home/bryan/go/bin:/home/bryan/.local/bin:/usr/bin:/bin
which sase=/home/bryan/.local/bin/sase
which just=/home/bryan/.cargo/bin/just
which chezmoi=/home/bryan/go/bin/chezmoi
which python=/home/bryan/.local/share/uv/tools/sase/bin/python
git version 2.43.0
git 1:2.43.0-1ubuntu7.5
Filesystem        1B-blocks         Used   Available Use% Mounted on
/dev/vda1      206900281344 180881707008 26001797120  88% /
--- sase version ---
{
  "packages": [
    {
      "code_directory": "/home/bryan/projects/github/sase-org/sase/src/sase",
      "display_version": "0.19.0+778.gdef619b3e",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.19.0",
      "git": {
        "commit": "def619b3eba042286f23700e2fa4f50012857224",
        "dirty": false,
        "distance": 778,
        "root": "/home/bryan/projects/github/sase-org/sase",
        "short_commit": "def619b3e",
        "tag": "v0.19.0"
      },
      "import_module": "sase",
      "import_path": "/home/bryan/projects/github/sase-org/sase/src/sase",
      "install_type": "editable",
      "name": "sase",
      "plugin_signals": [],
      "role": "host",
      "source_root": "/home/bryan/projects/github/sase-org/sase",
      "source_version": "0.19.0",
      "warnings": []
    },
    {
      "code_directory": "/home/bryan/projects/github/sase-org/sase-core",
      "display_version": "0.46.14",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.46.14",
      "git": {
        "commit": "8281196d768b0c223cb788e009bfb3e5c7a6d5d7",
        "dirty": false,
        "distance": 0,
        "root": "/home/bryan/projects/github/sase-org/sase-core",
        "short_commit": "8281196d7",
        "tag": "v0.46.14"
      },
      "import_module": "sase_core_rs",
      "import_path": "/home/bryan/projects/github/sase-org/sase-core/crates/sase_core_py/python/sase_core_rs",
      "install_type": "editable",
      "name": "sase-core-rs",
      "plugin_signals": [],
      "role": "core",
      "source_root": "/home/bryan/projects/github/sase-org/sase-core",
      "source_version": "0.46.14",
      "warnings": []
    },
    {
      "code_directory": "/home/bryan/projects/github/bobs-org/sase-bob/src/bob_sase",
      "display_version": "0.1.0+untagged.ge9a771665",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.1.0",
      "git": {
        "commit": "e9a77166536391afdb23470bfd3267fb559cdea2",
        "dirty": false,
        "distance": null,
        "root": "/home/bryan/projects/github/bobs-org/sase-bob",
        "short_commit": "e9a771665",
        "tag": null
      },
      "import_module": "bob_sase",
      "import_path": "/home/bryan/projects/github/bobs-org/sase-bob/src/bob_sase",
      "install_type": "editable",
      "name": "sase-bob",
      "plugin_signals": [
        "distribution_name:sase-bob",
        "entry_point:sase_commands:bob=bob_sase.cli",
        "entry_point:sase_config:bob_sase=bob_sase",
        "entry_point:sase_macros:bob_sase=bob_sase",
        "entry_point:sase_plugin_manifest:bob_sase=bob_sase",
        "entry_point:sase_task_types:bob=bob_sase.task_types:BOB_TASK_TYPES"
      ],
      "role": "plugin",
      "source_root": "/home/bryan/projects/github/sase-org/sase-bob",
      "source_version": "0.1.0",
      "warnings": []
    },
    {
      "code_directory": "/home/bryan/projects/github/sase-org/sase-github/src/sase_github",
      "display_version": "0.2.26",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.2.26",
      "git": {
        "commit": "412a3b8fd79b6182bbcfed98f7fc8abb7ca167f7",
        "dirty": false,
        "distance": 0,
        "root": "/home/bryan/projects/github/sase-org/sase-github",
        "short_commit": "412a3b8fd",
        "tag": "v0.2.26"
      },
      "import_module": "sase_github",
      "import_path": "/home/bryan/projects/github/sase-org/sase-github/src/sase_github",
      "install_type": "editable",
      "name": "sase-github",
      "plugin_signals": [
        "distribution_name:sase-github",
        "entry_point:sase_config:sase_github=sase_github",
        "entry_point:sase_macros:sase_github=sase_github",
        "entry_point:sase_task_types:github=sase_github.task_types:GITHUB_TASK_TYPES",
        "entry_point:sase_vcs:github=sase_github.plugin:GitHubPlugin",
        "entry_point:sase_workspace:github=sase_github.workspace_plugin:GitHubWorkspacePlugin",
        "entry_point:sase_xprompts:sase_github=sase_github"
      ],
      "role": "plugin",
      "source_root": "/home/bryan/projects/github/sase-org/sase-github",
      "source_version": "0.2.26",
      "warnings": []
    },
    {
      "code_directory": "/home/bryan/projects/github/sase-org/sase-listen/src/sase_listen",
      "display_version": "0.1.1+7.g8335b5e82",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.1.1",
      "git": {
        "commit": "8335b5e82c96e4f6033dedd4c37dd0ddd33db871",
        "dirty": false,
        "distance": 7,
        "root": "/home/bryan/projects/github/sase-org/sase-listen",
        "short_commit": "8335b5e82",
        "tag": "v0.1.1"
      },
      "import_module": "sase_listen",
      "import_path": "/home/bryan/projects/github/sase-org/sase-listen/src/sase_listen",
      "install_type": "editable",
      "name": "sase-listen",
      "plugin_signals": [
        "console_script:sase-listen=sase_listen.cli:main",
        "distribution_name:sase-listen",
        "entry_point:sase_commands:listen=sase_listen.sase_command"
      ],
      "role": "plugin",
      "source_root": "/home/bryan/projects/github/sase-org/sase-listen",
      "source_version": "0.1.1",
      "warnings": []
    },
    {
      "code_directory": "/home/bryan/projects/github/sase-org/sase-research-artifacts/src/sase_research_artifacts",
      "display_version": "0.3.1+26.g6d1b34cef",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.3.1",
      "git": {
        "commit": "6d1b34cef48a53d95a0b25e1ee0e8e187fa92a0f",
        "dirty": false,
        "distance": 26,
        "root": "/home/bryan/projects/github/sase-org/sase-research-artifacts",
        "short_commit": "6d1b34cef",
        "tag": "v0.3.1"
      },
      "import_module": "sase_research_artifacts",
      "import_path": "/home/bryan/projects/github/sase-org/sase-research-artifacts/src/sase_research_artifacts",
      "install_type": "editable",
      "name": "sase-research-artifacts",
      "plugin_signals": [
        "distribution_name:sase-research-artifacts",
        "entry_point:sase_artifact_refs:research=sase_research_artifacts.provider:RESEARCH_REF_PROVIDER",
        "entry_point:sase_config:sase_research_artifacts=sase_research_artifacts",
        "entry_point:sase_file_hooks:research-highlights=sase_research_artifacts.provider:RESEARCH_HIGHLIGHTS_HOOK",
        "entry_point:sase_macros:sase_research_artifacts=sase_research_artifacts",
        "entry_point:sase_xprompts:sase_research_artifacts=sase_research_artifacts"
      ],
      "role": "plugin",
      "source_root": "/home/bryan/projects/github/sase-org/sase-research-artifacts",
      "source_version": "0.3.1",
      "warnings": []
    },
    {
      "code_directory": "/home/bryan/projects/github/sase-org/sase-telegram/src/sase_telegram",
      "display_version": "0.4.33",
      "distribution_location": "/home/bryan/.local/share/uv/tools/sase/lib/python3.14/site-packages",
      "distribution_version": "0.4.33",
      "git": {
        "commit": "8faefc3590f4bbea5c7f575d66fc6cbfd305f9bd",
        "dirty": false,
        "distance": 0,
        "root": "/home/bryan/projects/github/sase-org/sase-telegram",
        "short_commit": "8faefc359",
        "tag": "v0.4.33"
      },
      "import_module": "sase_telegram",
      "import_path": "/home/bryan/projects/github/sase-org/sase-telegram/src/sase_telegram",
      "install_type": "editable",
      "name": "sase-telegram",
      "plugin_signals": [
        "console_script:sase_chop_tg_inbound=sase_telegram.scripts:inbound_main",
        "console_script:sase_chop_tg_outbound=sase_telegram.scripts:outbound_main",
        "console_script:sase_job_tg_inbound=sase_telegram.scripts:inbound_main",
        "console_script:sase_job_tg_outbound=sase_telegram.scripts:outbound_main",
        "distribution_name:sase-telegram",
        "entry_point:sase_config:sase_telegram=sase_telegram"
      ],
      "role": "plugin",
      "source_root": "/home/bryan/projects/github/sase-org/sase-telegram",
      "source_version": "0.4.33",
      "warnings": []
    }
  ],
  "runtime": {
    "executable": "/home/bryan/.local/bin/sase",
    "python_executable": "/home/bryan/.local/share/uv/tools/sase/bin/python",
    "python_version": "3.14.4"
  },
  "schema_version": 1
}
--- sase HEAD ---
def619b3eba042286f23700e2fa4f50012857224
## [32mmaster[m...[31morigin/master[m
research_sha_is_ancestor=0
--- workspace config ---
workspace:
  cleanup_ttl_days: 14
  git_mirror_cache: true
  git_mirror_cache_idle_ttl_days: 7
  git_mirror_cache_max_bytes: 21474836480
  held_claim_ttl_days: 14
  project_key: ''
  repo_clone_min_free_bytes: 21474836480
  root: xdg-state
  share_git_objects: true
--- config layers ---
--- default [loaded] ---
  path: (built-in)
  list_strategy: concatenate
  keys: memory, is_sase_managed, use_chezmoi, commit_hooks, file_hooks, plugins, default_linked_repos, repos, dispatch, max_running_agents, max_agent_pipe_chain, runner_slots, agent_scope, agent_scope_teardown, agent_auto_restart, agent_hijack, escalation, agent_hold_default_ttl, agent_hold_max_ttl, agent_hold_confirm_capture_threshold, agent_names, procs, footprint, tool_runs, service, disk, managed_tmp, markdown, pager, artifacts, update, chat_install, telegram, tmux_agent, mobile_gateway, ace, monitor, axe, llm_provider, commit, finalizers, vcs_provider, vcs_repo_completion, vcs_ref_completion, telemetry, sdd, goals, workspace, bead, gate, autonomy, external_mirror, macro_aliases, macros

--- plugin:bob_sase [loaded] ---
  path: (built-in)
  list_strategy: concatenate
  keys: bob_sase, axe

--- plugin:sase_github [loaded] ---
  path: (built-in)
  list_strategy: concatenate

--- plugin:sase_research_artifacts [loaded] ---
  path: (built-in)
  list_strategy: concatenate
  keys: llm_provider, ace

--- plugin:sase_telegram [loaded] ---
  path: (built-in)
  list_strategy: concatenate
  keys: service

--- user [loaded] ---
  path: /home/bryan/.config/sase/sase.yml
  list_strategy: replace
  keys: timezone, use_chezmoi, escalation, artifacts, artifact_refs, bob_sase, commit_hooks, file_hooks, github_orgs, repos, ace, llm_provider, macros

--- overlay:sase_apollo.yml [loaded] ---
  path: /home/bryan/.config/sase/sase_apollo.yml
  list_strategy: concatenate
  keys: id, memory, service, workspace

--- local [not found] ---
  path: /home/bryan/sase/sase.yml
  list_strategy: concatenate

--- live mirror ---
NO_LIVE_MIRROR
--- memory ---
               total        used        free      shared  buff/cache   available
Mem:            31Gi       5.5Gi       5.1Gi       6.0Mi        21Gi        25Gi
Swap:             0B          0B          0B
--- load ---
 19:08:55 up 73 days,  6:14,  4 users,  load average: 2.25, 1.96, 3.29
[2026-12-21T19:08:55Z] running measure.py with /home/bryan/.local/share/uv/tools/sase/bin/python
[2026-12-21T19:08:58Z] arm off cache_on=False setup
[2026-12-21T19:09:05Z] arm off pass cold
[2026-12-21T19:09:14Z] arm off pass warm
[2026-12-21T19:09:17Z] arm off pass churn
[2026-12-21T19:09:31Z] arm on cache_on=True setup
[2026-12-21T19:09:38Z] arm on pass cold
[2026-12-21T19:09:52Z] arm on pass warm
[2026-12-21T19:09:55Z] arm on pass churn
[2026-12-21T19:10:10Z] verdict={"lower_peak": true, "off_peak_bytes": 116137984, "on_peak_bytes": 101273600, "peak_delta_bytes": 14864384, "warm_research_single_digit_seconds": true, "warm_research_seconds": [0.759, 0.739], "fsck_ok": true, "historical_blob_ok": true, "origins_ok": true, "no_alternates": true, "shared_pack_inode": true, "passed": true, "worktree_dominates_residual": true}
[2026-12-21T19:10:10Z] measure.py rc=0
[2026-12-21T19:10:10Z] sase-21s.8 wrapper done measure_rc=0 update_rc=0


# zfsmgr

Puppet module to install the `zfs_mgmt` RubyGem, manage `/etc/zfsmgr/*.toml` configuration files and `/var/lib/zfs_mgmt`, and schedule `zfsmgr` cron jobs.

## Table of Contents

1. [Description](#description)
1. [Setup](#setup)
    * [Requirements](#requirements)
    * [Beginning with zfsmgr](#beginning-with-zfsmgr)
1. [Usage](#usage)
    * [Basic usage](#basic-usage)
    * [Configuring datasets via `$config`](#configuring-datasets-via-config)
    * [Purging `/etc/zfsmgr` while keeping `99-local.toml`](#purging-etczfsmgr-while-keeping-99-localtoml)
    * [Adding role/profile config snippets with `zfsmgr::config`](#adding-roleprofile-config-snippets-with-zfsmgrconfig)
    * [Customizing cron schedules](#customizing-cron-schedules)
    * [Sourcing keychain for send/recv cron jobs](#sourcing-keychain-for-sendrecv-cron-jobs)
    * [Enabling the Checkmk local state check](#enabling-the-checkmk-local-state-check)
1. [Reference](#reference)
1. [Development](#development)

## Description

`zfsmgr` automates the setup of [`zfs_mgmt`](https://github.com/aranc23/zfs_mgmt):

* **`zfsmgr::install`**: Installs the `zfs_mgmt` gem.
* **`zfsmgr::configure`**: Manages `/etc/zfsmgr` (with optional directory purging), `/var/lib/zfs_mgmt` (for `send_state.pstore`), `/etc/zfsmgr/50-puppet.toml` rendered from `$zfsmgr::config`, and `/etc/zfsmgr/99-local.toml` created with `replace => false` so local edits are preserved.
* **`zfsmgr::config`**: Defined type for adding `*.toml` configuration snippets under `/etc/zfsmgr` from roles/profiles.
* **`zfsmgr::service`**: Manages cron jobs for `zfsmgr snapshot destroy`, `zfsmgr snapshot create`, `zfsmgr send all`, and `zfsmgr recv all`.

## Setup

### Requirements

* `puppetlabs/stdlib` (`>= 8.1.0 < 10.0.0`, provides `stdlib::to_toml`)
* `puppetlabs/cron_core` (`>= 1.0.0 < 3.0.0`)
* Ruby / RubyGems environment capable of installing `zfs_mgmt`

### Beginning with zfsmgr

```puppet
include zfsmgr
```

## Usage

### Basic usage

```puppet
include zfsmgr
```

This installs `zfs_mgmt` via the `gem` provider, creates `/etc/zfsmgr/50-puppet.toml` and `/etc/zfsmgr/99-local.toml`, creates `/var/lib/zfs_mgmt`, and configures the four default cron jobs:

* `zfsmgr-snapshot-destroy` (`45 */12 * * *`)
* `zfsmgr-snapshot-create` (`1 */4 * * *`)
* `zfsmgr-send-all` (`57 */4 * * *`)
* `zfsmgr-recv-all` (`27 */4 * * *`)

### Configuring datasets via `$config`

```puppet
class { 'zfsmgr':
  config => {
    'mbuffer'      => true,
    'mbuffer_size' => '512M',
    'excludes'     => ['mountpoint', 'sharenfs'],
    'overrides'    => {
      'canmount' => 'noauto',
    },
    'zfs'          => {
      'tank'      => {
        'manage'   => true,
        'policy'   => '10y6m4w30d24h',
        'snapshot' => true,
      },
      'tank/data' => {
        'send'        => true,
        'destination' => 'zfs_recv@backup.example.com:backup/tank',
      },
    },
  },
}
```

### Purging `/etc/zfsmgr` while keeping `99-local.toml`

```puppet
class { 'zfsmgr':
  purge_config_dir => true,
}
```

Because `99-local.toml` is declared as a Puppet `file` resource with `replace => false`, Puppet preserves local edits to `99-local.toml` even when `purge_config_dir => true` removes unmanaged files from `/etc/zfsmgr`.

### Adding role/profile config snippets with `zfsmgr::config`

Other roles and profiles can add independent TOML drop-in files under `/etc/zfsmgr`:

```puppet
zfsmgr::config { '60-backups':
  config => {
    'zfs' => {
      'tank/backups' => {
        'send'        => true,
        'destination' => 'zfs_recv@offsite.example.com:offsite/backups',
      },
    },
  },
}
```

### Customizing cron schedules

```puppet
class { 'zfsmgr':
  snapshot_create_cron => {
    'minute' => 5,
    'hour'   => '*',
  },
  send_all_cron        => {
    'hour'       => '*/6',
    'extra_args' => '--filter ^tank/',
  },
}
```

### Sourcing keychain for send/recv cron jobs

If your SSH keys are managed by `keychain`, set `source_keychain => true` so `zfsmgr-send-all` and `zfsmgr-recv-all` source the keychain environment file before invoking `zfsmgr`:

```puppet
class { 'zfsmgr':
  source_keychain => true,
}
```

By default this prefixes the command with:

```sh
[ -r ~/.keychain/$(uname -n)-sh ] && . ~/.keychain/$(uname -n)-sh;
```

POSIX `.` and `$(uname -n)` are used instead of bash's `source` and `$HOSTNAME` because cron executes commands under `/bin/sh`, and `[ -r ... ]` ensures the job still runs if the keychain file is not yet present.

You can customize the path globally with `keychain_file`, or override `source_keychain` and `keychain_file` per cron job:

```puppet
class { 'zfsmgr':
  source_keychain => true,
  keychain_file   => '/root/.keychain/backup-sh',
  recv_all_cron   => {
    'source_keychain' => false,
  },
}
```

### Enabling the Checkmk local state check

```puppet
class { 'zfsmgr':
  manage_check_mk_state_check => true,
}
```

When enabled, Puppet creates `/usr/lib/check_mk_agent/local/zfsmgr_state_check` (mode `0755`) containing:

```bash
#! /bin/bash
exec /usr/local/bin/zfsmgr state --check
```

## Reference

### Classes

* `zfsmgr`: Main entry point. Parameters:
  * `manage_package` (`Boolean`, default: `true`)
  * `package_name` (`String[1]`, default: `'zfs_mgmt'`)
  * `package_ensure` (`String[1]`, default: `'installed'`)
  * `package_provider` (`String[1]`, default: `'gem'`)
  * `config_dir` (`Stdlib::Absolutepath`, default: `'/etc/zfsmgr'`)
  * `purge_config_dir` (`Boolean`, default: `false`)
  * `state_dir` (`Stdlib::Absolutepath`, default: `'/var/lib/zfs_mgmt'`)
  * `owner` (`String[1]`, default: `'root'`)
  * `group` (`String[1]`, default: `'root'`)
  * `config_dir_mode` (`Stdlib::Filemode`, default: `'0755'`)
  * `config_file_mode` (`Stdlib::Filemode`, default: `'0644'`)
  * `state_dir_mode` (`Stdlib::Filemode`, default: `'0755'`)
  * `config` (`Hash`, default: `{}`)
  * `manage_local_config` (`Boolean`, default: `true`)
  * `include_schema_comment` (`Boolean`, default: `true`)
  * `schema_url` (`String[1]`, default: `'https://raw.githubusercontent.com/aranc23/zfs_mgmt/master/schema/config.schema.json'`)
  * `validate_config` (`Boolean`, default: `true`)
  * `configs` (`Hash[String[1], Hash]`, default: `{}`)
  * `manage_cron` (`Boolean`, default: `true`)
  * `binary_path` (`Stdlib::Absolutepath`, default: `'/usr/local/bin/zfsmgr'`)
  * `cron_path` (`Variant[Undef, String]`, default: `'/sbin:$PATH'`)
  * `source_keychain` (`Boolean`, default: `false`)
  * `keychain_file` (`String[1]`, default: `'~/.keychain/$(uname -n)-sh'`)
  * `snapshot_destroy_cron` (`Zfsmgr::CronJob`, default: `{}`)
  * `snapshot_create_cron` (`Zfsmgr::CronJob`, default: `{}`)
  * `send_all_cron` (`Zfsmgr::CronJob`, default: `{}`)
  * `recv_all_cron` (`Zfsmgr::CronJob`, default: `{}`)
  * `manage_check_mk_state_check` (`Boolean`, default: `false`)
  * `check_mk_state_check_path` (`Stdlib::Absolutepath`, default: `'/usr/lib/check_mk_agent/local/zfsmgr_state_check'`)
  * `check_mk_state_check_mode` (`Stdlib::Filemode`, default: `'0755'`)

### Defined Types

* `zfsmgr::config`: Creates a `<title>.toml` file under `$config_dir`. Parameters:
  * `ensure` (`Enum['present', 'absent', 'file']`, default: `'file'`)
  * `config` (`Optional[Hash]`, default: `undef`)
  * `content` (`Optional[String]`, default: `undef`)
  * `replace` (`Boolean`, default: `true`)
  * `config_dir` (`Optional[Stdlib::Absolutepath]`, default: `undef`)
  * `owner` (`Optional[String[1]]`, default: `undef`)
  * `group` (`Optional[String[1]]`, default: `undef`)
  * `mode` (`Optional[Stdlib::Filemode]`, default: `undef`)
  * `include_schema_comment` (`Optional[Boolean]`, default: `undef`)
  * `validate` (`Optional[Boolean]`, default: `undef`, inherits `$zfsmgr::validate_config`)
  * `validate_cmd` (`Optional[String[1]]`, default: `"${zfsmgr::binary_path} config validate --quiet %"` when enabled and `ensure != 'absent'`)

## Development

This module uses Vox Pupuli [`jig`](https://github.com/voxpupuli/jig) (configured via `jig.toml`) to run spec tests and validation checks through Bundler.

### Running spec tests

```bash
# Run unit/spec tests serially (via rake spec)
jig test unit

# Run unit/spec tests in parallel (via rake parallel_spec)
jig test unit --parallel

# Pass additional arguments to rake after --
jig test unit -- SPEC=spec/classes/init_spec.rb
```

### Running validation checks

```bash
# Run syntax, puppet-lint, and RuboCop checks
jig validate

# Run individual checks selectively
jig validate --syntax   # or -s (rake validate)
jig validate --lint     # or -l (rake lint)
jig validate --rubocop  # or -r (rake rubocop)
```

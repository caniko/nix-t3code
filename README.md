# nix-t3code

A Home Manager module for [T3 Code](https://github.com/pingdotgg/t3code) that
replaces Home Manager's built-in `programs.t3code` (`disabledModules`) with
finer control. Option names stay compatible.

```nix
{
  inputs.nix-t3code.url = "github:caniko/nix-t3code";

  # in a Home Manager configuration
  imports = [ inputs.nix-t3code.homeManagerModules.default ];

  programs.t3code = {
    enable = true;
    baseDir = "${config.xdg.dataHome}/t3code";
    userSettings.enableProviderUpdateChecks = false;
    userSettingsDefaults.providerInstances.opencode = {
      driver = "opencode";
      enabled = true;
    };
    server = {
      enable = true;
      host = "127.0.0.1";
      port = 3774;
    };
    sourceControl = {
      gitCredentialHelpers = true;
      hosts = {
        "github.com".kind = "github";
        "gitlab.com".kind = "gitlab";
        "codeberg.org".kind = "forgejo";
        "codefloe.com".kind = "forgejo";
      };
    };
  };
}
```

## What it adds

- **Any T3 home.** `baseDir` replaces hardcoded `~/.t3` and is exported as
  `T3CODE_HOME`, so the desktop app, CLI and service agree.
- **Every settings file.** `settings.json`, `client-settings.json`, and
  `desktop-settings.json` support both enforced keys (`userSettings`, ...) and
  seeded defaults (`userSettingsDefaults`, ...) that keep later in-app edits;
  `keybindings.json` supports enforced rules only. Files stay regular and
  writable because the server rewrites `settings.json` and `keybindings.json`
  itself (store symlinks break it). `mutable* = false` resets a file to its
  declaration on every activation when the module has effective declarations
  for that file. The settings merge skips files with no effective settings or
  keybinding declarations. Usage-limit sources are synced separately and do not
  trigger a reset.
- **Environment themes.** `themes.<id>` publishes theme files to
  `userdata/themes`, which the server hot-reloads and offers to all clients.
  `defaultTheme` makes connected clients adopt one, again whenever it changes.
  [nix-theme-broker](https://github.com/caniko/nix-theme-broker)'s `t3code`
  target fills both from the broker palette.
- **Forges.** `sourceControl.hosts` installs `gh`, `glab` and `fj` for
  declared hosts and can make Git authenticate HTTPS with their logins. T3 Code
  recognizes hosts it does not know by name (such as `codefloe.com`) only
  through such a CLI login.
- **Service tuning.** `server.{host,port,extraArgs,path,environment,environmentFile,serviceConfig}`.
- **Usage limits.** `usageLimitSources.<id>` configures CLIProxyAPI sources for
  usage-limit display; keys can come from a runtime file or a T3 Code
  secret-provider reference.
- **Linked environments.** `linkedEnvironments.<name>` links this environment
  to another machine's T3 Code server via its HTTPS `urls` or else an SSH
  tunnel to a loopback port. SSH login must work without prompting, and each
  peer must enable `linkedEnvironmentsEnabled`. Without `urls`, set both `port`
  and `localPort`. `sshHost` takes one destination or a list of
  routes tried in order (LAN, then VPN). A timer pairs over SSH, attempts
  renewal within a week of expiry (skipping unreachable peers), and leaves a
  desktop session per peer. With `linkMesh` and reachable `urls` configured on
  this environment and every peer, it also links peers to each other and to
  this one, so one machine with SSH to all joins machines that have none.
- **Desktop connection.** With `server.enable = true` and an explicit
  `server.port`, `server.desktopProgram` (which must support
  `--import-connections` and be stopped when the import runs) saves the server
  and any peers with link-timer sessions in the desktop app's connections and
  renews its session, for an app running with `localEnvironmentEnabled = false`.
- **Antigravity from the store.** `antigravityPackage` makes the `antigravity`
  provider run a store copy of the Antigravity CLI (such as nixpkgs'
  `antigravity-cli`) instead of the runtime T3 Code downloads. Pass a hooks
  file to `antigravityHooks` (such as harbor-llm's
  `config.programs.harborLlm.lsp.antigravityHooks`, which reports
  language-server errors in agent-edited files); the module installs it as
  `hooks.json` in the provider's private profile. Locate that instance's MCP
  config at
  `"${config.programs.t3code.antigravityConfigDir}/mcp_config.json"`.

The server unit is Linux-only.

## Usage-limit sources

```nix
programs.t3code.usageLimitSources.local-proxy = {
  label = "Local CLIProxyAPI";
  url = "http://127.0.0.1:8317";
  managementKeyFile = "/run/secrets/cliproxy-management-key";
};
```

Pass `managementKeyFile` as an absolute runtime path string readable by the
Home Manager user, not a Nix path literal or `builtins.readFile`, so the key
stays out of the Nix store. Activation and `t3code.service` pre-start read the
file, trim trailing newlines, and write `settings.json` with mode `0600`. If
the file has not been created yet, `optional = true` (default) skips updating
that source without failing (note it does not preserve entries dropped by a
`mutableUserSettings = false` settings reset); set `optional = false` to
require it.

Or set `managementKey = { provider = "vault"; reference = "proxy/management"; };`
instead of `managementKeyFile`. `managementKey` enters the Nix store, so use it
only for a reference or a non-secret literal.

IDs must match `^[A-Za-z0-9][A-Za-z0-9._-]*$`. `kind` defaults to `"cliproxy"`,
`label` is optional, and `enable = false` keeps the source configured without
polling it. Removing a declaration drops only this module's entry without removing sources
created in the app, unless `mutableUserSettings = false` resets the whole
settings file. Add `Wants` and `After` for a proxy user service via
`systemd.user.services.t3code.Unit` if needed.

## Shared server (NixOS)

`nixosModules.t3codeServer` runs one shared T3 Code server per machine as the
`t3code` system user, with a socket-activated runner per user so agents,
terminals and Git run as the thread's owner.

```nix
{
  imports = [ inputs.nix-t3code.nixosModules.t3codeServer ];

  services.t3code = {
    enable = true;
    package = t3code;
    host = "0.0.0.0"; # default 127.0.0.1; the firewall stays yours
    oidc = {
      issuer = "https://auth.example.org/oauth2/openid/t3code";
      clientId = "t3code";
      clientSecretFile = config.age.secrets.t3code-oidc.path;
      publicOrigins = [ "https://t3.example.org" ];
      allowedGroup = "t3code_users";
    };
    runners.alice.roots = [ "/home/alice" ];
    operators = [ "alice" ];
  };
}
```

The package must provide `t3 runner`. State lives at `/var/lib/t3code`;
operators administer it with `sudo -u t3code /etc/t3code/t3 ...`.

- `policyFile`: non-secret policy JSON from the store (for example,
  `pkgs.writeText`) installed at `/etc/t3code/policy.json`; changes restart the
  server. The package must support the policy format.
- `backupGroup`: optional group with access to `/var/lib/t3code/backup`, not
  live userdata. Add readers via `users.groups.<group>.members` and have the
  snapshot command write group-readable files.
- `extraGroups`: additional existing groups for the server user.
- `sudoExtraEnv`: non-secret settings for operator commands run as `t3code`,
  alongside the module's fixed `T3CODE_HOME`; it does not change the server or
  runner environment.

## Scheduled backups (NixOS)

```nix
{
  imports = [ inputs.nix-t3code.nixosModules.t3codeBackup ];

  services.t3codeBackup.jobs.history = {
    onCalendar = "daily";
    user = "backup";
    execStart = "${backupPackage}/bin/backup-t3code";
  };
}
```

The job runs as the existing `backup` user with a private `$STATE_DIRECTORY`
(`/var/lib/t3code-backup-history` here). The timer catches missed runs and adds
up to 15 minutes of randomized delay by default. The command performs the
backup itself, including what to copy and how long to keep it. Adjust jobs with
`group`, `environment`, `randomizedDelaySec` or `serviceConfig`.

## Nightly binaries (x86_64 Linux)

```nix
inputs.nix-t3code.lib.mkT3CodeNightly {
  inherit pkgs;
  manifest = builtins.fromJSON (builtins.readFile ./manifest.json);
  runtimePackages = [ pkgs.git ]; # optional
}
```

Pass a manifest with `version` and `assets.cli` / `assets.desktop`, each with a
`url` and either an SRI `hash` or hex `sha256`. The CLI asset must be the glibc
x64 `.tar.gz` release and the desktop asset the x86_64 AppImage. The package
provides `t3` and `t3code-desktop`, with `cliUnwrapped` and `desktopPackage`
also available separately. No providers or state-path overrides are enabled by
default.

## Checks

```console
nix flake check
```

Contributions follow Home Manager's
[contributing guide](https://nix-community.github.io/home-manager/#ch-contributing):
the module keeps upstream option names, documents every option, and ships a
test for its behaviour.

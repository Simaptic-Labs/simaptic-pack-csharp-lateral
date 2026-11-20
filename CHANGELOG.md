# Changelog

All notable changes to `empire-pack-csharp-lateral` are documented here, in the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Versions follow
[semver](https://semver.org): patch for a module fix, minor for a new module or
option, major for a removed or renamed module or a removed option.

## [Unreleased]

## [1.0.0]

### Added

- Initial release: 5 `csharp-lateral` modules.
  - `csharp_lateral_movement_whisker`: Whisker — Shadow Credentials abuse
    (msDS-KeyCredentialLink → PKINIT impersonation). MIT license.
    Closes https://github.com/BC-SECURITY/Empire-Sponsors/issues/1375
  - `csharp_lateral_movement_sharpmapexec`: SharpMapExec — CrackMapExec-style
    multi-protocol lateral movement (SMB/WinRM/LDAP/Kerberos spray). BSD-3.
    Closes https://github.com/BC-SECURITY/Empire-Sponsors/issues/1377
  - `csharp_lateral_movement_sharpsvc`: SharpSvc — Windows SCM service
    create/start/stop/delete on remote hosts. ⚠ No upstream license file.
    Closes https://github.com/BC-SECURITY/Empire-Sponsors/issues/1409
  - `csharp_lateral_movement_sqlrecon`: SQLRecon — modern MSSQL toolkit
    (discovery, auth, linked-server pivot, impersonation, CLR load). BSD-3.
    Closes https://github.com/BC-SECURITY/Empire-Sponsors/issues/1425
  - `csharp_lateral_movement_sharpsqlpwn`: SharpSQLPwn — MSSQL linked-server
    abuse chain automation for UNC/NTLM coercion and xp_cmdshell pivot. MIT.
    Closes https://github.com/BC-SECURITY/Empire-Sponsors/issues/1426

### License notes

- **SharpSvc** (jnqpblc/SharpSvc): upstream repo has no LICENSE file. Verify
  license before release.

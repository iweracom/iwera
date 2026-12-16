# Security

If you find a security problem in the Iwera plugin or in the Iwera service, write to **contact@iwera.com**. Please describe what you found and how to repeat it, and do not publish it until we have answered and fixed it.

Please do not report security problems in public issues.

If the SHA-256 checksum printed by `iwera version` (old name `iwera wersja`) differs from the one in [README.md](README.md), do not connect the plugin to a project and write to contact@iwera.com.

On Windows the key folder `.iwera` in your user profile is protected by the permissions of your Windows user profile, not by `chmod`. Anyone who can sign in to your Windows account can read it, as on a Mac. On the Windows 11 computer used to test a pre-release build of 0.2.1, `icacls` showed access to this folder only for SYSTEM, Administrators and the user's own account.

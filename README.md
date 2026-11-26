# TaskTrove for TOS 7

TaskTrove organizes tasks and projects with labels, reminders and due dates. The TOS release uses upstream TaskTrove 0.12.4 for x86_64 and aarch64.

Open TaskTrove from App Center or visit `http://NAS:19157` on a trusted network. Set your password on the initial setup screen before opening the service to other users. Open the Inbox and add your first task. Keep the port private to trusted clients and use TLS for remote access.

The service runs as UID and GID 1000. An initializer prepares the package's data and backup directories and generates a per-install session signing secret. In Docker Manager, check the mounts at `/app/data` and `/app/backups`. Stop the app before backing up both mounts into access-controlled storage, and check uninstall data-retention settings before replacing the instance.

[Privacy policy](PRIVACY.md) · [Upstream project and license](https://github.com/dohsimpson/TaskTrove)

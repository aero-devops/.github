# Repository map

| Component | User result | First proof | Status |
| --- | --- | --- | --- |
| shell | Run and supervise a process without shell interpolation | Timeout, output, stop, and exit behavior are tested | First release |
| core | Manage named local services from a browser and HTTP API | Start the demo, read output, stop it | First release |
| hosts | Register remote machines with a hub and see which still check in | Agent handshake with single-use join tokens, heartbeats, and online, late and lost status; standalone demo | First release |
| deploy | Build and release an application | Reproducible deployment with rollback | Proposed |
| metrics | Observe CPU, memory and disk for one host and the services Core runs | Time series and threshold alerts for one host; standalone demo | First release |
| network | Route traffic, domains, and TLS | One public service with safe certificate renewal | Proposed |
| storage | Manage volumes, backups, and restores | Verified backup and restore | Proposed |
| secrets | Deliver scoped runtime secrets | Rotation and audit trail | Proposed |
| jobs | Schedule and inspect background work | Retry and cancellation | Proposed |
| providers | Use outside infrastructure when selected | One provider adapter alongside self-hosted operation | Proposed |

Components are split when they have a stable contract and a useful independent demo. Avoid creating empty repositories to make the map look complete. A future component can stay inside core until its contract is clear.


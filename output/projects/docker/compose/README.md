# docker/compose

Generated: 2026-12-04T12:56:47.955274+00:00

- Unassigned: 47
- [View all unassigned issues](https://github.com/docker/compose/issues?q=is%3Aissue%20is%3Aopen%20no%3Aassignee)

Most recently opened:

| Issue | Comments |
|---|---|
| [#14584 [BUG] Recreating a network after a config change reconnects containers without their endpoint settings (ipv4_address, aliases are lost)](https://github.com/docker/compose/issues/14584) | 0 |
| [#14507 [BUG] up: an optional (required: false) service_healthy dependent is not started when a required dependent shares the failing wait](https://github.com/docker/compose/issues/14507) | 2 |
| [#14482 [BUG] Negative replica count in scale flags (docker compose scale / --scale) is accepted without validation](https://github.com/docker/compose/issues/14482) | 0 |
| [#14447 [BUG] watch ignores every .dockerignore rule when it uses an allow-list (`*` then `!src`)](https://github.com/docker/compose/issues/14447) | 0 |
| [#14439 [BUG] initial_sync copies files excluded by nested watch ignore rules](https://github.com/docker/compose/issues/14439) | 1 |
| [#14438 [BUG] docker compose logs drops final output without a newline](https://github.com/docker/compose/issues/14438) | 1 |
| [#14435 buildMountOptions warns "should not define `bind` option" for named volumes carrying only an SELinux relabel flag, which compose itself consumes](https://github.com/docker/compose/issues/14435) | 2 |
| [#14433 [BUG] docker compose build ignores the buildx builder selected for a named context, and resets that selection](https://github.com/docker/compose/issues/14433) | 0 |
| [#14429 [BUG] `docker compose -p <name> config` fails with "no configuration file provided" for a running project started from another directory](https://github.com/docker/compose/issues/14429) | 1 |
| [#14383 [BUG] deploy.restart_policy without condition drops the restart policy](https://github.com/docker/compose/issues/14383) | 3 |
| [#14372 [BUG] A start failure in one service aborts the start of unrelated services (unreleased regression)](https://github.com/docker/compose/issues/14372) | 1 |
| [#14365 Support OSC 7501 progress](https://github.com/docker/compose/issues/14365) | 4 |
| [#14356 [FEATURE] Declare sensitive variables and redact config output by default](https://github.com/docker/compose/issues/14356) | 1 |
| [#14346 Epic: Move service selection into the backend API instead of pre-filtering the project in the CLI](https://github.com/docker/compose/issues/14346) | 0 |
| [#14311 [BUG] `start -p <name>` treats an optional (`required: false`) dependency as required](https://github.com/docker/compose/issues/14311) | 2 |
| [#14259 pre_start hooks: per_replica: true is accepted by the schema but always rejected at runtime](https://github.com/docker/compose/issues/14259) | 0 |
| [#14232 Add opt-in ordered replica startup with health-based readiness](https://github.com/docker/compose/issues/14232) | 6 |
| [#14163 Support Mounts and Secrets in Compose Provider Extensions](https://github.com/docker/compose/issues/14163) | 1 |
| [#13814 [BUG] compose watch does not work with Enhanced Container Isolation on Docker Desktop MacOS Enterprise](https://github.com/docker/compose/issues/13814) | 3 |
| [#13809 [BUG] `docker compose pull` does not update images that are used in volumes with `type=image`](https://github.com/docker/compose/issues/13809) | 3 |
| [#13807 Add optional auto-confirm label on volumes](https://github.com/docker/compose/issues/13807) | 13 |
| [#13757 [BUG] Per-layer pull progress restored by PR #13445 regressed](https://github.com/docker/compose/issues/13757) | 4 |
| [#13743 [BUG] docker compose watch fails to sync file changes for Node.js app when using bind mounts on Linux](https://github.com/docker/compose/issues/13743) | 2 |
| [#13739 Add --annotation option to 'docker compose publish'](https://github.com/docker/compose/issues/13739) | 1 |
| [#13733 Add fallback registry support and alternative image mapping in docker-compose](https://github.com/docker/compose/issues/13733) | 1 |
| [#13719 allow optional env_file for include top level](https://github.com/docker/compose/issues/13719) | 1 |
| [#13716 Detach pending during container health check](https://github.com/docker/compose/issues/13716) | 3 |
| [#13704 [Feature] Long syntax for images names](https://github.com/docker/compose/issues/13704) | 0 |
| [#13672 [BUG] docker compose publish rejects short-form port mapping](https://github.com/docker/compose/issues/13672) | 1 |
| [#13658 publish: parallelize image copy and add phase observability for --app](https://github.com/docker/compose/issues/13658) | 0 |
| [#13611 [BUG] containerID prefixed on container name when upgrading manifest [compose v5.0.2]](https://github.com/docker/compose/issues/13611) | 2 |
| [#13602 [BUG] bind.create_host_path: false is ignored and missing host path is still auto-created](https://github.com/docker/compose/issues/13602) | 8 |
| [#13501 Specify Context in compose.yaml](https://github.com/docker/compose/issues/13501) | 5 |
| [#13213 Ability to watch for dependent service rebuilds](https://github.com/docker/compose/issues/13213) | 1 |
| [#13203 A new lifecycle hook which executes after service becomes healthy](https://github.com/docker/compose/issues/13203) | 8 |
| [#12993 Mounting a volume to a target containing a colon (:)](https://github.com/docker/compose/issues/12993) | 6 |
| [#12948 [FEATURE REQUEST] Add GO templating capabilities to images and/or list commands](https://github.com/docker/compose/issues/12948) | 0 |
| [#12497 Allow glob in include statement paths](https://github.com/docker/compose/issues/12497) | 4 |
| [#12296 Support defining profiles on includes](https://github.com/docker/compose/issues/12296) | 2 |
| [#11948 Docker compose pull to respect DOCKER_CONTENT_TRUST](https://github.com/docker/compose/issues/11948) | 2 |
| [#11867 Support remote DOCKER_HOST by copying configs and secrets files instead of bind mounting them](https://github.com/docker/compose/issues/11867) | 51 |
| [#11433 Automatically add containers to no_proxy](https://github.com/docker/compose/issues/11433) | 5 |
| [#11257 Add additional service network alias (project_name + service_name).](https://github.com/docker/compose/issues/11257) | 1 |
| [#11003 [BUG] docker compose alpha watch does not recreate container with current config if config changes while command is running.](https://github.com/docker/compose/issues/11003) | 4 |
| [#10994 No variable substitution in service names](https://github.com/docker/compose/issues/10994) | 2 |
| [#10069 Allow overriding the default naming scheme for containers and other entities](https://github.com/docker/compose/issues/10069) | 1 |
| [#9026 docker-compose dynamic volume names for replicas](https://github.com/docker/compose/issues/9026) | 10 |

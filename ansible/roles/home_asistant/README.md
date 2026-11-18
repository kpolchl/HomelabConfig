# home_asistant

Deploys [Home Assistant](https://www.home-assistant.io/) as a rootless Podman Quadlet service managed by a user-scoped systemd instance.

## Requirements

- Target host with Podman and systemd (including user lingering support)
- The `containers.podman` Ansible collection available on the control node (not required by this role's current tasks, but consistent with the rest of the repository)

## Role Variables

Defined in `defaults/main.yml`:

| Variable | Default | Description |
| --- | --- | --- |
| `home_asistant_user` | `home_asistant` | System user that owns and runs the rootless containers |
| `home_asistant_data_dir` | `/srv/home_asistant/config` | Host path mounted into the container as `/config` |
| `home_asistant_version` | `stable` | Home Assistant container image tag |
| `home_asistant_image` | `ghcr.io/home-assistant/home-assistant:{{ home_asistant_version }}` | Container image to run |
| `home_asistant_port` | `8123` | Host port published to the Home Assistant web UI |
| `home_asistant_timezone` | `Europe/Warsaw` | Timezone passed to the container via `TZ` |

## What the role does

- Creates a dedicated system user and enables lingering
- Creates the Home Assistant config directory and Quadlet config directories
- Renders an environment file and Quadlet unit files (`.pod`, `.container`)
- Reloads the user systemd daemon and starts/enables the Home Assistant services

## Example Playbook

```yaml
- hosts: servers
  become: true
  roles:
    - home_asistant
```

## License

MIT

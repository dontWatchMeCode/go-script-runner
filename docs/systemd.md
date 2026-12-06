# Systemd

## 1 Create a .service file

`~/.config/systemd/user/go_script_runner.service`

```sh
[Unit]
Description=Go Script Runner

[Service]
ExecStart=/path/to/your/go/executable
WorkingDirectory=/path/to/your/go/executable/directory
Restart=always

[Install]
WantedBy=default.target
```

## 2 Restart the daemon

```bash
systemctl --user daemon-reload
```

## 3 Enable and start the service

```bash
systemctl --user enable go_script_runner.service
systemctl --user start go_script_runner.service
systemctl --user status go_script_runner.service
```

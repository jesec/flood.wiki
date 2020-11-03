# Troubleshooting

## stuck after log in

See flood logs or check `systemctl status flood` if installed as a service.

### Can't access web UI even though Flood starts correctly

If you are running Flood on a host other than your local machine, use `--host` argument to listen on all interfaces:

`--host 0.0.0.0`
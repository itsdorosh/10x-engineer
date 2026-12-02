# Ubuntu Initialization Process

## If running on Laptop

```bash
sudo nano /etc/systemd/logind.conf
```

then edit following parameters:

```bash
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

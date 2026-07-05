

### when locally DNS doesn't work even after the containers being online (Pihole and NginxProxyManager)

- check status of dns resolver
```
resolvectl status
```

- if any other then your pihole dns is active
- then quich reconnect to fix it
```
sudo nmcli networking off && sudo nmcli networking on
```

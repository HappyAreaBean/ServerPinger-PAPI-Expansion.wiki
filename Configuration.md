> An default ServerPinger config in plugins\PlaceholderAPI\config.yml
```yaml
expansions:
  serverpinger:
    offline: '&cOffline'
    check_interval: 30
    online: '&aOnline'
    dynamic:
      offline: '&c&lOFFLINE'
      online: '&e<onlineplayers> playing'
```

### **serverpinger**

- `offline` 

  Show when server is offline

- `check_interval`

  Check interval (seconds)

- `online`

  Show when server is online

### **dynamic**
> Used by the %serverpinger_dynamic% placeholder
- `offline` 

  Show when server is offline

- `online`

  Show when server is online
  - Variable supported: `<onlineplayers>, <max>, <motd>, <version>, <protocol>`
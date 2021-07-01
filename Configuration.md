> An default ServerPinger config in plugins\PlaceholderAPI\config.yml **(Version v2.1+)**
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

- `offline` 

  Show when server is offline
  - Variable supported: `<offline> (Return the default offline message)`

- `online`

  Show when server is online
  - Variable supported: `<onlineplayers>, <max>, <motd>, <version>, <protocol>, <online> (Return the default offline message)`
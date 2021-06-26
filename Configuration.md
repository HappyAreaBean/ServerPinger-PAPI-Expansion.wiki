> An example config in plugins\PlaceholderAPI\config.yml
```yaml
expansions:
  serverpinger:
    offline: '&cOffline'
    check_interval: 60
    online: '&aOffline'
    isonlineplayers:
      offline: '&c&lOFFLINE'
      online: '&e{onlineplayers} playing'
```
`offline` - 伺服器離線時會顯示的文本

`check_interval` - 檢查間隔 (秒)

`online` - 伺服器在線時會顯示的文本

## isonlineplayers:

`offline` - 伺服器離線時會顯示的文本

`online` - 伺服器在線時會顯示的文本 **所有變量請到[這裡](https://github.com/HappyAreaBean/Status/wiki/isonlineplayers)查看**
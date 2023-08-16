## registration - just put this anywhere near the beginning of the app
```
if (!!navigator.serviceWorker)
  navigator.serviceWorker.register('sw.js')
```

## notification sample
```
(await navigator.serviceWorker.ready).showNotification('hello world')
```

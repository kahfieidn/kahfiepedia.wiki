```
npm run build
zip -r deploy.zip .next public package.json
```

Upload deploy.zip → extract di cPanel → lalu:

```
node .next/standalone/server.js
```

Startup file:
```
.next/standalone/server.js
```
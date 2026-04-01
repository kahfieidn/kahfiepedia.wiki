# Build Proyek
```
npm run build
```

# Zip Proyek

```
zip -r deploy.zip .next public package.json
```

Kalau ada database, seperti prisma, sql lite, direkotori mysql:
```
zip -r deploy.zip .next public prisma .env package.json
```

# Upload deploy.zip → extract di cPanel → lalu:

# Startup file:
```
.next/standalone/server.js
```
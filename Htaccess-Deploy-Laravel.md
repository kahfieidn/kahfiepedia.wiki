```
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteRule ^(.*)$ public/$1 [L]
</IfModule>
```


# Jika di PleskDesk, Buka batasan restrict symlink

```
Options +FollowSymlinks
Options -SymLinksIfOwnerMatch
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteRule ^(.*)$ public/$1 [L]
</IfModule>
```

# Jika ga kebaca tanda dollar variabel karena echo

```
Options +FollowSymlinks
Options -SymLinksIfOwnerMatch
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteRule ^(.*)$ public/'$'.1 [L]
</IfModule>
```
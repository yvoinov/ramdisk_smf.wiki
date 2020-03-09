To avoid loss of ramdisk(s) contents, just add such command to crontab:

```
0 * * * * [ -x /lib/svc/method/ramdisk ] && /lib/svc/method/ramdisk backup >/dev/null 2>&1
```


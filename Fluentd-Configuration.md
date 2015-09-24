Beyond.ts will send logs under tag format `beyond.ts**`. So the config should contain the following lines.

```
<match beyond.ts.**>
  type file
  path /path/to/log
</match>
```
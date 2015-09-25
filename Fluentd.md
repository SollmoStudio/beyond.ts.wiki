## Install

With Ruby(the simple way):

```
gem install fluentd --no-ri --no-rdoc
```

Pre-built packages:

http://www.fluentd.org/download

## Configuration

Beyond.ts will send logs under tag format `beyond.ts**`. So the config should contain the following lines.

```
<source>
  type forward
</source>
<match beyond.ts.**>
  type file
  path /path/to/log
</match>
```
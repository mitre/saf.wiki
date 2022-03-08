Splunk's default configuration can cause data loss or indexing issues when using `saf convert:hdf2splunk`. Please enact the following changes to your Splunk server's configuration files (typically in `/opt/splunk/etc/system/local/`) before using the command. 

### limits.conf
```ini
[kv]
limit = 10000000
maxchars = 1000000
```

### props.conf
```ini
[HDF2Splunk]
SHOULD_LINEMERGE = false
EVENT_BREAKER_ENABLE = true
EVENT_BREAKER = ([\n]+)
TRUNCATE = 0
```

Here is the specification for the configuration files [limits.conf](https://docs.splunk.com/Documentation/Splunk/8.2.5/Admin/Limitsconf) and [props.conf](https://docs.splunk.com/Documentation/Splunk/8.2.5/Admin/Propsconf)
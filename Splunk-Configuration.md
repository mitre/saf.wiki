Splunk's default configuration can cause data loss or indexing issues when using `saf convert:hdf2splunk`. 

In order to use `hdf2splunk`, you have to update your Splunk service in a few places.
1. Update your Spunk Server to support the larger data requirements of HDF files
2. Setup SSL so `hdf2splunk` can security transmit your data

## 1. Splunk Server Servies

### limits.conf [docs](https://docs.splunk.com/Documentation/Splunk/8.2.5/Admin/Limitsconf)
```ini
[kv]
limit = 10000000
maxchars = 1000000
```

### props.conf [docs](https://docs.splunk.com/Documentation/Splunk/8.2.5/Admin/Propsconf)
```ini
[HDF2Splunk]
SHOULD_LINEMERGE = false
EVENT_BREAKER_ENABLE = true
EVENT_BREAKER = ([\n]+)
TRUNCATE = 0
```

## 2. Splunk Server `ssl` Setup

Coming Soon
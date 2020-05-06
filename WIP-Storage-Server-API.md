TODO

All requests are HTTPS i.e. https://127.0.0.1:22021/

as of 2.0.6 release

# GET

## stats
```
/get_stats/v1
```
## logs
```
/get_logs/v1
```

# POST

## ping_test
```
/swarms/ping_test/v1
```
Works even if snode is not ready

## Store/load from clients
Rate limited
```
/storage_rpc/v1
```

JSON body:
- `method`
- `params`

methods:
- `store` (parameters: `pubKey`, `ttl`, `nonce`, `timestamp`, `data` are all required)
- `retrieve` (parameters: `pubKey`, `lastHash` are required)
- `get_snodes_for_pubkey` (parameter: `pubKey` is required)
- `get_lns_mapping` (parameter: `name_hash` is required)


## Swarms stuff
Skipped here

## proxy (deprecating)
```
/proxy
```

## file server proxy (deprecating)
```
/file_proxy
```

## onion requests
```
/onion_req
```

## post data (deprecated)
```
/store
body: "hello world"
headers:
- X-Loki-recipient: "mypubkey"
- X-Loki-ttl: "86400"
- X-Loki-timestamp: "1540860811000"
- X-Loki-pow-nonce: "xxxx..."
```
## get data (deprecated)
```
/retrieve
headers:
- X-Loki-recipient: "mypubkey"
- X-Loki-last-hash: "" (optional)
```

## Integration test (optional)

### retrieve all
```
/retrieve_all
```

### quit
```
/quit
```

### sleep
sleep for 30s
```
/sleep
```
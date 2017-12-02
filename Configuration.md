A single daemon may need to be able to operate in a variety of modes (at the same time?)

```json
{
  "global": {
    "max_frontend_connections": 0,
    "max_backend_connections": 0
  },
  "logging": {},
  "frontends": [{
    "max_connections": 0,
    "reserved_connections": 0,
    "console_database": "",
    "literal_option": true,
    "listen": {
      "tcp": "",
      "unix": "",
      "ssl": {}
    },
    "authentication": {
      "hba_file": "",
      "timeout": "",
    }
  }],
  "backends": [{
    "match": "",
    "max_connections": 0,
    "authentication": {
      "lifetime": "",
      "timeout": ""
    },
    "distribution": "",
    "servers": [""],
    "pool": {
      "mode": "",
      "connection_reset_query": "",
      "connection_idle_timeout": "",
      "connection_keepalive": "",
      "connection_lifetime": "",
      "max_idle_connections": 0,
      "max_open_connections": 0
    }
  }]
}
```
```json
{
  "servers": [{
    "weight": 0, "conninfo": ""
  }]
}
```
```json
[{
  "match": "a !b c=d",
  "conninfo": "*"
},{
}]
```

## Routing

When routing incoming connections, the information available includes:

1. ~~Origin address~~
2. ~~Listen address, port~~
3. ~~SSL?~~
4. Startup parameters<br/>
   dbname, user, client_encoding, options, application_name, GUC


## Authentication

Use HBA file/format?

Methods:
- trust/reject
- md5/password (with file option)
- [peer](https://godoc.org/golang.org/x/sys/unix#Ucred) (map option?)
- cert (map option?)
- backend


## Modes / Pooling

1. ~~Proxy / Passthrough~~ (Session Pool + lifetime = 0)<br/>
   When a frontend connects, a corresponding backend connection is created. When the frontend disconnects, the backend disconnects.
2. Session Pool<br/>
   When a frontend connects, it receives a backend from a pool. When the frontend disconnects, its backend is returned to the pool.
3. Transaction Pool<br/>
   When a frontend connects, it receives a backend from a pool. When the frontend finishes a transaction, its backend is returned to the pool.


## ~~Scheduling / Balancing~~ Distribution

When multiple backends are defined, which one should be used?

- [Weighted] Round-robin (default)
- Fewest connections
- Repeat
- Does each backend have its own pool? Yes, pools are to manage the number of connections to a single backend.

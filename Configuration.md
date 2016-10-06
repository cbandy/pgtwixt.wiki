A single daemon may need to be able to operate in a variety of modes (at the same time?)

```json
{
  "listen": {
    "tcp": "",
    "unix": "",
    "ssl": {}
  }
}
```
```json
[{
  "expand_option": true,
  "expand_service": true,
  "match": "",
  "conninfo": "*"
},{
}]
```

```toml
[listen]
tcp = 
unix = 

[listen.ssl]
ca = 
cert = 
key =
```

## Routing

When routing incoming connections, the information available includes:

1. Origin address<br/>
   clientaddr?
2. Listen address, port<br/>
   hostaddr, port
3. SSL?
4. Startup parameters<br/>
   dbname, user, client_encoding, options, application_name, service, GUC


## Authentication

Use HBA file/format?

Methods:
- trust/reject
- md5/password (with file option)
- peer (map option?)
- cert (map option?)
- cache (with ttl option)


## Modes / Pooling

1. Proxy / Passthrough<br/>
   When a frontend connects, a corresponding backend connection is created. When the frontend disconnects, the backend disconnects.
2. Session Pool<br/>
   When a frontend connects, it receives a backend from a pool. When the frontend disconnects, its backend is returned to the pool.
3. Transaction Pool<br/>
   When a frontend connects, it receives a backend from a pool. When the frontend finishes a transaction, its backend is returned to the pool.


## Scheduling / Balancing

When multiple backends are defined, which one should be used?

- Always round-robin?
- Fewest connections?
- Weights?
- Does each backend have its own pool? Yes, pools are to manage the number of connections to a single backend.
- Is this where repeating/duplication takes place?

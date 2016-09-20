A single daemon may need to be able to operate in a variety of modes (at the same time?)

When routing incoming connections, the information available includes:

1. Origin address
2. Listen address, port
3. SSL
4. Startup parameters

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
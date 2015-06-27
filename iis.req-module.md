iis.req module.

## Reference

### iis.req.get_headers

```lua
-- dump request headers
for k, v in pairs(iis.req.get_headers()) do
    iis.print(k..v)
end
```

### iis.req.get_method

```lua
-- ex. GET
iis.print(iis.req.get_method())
```

### iis.req.get_remote_addr

```lua
-- ex. 127.0.0.1
iis.print(iis.req.get_remote_addr())
```

### iis.req.get_url

```lua
-- ex. /iisstart.htm
if iis.req.get_url() == "/" then
    iis.exit(404)
end
```

### iis.req.get_url_args

not implemented.

### iis.req.http_version

```lua
-- ex. HTTP/1.1
iis.print("HTTP/"..iis.req.http_version())
```

### iis.req.set_header

### iis.req.set_method

### iis.req.set_url
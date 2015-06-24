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
iis.print("HTTP/"..iis.req.http_version())
```

### iis.req.set_header

```lua
-- manual redirect
iis.req.set_header("Location", "http://buchizo.wordpress.com/")
iis.exit(302)
```

### iis.req.set_method

### iis.req.set_url
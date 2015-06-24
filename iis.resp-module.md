iis.resp module

## Reference

### iis.resp.clear

```lua
-- clear response
iis.resp.clear()
```

### iis.resp.clear_headers

```lua
-- clear response headers
iis.resp.clear_headers()
```

### iis.resp.get_headers

```lua
-- dump response headers
for k, v in pairs(iis.resp.get_headers()) do
    iis.print(k..":"..v)
end
```

### iis.resp.get_status

```lua
-- ex. 200
iis.print(iis.resp.get_status())
```

### iis.resp.set_header

```lua
-- manual redirect
iis.resp.set_header("Location", "http://buchizo.wordpress.com/")
iis.exit(302)
```

### iis.resp.set_status

```lua
-- set status code
iis.resp.set_status(401)
```
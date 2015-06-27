iis module.

## Reference

### iis.debug

```lua
-- call Win32 API OutputDebugString
iis.debug("debug message")
```

### iis.exec

```lua
-- execute another page
if iis.req.get_url() == "/" then
   iis.exec("/another_page")
end
```

### iis.exit

```lua
-- return 404 not found
iis.exit(404)
```

### iis.flush

```lua
-- flush buffering content
iis.flush()
```

### iis.headers_sent

```lua
if iis.headers_sent()
    iis.debug("already sent response headers")
end
```

### iis.map_path

```lua
-- map to physical path
physicalPath = iis.map_path("/")
iis.debug(physicalPath)
```

### iis.print

```lua
-- write to response body
iis.print("hello, world")
```

### iis.redirect

```lua
-- redirect to url (default: 302)
iis.redirect("http://buchizo.wordpress.com/")

-- 301 redirect
iis.redirect("http://buchizo.wordpress.com/", 301)
```

### iis.say

```lua
-- write with newline
iis.say("hello, world")
iis.say("newline")
```
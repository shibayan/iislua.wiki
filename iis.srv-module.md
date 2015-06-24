iis.srv module.

## Reference

### iis.srv.get_variable

```lua
-- ex. Microsoft-IIS/8.5
iis.print(iis.srv.get_variable("SERVER_SOFTWARE"))
```

### iis.srv.set_variable

```lua
iis.srv.set_variable("foo", "bar")

iis.print(iis.srv.get_variable("foo"))
```
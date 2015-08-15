## Sample Configuration

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <system.webServer>
    <iislua enableCodeCache="true">
      <beginRequest scriptPath="C:\inetpub\beginrequest.lua" />
      <mapPath scriptPath="C:\inetpub\mappath.lua" />
    </iislua>
  </system.webServer>
</configuration>
```

## Reference

### enableCodeCache

caching a lua code chunk. use for development.

### beginRequest#scriptPath
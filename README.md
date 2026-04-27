> **Frida 17 compatibility (community contribution)** — this `frida-17` branch ports the
> `frida-mono-api` runtime detection to Frida 17.x's new `Module` API. The original code
> calls `Module.findExportByName(...)`, which was removed in Frida 17.0.0 (May 2025).
> Submitted as a small contribution to the GoSecure tooling that powers
> [frida-xamarin-unpin](https://github.com/GoSecure/frida-xamarin-unpin). See the upstream
> [Frida 17.0.0 release notes](https://frida.re/news/2025/05/17/frida-17-0-0-released/) for
> the full migration guide.

# frida-mono-api
This module is meant to be used inside of a frida module.  
An easy injector can be found here: [frida-inject](https://github.com/freehuntx/frida-inject)  
  
It will give you access to the mono c functions, exported by mono.  
For easy use, there are some helper methods you should check out.

## Note
The functions exposed by "MonoApi" are "ExNativefunctions".  
They have some more properties for easy use. See: [frida-ex-nativefunction](https://github.com/freehuntx/frida-ex-nativefunction)

## Example
### Using helper
```javascript
import { MonoApiHelper } from 'frida-mono-api'

MonoApiHelper.AssemblyForeach(assembly => console.log(assembly))
```

### Using api
```javascript
import { MonoApi } from 'frida-mono-api'

const domain = MonoApi.mono_domain_get()
```
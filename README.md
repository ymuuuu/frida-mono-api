# Frida 17 Compatibility Fork

This branch (`frida-17`) is a community fork of [`freehuntx/frida-mono-api`](https://github.com/freehuntx/frida-mono-api) (and the [`extra` branch maintained by GoSecure](https://github.com/GoSecure/frida-mono-api/tree/extra)), updated to work with the [Module API changes introduced in Frida 17.0.0 (May 2025)](https://frida.re/news/2025/05/17/frida-17-0-0-released/). The original code calls `Module.findExportByName(...)` and other static `Module.*` helpers that were removed in Frida 17, causing every consumer (notably [`frida-xamarin-unpin`](https://github.com/GoSecure/frida-xamarin-unpin)) to crash at module-load time with `TypeError: not a function`.

**Credits:** all credit for the original library goes to [@freehuntx](https://github.com/freehuntx) (original author) and [GoSecure](https://github.com/GoSecure) (`extra` branch additions used by the Xamarin tooling). This fork is a small community contribution submitted back upstream as [GoSecure/frida-mono-api#1](https://github.com/GoSecure/frida-mono-api/pull/1) (paired with [GoSecure/frida-xamarin-unpin#19](https://github.com/GoSecure/frida-xamarin-unpin/pull/19)).

---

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
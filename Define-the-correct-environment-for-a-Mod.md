# 🧭 Define the Correct Environment for a Mod

Defining the correct **environment** for your mod is essential to prevent crashes and ensure
compatibility.  
A **client-side mod** running on a server may cause crashes — and vice versa.

## ❓ Why Is This Important?

- 🚫 A client-only mod running on a server can **crash the server**.
- 🛑 A server-only mod on a client may **cause launch failures or mod mismatches**.
- ✅ Clearly defining the environment helps **modpack creators** and **server admins** avoid common
  pitfalls.

## ⚙️ How to Define the Correct Environment?

The method to define the environment depends on your **mod loader**.

## 🔨 Forge

Forge supports two main methods to define the environment:

### 🧾 1. Define Sides via `mods.toml`

Located in:

```
META-INF/mods.toml
```

This file defines the mod’s metadata and its dependencies. You can also specify the **side**:

#### ✅ Example:

```toml
[[mods]]
modId = "example_mod"

[[dependencies.example_mod]]
modId = "forge"
mandatory = true
versionRange = "[36.1.0,)"
ordering = "NONE"
side = "CLIENT"

[[dependencies.example_mod]]
modId = "minecraft"
mandatory = true
versionRange = "[1.16.5,)"
ordering = "NONE"
side = "CLIENT"
```

#### Valid values for `side`:

- `CLIENT` → Runs on the client only 🖥️
- `SERVER` → Runs on the server only 🌐
- `BOTH` → Runs on both sides 🔁

🔗 [Forge docs: mod files](https://docs.minecraftforge.net/en/1.20.x/gettingstarted/modfiles/)

### 🧪 2. Use `displayTest` to Show Compatibility Warnings

The `displayTest` property in `mods.toml` defines how Forge should handle version mismatches or
side-only mods.

#### ✅ Example:

```toml
[[mods]]
modId = "example_mod"
displayName = "Example Mod"
displayURL = "https://www.example.com"
displayAuthors = "Markus Bordihn"
displayDescription = "This is an example mod."
displayTest = "IGNORE_SERVER_VERSION"
```

#### Valid values for `displayTest`:

- `MATCH_VERSION` – 🔁 Show red X if mod versions differ (default)
- `IGNORE_SERVER_VERSION` – 🛠 Hide red X for server-only mods
- `IGNORE_ALL_VERSION` – 🎨 Hide red X entirely (for client-only mods)
- `NONE` – ⚙ Custom `DisplayTest` logic in code via `IExtensionPoint.DisplayTest`

🔗 [Forge docs: writing one-sided mods](https://docs.minecraftforge.net/en/1.20.x/concepts/sides/#writing-one-sided-mods)

## 🧱 NeoForge

NeoForge follows the same conventions as Forge, including `mods.toml` and `displayTest`.  
However, it may have additional improvements and updates in future versions.

✅ To define the correct side in NeoForge, simply use the same `side` values within your dependency
declarations:

```toml
[[mods]]
modId = "example_mod"

[[dependencies.example_mod]]
modId = "neoforge"
mandatory = true
versionRange = "[20.2.0,)"
ordering = "NONE"
side = "CLIENT"
```

🛠 Additionally, NeoForge continues to support `displayTest` to warn users of compatibility
mismatches.

> 💡 Check the latest [NeoForge documentation](https://neoforged.net) or the `examplemod` template
> project for updates.

## 🧵 Fabric

Fabric defines the environment in the `fabric.mod.json` file:

#### ✅ Example:

```json
{
  "id": "example_mod",
  "version": "1.0.0",
  "name": "Example Mod",
  "environment": "client"
}
```

#### Valid values for `environment`:

- `"client"` – 🖥️ Client-side only
- `"server"` – 🌐 Server-side only
- `"*"` – 🔁 Runs on both sides (default)

🔗 [Fabric mod JSON spec](https://fabricmc.net/wiki/documentation:fabric_mod_json_spec)

## 🧶 Quilt

For Quilt, the environment is defined in the `quilt.mod.json` file under the `minecraft` section:

#### ✅ Example:

```json
{
  "quilt_loader": {
    "id": "example_mod"
  },
  "minecraft": {
    "environment": "client"
  }
}
```

#### Valid values:

- `"client"` – 🖥️ Client-side
- `"dedicated_server"` – 🌐 Server-side
- `"*"` – 🔁 Runs on both

🔗 [Quilt mod spec](https://github.com/QuiltMC/rfcs/blob/main/specification/0002-quilt.mod.json.md#the-minecraft-field)

## 🧠 Correctly Implementing Side Detection in Code

Many of the problems described above—such as mods crashing servers due to client-only code, can be
**completely avoided** by implementing proper **client/server side separation** in your code.

### 🔥 Why is this important?

When client-only code (like rendering or keybindings) is executed on a dedicated server, it can
result in:

- `ClassNotFoundException` or `NoClassDefFoundError`
- `RuntimeException` due to calling client-specific APIs
- Incompatibility with headless server environments

### ✅ Best Practices

- **Use sided APIs** like `DistExecutor`, `@Environment`, or `ExpectPlatform` depending on your
  loader.
- **Avoid loading client classes** (e.g. rendering, GUI, or sound) from common code.
- **Group your code into clearly separated packages** such as `client`, `server`, and `common`.

#### Example for Forge / NeoForge:

```java
DistExecutor.unsafeRunWhenOn(Dist.CLIENT, () ->()->{
  MinecraftForge.EVENT_BUS.register(new ClientEvents());
});
```

#### Example for Fabric:

Use `@Environment(EnvType.CLIENT)` on classes or methods that should only exist on the client:

```java
@Environment(EnvType.CLIENT)
public class ClientRenderer {
  // Client-side only logic here
}
```

### 🔁 When in Doubt, Detect at Runtime

If you have logic that must behave differently on client or server side, you can check at runtime:

#### Forge / NeoForge:

```java
if(FMLEnvironment.dist == Dist.CLIENT){
  // Client-only logic
}
```

#### Fabric:

```java
if(FabricLoader.getInstance().getEnvironmentType() == EnvType.CLIENT){
  // Client-only logic
}
```

### 💡 Summary

While metadata (`mods.toml`, `fabric.mod.json`, etc.) helps loaders know **where a mod should run**,
the **real safety** comes from:

- Structuring your code correctly
- Avoiding shared class loading of client/server-only code
- Using the proper APIs and annotations for side-specific features

Doing so improves:

- 🛡 Stability
- 🚀 Compatibility
- ⚙ Maintainability

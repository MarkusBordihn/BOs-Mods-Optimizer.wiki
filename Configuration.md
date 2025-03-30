# Configuration

The configuration file `config/mods_optimizer/mods.toml` allows you to define which mods are
intended for the **client**, **server**, or **both sides**.  
Additionally, it offers **debug options** to assist with troubleshooting and modpack development.

## Classifying Mods

You can manually edit the configuration file at:

```
config/mods_optimizer/mods.toml
```

and add mod IDs to classify them by their intended runtime side.

### Example:

```toml
[Mods]
ding = "client"
physicsmod = "client"
mousetweaks = "client"
client_side_mod_id = "client"
rubidium = "client"
server_side_mod_id = "server"
eatinganimation = "client"
```

### Valid values:

- `client`: The mod is only loaded on the **client side**.
- `server`: The mod is only loaded on the **server side**.
- `default`: The mod is loaded on **both** client and server sides.

Proper classification can help optimize your modpack, especially when uploading it to a server or
sharing it with others.

## How to Find the Mod ID

If you're unsure about a mod's ID, you can usually find it by checking the mod’s GitHub repository
or inspecting the mod's metadata files.

### 🧩 Common Locations:

#### Forge Mods

Look in the file:  
`src/main/resources/META-INF/mods.toml`

You should see a line like:

```toml
modId = "rubidium"
```

#### Fabric Mods

Look in:  
`src/main/resources/fabric.mod.json`

You’ll find a line like:

```json
  "id": "modmenu",
```

The value of `modId` (Forge) or `id` (Fabric) is the string you should use in your configuration
file under `[Mods]`.

### 🛠 Other Places to Check

In some mod repositories, especially multi-platform or modern setups, the mod ID is defined in:

`gradle.properties` as:

  ```properties
  mod_id=examplemod
  ```

or in a `build.gradle` file with:

  ```groovy
  id = 'examplemod'
  ```

These values are often injected into `mods.toml` or `fabric.mod.json` using build-time variable
substitution.

> 💡 **Tip:** If you see placeholders like `${mod_id}` in metadata files, check `gradle.properties`
> to find the actual value.

### 🔍 Alternative Methods

If you already have the mod installed, you can also:

- Use a mod like **Mod Menu** (Fabric) or open the **Mods list** (Forge) in-game. Hovering or
  clicking on a mod often reveals its mod ID.
- Use commands such as `/mods` or `/mod list`, if supported by your mod loader or utility mods.
- Inspect the mod JAR file using a zip tool and check for metadata files.

## 🛠️ Debug Mode

The debug mode provides detailed logging of how mods are classified.  
This is particularly useful during development or when fine-tuning a modpack.

### 🐞 Enabling Debug Mode

Add the following section to the TOML file:

```toml
[Debug]
debugEnabled = "true"
debugForceSide = "client"
```

- `debugEnabled = "true"`: Enables debug output in the log.
- `debugForceSide`: Overrides the side detection logic:
    - `server`: Disables all client-side mods (they are renamed to `???.client`).
    - `client`: Enables client-side mods again (reverts the `.client` renaming).
    - `default`: Uses automatic side detection.

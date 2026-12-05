# ADR-0001: Velocity Proxy Plugin Despite the Repository Name

- **Status**: accepted

## Context

The repository was named `HRPAuth-Spigot`, which suggested a Spigot/Bukkit
plugin. In reality the code targets the Velocity proxy. Anyone deploying or
extending this needs to know which plugin platform is actually in use.

The 2026-12-06 naming cleanup renamed the repository (and its workspace
directory) to `HRPAuth-Velocity`, so the name now matches the platform; this
record stays because older citations, images and the plugin id
(`hrpauth-proxy`) still carry the pre-rename wording.

## Decision

This is a **Velocity proxy plugin**, not a Spigot/Bukkit plugin. It registers
itself with Velocity, exposes the command `/armorial` (with `/hrpauth` and `/ha`
as aliases), and dispatches subcommands `reg` (register/claim) and `forcebind`.

## Consequences

- The former repository name was misleading; the README now names the canonical
  repository and describes it as an Armorial Velocity proxy plugin.
- There is no Bukkit/Spigot/Paper dependency anywhere; all imports are
  `com.velocitypowered.api.*`.
- Cost: tooling or documentation that assumes a Spigot plugin (e.g. placing the
  jar in a Spigot `plugins/` folder) will not work; it must be installed on the
  Velocity proxy.

## Evidence

- Velocity dependency, no Spigot dependency: `build.gradle.kts:L13-L14 fp=7489a6a5 ~ compileOnly("com.velocitypowered:velocity-api:4.`
  (`compileOnly("com.velocitypowered:velocity-api:4.1.1-SNAPSHOT")`).
- Plugin metadata: `src/main/resources/velocity-plugin.json (field: description)`
  ("Armorial Velocity Proxy Plugin", main class
  `com.hrp.auth.proxy.HrpAuthProxy`).
- Plugin annotation and Velocity imports:
  `src/main/java/com/hrp/auth/proxy/HrpAuthProxy.java:L17-L17 fp=f4f428f1 ~ @Plugin(id = "hrpauth-proxy", name = "Armorial Velo`
  (`@Plugin(id = "hrpauth-proxy", name = "Armorial Velocity Proxy", version = "1.3.0")`
  — the plugin id stays `hrpauth-proxy` because it is the deployed config
  directory name, `plugins/hrpauth-proxy/config.yml`).
- Command registration and dispatch:
  `src/main/java/com/hrp/auth/proxy/HrpAuthProxy.java:L79-L92 fp=9990ed4e ~ CommandMeta armorialMeta = commandManager.metaBui` (register
  `/armorial` plus the `/hrpauth` and `/ha` aliases), `:56-65` (dispatch
  `reg`→RegisterCommand, `forcebind`→ForceBindCommand).
- README self-description: `README.md:L7-L7 fp=397cdd4b ~ The canonical repository is [CoreMatch/HRPAuth-`
  ("an Armorial Velocity proxy plugin that connects in-game identities to
  Armorial accounts"). The pre-rename "despite the repository name" sentence was
  dropped when the repository was renamed.
- Not verified: none material.

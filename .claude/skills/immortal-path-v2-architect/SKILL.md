---
name: immortal-path-v2-architect
description: Master engineering skill for IMMORTAL PATH V2 (Roblox Studio Action RPG + Logistics English SRS + Gacha/Roguelike RNG). Enforces --!strict Luau, Server-Authoritative combat/vocab/gacha, R15 animation markers, and 60fps client juice.
---

# IMMORTAL PATH V2 — Master Development Skill

## 1. Core Luau & Engine Standards (Mandatory)
- Start EVERY script with `--!strict` and define explicit types for parameters, returns, and data schemas.
- Retrieve services at the top via `game:GetService("...")`.
- NEVER use legacy `wait()`, `spawn()`, or `delay()`. Always use `task.wait()`, `task.spawn()`, `task.defer()`, `task.delay()`, and `task.cancel()`.
- Use `typeof(x)` for Roblox data types (`Instance`, `CFrame`, `Vector3`).
- Construct `Instance` properties completely BEFORE setting `.Parent` last.
- Support `Workspace.SignalBehavior = Deferred`: never assume event callbacks fire synchronously, and always guard `if instance.Parent then` inside handlers.
- Enforce memory cleanup on all connections, tweens, and temporary instances using a single cleanup pattern (`Trove` or explicit `:Disconnect()`).
- Freeze shared config tables with `table.freeze()`.

## 2. Zero-Trust Server Authority (Security & Anti-Cheat)
- **Vocabulary & SRS Security:** NEVER replicate `CorrectAnswer`, `AcceptedAnswers`, or answer keys to `ReplicatedStorage` or the Client. Store them strictly in `ServerStorage` / `ServerScriptService`. Clients only receive `{sessionId, questionId, mode, prompt, choices, expiresAt}`.
- **Combat Validation:** Clients send only intent requests (`RequestAttack`, `RequestCastSkill`) with `workspace:GetServerTimeNow()`. Server validates parameter types from `unknown`, rate limits, cooldowns, stun state, and checks hitboxes using a ~1-second (60-frame) `CFrame` Ring Buffer for lag compensation.
- **Gacha & RNG Authority:** All Gacha rolls, Pity counters, Roguelike blessing cards, and loot drops are calculated exclusively on the Server using `Random.new()`.
- **DataStore Safety:** Use session-locked `UpdateAsync` patterns. If a player's profile fails to load, kick or block entry with an error message—NEVER overwrite existing data with a blank template.

## 3. High-Impact Anime Combat & Animation Rules
- **Rig Standard:** Player characters are `R15 Only` with `Consistent Gameplay` collider scaling. Enemies, bosses, and animated props use custom rigs with `AnimationController` + `Animator` instead of heavy `Humanoid` instances wherever possible.
- **Animation Priorities:** Enforce strict layering: `Idle` -> `Movement` -> `Action` (M1 Combo) -> `Action2` (Active Skills / Tap-Hold / Parry) -> `Action3` (Ultimate / Domain Expansion) -> `Action4` (Hit Reaction / Stun / Cutscenes).
- **Frame-Accurate Sync:** Never hardcode `task.wait()` for hit timing. Bind combat logic, VFX, and SFX to `AnimationTrack:GetMarkerReachedSignal("HitStart" | "VFX" | "SFX" | "FootStep")`.
- **Pro Hitstop Trick:** Implement hitstop exclusively on the Client by temporarily setting `track:AdjustSpeed(0.01)` on attacker and target tracks for `0.045s` (Light), `0.095s` (Heavy), or `0.15s` (Crit/Ultimate), then restoring original speed—NEVER freeze the Server.
- **Trauma Camera Shake:** Run exclusively on the Client via `RunService:BindToRenderStep` at priority `199` (subtract previous offset to prevent camera drift) and `201` (apply `trauma * trauma` with `math.noise`). Provide a toggle to disable shake and bright flashes.
- **Client-Only Tweening:** NEVER run `TweenService` on the Server. Server updates state/attributes and fires remotes; Clients execute smooth 60+ FPS `TweenService` visuals, telegraphs, and floating props.

## 4. Dual-AI Collaboration Protocol
- **Client/UI/Config Role:** Build responsive cross-platform controls (`InputActionSystem` / `ContextActionService` supporting PC, Mobile Touch, and Gamepad), modular `Controllers`, and clean `ModuleScript` configs.
- **Server/Systems Role:** Build authoritative `Services`, anti-replay session tokens, SRS spaced-repetition math, state-machine Boss AI with `0.8s` fair telegraph windows, and persistent `ProfileStore` schemas.

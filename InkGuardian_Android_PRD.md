# Product Requirements Document
# 《墨守 · Ink Guardian》— Android Action Roguelike
**Version:** 1.0  
**Date:** 2026-06-11  
**Status:** Ready for Implementation

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tech Stack & Architecture](#2-tech-stack--architecture)
3. [UI/UX Design System](#3-uiux-design-system)
4. [Screen Specifications](#4-screen-specifications)
5. [Core Gameplay Systems](#5-core-gameplay-systems)
6. [Combat & Juice Framework](#6-combat--juice-framework)
7. [Gesture Input System](#7-gesture-input-system)
8. [Roguelike Systems](#8-roguelike-systems)
9. [Rendering & Visual Effects](#9-rendering--visual-effects)
10. [Audio](#10-audio)
11. [Data Architecture](#11-data-architecture)
12. [Performance Requirements](#12-performance-requirements)
13. [Implementation Milestones](#13-implementation-milestones)

---

## 1. Project Overview

### 1.1 Summary

《墨守》is a 2D top-down/side-scrolling Action Roguelike for Android. The player wields a unique **gesture-drawing spell system** — tracing shapes on the touchscreen to cast spells — set within a hand-painted Chinese ink-wash (水墨) visual world. Each run through procedurally generated rooms is unique; Buff pickups between rooms alter the build each time.

### 1.2 Target Platform

- **OS:** Android 8.0 (API 26) and above
- **Engine:** Unity 2022 LTS (URP pipeline) or Godot 4.x
- **Orientation:** Portrait (9:16 primary), Landscape (16:9 secondary
- **Input:** Touchscreen only (no physical controller requirement, but gamepad supported as bonus)
- **Minimum Hardware:** Snapdragon 660 / Mali-G72 equivalent, 3 GB RAM

### 1.3 Core Design Pillars

| Pillar | Description |
|---|---|
| **Feel First** | Every hit, spell, and death must feel tactile and satisfying via hitstop, camera shake, and haptic feedback |
| **Readable at a Glance** | UI never occludes the game; all critical info is peripheral and color-coded |
| **Gesture as Gameplay** | Spell drawing is a skill with depth — fast, sloppy gestures are penalized; clean gestures rewarded |
| **Ink Aesthetic** | All visuals, including UI chrome, follow the 水墨 ink-wash palette and brush-stroke language |

---

## 2. Tech Stack & Architecture

### 2.1 Recommended Stack (Unity)

```
Unity 2022.3 LTS
├── Rendering:     Universal Render Pipeline (URP) 2D
├── Physics:       Unity 2D Physics (Rigidbody2D, Collider2D)
├── Input:         Unity Input System (new) — Touch, Gamepad
├── Audio:         FMOD Studio (or Unity Audio with AudioMixer)
├── Save:          Unity PlayerPrefs + JSON serialization to Application.persistentDataPath
├── Addressables:  For async asset loading (rooms, enemy prefabs, VFX)
└── Build Target:  Android ARM64
```

### 2.2 Project Folder Structure

```
Assets/
├── _Game/
│   ├── Scripts/
│   │   ├── Core/            # GameManager, SceneLoader, TimeManager
│   │   ├── Player/          # PlayerController, GestureInputManager, InkResource
│   │   ├── Combat/          # IDamageable, HitStop, CameraShake, DamageNumber
│   │   ├── Enemies/         # EnemyBase, EnemyFSM, states/
│   │   ├── Spells/          # SpellBase, SpellCaster, SpellFactory
│   │   ├── Roguelike/       # RoomManager, RoomTrigger, RewardSystem
│   │   ├── Buffs/           # BuffBase (ScriptableObject), BuffManager
│   │   └── UI/              # All UI controllers (see Section 4)
│   ├── ScriptableObjects/
│   │   ├── Spells/
│   │   ├── Buffs/
│   │   └── Enemies/
│   ├── Prefabs/
│   ├── Shaders/
│   ├── Sprites/
│   ├── Audio/
│   └── Scenes/
│       ├── Boot
│       ├── MainMenu
│       ├── Game
│       └── RunEnd
```

### 2.3 Core Singleton Architecture

```csharp
// Required singletons (use generic MonoSingleton<T> base class)
GameManager        // Game state machine (MainMenu, InRun, Paused, RunEnd)
TimeManager        // Controls Time.timeScale for hitstop
AudioManager       // Wraps FMOD/AudioSource pooling
InputManager       // Dispatches touch input to subsystems
EventBus           // Decoupled pub/sub (OnPlayerDeath, OnEnemyKilled, OnSpellCast)
```

---

## 3. UI/UX Design System

### 3.1 Visual Language

The entire UI must feel like it was painted with an ink brush, not designed in a software tool. Every element should evoke **brushstroke, rice paper, and sumi ink**.

**Core principles:**
- Borders are brushstroke-style (irregular edges, not pixel-perfect rectangles)
- Backgrounds use a parchment/paper texture (`parchment_base.png`) with ink-wash gradient overlays
- Text uses a custom Chinese-brush-style TTF font for headings; clean sans-serif for body/numbers
- Color fills are translucent ink washes, not solid fills
- Transitions use ink-bleed/spread animations (not slides or fades)

### 3.2 Color Palette

| Token Name | Hex | Usage |
|---|---|---|
| `ink-black` | `#1A1008` | Primary text, outlines |
| `ink-dark` | `#2D1F0E` | Secondary text, shadows |
| `parchment-light` | `#F5EDD6` | Background base |
| `parchment-mid` | `#E8D9BB` | Panel backgrounds |
| `red-cinnabar` | `#C0392B` | Danger, health, player HP |
| `blue-indigo` | `#2C3E6E` | Ink resource (mana), spells |
| `gold-amber` | `#C9A227` | Rewards, special items |
| `green-jade` | `#2E8B57` | Buffs, positive status |
| `gray-ash` | `#8B7355` | Disabled states, ghosts |
| `white-rice` | `#FAF6EE` | Highlight, selected states |

### 3.3 Typography

| Role | Font | Size | Weight |
|---|---|---|---|
| Screen Title | `MaoKai` (brush style) | 36sp | Regular |
| Section Header | `MaoKai` | 24sp | Regular |
| Body Text | `NotoSansSC` | 14sp | Regular |
| Numeric / Stats | `NotoSansSC` | 18sp | Bold |
| Tooltip | `NotoSansSC` | 12sp | Regular |
| HUD Numbers | `DamageNum` (custom bitmap) | 20sp | Bold |

### 3.4 Icon & Button System

All interactive buttons follow a three-state system:

- **Default:** Parchment fill, ink-black border (brushstroke style), opacity 1.0
- **Pressed:** Ink-dark fill, slight scale-down (0.95), haptic feedback (light impact)
- **Disabled:** Gray-ash fill, 0.5 opacity, non-interactive

Button minimum tap target: **48dp × 48dp** (Android accessibility requirement).

### 3.5 Layout Grids

- **Portrait (9:16):** 4-column grid, 16dp gutters, 16dp margins
- **Landscape (16:9):** 12-column grid, 8dp gutters, 24dp margins
- Safe area insets must be respected (notch, gesture bars)

---

## 4. Screen Specifications

### 4.1 Boot / Splash Screen

**Purpose:** Load assets, display studio logo.

**Layout:**
- Full-screen black background
- Studio logo centered, ink-bleed-in animation (0.8s)
- Loading bar at bottom: thin brushstroke-style horizontal line, fills left to right
- Progress text: `"加载中... XX%"` in gray-ash, 12sp, below progress bar
- Transition: ink-wash wipe to Main Menu once load completes

**Logic:**
```
OnSceneLoad → AddressablesManager.PreloadAll()
              → OnProgress(float p) → UpdateProgressBar(p)
              → OnComplete() → SceneLoader.LoadScene("MainMenu", transition: InkWipe)
```

---

### 4.2 Main Menu Screen

**Layout (Portrait):**

```
┌─────────────────────────────────┐
│  [top-safe-area]                │
│                                 │
│     ░░░░░░░░░░░░░░░░░           │
│     ░  墨  守  Ink  ░           │  ← Title, MaoKai 48sp, centered
│     ░  Guardian    ░           │
│     ░░░░░░░░░░░░░░░░░           │
│                                 │
│  [Animated ink-wash background] │  ← Looping particle ink bleed
│                                 │
│  ┌─────────────────────┐        │
│  │    ▶  开始游戏       │        │  ← Primary CTA button
│  └─────────────────────┘        │
│  ┌─────────────────────┐        │
│  │    📖  图鉴/记录     │        │  ← Secondary button
│  └─────────────────────┘        │
│  ┌─────────────────────┐        │
│  │    ⚙️  设置          │        │  ← Secondary button
│  └─────────────────────┘        │
│                                 │
│  VERSION 1.0.0      [Credits]   │  ← Footer row
│  [bottom-safe-area]             │
└─────────────────────────────────┘
```

**Component specs:**
- Title uses a layered ink-drip particle emitter (looping, 24fps, 8 particles max)
- Background: parallax ink-wash layers (3 layers, speeds: 0.2/0.5/1.0)
- Primary button: `120dp height`, cinnabar border, `开始游戏` in MaoKai 22sp
- Secondary buttons: `56dp height`, ink-dark border

**Navigation:**
- 开始游戏 → `RunSetup` or direct `GameScene` if no setup needed
- 图鉴/记录 → `CodexScreen`
- 设置 → `SettingsScreen` (modal overlay)

---

### 4.3 HUD (In-Game)

**Layout (Portrait — primary):**

```
┌─────────────────────────────────┐
│ [HP Bar]         [Ink Bar]      │  ← Row A: resource bars (top)
│ ████████░░  ❤️   🖌️  ████████░░ │
│ [Room: 3/8]     [Floor: 2]      │  ← Row B: run progress
│                                 │
│                                 │
│        [GAME VIEWPORT]          │  ← Center: full game view
│                                 │
│                                 │
│ ┌──────────────────────────────┐│
│ │  [GESTURE ZONE]              ││  ← Bottom ~35% of screen
│ │  Hold & Draw to Cast         ││
│ │  ╭──────────────────────╮   ││
│ │  │  (touch trace area)  │   ││
│ │  ╰──────────────────────╯   ││
│ └──────────────────────────────┘│
│ [⚡Dash]  [🗡️Atk]   [⏸ Pause]  │  ← Action buttons row
│ [bottom-safe-area]              │
└─────────────────────────────────┘
```

**Row A — Resource Bars:**

| Element | Spec |
|---|---|
| HP Bar | Left-aligned, red-cinnabar fill, parchment-mid track, 12dp height, brushstroke end caps, label `"HP: XX/XX"` |
| Ink Bar | Right-aligned, blue-indigo fill, same height, label `"墨: XX/XX"` |
| Both bars | Animate fill change with 0.15s ease-out; flash white on sudden drop |

**Row B — Run Info:**
- `Room X/Y` in NotoSansSC 12sp, gold-amber
- `Floor Z` right-aligned, same style
- Icon of a small pagoda for floor

**Gesture Zone:**
- Occupies bottom 35% of screen height
- Translucent parchment overlay: `parchment-mid` at 60% alpha
- Ink-brushstroke border around the zone
- `TrailRenderer` draws the gesture path in blue-indigo ink as the player traces
- Visual feedback text `"识别中..."` appears during recognition, replaced by spell name on success
- On failed recognition: brief red-ink flash and `"未识别"` text

**Action Buttons:**
- `Dash (⚡)`: 64dp circle, bottom-left; shows cooldown as arc-fill overlay
- `Attack (🗡️)`: 72dp circle (larger = primary action), bottom-center
- `Pause (⏸)`: 44dp, bottom-right, lower opacity (less prominent)
- All buttons use ink-style icons (brushstroke aesthetics, not flat icons)

**HUD Design Rules:**
- HUD elements must NEVER overlap the center 60% of screen at any time
- All HUD elements use `Canvas Render Mode: Screen Space — Overlay`
- HP bar flash: white fill for 0.1s then back to red on any damage taken
- Ink bar glow pulse when full (idle: blue-indigo glow, 1.5s cycle)

---

### 4.4 Spell Casting Overlay

Appears when the player holds down the **Gesture Zone**. The game does NOT pause (real-time casting).

**Elements:**
- Semi-transparent dark ink wash covers the gesture zone (80% alpha `ink-dark`)
- TrailRenderer path: `blue-indigo` brushstroke, 8dp width, tapers to 2dp at tail
- Shape guide ghosts: faint parchment outlines showing the three learnable shapes (circle, line, zigzag) as hints in background
- Recognition result panel: slides up from bottom (0.2s ease-out) showing:
  - Spell icon (48dp)
  - Spell name in MaoKai 18sp
  - Ink cost: `🖌️ -XX` in blue-indigo

---

### 4.5 Room Reward Screen

Appears between rooms after all enemies are defeated. Blocks game input until a choice is made.

**Layout:**

```
┌─────────────────────────────────┐
│                                 │
│    ✦  选择奖励  ✦               │  ← Title
│                                 │
│  ┌──────────┐  ┌──────────┐    │
│  │  [Icon]  │  │  [Icon]  │    │  ← Two buff cards (or 3 in landscape)
│  │ Buff A   │  │ Buff B   │    │
│  │ Desc...  │  │ Desc...  │    │
│  └──────────┘  └──────────┘    │
│                                 │
│       [ 跳过 (Skip) ]           │  ← Optional skip, smaller
│                                 │
└─────────────────────────────────┘
```

**Buff Card Spec:**
- `180dp × 240dp` cards
- Brushstroke border, parchment-mid background
- Icon: 64dp, ink-brush style
- Name: MaoKai 16sp
- Description: NotoSansSC 12sp, max 3 lines
- Rarity border glow: none (Common), gold-amber (Rare), red-cinnabar (Epic)
- Tap: card scales to 1.05, then triggers selection and screen ink-wipes to next room

---

### 4.6 Pause Screen

Modal overlay, game freezes (`Time.timeScale = 0`).

**Layout:**
- Full-screen ink-wash overlay (ink-dark, 70% alpha)
- Centered panel (280dp wide, parchment-mid, brushstroke border)
- Options:
  - `继续 (Resume)` — primary button
  - `重新开始 (Restart)` — secondary, confirms with dialog
  - `设置 (Settings)` — opens settings sub-panel
  - `主菜单 (Main Menu)` — secondary, confirms with dialog

---

### 4.7 Run End Screen (Death / Victory)

**Death:**
- Ink-bleed-out black transition (0.5s)
- Title `"墨尽…"` (Ink Runs Out) in red-cinnabar, animated brush-stroke write-on effect
- Run stats: floor reached, enemies slain, spells cast, time elapsed
- Two buttons: `再来一次 (Try Again)` / `主菜单 (Main Menu)`

**Victory:**
- Gold ink-bleed transition
- Title `"守成！"` (Defended!) in gold-amber
- Same stats + unlock notification if new codex entry

---

### 4.8 Settings Screen

Accessible from Main Menu and Pause. Modal overlay.

**Controls:**

| Setting | Control Type | Default |
|---|---|---|
| BGM Volume | Slider (0–100) | 80 |
| SFX Volume | Slider (0–100) | 100 |
| Haptic Feedback | Toggle | ON |
| HUD Opacity | Slider (40%–100%) | 75% |
| Gesture Sensitivity | Slider (Low/Mid/High) | Mid |
| Screen Orientation | Dropdown (Portrait / Landscape / Auto) | Portrait |
| Language | Dropdown (中文 / English) | System Default |

---

### 4.9 Codex / Records Screen

**Tabs:** `图鉴 (Bestiary)` | `法术 (Spells)` | `遗物 (Relics)` | `记录 (Records)`

Each tab shows a scrollable grid of cards (locked items shown as silhouettes). Tapping a discovered entry shows a full-screen detail view with lore text and stats.

---

## 5. Core Gameplay Systems

### 5.1 Player Controller

```csharp
// PlayerController.cs
public class PlayerController : MonoBehaviour, IDamageable
{
    [Header("Movement")]
    public float moveSpeed = 5f;
    public float dashForce = 18f;
    public float dashDuration = 0.15f;
    public float dashCooldown = 1.2f;

    [Header("Combat")]
    public float attackRange = 1.5f;
    public float attackCooldown = 0.4f;
    public LayerMask enemyLayer;

    // Internal state
    private Rigidbody2D rb;
    private Vector2 moveInput;
    private bool isDashing;
    private float dashCooldownTimer;

    // Touch input: moveInput comes from a virtual joystick (left thumb zone)
    // Dash: tap the dash button (right zone)
    // Attack: tap the attack button
}
```

**Movement:**
- 8-directional movement via **virtual joystick** (left side of screen, 120dp radius, deadzone 15%)
- Joystick is invisible until touched; appears at touch-down position (floating joystick pattern)
- Movement uses `Rigidbody2D.MovePosition` for physics-correct response

**Dash:**
- Physics-based: `Rigidbody2D.AddForce(dashDir * dashForce, ForceMode2D.Impulse)`
- Invincibility frames: 0.1s during dash
- Visual: afterimage trail (3 fading sprite copies, 0.05s apart)
- Cooldown visualized as arc-fill on the Dash button

**Attack (Basic):**
- Melee sweep in facing direction
- Triggers `IDamageable.TakeDamage()` on all enemies in `attackRange`
- Grants ink on hit: `InkResource.AddInk(inkPerHit)` via `OnHit` event
- Animation: brush-slash VFX (white-to-transparent ink slash sprite)

### 5.2 Ink Resource System

```csharp
public class InkResource : MonoBehaviour
{
    public float maxInk = 100f;
    public float currentInk;
    public float regenRate = 2f; // per second when not casting
    public float inkPerHit = 8f;

    public event Action<float, float> OnInkChanged; // current, max

    public bool ConsumeInk(float amount)  // returns false if insufficient
    public void AddInk(float amount)
    public void RegenTick(float deltaTime)
}
```

- Ink regenerates passively at `regenRate` per second
- Ink is also gained by landing basic attacks (`inkPerHit` per hit)
- Casting spells consumes ink (each spell has a `SpellData.inkCost`)
- UI bar animates smoothly; glows when full

---

## 6. Combat & Juice Framework

### 6.1 IDamageable Interface

```csharp
public interface IDamageable
{
    float MaxHealth { get; }
    float CurrentHealth { get; }
    bool IsAlive { get; }
    void TakeDamage(float amount, Vector2 knockbackDir, float knockbackForce = 5f);
    void OnDeath();
}
```

### 6.2 TimeManager (Hitstop)

```csharp
public class TimeManager : MonoSingleton<TimeManager>
{
    private Coroutine hitstopCoroutine;

    /// <summary>
    /// Freezes time to create impact feel on significant hits.
    /// </summary>
    /// <param name="duration">Duration in real seconds (unscaled)</param>
    /// <param name="slowScale">Time scale during hitstop (default 0.05)</param>
    public void TriggerHitstop(float duration = 0.05f, float slowScale = 0.05f)
    {
        if (hitstopCoroutine != null) StopCoroutine(hitstopCoroutine);
        hitstopCoroutine = StartCoroutine(HitstopRoutine(duration, slowScale));
    }

    private IEnumerator HitstopRoutine(float duration, float slowScale)
    {
        Time.timeScale = slowScale;
        yield return new WaitForSecondsRealtime(duration);
        Time.timeScale = 1f;
    }
}
```

**Hitstop values by hit type:**

| Hit Type | Duration | Scale |
|---|---|---|
| Basic attack | 0.04s | 0.05 |
| Spell hit | 0.07s | 0.05 |
| Killing blow | 0.12s | 0.02 |
| Player takes damage | 0.05s | 0.1 |

### 6.3 Camera Shake

```csharp
public class CameraShake : MonoBehaviour
{
    // Uses Perlin Noise for organic feel
    // shakeStrength mapped from damage amount
    public void Shake(float duration, float strength, float frequency = 10f)

    // Preset helpers:
    public void ShakeLight()   // damage < 10
    public void ShakeMedium()  // damage 10-30
    public void ShakeHeavy()   // damage > 30 or spell
}
```

### 6.4 Haptic Feedback

All impactful events trigger Android haptic feedback via `Handheld.Vibrate()` or the Vibrator API:

| Event | Haptic Pattern |
|---|---|
| Basic attack hit | Light impact (10ms) |
| Spell cast success | Medium impact (20ms) |
| Player takes damage | Double pulse (10ms + 10ms) |
| Player death | Long rumble (300ms) |
| Room cleared | Triple pulse (success pattern) |

### 6.5 Hit Flash Shader (Sprite Flash White)

URP 2D custom shader `HitFlash.shader`:
- Property `_FlashAmount` (float 0–1)
- When `_FlashAmount = 1`: output `fixed4(1,1,1,originalAlpha)` (full white)
- Lerp between original color and white using `_FlashAmount`
- Triggered on `TakeDamage()`, animates `_FlashAmount` 1→0 over 0.1s

### 6.6 Knockback

```csharp
// Inside TakeDamage implementation:
rb.velocity = Vector2.zero;
rb.AddForce(knockbackDir.normalized * knockbackForce, ForceMode2D.Impulse);
```

### 6.7 Damage Numbers

- Floating text prefab spawns at hit position
- Rises 80px over 0.6s, then fades out
- Color: white (normal), gold-amber (crit), red-cinnabar (player takes damage)
- Font: `DamageNum` bitmap, 20–28sp depending on magnitude
- Uses `TextMeshPro` with `WorldSpace` canvas

---

## 7. Gesture Input System

### 7.1 GestureInputManager

```csharp
// GestureInputManager.cs
// Responsible for: capturing touch input, smoothing points, dispatching to ShapeRecognizer

public class GestureInputManager : MonoBehaviour
{
    [Header("Settings")]
    public float minDistanceBetweenPoints = 5f; // pixels; prevents over-sampling
    public int gaussianWindowSize = 5;           // smoothing window
    public float gestureTimeLimit = 2.5f;        // max seconds to complete a gesture
    public RectTransform gestureZoneRect;        // the UI zone that accepts touch

    private List<Vector2> rawPoints = new();
    private bool isCapturing = false;

    // Events
    public event Action<ShapeType, SpellData> OnGestureRecognized;
    public event Action OnGestureFailed;

    // TrailRenderer reference for ink-drawing effect
    private TrailRenderer trail;
}
```

**Input Pipeline:**

```
TouchDown in GestureZone
    → Start capture, clear rawPoints, enable TrailRenderer
    → Each TouchMove: if distance > minDistanceBetweenPoints, add point
TouchUp
    → Apply Gaussian smoothing to rawPoints
    → Pass smoothedPoints to ShapeRecognizer.Recognize()
    → If ShapeType != Unknown:
          SpellCaster.CastSpell(shape)
          Show recognition UI (spell name, ink cost)
    → If ShapeType == Unknown:
          Play fail sound, flash gesture zone red, show "未识别"
    → Clear trail
```

**Gaussian Smoothing:**

```csharp
private List<Vector2> SmoothPoints(List<Vector2> points, int windowSize)
{
    // Applies a simple moving-average window to reduce jitter
    // Preserves start and end points exactly
    // windowSize recommended: 5
}
```

### 7.2 ShapeRecognizer

Recognizes three base shapes. All recognition is purely geometric — no ML required.

```csharp
public enum ShapeType { Unknown, Circle, Line, Zigzag }

public class ShapeRecognizer
{
    // Config thresholds (tunable via Settings > Gesture Sensitivity)
    public float circleClosureThreshold = 0.25f;  // startPoint-endPoint dist / totalLength
    public float circleAspectRatio = 0.4f;        // how close to 1:1 bounding box must be
    public float lineVarianceThreshold = 15f;     // max perpendicular deviation (pixels)
    public float lineLengthMin = 80f;             // minimum stroke length (pixels)
    public int zigzagMinCorners = 2;              // minimum direction-reversal corners
    public float zigzagAngleThreshold = 60f;      // degrees; sharper = recognized corner

    public ShapeType Recognize(List<Vector2> smoothedPoints)
    {
        if (IsCircle(smoothedPoints)) return ShapeType.Circle;
        if (IsLine(smoothedPoints))   return ShapeType.Line;
        if (IsZigzag(smoothedPoints)) return ShapeType.Zigzag;
        return ShapeType.Unknown;
    }
}
```

**Circle Recognition:**
1. Calculate total path length `L`
2. Distance between start and end point `D`
3. Bounding box aspect ratio `W/H`
4. **Pass if:** `D/L < circleClosureThreshold` AND `|W/H - 1| < circleAspectRatio`

**Line Recognition:**
1. Fit a line between first and last point (principal axis)
2. For each intermediate point, calculate perpendicular distance to this axis
3. Take the maximum deviation `maxDev`
4. Total length `L = sum of segment lengths`
5. **Pass if:** `maxDev < lineVarianceThreshold` AND `L > lineLengthMin`

**Zigzag Recognition:**
1. Compute derivative (direction) between consecutive points
2. For each consecutive direction pair, compute angle change
3. Count corners where `angleChange > zigzagAngleThreshold`
4. **Pass if:** `cornerCount >= zigzagMinCorners`

### 7.3 Spell Mapping

```csharp
// SpellData ScriptableObject
[CreateAssetMenu(fileName = "SpellData", menuName = "InkGuardian/SpellData")]
public class SpellData : ScriptableObject
{
    public string spellName;            // "燃 · Flame Burst"
    public string spellNameEN;
    public ShapeType requiredShape;
    public float inkCost;
    public float damage;
    public float range;
    public float cooldown;
    public Sprite icon;
    public GameObject vfxPrefab;
    public AudioClip castSound;
    [TextArea] public string description;
}
```

**Default Spell Set:**

| Shape | Spell | Effect | Ink Cost |
|---|---|---|---|
| Circle | 聚·Convergence | Pulls all nearby enemies toward player center | 25 |
| Line | 刺·Ink Lance | Fires a piercing ink projectile in stroke direction | 20 |
| Zigzag | 裂·Fracture | Chain lightning between up to 3 enemies | 35 |

---

## 8. Roguelike Systems

### 8.1 Room Structure

Each floor consists of a sequence of rooms. Room types:

| Type | Frequency | Description |
|---|---|---|
| Combat | 60% | Standard enemy encounter |
| Elite | 15% | 1–2 stronger enemies; guaranteed Rare reward |
| Treasure | 10% | No enemies; choose from 3 Buffs |
| Rest | 10% | Heal 30% HP; no combat |
| Boss | 1 per floor | Floor boss; unlocks next floor on kill |

### 8.2 RoomManager

```csharp
public class RoomManager : MonoBehaviour
{
    public int roomsPerFloor = 8;
    public RoomTemplate[] roomTemplates; // Addressable prefabs
    private int currentRoomIndex = 0;

    public void LoadNextRoom()
    public RoomType GetRoomType(int index)   // Predetermined on floor start
    public void OnRoomCleared()              // Called by EnemyManager
}
```

### 8.3 RoomTrigger

```csharp
public class RoomTrigger : MonoBehaviour
{
    [SerializeField] private DoorController[] doors;    // 4 possible doors N/S/E/W
    [SerializeField] private EnemyManager enemyManager;
    [SerializeField] private RewardSpawner rewardSpawner;

    private void OnPlayerEnter()
    {
        // Lock all doors (enable Collider2D + play close animation)
        // Activate all enemy spawners
        enemyManager.OnAllEnemiesDead += OpenRoomAndReward;
    }

    private void OpenRoomAndReward()
    {
        foreach (var door in doors) door.Open();   // Open animation + disable Collider2D
        rewardSpawner.SpawnReward();               // Show RewardScreen UI
    }
}
```

### 8.4 Enemy FSM

```csharp
// EnemyBase.cs — attach this + an EnemyFSM component to every enemy prefab

public enum EnemyState { Idle, Patrol, Chase, Attack, Hurt, Dead }

public class EnemyFSM : MonoBehaviour
{
    public float detectRange = 6f;
    public float attackRange = 1.2f;
    public float patrolSpeed = 1.5f;
    public float chaseSpeed = 3f;
    public float attackCooldown = 1.2f;

    // State transitions:
    // Idle → Patrol (after idle duration)
    // Patrol → Chase (player enters detectRange)
    // Chase → Attack (player enters attackRange)
    // Attack → Chase (after attack animation completes)
    // Any → Hurt (on TakeDamage if still alive)
    // Any → Dead (on TakeDamage if health <= 0)
}
```

### 8.5 Buff System

```csharp
// BuffBase.cs ScriptableObject
public abstract class BuffBase : ScriptableObject
{
    public string buffName;
    public string buffNameEN;
    public Sprite icon;
    public BuffRarity rarity;
    [TextArea] public string description;

    public abstract void OnApply(PlayerController player);
    public abstract void OnRemove(PlayerController player);  // for timed buffs
}

// Example concrete buff
[CreateAssetMenu(menuName = "InkGuardian/Buffs/InkOverflow")]
public class InkOverflowBuff : BuffBase
{
    public float inkGainMultiplier = 1.5f;
    public override void OnApply(PlayerController player)
        => player.inkResource.inkPerHit *= inkGainMultiplier;
}
```

**Buff Rarity Distribution:**

| Rarity | Weight | UI Color |
|---|---|---|
| Common | 60% | No glow |
| Rare | 30% | Gold-amber glow |
| Epic | 10% | Red-cinnabar glow + particle emitter |

**Minimum Buff Pool (20 buffs required for launch):**

| ID | Name | Effect |
|---|---|---|
| B01 | 墨泉 Ink Spring | +50% max ink |
| B02 | 苦练 Hard Training | +20% attack speed |
| B03 | 铁骨 Iron Bone | +30% max HP |
| B04 | 墨刃 Ink Blade | Basic attacks leave damaging ink trails |
| B05 | 急流 Torrent | Dash now damages enemies passed through |
| B06 | 聚气 Focus | Spell damage +25% |
| B07 | 回响 Echo | 20% chance to cast spell twice for free |
| B08 | 蓄势 Momentum | Each hit increases next spell damage by 5% (stacks, resets on cast) |
| B09 | 厚积 Accumulation | Ink regens 2x faster when below 30% |
| B10 | 墨渗 Ink Seep | Ink cost of all spells reduced by 15% |

---

## 9. Rendering & Visual Effects

### 9.1 URP 2D Renderer Setup

```
URP Asset settings:
  Anti Aliasing: 2x MSAA
  HDR: disabled (performance)
  Renderer: 2D Renderer
  Post Processing: enabled (for bloom and vignette)

Post Processing Stack:
  Bloom: Threshold 0.9, Intensity 0.3, Scatter 0.7 (subtle ink-glow on spells)
  Vignette: Intensity 0.25, Smoothness 0.5 (parchment edge darkening)
  Color Adjustments: Saturation -15 (desaturated ink-wash look)
```

### 9.2 Custom Shaders

**9.2.1 Ink Spread Shader** (`InkSpread.shader`)
- Used on spell VFX and hit decals
- Properties: `_NoiseTex`, `_SpreadAmount` (0→1), `_InkColor`
- Algorithm: UV offset by noise texture × `_SpreadAmount`; mask edges with step function to create irregular, organic bleed edge
- Animate `_SpreadAmount` from 0→1 over 0.3s on spawn

**9.2.2 Parchment Background Shader** (`Parchment.shader`)
- Screen-space UV; adds paper-grain noise over base color
- Properties: `_GrainTex`, `_GrainStrength` (0.05), `_BaseColor`
- Used on all panel backgrounds and HUD

**9.2.3 Sprite Hit Flash** (`HitFlash.shader`)
- Described in Section 6.5

**9.2.4 Ink Trail Shader** (`InkTrail.shader`)
- Used on player TrailRenderer during dash and gesture drawing
- Tapers width via custom vertex shader using UV.x as taper parameter
- Brush-stroke texture applied along trail UV

### 9.3 Particle Systems

**Hit Splatter (OnEnemyHit):**
- 8–12 particles, ink-black color, spread 120° cone in knockback direction
- Lifetime: 0.3–0.5s; use GPU Instancing
- On death: 20–30 particles, full sphere, larger scale

**Ink Decal (Ground Stain):**
- On significant hits/deaths, spawn a Decal prefab on the ground Tilemap layer
- Use `SpriteRenderer` with `DrawMode: Sliced` + `InkSpread.shader`
- Decal persists for duration of current room, then fades over 1s
- Max 16 simultaneous decals per room (cull oldest)

**Spell VFX Prefabs:**
- Each spell has a dedicated VFX prefab (see SpellData)
- All spell VFX must complete within 0.8s
- No spell VFX may exceed 30 simultaneous particles on mid-range hardware

---

## 10. Audio

### 10.1 Audio Categories (AudioMixer Groups)

```
Master
├── BGM     (loop music per floor)
├── SFX
│   ├── Combat  (attacks, hits, death)
│   ├── Spells  (cast, impact, ambient)
│   └── UI      (button clicks, transitions)
└── Ambience    (room ambient loops)
```

### 10.2 Required Audio Assets

| ID | Event | Type | Notes |
|---|---|---|---|
| A01 | Player attack swing | SFX | Brush-on-paper swish |
| A02 | Enemy hit | SFX | Ink splat, pitched per enemy type |
| A03 | Player takes damage | SFX | Cloth tear + ink drop |
| A04 | Player death | SFX | Ink pouring out |
| A05 | Spell: Circle cast | SFX | Resonant bell + ink whoosh |
| A06 | Spell: Line cast | SFX | Ink brush slash |
| A07 | Spell: Zigzag cast | SFX | Crackling ink chain |
| A08 | Dash | SFX | Air rush + brief paper slide |
| A09 | Room locked | SFX | Door seal + low drum |
| A10 | Room cleared | SFX | Gentle bell chord |
| A11 | Gesture recognized | SFX | Soft ink-drop confirmation |
| A12 | Gesture failed | SFX | Paper crumple |
| A13 | Buff selected | SFX | Warm resonant tone |
| BGM01 | Floor 1 BGM | Music | Erhu + guqin, moderate tempo |
| BGM02 | Boss BGM | Music | Percussion-heavy, intense |
| BGM03 | Main Menu BGM | Music | Ambient, guzheng, calm |

---

## 11. Data Architecture

### 11.1 Runtime Data Flow

```
ScriptableObjects (design-time) ──► SpellFactory / BuffFactory ──► Runtime instances
PlayerPrefs / JSON (save data)  ──► SaveManager ──► GameManager state
EventBus (pub/sub)              ──► All systems subscribe to relevant events
```

### 11.2 Save Data Schema

```json
{
  "version": 1,
  "runHistory": [
    {
      "date": "2026-06-11T12:00:00Z",
      "floorsCleared": 2,
      "enemiesKilled": 34,
      "spellsCast": 15,
      "buffsCollected": ["B01", "B05"],
      "survived": false
    }
  ],
  "codexUnlocked": {
    "enemies": ["slime", "brushKnight"],
    "spells": ["circle", "line"],
    "buffs": ["B01", "B03", "B05"]
  },
  "settings": {
    "bgmVolume": 0.8,
    "sfxVolume": 1.0,
    "haptic": true,
    "language": "zh"
  }
}
```

Save file location: `Application.persistentDataPath/save.json`

### 11.3 EventBus Events

```csharp
// All events the EventBus must support:
public static event Action<float, Vector2> OnPlayerDamaged;   // amount, position
public static event Action OnPlayerDied;
public static event Action<EnemyBase> OnEnemyKilled;
public static event Action OnAllEnemiesKilled;
public static event Action<ShapeType> OnSpellCast;
public static event Action<BuffBase> OnBuffApplied;
public static event Action OnRoomEntered;
public static event Action OnRoomCleared;
public static event Action<int> OnFloorChanged;               // new floor number
```

---

## 12. Performance Requirements

### 12.1 Targets

| Metric | Target | Minimum |
|---|---|---|
| Frame Rate | 60 FPS stable | 45 FPS |
| Memory (RAM) | < 400 MB | < 600 MB |
| Load Time (first room) | < 3s on mid-range | < 6s |
| APK Size | < 150 MB | < 250 MB |
| Battery drain | < 8% per hour | < 12% per hour |

### 12.2 Optimization Rules

- All enemy and VFX prefabs must use Object Pooling (minimum pool size: 10 per type)
- Sprite atlases: 2048×2048 max, separate atlases per category (UI, enemies, spells)
- No runtime `FindObjectOfType` or `GetComponent` calls in `Update()`; cache all references in `Awake()`
- Physics: enemies use `Collider2D` with discrete collision detection; player uses Continuous
- UI: all HUD elements on a single Canvas; Reward/Pause screens on separate canvases (deactivated when not in use)
- Addressables: pre-warm next room during current room play (async background load)
- Textures: all sprites compressed with `ASTC 6x6` on Android

---

## 13. Implementation Milestones

Work through phases in order. Do not start a new phase until the previous one is verified working.

### Phase 0 — Project Skeleton
- [ ] Unity project created with URP 2D, Input System, TextMeshPro
- [ ] Folder structure as defined in Section 2.2
- [ ] `MonoSingleton<T>` base class
- [ ] `EventBus` static class with all events from Section 11.3
- [ ] Basic `GameManager` state machine (MainMenu → InRun → RunEnd)
- [ ] `SceneLoader` with async loading + ink-wipe transition coroutine

### Phase 1 — Player Controller
- [ ] `PlayerController` with 8-directional Rigidbody2D movement
- [ ] Floating virtual joystick (invisible until touched)
- [ ] Physics-based Dash with i-frames and afterimage trail
- [ ] Basic melee attack with hitbox
- [ ] `InkResource` component (consume, add, regen)
- [ ] `CameraShake` (Perlin noise)
- [ ] **Verify:** Player moves, dashes, attacks; ink bar updates correctly

### Phase 2 — Gesture System
- [ ] `GestureInputManager` (touch capture, Gaussian smooth)
- [ ] `ShapeRecognizer` (Circle, Line, Zigzag)
- [ ] TrailRenderer ink drawing in gesture zone
- [ ] Console + on-screen debug output of recognized shape
- [ ] `SpellData` ScriptableObjects for 3 base spells
- [ ] `SpellCaster` dispatches correct spell on recognition
- [ ] Gesture zone UI with recognition result display
- [ ] **Verify:** All 3 shapes recognized reliably; spells cast with correct ink cost

### Phase 3 — Combat & Enemies
- [ ] `IDamageable` interface implementation on Player and Enemy
- [ ] `TimeManager` hitstop (all hit type presets)
- [ ] `HitFlash` shader + animation on all damageable entities
- [ ] Knockback force on `TakeDamage()`
- [ ] Haptic feedback on all combat events
- [ ] Floating damage numbers (TextMeshPro world-space)
- [ ] `EnemyBase` + `EnemyFSM` (Patrol, Chase, Attack, Hurt, Dead states)
- [ ] `EnemyManager` tracking alive count, firing `OnAllEnemiesKilled`
- [ ] **Verify:** Combat feels impactful; enemies die and unlock room

### Phase 4 — Roguelike Loop
- [ ] `RoomManager` with floor plan generation
- [ ] `RoomTrigger` (lock on enter, open on clear)
- [ ] 3 room templates (Combat, Treasure, Rest) as Addressable prefabs
- [ ] `RewardScreen` UI with `BuffBase` cards
- [ ] 10 concrete `BuffBase` ScriptableObjects (B01–B10)
- [ ] `BuffManager` applies buffs to player
- [ ] `SaveManager` writes/reads JSON save file
- [ ] Run End screen (death + victory)
- [ ] **Verify:** Full run loop: start → 3 rooms → floor boss → run end → save

### Phase 5 — Polish & UI
- [ ] All screens from Section 4 fully implemented
- [ ] All shaders from Section 9.2
- [ ] All particle systems from Section 9.3
- [ ] Post-processing stack configured
- [ ] All audio assets integrated with AudioMixer
- [ ] Settings screen functional (persisted to save)
- [ ] Codex screen with unlock logic
- [ ] Performance pass: object pooling, atlases, addressables pre-warming
- [ ] **Verify:** Hits 60 FPS on mid-range device; APK < 150 MB

---

*End of PRD — 《墨守 · Ink Guardian》v1.0*

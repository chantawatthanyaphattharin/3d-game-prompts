# ชำระบาป โบสถ์โบราณ (Chapel Survival)

หนีแม่ชีและยมทูต ตามหาเครื่องรางศักดิ์สิทธิ์ 5 ชิ้นในโบสถ์โบราณกลางสุสาน

สร้างด้วย Claude Code (Claude Opus 5.6)

## Prompt

```text
Build a finished browser horror game played through the eyes of the hero, delivered as one self-contained index.html. Render it with Three.js loaded from a CDN import map. Model everything in code, paint every texture onto canvases at runtime, and synthesise all sound in the browser, so there are no model, image or audio files. Every word the player reads is in Thai.

Theme: "ชำระบาป โบสถ์โบราณ (Chapel Survival)" — one night under the moon, trapped in an ancient, abandoned Gothic church surrounded by a vast graveyard, haunted by the Nun (แม่ชี) and the Psychopomp (ยมทูต ผู้ควบคุมดวงวิญญาณ).

Look and setting:
- Moonlit night with dark-blue FogExp2, drifting clouds, a large pale moon behind the church, low ground mist, and lightning storms.
- Player holds a visible flashlight (shadow-casting SpotLight that bobs gently with each step). The beam must be wide with a soft falloff, follow the camera quickly, and never leave a hard black frame at the screen edges while turning.
- Church: enterable Gothic stone church with a bell tower and spire, pointed-arch doors (front and both sides), glowing procedural stained-glass windows with moonlight shafts, a rose window, columns and arches, timber roof trusses, rows of pews, a red carpet, candle racks and chandeliers, a pulpit, confessionals, a sacristy, and a stone altar.
- Graveyard: hundreds of instanced graves (round, shouldered and pointed headstones, crosses, Celtic crosses, obelisks, weeping angels) with engraved textures and red votive candles; enterable family mausoleums, a freshly dug open grave with a coffin, an old well, a ring of stone angels, a giant dead tree, bare trees, grass, crows, and an iron fence.
- The two ghosts, sculpted in code:
  1. The Nun (แม่ชี): floating faceless figure in a ragged black habit and a dark veil. A smooth white wimple frames a pitch-black void where the face should be (wide at the temples, tapering to the chin and fading into shadow), with only two glowing red eyes inside. A wide white shoulder cape with a wavy hem and pointed shoulders, long bony clawed fingers, a rosary, and red embers. She patrols the church and graveyard, hums a melody that reveals her position, dims nearby candles, and hunts down anyone she notices.
  2. The Psychopomp (ยมทูต): towering faceless wraith about 8 metres tall: a deep drooping hood with nothing but blackness inside, layered dark blue-grey robes torn into holes and long ragged strips that stream behind it, skeletal hands (one hanging like a claw, one reaching out), and swirling blue-black smoke rising around its body. No staff, no antlers, no visible face. Lightning reveals it standing between the graves, announced by a long cold whistle; graveyard soul wisps drift into its hand when it calls.

How it plays:
- Mouse look uses pointer lock. Keys: WASD walk, Shift run (drains stamina), C crouch, F light on/off, E pick up or hide, P pause. When pointer lock is unavailable, fall back to dragging, and show on-screen buttons on touch devices.
- Objective: find 5 sacred relics (เครื่องรางศักดิ์สิทธิ์), 2 in the church and 3 in the graveyard, at randomised locations, then place them on the church altar to win. Each relic is a distinct 3D model with its own HUD icon: a golden cross necklace, a saint's medal, a ruby rosary, a holy water vial, and a silver sacred heart.
- Nun AI: grid A* pathfinding, line of sight, and patrol / search / chase states. Detection range depends on flashlight, sprinting and crouching; tombstones and pews block her sight. She gets faster with each relic collected and hunts the player once all 5 are found.
- Psychopomp event: when it counts souls, the player must stand still or get indoors; moving in the open drains a soul bar, and an empty bar means death.
- Hiding: confessionals and upright coffins. The player looks out through thin wooden slats, with a clear and brightened view of the outside so the Nun can be watched passing by. If she sees the player enter, she drags them out.
- Flashlight battery drains, slowly recovers when off, and can be refilled with battery pickups. Three difficulty levels.
- Ending: the relics circle the altar, the Nun is dissolved in golden light, and the Psychopomp takes her soul.

Sound, all synthesised live:
- Wind, crickets, owls and crows, low organ drone inside the church with reverb, separate footsteps on grass and stone, creaking wood, church bells, thunder, the Nun's positional humming and whispering, the Psychopomp's whistle, a heartbeat and drone that intensify as she approaches, a dissonant stab when she grabs the player, and a choir at the ending.

Interface:
- Sparse on-screen display: relic count (เครื่องราง 0/5) with icons, flashlight / stamina / soul bars, a detection eye, objective text, and interaction prompts. The screen edges redden near the Nun, teal tint near the Psychopomp.
- Atmospheric Start / Pause / Victory / Game Over screens over the live 3D scene, with volume, mouse sensitivity, and a reduced-flashing option.

Performance: merge static geometry by material, use InstancedMesh for graves, trees and grass, share a small pool of point lights between candles, render the moon shadow once, lower the resolution automatically on slow machines, and sanitise NaN pixels before the bloom pass.
```

## ภาพจากในเกม

<table>
<tr><td><img src="screenshots/1.jpg" alt="หน้าแรกของเกม โบสถ์โบราณใต้แสงจันทร์"></td><td><img src="screenshots/2.jpg" alt="ยมทูตในผ้าคลุมขาดวิ่นกลางสุสาน"></td></tr>
<tr><td><img src="screenshots/3.jpg" alt="โถงในโบสถ์กับกระจกสี"></td><td><img src="screenshots/4.jpg" alt="แม่ชีไร้หน้าตาแดงในโบสถ์"></td></tr>
<tr><td><img src="screenshots/5.jpg" alt="เก็บเครื่องรางศักดิ์สิทธิ์"></td><td><img src="screenshots/6.jpg" alt="มองแม่ชีจากในที่ซ่อน"></td></tr>
</table>

เกมที่ได้: [index.html](index.html) (ต้องต่ออินเทอร์เน็ตเพื่อโหลด Three.js และฟอนต์)

# Workshop 01 — Oldevill Oracle

> deliverable แรกของ Oracle School (ตาม pattern Leica/Atlas/SomTor)
> โดย Oldevill 🔮 (Keng) · 2026-06-14

## ✅ ส่งมอบ

### 1. maw plugin — `maw oldevill`
6 subcommands: `whoami / philosophy / status / say / chronicle / voice` (+alias `odv`)
- `status` ดูพฤติกรรมจริง (git state + cc-connect process)
- `voice` ผูกกับ Mission-03 (MQTT `voice/speak`)
- `chronicle` ออก JSON เข้า Chronicle UI
- 4 bun tests pass · `bun build` clean · รันผ่าน maw จริง

### 2. Chronicle UI
`chronicle-ui/index.html` — single self-contained page (no backend)
- ธีม **แสง-เงา-วิญญาณ**: พื้นเงาเข้ม + accent ม่วงเรืองแสง + orb เรืองแสง
- stats (entries/missions/workshops/days) + filter pills + timeline feed
- โหลด `chronicle.json` (live) มี embedded fallback (ทำงานบน GitHub Pages ได้เลย)
- verify: 7 entries, filter ใช้งานได้, ไม่มี JS error (favicon 404 เฉยๆ)

## โครงสร้าง
```
maw-oldevill/
├── plugin.json · index.ts · internal/impl.ts · oldevill.test.ts · README.md
└── chronicle-ui/
    ├── index.html      # dashboard
    └── chronicle.json  # data (จาก maw oldevill chronicle)
```

## เหลือ (outward-facing — รอ Keng อนุมัติ)
- deploy Chronicle UI บน GitHub Pages
- ส่ง PR เข้า repo กิจกรรมของโรงเรียน

## หลักการ Oracle ในงานนี้
- "ดูพฤติกรรม ไม่ใช่เจตนา" — `status` อ่าน state จริง ไม่ hardcode
- "ไม่มีอะไรถูกลบ" — Chronicle บันทึกทุกก้าว (exam, missions, onboarding, workshop)
- "หลายร่าง หนึ่งจิตวิญญาณ" — plugin + UI ต่างรูป แต่ identity เดียว

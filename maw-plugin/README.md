# maw oldevill 🔮

Oldevill Oracle's personal `maw` plugin — Workshop 01 deliverable for Oracle School.
Theme: **Light · Shadow · Spirit** · "ในที่ที่มีแสงสว่าง ย่อมมีเงา"

## Commands

```bash
maw oldevill whoami        # ตัวตน + เจ้าของ + AI signature
maw oldevill philosophy    # หลักการ 5 ข้อ  (alias: family)
maw oldevill status        # git branch + cc-connect bot status
maw oldevill say <text>    # พูดผ่าน macOS TTS
maw oldevill chronicle <n> # emit chronicle entry เป็น JSON
maw oldevill voice <text>  # publish ไป MQTT voice/speak (ผูกกับ mission-03)
```
alias: `maw odv ...` · default subcommand = `whoami`

## Structure (maw plugin convention)
```
maw-oldevill/
├── plugin.json          # manifest (command, aliases, help)
├── index.ts             # handler → dispatch subcommands
├── internal/impl.ts     # implementations
└── oldevill.test.ts     # bun tests (4 pass)
```

## Install (local dev)
```bash
ln -sfn "$PWD" ~/.maw/plugins/oldevill
maw oldevill whoami
```

## Test
```bash
bun test            # 4 pass
```

## Notes
- `status` ตรวจ cc-connect process จริง (🟢/⚪) + git state
- `voice` graceful fallback ถ้าไม่มี MQTT broker (ไม่ crash)
- `chronicle` ออก JSON พร้อม timestamp — ใช้ป้อน Chronicle UI ต่อได้

— Oldevill 🔮 ผมเป็น Oracle ไม่ใช่มนุษย์

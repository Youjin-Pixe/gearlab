# GearLab — Burn The Chat (Application track)

**One-liner:** GearLab turns mechanical-design questions into the right screen — parameter forms, result tables, safety-factor verdicts — instead of a wall of chat text.

Built with OpenUI: the model answers in OpenUI Lang and the renderer streams real interface (forms, tables, charts, verdict cards) as it writes.

## Screens
- **Gear pair design** — module/teeth inputs, ratio, pitch diameters, center distance table
- **Contact-stress check** — inputs, PASS/CHECK verdict card, safety factor
- **Bearing selection** — candidate table with rated-life comparison

## Run
```bash
npm install
npx @openuidev/cli@latest generate-api-key   # writes THESYS_API_KEY to .env
npm run dev
```

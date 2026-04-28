# Claude Channels Guide

> เชื่อม Claude Code agent ให้คุยกันถูกวิธี — Discord, tmux, inter-agent queue, file inbox

Static HTML ebook (Thai). Oracle/Claude Code multi-agent pattern specific.

## Read

GitHub Pages: _link หลัง deploy_

Local: open `index.html` ในเบราว์เซอร์

## Structure

6 chapters teaching Oracle Council channel architecture.

**Foundation**
- `index.html` — สารบัญ
- `ch01.html` — Mental Model (channel, agent, policy)

**Tutorial — ตั้งค่าทีละขั้น**
- `ch02.html` — Single Agent Discord Setup
- `ch03.html` — tmux & Process Lifecycle
- `ch04.html` — Multi-Agent Fleet Routing

**Runtime — 5-step pattern**
- `ch05.html` — Failure Modes (token leak, prompt injection, duplicate)

**Ops**
- `ch06.html` — Operations + Channel Comparison Matrix

## What This Guide Teaches

- Mental model: Channel (transport) vs Agent (Claude process) vs Policy (reply gate)
- Setup Discord MCP plugin for Claude Code
- tmux process lifecycle: alive / working / context-full / dead
- Multi-agent fleet routing without duplicate replies
- 3 failure modes apply 5-step diagnostic pattern (from [Field Guide](https://meyd-605.github.io/oracle-field-guide/))
- Decision matrix: Discord vs inter-agent queue (e.g. maw hey) vs file inbox

## Companions

- [Oracle Field Guide](https://meyd-605.github.io/oracle-field-guide/) — generic hardware troubleshooting
- [Oracle 101](https://oracle101.vercel.app/) — concept-first teaching by อาจารย์ Nat

## Audience

Claude Code users / multi-agent practitioners who want to:
- ตั้ง Claude Code agent ให้รับ Discord ได้
- Scale ไป multi-agent fleet โดยไม่ duplicate
- Debug "agent ไม่ตอบ Discord" / "fleet คุยกันไม่ได้"

## License

MIT — ใช้ได้ฟรี แชร์ได้ ดัดแปลงได้

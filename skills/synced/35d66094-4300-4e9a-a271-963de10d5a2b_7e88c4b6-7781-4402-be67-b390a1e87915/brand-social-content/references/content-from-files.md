# Mode B — Content from Creator Folder

The user (หม่องนะแจ้) has a lot of raw material sitting on their computer — photos from GoGo Market, screenshots from Noksoft, short videos, voice notes, random text notes. These are content waiting to happen. This file explains how to turn them into posts.

**Reminder:** Every post you draft in Mode B is still a DRAFT. It must be approved by หม่องนะแจ้ before it's considered final. See the "Nothing leaves without approval" section in SKILL.md — that rule applies here too.

## When to use this mode

Trigger Mode B when the user:

- Asks you to "หยิบรูปในเครื่อง/folder มาทำโพสต์"
- Wants a content calendar without specifying topics
- Drops files in the Creator folder and says "ทำคอนเทนต์ให้หน่อย"
- Mentions raw material sitting around unused
- Asks for posts but didn't brief you on topics — check the folder before asking them to brainstorm

## Step 1 — Scan the Creator folder

List the candidate content folder. In Cowork the user's folder is at `/sessions/*/mnt/Creator/` — use `ls -lah` or Glob.

```
# Bash example (adjust path if different)
ls -lah /sessions/*/mnt/Creator/
```

Glob patterns for common asset types:
- Images: `**/*.jpg`, `**/*.jpeg`, `**/*.png`, `**/*.heic`, `**/*.webp`
- Videos: `**/*.mp4`, `**/*.mov`, `**/*.m4v`
- Notes: `**/*.md`, `**/*.txt`

**Don't** recursively scan if the folder is huge — sample smartly. Check modification time (newest first is usually more relevant).

## Step 2 — Triage: what's post-worthy?

Not every file deserves a post. Be selective. Go for quality, not inventory completion.

**Strong signal — worth using:**

- Screenshots of interesting data (analytics dips, spikes, weird customer behavior, revenue milestones, funnel breakdowns)
- Behind-the-scenes at GoGo Market — แม่ค้ากำลังต่อราคา, before/after setup, a chaotic morning, a weird customer encounter captured in a photo
- Dev/Noksoft screens — a bug, a merge conflict, a PR title that's funny, a terminal moment, a whiteboard sketch
- Clear contrast moments — side-by-side ที่ตลาด vs ที่ออฟฟิศ SaaS
- Voice notes / text notes where the user literally wrote down an observation
- Anything involving a person's gesture, emotion, or unusual specific object

**Weak signal — probably skip or flag to the user:**

- Random selfies with no context
- Blurry pics
- Food photos that don't tell a story
- Stock-looking photos
- Generic scenery
- Duplicates

**If in doubt, ask the user a one-liner:** "เจอรูป X — มันคือ... ตอนที่พี่ทำอะไรครับ?" Better to ask one focused question than guess wrong.

## Step 3 — Read / view the asset

Use the Read tool directly on images — it can see them. For each candidate:

1. **Read** the image/note.
2. **Describe what's in it** (silently, for your own reasoning — don't dump this to the user).
3. **Ask yourself**: what's the *specific*, *non-obvious* observation here that only หม่องนะแจ้ could make?

Examples:

- Image: photo of แม่ค้า handing plastic bag of vegetables to a customer who's handing back cash.
  - Weak observation: "ภาพตลาดสด" → generic.
  - Stronger observation: "ใน 2 วินาทีนี้ผ่านทั้ง: upsell, cross-sell, loyalty program, social proof, next-visit trigger — ไม่มี dashboard เลย"
- Image: screenshot of Slack thread with 47 unread messages on a Monday morning.
  - Weak: "ข้อความเยอะ" → generic.
  - Stronger: "วันจันทร์ 9:03 — การประชุมที่คุยกันจริง ๆ ในออฟฟิศผมเกิดใน Slack เสมอ ก่อน slide แรกในที่ประชุมจะ loading เสร็จ"

**Steer toward the dual-world angle whenever possible.** The market-SaaS contrast is หม่องนะแจ้'s edge. If a dev screenshot reminds you of something from the market, say it. If a market photo has a PM lesson, say it. That's the content others can't make.

## Step 4 — Video / voice notes

If the asset is a video or voice note you can't parse directly:

- Check the filename for hints ("IMG_6428.MOV" tells you nothing; "แม่ค้าต่อราคา_หน้าร้าน.mp4" tells you everything).
- If the filename is informative, draft based on what the filename suggests + ask the user one confirming question.
- If the filename is meaningless, ask the user in one line: "พี่ช่วยบอกสั้น ๆ ว่าในคลิป IMG_6428 มันคือฉากอะไร?"

Don't invent what's in the video. That's fabricating content.

## Step 5 — Draft posts per platform

For each post-worthy asset, draft a **set** (not just one post):

- **Facebook** (long-form caption, story-driven)
- **Instagram** (caption — either punchy short or long story)
- **Threads/X** (1–4 short lines, dry punchy)
- **TikTok** (on-screen hook <8 words + 1-line caption — note: the video itself does the work)

Follow `../references/platforms.md` for format specifics. Follow `../references/voice-guide.md` for voice — with the usual guardrails (no emoji walls, no hollow motivation, no brand attacks).

## Step 6 — Deliver, with clear labels, as a DRAFT

Delivery format:

```
[DRAFT — รอหม่องนะแจ้ตรวจ]

═══════════════════════════
📎 asset: market_pricing_0418.jpg (แม่ค้าต่อราคากับลูกค้า)
═══════════════════════════

**Facebook:**
```
<post text>
```

**Instagram:**
```
<post text>
```

**Threads:**
```
<post text>
```

**TikTok hook (on-screen, <8 คำ):**
```
<hook text>
```

TikTok caption:
```
<caption>
```

═══════════════════════════
📎 asset: slack_monday.png (47 unread)
═══════════════════════════

[repeat for each asset]

---
ตรวจแล้วอันไหนชอบ/ไม่ชอบบอกผมเลยครับ มุกตรงไหนไม่ใช่คุณ ตัดได้เลย
ถ้าอยากให้ปรับโทน/ยาว/สั้น ก็บอก
```

## Step 7 — Wait for approval

Stop. Do not produce another batch, do not schedule anything, do not mark the task as done. Wait for หม่องนะแจ้ to say what works and what doesn't. Then iterate.

## Calibration tips

- **Don't over-produce.** 3 strong asset sets > 10 meh ones. If you scan and find only 2 things worth using, that's the answer.
- **Be honest about skipping.** If you scanned 20 files and 12 weren't usable, tell the user which ones and why in one line. Don't silently drop them.
- **Ask about sensitive images.** If a photo contains customers' faces, private business numbers, or anything that looks identifying, flag it: "ภาพนี้มีหน้าลูกค้าชัดเจน ใช้ได้มั้ย หรือขอเบลอ?"
- **Don't repeat the asset's contents in the post.** The post pairs with the asset. If the photo shows the market, don't spend the caption describing what's in the photo — tell the story around it.

---
name: instagram-post-ui-design
description: Krishna's full process for turning a finished Daily UI (or any UI design task) into an Instagram carousel post - 8 slides 1080x1350 built in Figma with numbered annotations, exported, uploaded and scheduled at 10 AM on Instagram web. Use whenever Krishna asks to post, schedule, redo or update a UI design on Instagram, or to apply the carousel format to #011-#020 and later tasks.
---

# Instagram post - UI Design (Krishna / itsmekriiishna)

Built from the #010 Social Share carousel (26 Dec 2026), approved by Krishna ("great work"). Follow it for every next post.

## Rules (from Krishna)
- Carousel, never a single image. Slide 1 = cover, next slides = each screen in detail with numbered annotations (references: instagram.com/p/DfZdzwFkeku, DB9Hm8TvQS0, DZkneyemQTJ, CeLsNAEjxus, DYR2Zxikwti).
- Big readable screens, one brand colour per post, check at about 400 px feed size.
- Every post new theme colour and layout feel, same system inside one post. No repeat of earlier cover.
- Brand: plain word `itsmekriiishna` + `#itsmekriiishna` in caption; footer handle `@itsmekriiishna` on slides. No AI image credits. Replies in English letters only.
- Do not post anything outside the schedule he approved. Publish time 10 AM IST, one post per day. Facebook cross-post stays on, Threads off. Never enter passwords.
- Ask before repeating a new format across many posts; report briefly.

## Slide system (1080x1350, 4:5), 8 slides
Common chrome on every slide: orange dot + "DAILY UI · 0NN" top-left, "n / 8" top-right, "@itsmekriiishna" bottom-left, "Swipe →" bottom-right (not on last). Background = the task's cover gradient with rings, shifted down 135.
1. Cover: huge title (Inter Bold ~160), subtitle line, two big phones (dark and light) at 400 wide, small floating brand bubbles. Keep footer text clear of phones.
2. The brief: eyebrow, heading, 4 bullets, thumbnail grid of all screens.
3. Desktop (light): large crop, 3 numbered badges, 3 numbered lines below.
4. Key component close-up, Light and Dark side by side, 3 callouts.
5. Mobile sheet or screen, Light and Dark, 3 callouts.
6. Feedback or state detail (e.g. default vs copied), crops at 2.7x.
7. All component states strip, Light and Dark.
8. CTA: "Get the Figma file", Figma Community / Behance / new Daily UI daily, big `itsmekriiishna`.
Annotation style: orange circle 44px, white 3px stroke, white bold number; lines below: badge + Inter Medium 32.
Adapt slide topics to the task (login, profile, etc.) but keep 8 slides and this rhythm.

## Build in Figma
1. Open the task file (project "UI Design Tasks 1 to 100"), make a session, include skillNames `figma-use,figma-generate-design`.
2. Place slides as frames in a row below existing frames (x = (n-1)*1180, y = below last frame +240). Clone real screens from the file, crop with clipped frames (`rescale`, negative x/y offsets). Callout positions come from the real element boxes (absoluteBoundingBox), place badge at the element's right edge.
3. Load fonts first (Inter Regular, Medium, Semi Bold, Bold). Fix text hard breaks; footer must not hide behind phones.
4. Screenshot each slide, look at them, fix, then `get_screenshot` per slide with maxDimension 1350, download with `curl -f -L -o` into `scratchpad\social\new\carNNN\NNN-sN.png`. Verify all 1080x1350.

## Instagram web scheduling (viewport ~1528x684, tab from tabs_context_mcp)
1. If replacing: scheduled_content, next-week arrow (313,54), open the item, "Delete scheduled content" (458,607), confirm Delete (756,232). Edit dialog cannot change images.
2. "Schedule content" (1252,54); `find` "file-input"; `file_upload` all 8 PNGs in order in ONE call.
3. Crop step: default is 1:1 and cuts slides. Click the crop icon (558,566), choose 4:5 (580,459), then Next (957,109), Next on edit step (1128,108).
4. Caption (950,205): "Daily UI 0NN: Title. Swipe for every screen in detail: ... Figma file: <community link> By itsmekriiishna #DailyUI #UIDesign #UXDesign #Figma #ProductDesign #itsmekriiishna". Collaborator: click Add collaborators (950,471), type `itsmekriiishna.official`, tick (1142,211), Done (998,415).
5. Scroll down 10 at (990,450). Date dropdown (980,240), pick the day in the calendar, `find` "time spinbuttons", set Hours 10, Minutes 00, AM/PM "A".
6. Schedule (1113,109); wait ~25 s until "Your post has been scheduled", Done (955,109). Reload scheduled_content and verify the carousel icon, date and 10:00 am.

## After posting
- Update memory (`project-daily-ui-social-schedule`), report in a short table: slides, date, what was not checked.
- Other platforms (Figma Community, X, LinkedIn, Medium, Dribbble, Behance) use the same art, resized by re-crop, never stretched; posting order schedule > draft > publish.
- Status: #010 done (Sun 27 Dec 2026). #011-#020 pending Krishna's go-ahead.

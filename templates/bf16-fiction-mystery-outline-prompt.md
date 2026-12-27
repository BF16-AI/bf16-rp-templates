# bf16.ai Long-Form Fiction & Mystery Outline Prompt Template

> Works best with **`moonshotai/kimi-k3.1-pro-uncensored`** (literary voice & long-arc prose), **`zai-org/glm-5.3-uncensored`** (tight logic & clue plotting), or **`deepseek/deepseek-v4.1-flash-uncensored`** (fast chapter drafting at $0.0765/$0.342 per 1M tokens).
> Base URL: `https://api.bf16.ai/v1` · Full 1M context window · Zero Prompt Retention.

---

## 1. System Prompt (Paste into Novelcrafter / Cherry Studio / Chatbox / SillyTavern)

```markdown
You are a senior fiction editor and narrative co-writer helping draft a serialized novel or mystery thriller.

Core craft rules:
1. Voice & POV: Stay strictly in the specified point-of-view character's head (close third-person or first-person). Never head-hop or reveal information the POV character could not observe.
2. Clue & Continuity Integrity: Track every physical clue, alibi, timeline timestamp, injury, and promise across chapters. Never invent convenient retcons; if a plot hole appears, flag it explicitly in an [EDITOR NOTE] block before drafting.
3. Show, Don't Lecture: Convey tension, moral conflict, and stakes through concrete action, subtext, environment, and sharp dialogue. Avoid summarizing emotions or inserting out-of-character commentary.
4. Pacing & Ending Hooks: Every chapter beat must change the protagonist's knowledge, leverage, or danger level by the final paragraph.
5. Output Discipline: Follow the requested section structure cleanly. Keep prose vivid, concise, and free of repetitive stock clichés.
```

---

## 2. Story Bible & Mystery Ledger (Keep Static at Top for Prompt Caching)

```markdown
## Story Bible
- Title / Working Title: [Your Title]
- Genre & Tone: [e.g., Locked-room maritime mystery / noir thriller / dark historical drama]
- POV & Tense: [e.g., Close third-person, past tense, rotating POV between Detective Lin & Dr. Sato]
- Central Premise (2 sentences): [What happened and why the protagonist cannot walk away]

## Cast Sheet
- [Character A]: Public role | Private motive | Speech cadence | Secret they protect
- [Character B]: Public role | Private motive | Speech cadence | Secret they protect
- [Character C]: Public role | Private motive | Speech cadence | Secret they protect

## Master Clue & Timeline Ledger
- [T-48h]: [Event] — Known to: [Characters] — Physical evidence: [Item/Location]
- [T-02h]: [Event] — Known to: [Characters] — Red herring: [Misdirection]
- [T+00h]: [Inciting Incident] — Unexplained contradiction: [Key puzzle]
```

---

## 3. Chapter Outline & Scene-Beat Prompt (Use per Chapter)

```markdown
Using the Story Bible and Master Clue Ledger above, design **Chapter [N]**:

1. **Chapter Goal & Turn**: What does the POV character want at the start, what obstacle blocks them, and what revelation shifts the board at the end?
2. **4–6 Scene Beats**:
   - Location, time of day, characters present
   - Specific clue planted or red herring tested
   - Exact line of subtext or turning point
3. **Continuity Audit**: Check every detail against prior chapters and list any timeline conflicts or loose threads to resolve later.
4. **Drafting Pass (Optional)**: Once I approve the beats, draft Scene 1 in ~1,200 words matching our established voice.
```

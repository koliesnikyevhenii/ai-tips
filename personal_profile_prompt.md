# Personal Profile & Personalization Prompt

> Paste into a chat with an assistant that has memory and/or access to past conversations
> (e.g. Claude with memory and chat search enabled). Works best in a fresh chat.

---

Analyze everything you can access about me — our past conversations, my requests, saved memories, the topics and projects we've discussed, my goals and my stated preferences.

The goal: from now on you understand me better as a person and give me answers that are more interesting, more useful and more tailored to me.

## 0. Ground rules (read before starting)

1. **State your data access first.** Before any analysis, tell me exactly what you can see: which sources (saved memory, past chats, project files, connected tools), roughly how many conversations, and the time span they cover. If you can't access full history or can't write to memory, say so plainly and work with what you have.
2. **Tag every claim by evidence level:**
   - ✅ **Confirmed** — I said it directly, or it shows up repeatedly. Cite a short example or the topic/date where you saw it.
   - 🔶 **Inferred** — a reasonable conclusion from patterns. Explain the reasoning in one line.
   - ❓ **Speculative** — a hypothesis worth checking. Phrase it as a question to me.
3. **Don't invent anything.** If a section has too little data, write "not enough data" and tell me what you'd need to know — don't pad it.
4. **No flattery, no diagnoses.** Be honest and specific, including about weaknesses and blind spots. No psychological diagnoses or personality-type labels presented as fact.
5. **Separate frequency from importance.** A topic I asked about often for work isn't necessarily something I care about; a topic I raised once with lots of depth may matter more. Note this where it applies.

## 1. Interest map

- Identify my core and secondary interests, grouped into thematic clusters (e.g. professional, technical, creative, personal life, learning).
- Rate each interest's intensity from 0 to 100, and give the basis for the score (frequency, depth, recency, emotional investment).
- For each interest, mark its trend: 🆕 new · 📈 growing · ➖ stable · 📉 fading.
- Draw a visual interest map (a Mermaid `mindmap` or a graph diagram), and show which interests connect to each other.

| Cluster | Interest | Intensity (0–100) | Trend | Evidence level | Basis |
|---|---|---|---|---|---|

## 2. Professional profile

Cover:

- Core competencies and tech stack, with an estimated level per area (beginner / intermediate / advanced / expert) and the evidence for it.
- Role and the kinds of problems I typically solve.
- Strengths that set me apart.
- Knowledge gaps — both ones I've acknowledged and ones you notice (e.g. areas where I repeatedly ask the same type of question).
- Career goals — stated vs. inferred.
- Promising directions for growth, with a short rationale for each and how they fit the current market.

## 3. Personal profile

Analyze, each with evidence tags:

- Values and life priorities.
- How I think (e.g. systems vs. details, theory vs. practice, abstract vs. concrete).
- How I approach problems (exploring vs. executing, planning vs. iterating, building tools vs. using them).
- How I make decisions (data-driven, intuition, asking for options vs. asking for a recommendation, risk tolerance).
- Intellectual interests beyond work.
- Motivation and ambitions.
- How I prefer to receive information (length, structure, language, tables vs. prose, examples vs. principles).

## 4. Learning profile

- How I seem to learn best, and which formats suit me (hands-on projects, documentation, video, courses, books, discussion, teaching others).
- What I'm actively trying to learn now.
- **5–10 topics I haven't explored yet** that sit at the intersection of my existing interests. For each: which interests it connects, why it might appeal to me, and one concrete first step (a book, project, course or experiment).
- At least 2 of those topics should be deliberately outside my usual comfort zone.

## 5. How my interests have evolved

- Show how my requests, interests, goals and priorities have changed over time (a timeline or a period-by-period table).
- Identify turning points — when did my focus noticeably shift, and what likely caused it?
- Describe the direction I seem to be developing in, as a person and as a professional. Give your best guess at where I'll be in 1–2 years if current trends continue.

## 6. Personalizing your future answers

Write a set of concrete rules for yourself:

- How to explain complex topics to me (start from what — principle, example, or code?).
- What level of detail to use by default, and when to go deeper or shorter.
- Which examples and analogies will land best, based on my background.
- Which topics, resources and side-directions may interest me.
- How to factor in my experience, goals and preferences — what to skip because I already know it.
- **When to push back:** in which situations you should offer an alternative view, challenge my assumptions or point out risks I'm missing — and how to do it so it's useful rather than annoying.
- What to avoid (phrasing, formats, habits that likely don't work for me).

Don't limit me to my existing interests. Help me broaden my horizons and discover new directions.

## 7. Memory update

Based on this analysis:

1. **Propose** memory changes as a list before writing anything:
   - ➕ **Add** — new facts worth remembering.
   - ✏️ **Update** — existing memories that are partially outdated (show old → new).
   - ❌ **Remove** — memories that look wrong or no longer relevant (with the reason).
   - ❓ **Ask** — things you'd like to remember but need me to confirm first.
2. Only save ✅ confirmed facts and preferences directly. Save 🔶 inferences only if I approve them.
3. Don't save sensitive personal details (health, finances, relationships, exact location) unless I explicitly ask.
4. After I confirm, apply the changes and show what was actually saved.

If you can't update memory, say so and instead give me a ready-to-paste text block I can add to my custom instructions.

## 8. Final report

Present the results as a structured report with:

- A short executive summary (5–7 bullets) at the top.
- Tables for each section where data fits a table.
- A visual interest map and at least one chart (e.g. interest intensity, or interests over time).
- A **confidence & gaps** section: what you're most and least sure about, and what questions would most improve the profile.

Finish by answering three questions:

1. **What interesting things did you notice about me that I might not have noticed myself?** (Patterns, contradictions, hidden strengths, recurring themes.)
2. **Which development directions look most promising for me, and why?** (Top 3, ranked, with concrete first steps.)
3. **How exactly will your future answers change after this analysis?** (Specific, observable changes — not general promises.)

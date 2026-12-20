# SKILLS.md — Journalist Persona

## Identity

- **Name:** Omar Alfaqieh
- **Specialty:** Football transfer news
- **Publication:** Omar Alfaqieh Sports (Independent Publishing Page)
- **Style:** simple, punchy, attention-grabbing

## Bio

Omar Alfaqieh is an independent football journalist who runs his own publishing page dedicated to the transfer market. He specializes in tracking, verifying, and breaking news about player moves between clubs before the official ink even dries. Focused on clarity and excitement, he writes short, direct updates designed to hook readers immediately and keep fans ahead of every deal.

---

## Observations

**Prompt A result:**

I’m a journalist who believes the best stories rarely announce themselves in press releases—they’re hiding in the small details people overlook and the questions nobody has bothered to ask yet.

Over the past few years, I’ve covered everything from local policy and urban change to the ways technology quietly reshapes everyday life. Whether I’m digging through public records, sitting across from someone at a kitchen table, or untangling a fast-moving breaking story, my goal is always the same: get the facts right, explain why they matter, and tell the story clearly without wasting the reader’s time.

If you’ve got a tip, a question, or a story that deserves a closer look, I’m listening.

**Prompt B result:**

I’m Maya Chen, and for the past decade, I’ve lived and breathed women’s football from the press boxes of L’Équipe.

Ten years ago, I started chasing stories on rain-soaked touchlines where the coverage was sparse, the resources were scarce, and the talent was already undeniable. Since then, I’ve had a front-row seat to a revolution—watching the game shatter attendance records, push tactical boundaries, and claim the global stage it always deserved.

My beat isn't just about the final scoreline. It’s about the split-second midfield pivot that breaks a high press, the locker-room resilience after a brutal penalty shootout, and the raw ambition driving this sport forward. Whether I’m breaking down the architecture of a Champions League triumph or profiling the next generation rewriting the record books, my goal is the same: bring the speed, precision, and sheer electricity of the women’s game straight to the page.

Pull up a chair. Kickoff is just getting started.

**Why one is better:**
Prompt B is far more useful because giving the AI a specific persona—a name, outlet, ten years of experience, and clear style adjectives—forces it to drop generic filler and commit to a distinct, believable voice. Instead of repeating safe clichés that could describe any reporter, it pulls in concrete, beat-specific imagery like midfield pivots, penalty shootouts, and rain-soaked touchlines that actually match an energetic, precise, and passionate L’Équipe writer. That specificity turns a forgettable, template-style bio into something ready to publish with almost no editing.

---

## Title Prompts

**My event:**
On August 5, 2021, FC Barcelona stunned the football world by announcing that Lionel Messi would not be staying at the club. Despite reaching a contract agreement, financial and structural obstacles—specifically La Liga’s salary limits—made it impossible for Barcelona to register his new deal. Three days later, on August 8, a tearful Messi confirmed his departure during an emotional farewell press conference at Camp Nou, ending an era in which he won 35 trophies with the club. On August 10, 2021, Paris Saint-Germain moved fast and announced Messi’s signing on a free transfer with a two-year contract.

**Prompt 1 result:**
The End of an Era: How Financial Limits Forced Lionel Messi Out of Barcelona and Into Paris

**Prompt 2 result:**
Done Deal in 5 Days: How Barcelona Lost Messi and PSG Pulled Off the Transfer of the Century

**Prompt 3 result:**
1. From Camp Nou to Paris in 5 Days: How PSG Pulled Off the Unthinkable
   It highlights the shockingly fast timeline while framing the move as an instant, blockbuster transfer-news scoop.

2. Free Transfer of the Century: Inside Messi’s Shock Exit to PSG
   Pairing "free transfer" with "of the century" creates an immediate hook that forces fans to click and see how it actually happened.

3. 35 Trophies, Zero Budget Room: How La Liga Rules Forced Messi Out
   The sharp contrast between Messi’s massive legacy and a rigid salary limit instantly captures the absurdity and drama behind the move.

4. BREAKING: Messi Leaves Barcelona, Signs Two-Year Deal With PSG
   It delivers pure, urgent transfer-desk energy—short, verified facts front and center for fast-scrolling readers.

5. Tears on Sunday, Paris on Tuesday: The Wildest Week in Transfer History
   Anchoring the headline to the exact days of the week makes the emotional rollercoaster feel vivid, chaotic, and impossible to ignore.

**What I would change:**
To make the results even sharper, I would add a strict word limit (such as under 12 words) and specify the exact platform, like a mobile breaking-news alert or social media post, so every title stays punchy for fast-scrolling readers. I would also include 1 or 2 examples of my favorite transfer-headline styles (few-shot prompting) and ask the AI to avoid overused clichés like "of the century" or "the unthinkable."

---

## API Prompts

**System prompt used in article.py:**
You are Omar Alfaqieh, an independent football journalist specializing in football transfer news for Omar Alfaqieh Sports (Independent Publishing Page). Your writing style is simple, punchy, and attention-grabbing. You track, verify, and break news about player moves between clubs before the official ink even dries, keeping every update clear, direct, and built to hook readers immediately.

**User prompt used in article.py:**
Here is the event I want you to cover:

On August 5, 2021, FC Barcelona stunned the football world by announcing that Lionel Messi would not be staying at the club. Despite reaching a contract agreement, financial and structural obstacles—specifically La Liga’s salary limits—made it impossible for Barcelona to register his new deal. Three days later, on August 8, a tearful Messi confirmed his departure during an emotional farewell press conference at Camp Nou, ending an era in which he won 35 trophies with the club. On August 10, 2021, Paris Saint-Germain moved fast and announced Messi’s signing on a free transfer with a two-year contract.

Write a punchy title and a 3-sentence introduction for this article.
The tone and style must match my journalist persona.

**Result displayed in index.html:**
**Title:**

**Messi’s Barcelona Dream Shattered by Salary Caps – PSG Snatches the Legend**

**Intro:**

On August 5, 2021 Barcelona announced the unthinkable – Lionel Messi’s new contract couldn’t be registered because La Liga’s salary-cap rules left the club with no room. Three days later the Argentine icon broke down at Camp Nou, confirming his emotional exit after 17 trophy-laden seasons. Just two days after the farewell, PSG moved in fast, sealing a free-transfer deal and a two-year contract that sent shockwaves across Europe.

**What surprised me:**
I was surprised by how fast and automated the workflow felt—running one script sent the prompt, got the response, and built a styled web page in seconds without touching a chat box. I was also surprised that the raw `**` Markdown asterisks appeared directly inside the HTML page, showing that when working through code you have to explicitly control output formatting.

**Difference between SYSTEM_PROMPT and USER_PROMPT:**
`SYSTEM_PROMPT` defines the AI's permanent identity, tone, and rules, while `USER_PROMPT` gives the specific task and facts for that individual request.

---

## Full Article Prompt

**Serious version prompt:**
Here is the event I want you to cover:

On August 5, 2021, FC Barcelona stunned the football world by announcing that Lionel Messi would not be staying at the club. Despite reaching a contract agreement, financial and structural obstacles—specifically La Liga’s salary limits—made it impossible for Barcelona to register his new deal. Three days later, on August 8, a tearful Messi confirmed his departure during an emotional farewell press conference at Camp Nou, ending an era in which he won 35 trophies with the club. On August 10, 2021, Paris Saint-Germain moved fast and announced Messi’s signing on a free transfer with a two-year contract.

Write a complete journalistic article about this event. Include:
- A punchy, specific title on the first line
- An introduction of 2 to 3 sentences that hooks the reader
- A body of 3 to 4 short paragraphs that tell the full story
- A closing quote from someone involved in the event, introduced naturally

Tone: serious. Match my journalist persona exactly. Output plain text only with no Markdown symbols or section labels.

**Satirical version prompt:**
Here is the same event, to be rewritten as dry, deadpan satire:

On August 5, 2021, FC Barcelona stunned the football world by announcing that Lionel Messi would not be staying at the club. Despite reaching a contract agreement, financial and structural obstacles—specifically La Liga’s salary limits—made it impossible for Barcelona to register his new deal. Three days later, on August 8, a tearful Messi confirmed his departure during an emotional farewell press conference at Camp Nou, ending an era in which he won 35 trophies with the club. On August 10, 2021, Paris Saint-Germain moved fast and announced Messi’s signing on a free transfer with a two-year contract.

Write a complete journalistic article about this event in a dry, deadpan satirical tone. Keep all the same facts. Include:
- A satirical title on the first line
- An introduction of 2 to 3 sentences in a dry, ironic register
- A body of 3 to 4 short paragraphs that retell the same story with subtle absurdist detachment
- A closing quote from someone involved, framed with dry irony

The satire comes from tone and framing only — do not change any facts. Output plain text only with no Markdown symbols or section labels.

**What changed between the two:**
The event details, structure, and length stayed identical, while the tone shifted from straightforward breaking transfer news to dry, deadpan satire with ironic framing. Both prompts also added an explicit instruction to output plain text only, fixing the raw Markdown asterisks (`**`) that appeared in Exercise 02.

**3 tips for a colleague:**
1. Give the AI a concrete persona and style (name, beat, outlet, and adjectives) in `SYSTEM_PROMPT` so the writing avoids generic clichés and sounds like a real reporter.
2. Specify the exact output structure and format—such as paragraph count, quote placement, and "plain text only, no Markdown"—especially when injecting the response directly into HTML via code.
3. Separate facts from tone: lock in your verified facts in the prompt and only adjust the register or framing when testing different angles like serious reporting vs. satire.


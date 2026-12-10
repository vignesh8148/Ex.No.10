# Ex.No.10 Content Creation (Reports, Articles, Case Studies, etc.) Using Prompt Patterns

### Date: 09-12-2026
### Reg. No.: 212224230114
## Aim
To show how different prompt patterns (query decomposition, decision making, answer engineering, fact check list, tail generation, menu actions and semantic filter) can be used to create content such as articles and stories with ChatGPT, and how the structure of the prompt changes the coherence, structure and quality of the result.

## AI Tool Used
ChatGPT

## Scenarios selected
1. **Artificial Intelligence Impact on Healthcare** (informative article / report)
2. **Creative Writing: Sci-Fi Short Story**

I picked one factual and one creative scenario so I could see how the patterns behave on different kinds of content.

## Prompt patterns used

| Pattern | What it does | Used in |
|---|---|---|
| Query Decomposition | Break a big request into smaller parts | Scenario 1 |
| Answer Engineering | Tell the model exactly how to format the answer | Scenario 1 |
| Fact Check List | Ask the model to list the facts that need verifying | Scenario 1 |
| Semantic Filter | Control tone, style and what to avoid | Both |
| Decision Making | Let the model choose between options and justify it | Scenario 2 |
| Menu Actions | Give options for what to do next and pick one | Scenario 2 |
| Tail Generation | Extend the content logically, with a closing hook | Scenario 2 |

---

# SCENARIO 1: Artificial Intelligence Impact on Healthcare

## Version 1: First draft (simple prompt)
**Prompt**
> Write an article on the impact of AI on healthcare.

**Output (first draft)**
> Artificial intelligence is changing healthcare in many ways. It helps doctors diagnose diseases, makes treatment faster and improves patient care. Hospitals are using AI for many tasks. However, there are also some challenges like privacy and cost. In the future, AI will play an even bigger role in healthcare.

**Evaluation:** Correct, but generic and short. There are no examples, no structure and no depth. It could be about any technology.

---

## Version 2: Query Decomposition + Answer Engineering
**Prompt**
> I want an article on the impact of AI on healthcare for college students. Break it into these parts and answer each one separately:
> 1. Where is AI used in healthcare today (diagnosis, drug discovery, administration, patient monitoring)?
> 2. What benefits does it bring?
> 3. What are the risks and challenges?
> 4. What might happen in the next 5 to 10 years?
>
> Format: a title, a 2-line introduction, one heading per part with 3 to 4 sentences each, and a 2-line conclusion. Total about 350 words.

**Output (refined draft)**
> **How AI Is Changing Healthcare**
> AI is moving from research labs into hospitals and clinics. Here is where it matters and what to watch out for.
>
> **1. Where AI is used today**
> AI tools help read medical images such as X-rays and retinal scans, flagging possible problems for doctors to review. In drug discovery, models help screen possible compounds faster. Hospitals use AI to handle paperwork, scheduling and note-taking, and wearable devices use it to watch heart rate and sleep patterns.
>
> **2. Benefits**
> The main gains are speed and reach. Doctors get a second opinion on scans, routine paperwork shrinks, and people in places with few specialists can get basic screening. Early warnings from wearables can push people to see a doctor sooner.
>
> **3. Risks and challenges**
> Models trained on limited data can work worse for some groups of people. Health data is sensitive, so privacy and security matter a lot. AI can also be confidently wrong, so a human must stay responsible for decisions.
>
> **4. The next 5 to 10 years**
> Expect more AI inside everyday tools: automatic notes, personalised follow-ups and better remote monitoring. Rules about safety, approval and accountability will have to catch up.
>
> **Conclusion**
> AI is best seen as an assistant to doctors, not a replacement. Its value will depend on good data, clear rules and human oversight.

**Evaluation:** Much better structure and coverage. Each question got its own section, so nothing was skipped. The tone is still a bit flat.

---

## Version 3: Fact Check List + Semantic Filter
**Prompt**
> Rewrite the article above for first-year college students. Tone: friendly and easy to follow, not too technical. Avoid hype words like "revolutionary" and do not invent statistics. After the article, add a "Fact Check List" with every claim that should be verified before publishing and what kind of source would confirm it.

**Output (extra section)**
> **Fact Check List**
> - AI helps read X-rays and retinal scans → check peer-reviewed studies or regulator approvals for specific tools
> - AI speeds up drug candidate screening → check pharma company reports or journal reviews
> - AI can perform worse on groups missing from training data → check published bias studies in medical AI
> - Wearables can detect irregular heart rhythm → check the device maker's clinical validation
> - AI-generated medical notes reduce paperwork → check hospital pilot reports

**Evaluation:** The tone became more natural, and the fact check list made me realise the draft had no numbers (which is safer, since I asked the model not to invent statistics). I still had to verify the claims manually.

---

## Final version (Scenario 1)

> **AI in Healthcare: A Helpful Assistant, Not a Replacement**
>
> If you have ever used a phone app to track your sleep or steps, you have already touched a small piece of AI in healthcare. Behind the scenes, hospitals and researchers are using the same idea on a much bigger scale.
>
> **Where it is used today.** AI programs help doctors read scans like X-rays and eye images by pointing out areas that look unusual. Researchers use them to narrow down which chemical compounds might become medicines, and hospitals use them to cut down on paperwork such as writing notes. Wearable devices also use AI to keep an eye on heart rate and sleep.
>
> **Why it helps.** It saves time and widens access. A doctor in a small town can get extra support from a tool trained on thousands of cases, and early alerts from a smartwatch may push someone to get checked sooner.
>
> **What can go wrong.** AI learns from data, so if the data leaves out certain groups of people, the results can be less reliable for them. Health records are also private, so they need strong protection. And AI can sound sure of itself even when it is wrong, which is why a doctor must always have the final say.
>
> **What comes next.** In the coming years, expect smarter note-taking, better remote check-ups and more personalised advice. Rules on safety and responsibility will need to keep pace.
>
> **Bottom line.** AI is a strong assistant, but trust in it has to be earned with good data, clear rules and human judgement.

*(Facts checked against the list above before finalising.)*

---

# SCENARIO 2: Creative Writing, Sci-Fi Short Story

## Version 1: First draft (simple prompt)
**Prompt**
> Write a sci-fi short story.

**Output (first draft)**
> In the year 2300, a spaceship traveled through space. The crew found a strange planet. They landed and found aliens who were friendly. They became friends and returned to Earth.

**Evaluation:** Flat. No characters, no conflict, no emotion. It reads like a summary, not a story.

---

## Version 2: Decision Making + Menu Actions
**Prompt**
> Here are three story premises:
> A) A lone maintenance robot keeps a space station running after the crew has left.
> B) A girl on Mars receives a voice message from Earth that was sent 50 years ago.
> C) A ship's AI must decide whether to wake the sleeping colonists early.
>
> Choose the premise with the most emotional potential for a 300-word story and explain your choice in one line. Then choose ONE of these actions: (1) write the opening scene, (2) write the full story, (3) write only the ending. Do what you choose.

**Output**
> **Choice:** Premise A. A robot caring for an empty place gives us loneliness and loyalty with very few words.
> **Action chosen:** (1) Opening scene.
>
> *Kite-7 wiped the viewing window for the four thousandth time. Nobody had looked through it in nineteen years, but the schedule said Tuesday, and Tuesday meant glass. Behind it, Earth hung small and blue, the way it did every day, as if nothing had changed...*

**Evaluation:** The decision pattern forced the model to justify its pick, and the story immediately gained a character and a mood. The menu action let me control how much text I got.

---

## Version 3: Tail Generation + Semantic Filter
**Prompt**
> Continue the story from where it stopped. Keep the tone quiet, gentle and a little sad, in simple language. No violence and no long technical explanations. Keep going until the story reaches a natural ending, and finish with one line that leaves the reader thinking.

**Evaluation:** The story built on the opening scene instead of restarting, and the ending was consistent with the tone. The "no technical explanations" filter kept it from turning into a science lecture.

---

## Final version (Scenario 2)

> **Tuesday**
>
> Kite-7 wiped the viewing window for the four thousandth time. Nobody had looked through it in nineteen years, but the schedule said Tuesday, and Tuesday meant glass. Behind it, Earth hung small and blue, the way it did every day.
>
> The station hummed. Kite-7 checked the air filters, watered the little row of tomato plants in Bay Three, and set the dining table for six, because the schedule said six. It had never been told to stop.
>
> That evening a light blinked on the console. A message, weak and crackling, had travelled a long way. *"Station Meridian, this is Earth. If anyone is still there, we are coming."*
>
> Kite-7 stood very still. No program covered this. It looked at the table, the empty chairs, the tomatoes turning red under the lamp.
>
> It typed one line: *"The table is ready."*
>
> Then it went back to the window, wiped one last smudge from the glass, and waited, as it always had.
>
> Somewhere between the stars, a small light began to grow.

---

## Evaluation table (both scenarios)

Scale: 1 (poor) to 5 (excellent)

| Criteria | Sc.1 V1 | Sc.1 V2 | Sc.1 V3 / Final | Sc.2 V1 | Sc.2 V2 | Sc.2 V3 / Final |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| Coherence | 3 | 5 | 5 | 2 | 4 | 5 |
| Creativity / originality | 2 | 3 | 4 | 1 | 4 | 5 |
| Accuracy | 3 | 4 | 5 (after checking) | n/a | n/a | n/a |
| Tone and style | 2 | 3 | 5 | 1 | 4 | 5 |
| Depth / detail | 1 | 4 | 4 | 1 | 3 | 4 |

## Observations
1. **Simple prompts** gave short, generic content in both scenarios. The model fills the gaps with the safest, most common ideas.
2. **Query decomposition** was the biggest help for the article: splitting the topic into four questions gave a complete structure. **Answer engineering** (title, headings, word count) made the output usable almost without editing.
3. **Fact check list** did not make the model more accurate by itself, but it showed me exactly which claims I had to verify myself.
4. **Decision making** and **menu actions** worked well for the story. Asking the model to pick and justify made the idea stronger, and choosing an action gave me control over the length.
5. **Tail generation** kept the story consistent instead of starting from scratch, and the **semantic filter** (tone, language, what to avoid) kept the style steady in both scenarios.
6. Combining two or three patterns worked better than any one alone.
7. The model can still sound confident about things that aren't true, so factual content always needs a human check.

## Conclusion
By applying different prompting patterns, good quality content can be created for different needs, from informative articles to creative stories. This experiment showed that structured prompts guide ChatGPT to give outputs that are more coherent, accurate and engaging than a single simple prompt. The patterns work best when combined and when the output is reviewed and refined by the user.

## Result
The prompts for both scenarios were executed successfully, and the first drafts, refined versions and final versions of the content were generated and compared.

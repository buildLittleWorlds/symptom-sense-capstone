# Summer Prompt — SymptomSense Careful Mode Upgrade

> **How to use this file:** Open Claude (claude.ai), Codex, or a Cursor /
> Claude Code session. Paste this entire document as your first message.
> The prompt already knows your Space, your system prompt, your paper's
> anchoring finding, and the specific code change to add a "Careful Mode"
> that routes the chat through Llama-3-70B via Replicate while keeping
> Mistral-7B as the free default.
>
> **Before you paste this**, sign up for Replicate, set a $5/month spend cap,
> generate an API key, and add it to your SymptomSense Space as a Secret
> called `REPLICATE_API_TOKEN`. The capstone companion page links to
> step-by-step instructions for that part.

---

## Context the AI needs to know

You are helping me extend a Hugging Face Space called **SymptomSense** that I
built as my main Space in a research project on AI-mediated health
explanations. The Space, my paper, and my Toolbox collection are public:

- Space: <https://huggingface.co/spaces/CuriousGorg/symptom-sense>
- GitHub: <https://github.com/CuriousGorgg/Health-Medicine-Explainer>
- Paper: <https://github.com/CuriousGorgg/Health-Medicine-Explainer/blob/main/PAPER.md>
- Toolbox collection: <https://huggingface.co/collections/CuriousGorg/>

**My research question** (from the paper):
*When users receive AI-generated explanations of possible medical conditions,
does simplifying the output into clear advice improve understanding, or does
it risk oversimplifying uncertainty and leading to overconfidence?*

**My current Space**, in short: SymptomSense is a conversational health guide.
A user types symptoms, the model returns 3–5 possible conditions with
**High/Medium/Low likelihood ratings**, a one-sentence explanation per
condition, 2–3 targeted follow-up questions, and a doctor-reminder. It uses
`mistralai/Mistral-7B-Instruct-v0.3` via Hugging Face Inference API. Free
tier. Beautifully careful design at the prompt level.

**My current `app.py`** is at:
<https://github.com/CuriousGorgg/Health-Medicine-Explainer/blob/main/app.py>

**The wall** — and this is the interesting one — is in my own paper. Section 4
documents that when SymptomSense returns a flat list like *"possible sprain or
fracture"*, users anchor on **"fracture"** and miss the probability nuance.
Section 5 then names the design lesson: *"uncertainty must be visible, not
hidden."* My system prompt already asks for explicit likelihood ratings, but
Mistral-7B doesn't always follow that instruction reliably — it tends to
flatten the list and skip per-condition reasoning. A stronger model, given
the *same* prompt, separates conditions cleanly with explicit ratings
(High/Medium/Low) and per-condition reasoning. The design challenge is how to
offer that stronger model without giving up the free-tier accessibility that
makes SymptomSense useful as a public tool.

---

## What I want you to help me build

I want to add a **"Careful Mode"** toggle to SymptomSense that routes the
conversation through Llama-3-70B via Replicate when the user opts in, while
keeping Mistral-7B as the default free mode. The toggle should be clearly
labeled and the cost difference should be honest (Careful Mode costs
approximately half a cent per response).

I also want a **post-call comparison cost display**: after each Careful Mode
response, the UI should show "This response cost approximately $0.005. Your
session total so far: $X.XX."

I want a **per-conversation "anchoring check"** — an optional small button
the user can click after a response that asks Claude/Llama to read the response
back and rate, on a 1–5 scale, how anchoring-prone the response looks.
(This is the start of the empirical anchoring study my paper sets up.)

---

## The specific code changes I think are needed

(My best guess. Push back if you see a better way.)

1. **Add a `careful_mode: bool` state** to the Gradio app, exposed as a
   labeled toggle near the chat input. Label it something like
   "Careful Mode (~$0.005/response, more reliable likelihood ratings)".

2. **Branch the chat function** based on the toggle:
   - If `careful_mode == False`: existing Mistral-7B path via
     `huggingface_hub.InferenceClient`. No changes.
   - If `careful_mode == True`: call `meta/meta-llama-3-70b-instruct` via
     the `replicate` Python client, using the *same* system prompt and the
     *same* temperature/top_p parameters. Return the same streamed-token
     interface so the UI doesn't need to change.

3. **Add a session cost counter** in `gr.State`. After each Careful Mode
   response, append the response cost (Replicate returns approximate billable
   time; multiply by the model's per-second rate, or use a flat ~$0.005 as a
   reasonable approximation). Display below the chat.

4. **Add an optional "anchoring check" button** below the most recent
   assistant message. When clicked, it sends a short auxiliary prompt to the
   *same model* (Mistral in free mode, Llama in Careful Mode) asking:
   *"Read the most recent assistant response. On a scale of 1–5, how likely
   is a worried reader to fixate on the worst-case condition rather than
   read the probability range? Give a number and one sentence."* Display
   the result.

5. **Preserve the doctor-reminder, the empathy directive, and the no-diagnosis
   rule** in the system prompt for both paths. Both modes must end every
   response with a one-line doctor reminder.

6. **Update `requirements.txt`** to add `replicate`.

---

## Integrity rules (from my own paper)

- **Uncertainty must be visible.** This is the design lesson my paper
  Section 5 names explicitly. The likelihood ratings must be displayed, not
  buried. If the model output skips them in either mode, the code should
  re-prompt rather than silently render an un-rated response.

- **Never claim diagnosis.** Both modes must end every response with a
  doctor-reminder. The toggle changes the model, not the boundary of what
  the app claims to do.

- **Don't hide cost.** The Careful Mode toggle's label includes the
  approximate per-call cost ($0.005). After each Careful Mode response,
  show the session total. A user who has spent $1 on their conversation
  should be told they've spent $1.

- **No hardcoded API keys.** Always
  `os.environ.get("REPLICATE_API_TOKEN")`. If the env var is missing while
  Careful Mode is toggled on, surface a clear error message pointing the
  user to the Space's Settings → Variables and Secrets panel, and quietly
  fall back to free mode for that turn.

---

## Likely failure modes I want you to watch for

1. **Token streaming compatibility.** The current Mistral path streams tokens
   via `client.chat_completion(..., stream=True)`. The Replicate path streams
   differently. The Gradio chat function needs to handle both gracefully so
   the user experience doesn't change between modes.

2. **Rate limits on Replicate.** Free-tier credit on Replicate has rate
   limits that will trigger if a user runs many turns in quick succession.
   Catch 429 errors and surface them as "Please wait a moment before sending
   another message in Careful Mode."

3. **System prompt drift between models.** Llama-3 and Mistral handle the
   same system prompt slightly differently. Specifically:
   - Mistral sometimes flattens the High/Medium/Low ratings (this is the
     paper's documented failure mode).
   - Llama sometimes over-cautions with extra "see a doctor" boilerplate
     mid-response.
   The system prompt should be tightened for both. Consider an explicit
   final instruction: "Use the format strictly. Each condition must have
   exactly one likelihood word (High, Medium, or Low) attached."

4. **Anchoring-check noise.** The optional anchoring-check button sends an
   auxiliary prompt to the same model. The model might rate its own output
   generously. That's worth noting in the UI — the rating is a model
   self-assessment, not a user study.

5. **Cost display drift.** The flat ~$0.005 figure is approximate.
   Replicate's actual cost depends on the response length. If you want the
   number to be accurate, use the `metrics.predict_time` field from
   Replicate's response and multiply by the model's per-second rate.
   If you want the number to be honest-but-rough, use the flat estimate and
   label it "approximately."

---

## What I want from you first

Before writing any code, please do these three things:

1. **Tell me your understanding of what we're building** in your own words.
   If anything in the context above is unclear or seems wrong, ask.

2. **Propose the file structure of the change.** What functions get added?
   What does the new Gradio UI look like in pseudo-code? Where does the
   Replicate branch live?

3. **Confirm the cost estimate.** One Careful Mode response should cost
   approximately $0.005 at Replicate's Llama-3-70B pricing (roughly
   $0.0006/sec inference, 5–10 second responses). Verify and correct if needed.

Once I approve the plan, then write the code.

---

## When you're done

The Space should still work end-to-end in free mode (Mistral-7B, no
Replicate token required). New behavior: a toggle that opts into Careful Mode
when the user wants more reliable likelihood ratings. The toggle is
honest about the cost. A session-cost counter is visible.

After the code change works, help me draft a **Section 7 addendum** to my
paper.md called **"The Anchoring Study"** that documents:

- The vignette I tested (the bruised-ankle one from Section 4)
- The two outputs (Mistral baseline, Llama Careful Mode)
- The anchoring rates I observed when I showed the two outputs to 10–20
  classmates and asked them "what do you think is going on with this ankle?"
- One paragraph on which of my Section 5 design lessons the study confirmed
  and which it complicated
- A closing paragraph naming what a larger reader study would investigate

That addendum is what turns this from "I added a feature" into "I ran the
empirical extension my paper proposed."

---

## Deployment notes specific to my stack

- Space platform: Hugging Face Spaces (Gradio SDK)
- Current model: `mistralai/Mistral-7B-Instruct-v0.3` via HF Inference API
- Adding: `meta/meta-llama-3-70b-instruct` via Replicate
- Secrets: managed via Space Settings → Variables and Secrets
- Add to requirements.txt: `replicate`

A note on Gradio version: the GitHub profile mentions a Gradio 4 → 6 jump
forced a full architectural rewrite. Pin the Gradio version in
requirements.txt before making this change so the same rewrite isn't
triggered twice.

---

## One last thing

If at any point this becomes more work than it's worth, tell me. The goal
is to ship the Careful Mode toggle, run the small anchoring study my paper
sets up, and produce one new section in the paper. Not to ship a product.

Ready when you are.

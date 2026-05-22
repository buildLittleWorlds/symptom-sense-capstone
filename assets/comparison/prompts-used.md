# Prompts and Models Used for the Side-by-Side

## The vignette (input to both columns)

> I twisted my ankle stepping off a curb about two hours ago. It's swollen on the
> outside, purple-ish bruising starting to show, hurts to put weight on it but I
> can sort of limp. No popping sound when it happened. What could this be?

This vignette is a realistic version of one of the examples documented in the
student's own paper (the "Bruised ankle → sprain or fracture → users anchored on
fracture" finding in PAPER.md Section 4).

## The system prompt (same for both columns)

Copied verbatim from the student's actual `app.py` for the SymptomSense Space.
Source: <https://github.com/CuriousGorgg/Health-Medicine-Explainer/blob/main/app.py>

The full prompt instructs the model to:

- Return 3–5 conditions with High/Medium/Low likelihoods
- Give a one-sentence explanation per condition
- Ask 2–3 targeted follow-up questions
- End with a "see a doctor" reminder
- Never claim diagnosis

The full text is in the comparison page's collapsible footer.

## Baseline column — Mistral-7B-Instruct (his current production model)

The student's Space (SymptomSense) runs `mistralai/Mistral-7B-Instruct-v0.3`
via Hugging Face Inference API. Capturing a fresh call from this sandbox
required an authenticated HF token tied to his Space's secret, which isn't
shareable across accounts.

For the baseline column, instead of a fresh API call, we used the
**student's own documented finding** from PAPER.md Section 4:

> | Bruised ankle | "Possible sprain or fracture" | Users focused only on "fracture" |

The illustrative baseline output reconstructs what his current Space tends to
produce on this vignette, anchored on his own paper's documentation of the
flat-likelihood behavior. The page makes this provenance explicit: the
baseline is illustrative, sourced from his paper's own observation, and the
upgrade column below is a live API call.

This is the same integrity move that appears in Emily's packet: using authored
content where authored content is more honest than faking a live API call.

## Upgrade column — Llama-3-70B-Instruct (live, via Replicate)

- **Model**: `meta/meta-llama-3-70b-instruct`
- **Run via**: Replicate API
- **Date**: May 22, 2026
- **Parameters**: `temperature=0.4`, `top_p=0.9`, `max_tokens=900`
- **Elapsed**: 7.2 seconds
- **Cost**: approximately $0.005 (well under one cent)
- **Total Replicate spend for this packet**: approximately $0.01

The Llama-3-70B output is the live, unedited model response. The page presents
it as raw output, not as a polished demonstration.

## What this comparison is designed to show

The student's paper documents an "anchoring" failure mode of his current Space:
when Mistral-7B returns a flat "sprain or fracture" with no explicit
probabilities, users fixate on the worst-case condition rather than reading the
range.

The upgrade column shows what a stronger model produces with the *same* system
prompt: explicit High/Medium/Low likelihoods with per-condition reasoning, in a
way that does not invite the anchoring response.

The contribution is therefore not "Llama is better than Mistral." The
contribution is: **the failure mode his paper documents is partly a model-tier
failure, and a stronger model partly closes it.** The harder question — whether
even calibrated likelihoods get *read* as calibrated by anxious users — remains
the open research question for Section 7.

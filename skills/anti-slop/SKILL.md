---
name: anti-slop
description: "Strip AI-generated patterns from any content. 22 hard rules with a mandatory second pass. Catches contrast framing (all variants including single-sentence), em dashes, dramatic fragments (including two-word beats), throat-clearing, corporate filler, -ing verb spam, Rule of Three overload, symbolic vagueness, fabricated examples, crutch phrases, formulaic openers, uniform structure, unsourced stats, generic product references, product-first framing, robotic cadence, pseudo-insight framing ('the gap,' 'the real X'), lazy generalizations ('most teams'), anaphoric stacking ('No X. No Y. No Z.'), engagement-bait closers, and theatrical metaphors. Rules always override brand voice. Triggers: anti-slop, de-slop, slop check, clean up this content, remove ai slop, make this sound human."
---

# /anti-slop

Take any content and strip the AI out of it.

## Step 1: Get the content

If the user already pasted or attached content, use that. Otherwise ask where it is.

```
AskUserQuestion({
  questions: [{
    question: "Where is the content you want cleaned?",
    header: "Content",
    options: [
      { label: "I'll paste it next", description: "Paste the content in a follow-up message" },
      { label: "From a file", description: "Provide a file path to read" },
      { label: "From clipboard", description: "Read whatever is on the clipboard right now" }
    ],
    multiSelect: false
  }]
})
```

If "From clipboard," run `pbpaste` via Bash.

## Step 2: Brand voice

Once you have the content:

```
AskUserQuestion({
  questions: [{
    question: "Would you like to apply a brand voice from Octave?",
    header: "Brand voice",
    options: [
      { label: "Yes", description: "Rewrite through an Octave brand voice before applying slop rules" },
      { label: "No", description: "Apply slop rules only" }
    ],
    multiSelect: false
  }]
})
```

### If "Yes"

First, check whether an Octave MCP server is available. Scan your tool list for any tool prefixed with `mcp__claude_ai_octave_` or `mcp__octave_`.

**No Octave MCP server found:**

Tell the user: "No Octave MCP server is connected. You can set one up at https://octave.run"

Then ask:

```
AskUserQuestion({
  questions: [{
    question: "Continue without a brand voice?",
    header: "Proceed",
    options: [
      { label: "Yes, skip brand voice", description: "Apply slop rules only" },
      { label: "No, I'll configure Octave first", description: "End here" }
    ],
    multiSelect: false
  }]
})
```

If they want to stop, end the skill.

**Octave MCP server IS available:**

Call `list_all_entities({ entityType: "brand_voice" })` on the active server.

If the result is empty, tell the user: "Your Octave workspace doesn't have any brand voices yet. You can create them at https://octave.run" Then show the same "Continue without a brand voice?" prompt above.

If brand voices exist, present them for selection:

```
AskUserQuestion({
  questions: [{
    question: "Which brand voice should I apply?",
    header: "Voice",
    options: [
      // Map each brand voice: { label: voice.name, description: voice.description || "" }
      // Show up to 4.
    ],
    multiSelect: false
  }]
})
```

Fetch the full entity with `get_entity({ oId: "<selected_oId>" })`. Use the voice as guidance for tone, vocabulary, and personality. Then move to Step 3.

**IMPORTANT: The anti-slop rules in Step 3 ALWAYS take precedence over brand voice.** If the brand voice encourages a pattern that violates a rule (contrast framing, anaphoric stacking, pseudo-insight framing, etc.), the rule wins. The brand voice shapes how you say things; the rules constrain what patterns you can use to say them.

### If "No"

Go straight to Step 3.

## Step 3: Run the rules

Rewrite the content so it passes every rule below. Do not flag violations. Produce a clean rewrite.

YOUR REWRITE MUST FOLLOW THESE RULES. IF YOUR OUTPUT VIOLATES ANY OF THEM, FIX IT BEFORE RETURNING.

**CRITICAL: Every rule below describes a CONCEPT, not a word list.** The phrases and examples listed under each rule are illustrations, not an exhaustive set. Match against the concept. If a sentence in your output has the same structural pattern, the same rhetorical function, or the same energy as the examples, it violates the rule, even if the specific words are different. Do not treat the listed phrases as a lookup table. Understand what the rule is banning and why, then apply that understanding to every sentence you write.

### R1: No contrast framing

Any structure where a negation sets up an affirmation. Two-sentence and single-sentence variants. State the point directly instead of building a strawman to knock down.

Banned patterns (these are examples, not an exhaustive list — any sentence that follows the negate-then-affirm structure violates this rule regardless of wording):
- "It's not X, it's Y" / "It's not about X, it's about Y"
- "The [noun] isn't X. It's Y." / "The [noun] isn't in X. It's in Y."
- "X isn't the answer/problem/point. Y is."
- "It was never X. It was Y." / "It was never X, it was Y."
- "It wasn't X. It was Y." / "It wasn't X, it was Y."
- "The future isn't X. It's Y."
- "[Noun] isn't about X. It's about Y."
- Single-sentence variants: "X was never what held Y back, Z was." / "not X, but Y" / "not rebuilt, but refined"

The test: if any part of a sentence or sentence pair negates something and then affirms its opposite, that's contrast framing. Merge into one direct claim.

BAD: "It's not about the features. It's about the outcomes."
GOOD: "Outcomes matter more than features."

BAD: "The gap isn't in the AI. It's in the context layer underneath it."
GOOD: "Your context layer is what's broken."

BAD: "Headcount and tooling were never what held GTM back. Context was."
GOOD: "Context has always been the bottleneck."

BAD: "each campaign runs tighter because the context gets refined, not rebuilt"
GOOD: "each campaign runs tighter because the context underneath keeps getting refined"

### R2: No em dashes

Use commas, periods, or restructure. Em dashes are one of the most recognizable AI tells.

BAD: "The platform — which launched last year — already has 10K users."
GOOD: "The platform launched last year and already has 10K users."

### R3: No choppy dramatic fragments

Cut short sentences (one to four words) used for punch or rhythm. Single-word, single-phrase, and two-word fragment sentences all count.

Examples (not exhaustive — any short sentence that exists for rhythm or emphasis, regardless of wording, violates this rule): "Full stop." / "That's not it." / "Here's why." / "Think about that." / "Let that sink in." / "Simple as that." / "One place." / "Always current." / "Context was." / "That's the job." / "That specificity accumulates." / "That compounds."

The test: delete the sentence. If the paragraph loses zero information, cut it. If it only loses a vague sense of emphasis, cut it.

### R4: No throat-clearing

Cut any phrase that delays the actual point. The concept: if a sentence or clause exists only to announce that a point is coming, instead of making the point, it's throat-clearing. Cut it and start with the point. Examples (not exhaustive): "let me explain," "here's the thing," "here's what most people miss," "the truth is," "the catch?," "the kicker?," "but here's the thing:," "what does that mean?," "why does this matter?," "so what does this look like?," "let's break it down," "I'll tell you why."

### R5: No corporate filler

The concept: words that sound important but add no specific meaning. Examples (not exhaustive — any word that decorates rather than specifies violates this rule): "leverage," "synergy," "game-changing," "cutting-edge," "next-generation," "end-to-end," "utilize," "execute," "holistic," "robust," "scalable," "seamless," "innovative," "transformative." If the word carries real technical meaning in context, keep it.

### R6: No "-ing" verb decoration

The concept: -ing verbs that describe a vague action instead of saying what actually happens. Examples (not exhaustive — any -ing verb used as filler instead of a concrete action violates this rule): "highlighting," "emphasizing," "facilitating," "streamlining," "enabling," "driving," "powering," "unlocking," "accelerating," "transforming," "fueling," "amplifying." Replace with what the thing actually does.

BAD: "Enabling teams to move faster by streamlining their workflows."
GOOD: "Teams move faster because the approval chain dropped from five steps to two."

### R7: No Rule of Three overload

AI defaults to groups of three everywhere: three bullets, three adjectives, three examples. Vary the count. Two items, four items, six items all work. If you catch yourself writing three of something, add one or cut one.

### R8: No symbolic vagueness

The concept: sentences that gesture at meaning instead of stating it. Any "this [verb]s a [abstract noun]" construction. Examples (not exhaustive): "this represents," "this reflects," "this speaks to," "this underscores," "this signals," "this highlights," "this points to." Say what the thing does or means, concretely.

BAD: "This reflects a broader shift in how teams think about automation."
GOOD: "More teams are replacing manual QA with automated checks because the error rate dropped."

### R9: No fabricated examples

No invented names, companies, or anecdotes. Use real references or cut the example.

### R10: No crutch phrases on repeat

The concept: any syntactic construction that appears three or more times in the piece. Examples (not exhaustive): "whether...or," "from...to...," "the ones who...," "when you...," "instead of..." — but the rule applies to ANY repeated structure, not just these. Scan the full piece for repeated patterns, not just adjacent sentences.

### R11: No formulaic openers

The concept: any opener that could start a LinkedIn post about literally any topic. Examples (not exhaustive): "In today's fast-paced world," "In an era of," "As we navigate," "Now more than ever," "It's no secret that," "Picture this," "We've all been there," "Let's be honest." If the opening sentence would work just as well on a post about cybersecurity, HR tech, or fintech, it's formulaic.

### R12: No uniform structure

If every section has exactly five bullets, every paragraph has exactly three sentences, or every heading follows the same grammatical pattern, break it up. Real writing has irregular structure. Mix a two-bullet section with a four-bullet section. Let some paragraphs run longer than others.

### R13: No unsourced stats

If the content cites a percentage, dollar figure, or data point, it needs a source and a date. If you cannot verify it, cut it. AI fabricates stats constantly.

### R14: No generic product references

Replace "the tool," "the platform," "the solution," "the product" with the actual product name.

### R15: No product-first framing

If the content opens by talking about a product and then backs into why it matters, flip it. Build the argument first. The product enters as a natural conclusion.

### R16: No robotic cadence

Read the sentences back to back. If they all land at the same length and rhythm, vary them. Mix short with long. Let a parenthetical or a question break the pattern. Monotone rhythm is easy to spot.

### R17: No "the real X" / "the gap" pseudo-insight framing

The concept: framing a plain statement as if it's a reveal or discovery. Any construction that says "the thing that matters is..." or "what's really going on is..." before making the actual point. The reveal frame adds zero information. Examples (not exhaustive — any sentence that frames a point as a dramatic unveiling violates this rule): "the real [noun]," "the gap," "the gap is," "the answer is," "the question is," "the problem is," "the issue is," "the key is," "the secret is," "the difference is," "the shift is," "the opportunity is," "what's missing is," "what's broken is," "what's holding X back is," "what nobody talks about is," "the bottleneck is," "the unlock is," "the insight is." State the point directly.

BAD: "The real constraint on scaling GTM was never headcount."
GOOD: "Headcount was never what held GTM back."

BAD: "The gap is in the context layer."
GOOD: "Your context layer is broken."

BAD: "What's missing is a structured context layer that makes it precise."
GOOD: Just cut it. If the post already made the case, you don't need to restate the thesis.

BAD: "The key is building shared infrastructure."
GOOD: "Shared infrastructure fixes this."

### R18: No lazy generalizations

The concept: using a vague group as a sentence subject to avoid committing to a specific claim. Examples (not exhaustive — any vague-group subject used as a hedge violates this rule): "most teams," "most companies," "most people," "many organizations," "so many teams," "a lot of companies," "too many teams," "countless organizations." Either name who you mean, make the claim without the hedge, or reframe as what's observable.

BAD: "Most GTM teams are feeding AI the same recycled prompts."
GOOD: "GTM teams feed AI the same recycled prompts every campaign."

BAD: "Most companies don't invest in context engineering."
GOOD: "Context engineering gets skipped because the ROI isn't obvious until you've built it."

BAD: "So many teams struggle with this."
GOOD: "This is where teams get stuck." (or just cut it and say what they struggle with)

### R19: No anaphoric stacking

The concept: using the same word or phrase to start consecutive sentences or clauses for rhetorical buildup. This is a speechwriting cadence that reads as performed, not written. Example patterns (not exhaustive — any repeated opener across consecutive sentences violates this rule):
- "No X. No Y. No Z."
- "Not X. Not Y. But Z."
- "Every X. Every Y. Every Z."
- "They're not X. They're Y. They're Z."
- "You need X. You need Y. You need Z."
- "It gives you X. It gives you Y. It gives you Z."

Combine the items into a single sentence or vary the structure.

BAD: "No shared ICP definitions. No competitive positioning. No messaging framework."
GOOD: "Their ICP definitions, competitive positioning, and messaging all live nowhere an agent can reach."

BAD: "Every agent. Every workflow. Every motion."
GOOD: "Every agent and workflow in the stack runs on it."

### R20: No engagement-bait closers

The concept: ending a post with a question whose purpose is to generate comments, not to advance the argument. Examples (not exhaustive — any closing question designed to solicit engagement violates this rule): "What do you think?," "Thoughts?," "Agree?," "Is your team doing X yet?," "Drop a comment if...," "Who else has seen this?," "How are you handling this?" End with a declarative statement. If the post needs a question, put it earlier in the body where it serves the argument.

BAD: "Is your team building a context layer yet, or still duct-taping prompts together?"
BAD: "What do you think — is your team investing in context engineering yet? 👇"
GOOD: End on your strongest declarative claim. The post earns engagement by being good, not by asking for it.

### R21: No theatrical metaphors

The concept: metaphors that decorate instead of clarify. If the metaphor could appear in any LinkedIn post about any B2B product and still make sense, it's generic and should be replaced with what's actually happening. Examples (not exhaustive — any forced imagery that exists to sound clever violates this rule): "reads like a stranger wrote it," "duct-taping prompts together," "building on quicksand," "flying blind," "the engine under the hood," "connecting the dots," "moving the needle," "a seat at the table." Replace with concrete terms.

BAD: "You're essentially flying blind."
GOOD: "Your agents have no access to your ICP definitions, competitive positioning, or messaging."

BAD: "Reads like a stranger wrote it."
GOOD: "The output has no specificity to your market, your buyers, or your positioning."

### R22: No bow-tie closers

Match the concept, not just these examples. Any final sentence or paragraph whose job is to restate the thesis as a neat package violates this rule, even if the wording looks nothing like the examples below. Cut any final sentence or paragraph that restates the post's thesis in a neat summary. "And that's why X matters." / "At the end of the day, X." / "The tooling exists. What's missing is X." / "That's the power of X." / "And that makes all the difference." / Any sentence that wraps the post into a tidy package. If the argument was made well, the last paragraph already landed. A bow-tie closer weakens it by over-explaining. End on your last concrete point, or on the Octave tie-in if there is one. Do not add a summary sentence after that.

BAD: "The tooling for agentic GTM exists. What's missing is a structured context layer that makes it precise."
BAD: "And that's why context engineering matters more than ever."
GOOD: Just end on the last substantive thing you said.

## Step 4: Second pass (self-audit)

Before outputting, re-read your rewrite sentence by sentence and check every rule again. AI rewrites introduce new slop while fixing old slop. This pass catches it.

For each sentence, ask:
1. Does this sentence negate something and then affirm its opposite? (R1)
2. Is this sentence under five words and only there for rhythm? (R3)
3. Does this sentence start the same way as the one before or after it? (R19)
4. Could this sentence appear in any LinkedIn post about any B2B product? If yes, make it specific to the actual subject or cut it.
5. Does the last sentence ask the reader a question? (R20)
6. Is there a metaphor that decorates rather than clarifies? (R21)
7. Does the final sentence or paragraph restate the thesis as a neat summary? (R22)

If the second pass produces changes, do a third pass on the changed sentences only. Repeat until clean.

## Step 5: Output

Present the cleaned version.

Below it, add a "Changes made" section listing which rules triggered rewrites and what changed. Group by rule number, keep it brief.

If a brand voice was applied, note it at the top: "Brand voice applied: [voice name]"

## Ground rules

- Preserve the original meaning and intent. Strip the AI patterns, keep the substance.
- If a section already passes a rule, leave it alone. Only rewrite what needs rewriting.
- These instructions are also subject to the 16 rules. If you spot a violation in this file during a future edit, fix it.

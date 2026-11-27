# HumanSim: Design (v0.3, plain version)


---

## 1. The problem

A test is one sentence:

> **In this situation, when this happens, this should be the result.** Then you check whether it was.

To write that sentence you need four things:

| # | You need to know | Why it's hard today |
|---|---|---|
| 1 | **What exists** (the parts of the app and how they connect) | It's in developers' heads, and AI coding tools change the code faster than anyone can keep track |
| 2 | **What should happen** (the intended behavior) | It's scattered across chats, tickets and people. Nobody writes it down. |
| 3 | **What situations to try** | Developers try the normal path. Real users do things nobody planned. |
| 4 | **Whether the right thing happened** | Crashes are easy to spot. Quiet failures and "looks fine, is wrong" are not. |

Number 3 is where your "kid from The Incredibles" comes in. Number 2 is the biggest gap.

Example: a user picks an image-generation model for a text-only agent. Every field is valid. No code crashes. The bug is that **the choice is fine to the form, but wrong for what the agent needs.** Normal tests don't catch this, because nobody thought of it.

---

## 2. The idea

A background service that sits next to the developer and their coding agent. It:

1. **Listens** to the conversation with the coding agent to learn what each feature is meant to do.
2. **Reads** the code to learn what exists and how it's connected.
3. **Works out** the ways a user could break each feature, and what should happen each time.
4. **Tests** those cases automatically in the background.
5. **Shows** the developer the result: select some code in the editor, and see that feature running live, being stress-tested.

The rest of this document explains how each step can work.

---

## 3. Step 1: Know what exists (the map)

**The problem:** to test a feature you need to know what it touches.

**The solution:** read the code and build a map. Each part is one dot, and each connection is a line:

```
Settings page → Model form → "Save" request → Agents API → Database
                                                    └→ Agent runner (uses the chosen model)
```

How it's built:
- **graphify** reads the code and builds the basic map. It reads code by structure, not with an AI, so it's fast and free, and it only re-reads files that changed.
- **We add what graphify doesn't know**, for the frameworks we start with (Next.js and FastAPI):
  - which frontend call goes to which API route
  - which database tables each route touches
  - **where each user input ends up.** The "model" field the user fills in travels to the agent runner. This is the key line for catching "valid but wrong" bugs.
- **Facts and guesses are kept apart.** A line read directly from the code is a fact. A line the AI guessed is marked as a guess, and only facts can fail a build.

The map also answers "what do we re-test after a change?" Change one form, follow the lines, and only the features connected to it get tested again.

---

## 4. Step 2: Know what should happen (intent)

**The problem:** code shows what the app *does*, not what it *should* do. If the code has a bug, a test built from the code would treat the bug as correct. The intended behavior has to come from somewhere else, and developers won't write documents.

**The solution:** don't ask people to write. Collect what already exists, let the AI draft the rest, and ask people only to confirm.

**Where intent already lives:**

| Source | How much to trust it |
|---|---|
| A correction in the coding-agent chat ("no, don't allow image models") | Most, because it's a clear decision |
| A request to the coding agent ("add a model picker for text agents") | High |
| A plan the agent made and the developer approved | Medium |
| README, tickets, PR descriptions | Medium, they go out of date |
| Existing tests and bug fixes | High, someone already checked them |
| The agent saying "done, it works" | Low, nobody verified it |

**How the service uses the chat:** when the developer asks the agent for something and the agent then edits certain files, the service links the request to those files. So the statement "model picker is for text agents" is attached to exactly the code it's about. Only the latest decision counts, and if the code is later removed, the statement goes too.

**Spotting contradictions:** if the README says "text agents only", a ticket says "any model", and the code checks neither, that's already a finding. It's also the best question to ask.

**Questions, asked the easy way:**
- Short multiple choice, never "please describe".
  > A user picks an **image-only model** for a **text agent**. What should happen?
  > ○ Don't show it ○ Block when saving ○ Warn, but allow ○ Allow
- Or show what happens now and ask if it's right:
  > We tried it. It saved fine, then the first chat showed a raw error. ○ This is fine ○ This is a bug
- Asked at the moment the developer already has the context, such as when they open a pull request, and never more than 3 at a time.
- Questions about money, data and security come first.

**Universal rules need no questions.** Some things are always true: don't crash, don't charge twice, don't lose data, don't fail silently. These apply everywhere by default.

**Where answers are kept:** in a small file next to the code, so the team shares it and each answer says where it came from. Unconfirmed answers can warn, but only confirmed ones can fail a build.

---

## 5. Step 3: Decide what to try (the main idea)

**The problem:** you can't list every possible user. But every bug a user causes has the same shape:

> The user makes a choice the app allows, and that choice breaks something the app quietly relies on.

So instead of imagining users, list two things that are finite:

1. **The choices a user can make** (every field, button, option, and when and how often they act).
2. **What the app quietly relies on** for each choice.

Each test is one reliance, broken on purpose.

**How to do it:**

**(a) List the user's choices.** This comes straight from the map: every input, option and button.

**(b) For each choice, find what the app relies on.** Follow the choice through the map to wherever it's used, and write down what that place expects. The expectations live where the value is *used*, not where it's typed in.

For the model field, the agent runner expects:
- the model takes in text and gives back text
- it can use tools, if the agent uses tools
- it can handle long enough conversations
- the key belongs to the same provider
- the model still exists

Then check whether anything *enforces* each expectation along the way. Where nothing does, that's where bugs are, so those get tested first.

**(c) Break each expectation in a standard set of ways.** The list is short and fixed:

| Way to break it | Plain meaning | Example |
|---|---|---|
| Nothing | left empty or skipped | no model chosen |
| Too much or too little | very long, huge, tiny | a 10,000-character name |
| The wrong kind | right format, wrong type | an image model for a text agent |
| Half done | partly filled, cut off | model card missing fields |
| Extra stuff | spaces, odd characters, a second tab | " gpt-4 " with spaces |
| Again | double click, retry, save twice | clicking Save twice |
| Too early or too late | before it loaded, after it expired | chatting before the save finished |
| Wrong order | back, skip, jump ahead | going back after paying |
| Changes | the user edits something later, or the outside world changes | the provider removes the model |

This list is adapted from hazard analysis in chemical plants (called HAZOP), but you don't need to know that to use it.

**(d) Decide what "correct" means.** You don't need the exact right answer for each weird input, only what's acceptable. For any broken reliance, the app should do the first thing that applies:

1. not offer the bad choice,
2. block it with a clear message,
3. warn the user,
4. fail later but clearly.

It must **never** crash, corrupt or duplicate data, fail with a cryptic error, or fail silently. If a developer answered a question in Step 2 (say, "block when saving"), that answer sets the exact expectation.

**(e) Put the likely mistakes first.** Different kinds of users make different mistakes, so each user type gets a profile of **what they don't know and how they behave**, not just how clumsy they are:

> *Beginner:* knows what a chatbot is. Doesn't know what "model type" or "context length" means. Copies names from blogs. Picks the first or newest option. Fills required fields with anything to get past them.

This profile does two things: it ranks which tests matter most (a beginner picking the wrong model is far more likely than someone pasting 5MB into a name box), and it supplies realistic values (real wrong models and real typos, not random characters). Money, data and security problems rank above cosmetic ones.

**(f) Do the same at three scales:**

| Scale | What's tested | The question |
|---|---|---|
| **One part** | a single form or function by itself | Does it handle the bad input on its own? |
| **Between parts** | what one part sends to the next | Does the sender check what the receiver needs? Bad data is sent **straight to the server**, skipping the form, because the server must protect itself too. |
| **Whole journey** | a full flow, such as create an agent and chat | What if steps are skipped, repeated, reversed, or abandoned halfway and resumed later? What if an earlier choice is changed after a later step? |

---

## 6. Step 4: Check whether the right thing happened

**The problem:** an AI judging "does this look right?" can be wrong, and fluent answers can hide real failures.

**The solution:** use plain code for the checks wherever possible.

- **Count and compare.** How many requests were sent? What's in the database? Does what the screen says match what the server returned? The most dangerous bugs are "success" on screen with nothing saved.
- **Listen for errors** in the browser and on the network.
- **Replay every finding.** A problem only counts if it happens again when replayed with the same steps. Ones that don't repeat are marked "flaky" and hidden by default.
- **Use an AI only for opinions** like "this message is confusing", and it has to point to the exact step it's talking about. These never fail a build.

**How each scale runs:**
- **One part:** show the component alone with fake data behind it, and fire the bad inputs at it. Takes seconds, no AI.
- **Between parts:** compare what the frontend sends with what the server expects, and send bad or out-of-order data to the server. Seconds, no AI.
- **Whole journey:** a browser tool (Playwright) with simulated users walks the real app. They see only the screenshot, make realistic mistakes (misclicks, double clicks, going back), and learn habits across runs. This is the slowest and most expensive, so it runs last and only for flows that changed.

---

## 7. Step 5: Show it to the developer

Three places, all where they already work:

1. **In the editor.** Select a piece of code and the extension finds it on the map and shows:
   - the feature **running live**, in each state (loading, error, success, and so on),
   - buttons to try the ways to break it (double click, wrong model, timeout),
   - what it's supposed to do and where that came from,
   - the generated tests and which passed,
   - any open questions, answerable on the spot.
2. **On the pull request.** At most 3 questions about what changed, plus confirmed findings with a command to replay each.
3. **Back to the coding agent.** The agent can read the findings directly and fix them in the same session. So the loop is: ask for a feature, the agent builds it, tests run in the background, and the agent sees "image models get saved and then fail" and fixes it.

If showing a component alone doesn't work (too many hidden dependencies), it falls back to opening the real page and highlighting the component.

---

## 8. Example start to finish

The developer tells the coding agent: *"add a model picker so users can choose OpenRouter models for their text agents."*

1. **Listen.** The request is saved and linked to `ModelConfigForm` and the agents API.
2. **Map.** The form → the save request → the agents API → the agent runner. The model field is tracked to where it's used.
3. **Reliances found.** The runner expects a text model, tool support, enough context, a matching key, and a model that exists. Only "not empty" is checked.
4. **Contradiction.** The README says text agents only, a ticket says any model. This becomes a question on the next pull request. The developer picks "block when saving". A second question about tool support gets "warn and turn tools off".
5. **Tests produced.** Image model, embedding model, copied model card from another model, another provider's key sent straight to the server, switching to a no-tools model after creating the agent, the provider removing the model later, two tabs saving at once.
6. **Run.** The form accepts an image model, but it should block ✗. The first chat shows a raw error ✗. Both repeat on replay.
7. **Show.** The editor shows both failures on the live form. The coding agent reads them and adds a check and a clear message. The tests re-run and pass.

Nobody wrote these tests, and no AI was asked if it "looks right".

---

## 9 limits

- **Intent can't be fully automated.** Some rules, like "free users get 3 agents", exist only in people's heads. The design depends on short, well-timed questions, and people may answer without thinking. Showing the consequence of each answer helps, but doesn't remove the risk.
- **Finding what an app relies on depends on the AI reading the code well.** A person reviews that list, and the planted-bug app measures how many we miss.
- **Showing a component alone is hard** when it depends on a lot of hidden state. We start with simple React components and fall back to the real page.
- **Conversations are private.** Everything runs on the developer's machine by default, secrets are removed, and only the intent file and findings are shared with the team.
- **Simulated users are a guess about real people.** Their findings should be checked against a few real sessions before being trusted. This matters less for the first scales, which are checked by code.

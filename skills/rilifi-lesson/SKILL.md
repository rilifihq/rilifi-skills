---
name: rilifi-lesson
description: Turn notes, a chapter or a topic into a RiLiFi lesson where learners answer on their phones between the slides. Use when a teacher, trainer or tutor wants an interactive lesson, class, training or teaching workshop with questions, polls or a quiz inside the slides, or asks for a RiLiFi lesson. Not for a plain PowerPoint or PDF file.
---

# A lesson that asks questions

People remember more when they have to answer, not only listen. So plan the questions first and build the slides around them.

## 1. Before you build

- Call `get_account` on the RiLiFi connector. If the RiLiFi tools are missing, tell the user to add and sign in to RiLiFi under Connectors on the plugin page, and offer the lesson plan as text meanwhile.
- Look at `limits` in that reply. If no new item fits the plan (`activities.left` is 0), say so before you write anything and offer to change an existing item instead. Do not delete anything to make room. If more people are expected than `peoplePerSession`, say that too.
- Work out who learns, how long it takes and the one thing they should be able to do at the end. If the user did not say, choose something sensible, say what you chose, and go on. Do not stop to ask.
- With notes from the user, take the facts from the notes. If you add a fact, check it is right and list it at the end, so the teacher can look at it.

## 2. Plan

Write the plan for yourself first:

1. Goal: one sentence with a verb, such as "Explain why the sea is salty".
2. Two to five ideas that lead there, in order.
3. For each idea, the mistake learners usually make. This becomes the question.

Then lay it out:

| Part | Slide | Why |
|---|---|---|
| Open | Title, then one live question about what they already know (`choice` or `wordcloud`) | Shows the teacher where to start |
| Each idea | 1 or 2 slides that show it, then 1 `quiz` slide that checks it | A gap shows up while there is still time to fix it |
| Close | A short summary, then `open`: "What is still unclear?" | Tells the teacher what to repeat |

- Never more than three slides in a row without a question.
- Time: about 2 minutes for a slide, 1 to 2 for a question. Set `minutes` on the slides so the total fits. Too full: drop an idea, do not squeeze the text.
- One `leaderboard` near the end is enough, and only if the group likes to compete.

## 3. Write good check questions

- Ask about the idea, not about a word on the slide before. "What happens to the water level if the ice melts?" is better than "What is melting?".
- Each wrong answer is a real mistake a learner makes. Then the results show what they misunderstood.
- One answer is clearly right. All answers have about the same length. The right one is in a different place each time.
- On a slide that comes before a question, do not give the answer away word for word.

## 4. Speaker notes

Put `notes` on every slide a teacher talks over: what to say in two or three short sentences. On each question slide add what to do next, such as "If fewer than 7 in 10 are right, go back to the drawing and ask them to explain it to a neighbour."

## 5. Build it

1. Call `get_formats` with names `["presentation"]`. It lists the slide types, their fields and the ready-made designs you can use.
2. Every slide that explains something shows that thing, because learners remember what they saw. For a process, draw it with an `art` element on the slide's `canvas`: rain, a hill, a river running into the sea, each part labelled. For numbers, a chart. For things people know by sight, a real picture. Or a `scene` that means the same. Words next to a plain circle are not finished, and a picture that shows something else is worse than none.
3. Send the whole deck in one `create_item` call.
4. The reply lists what looks wrong. Fix all of it with `edit_slides`, also slides it calls plain, before you show the deck to the user. Set `finished` to true on the last change.

## 6. Tell the user

Keep it short: the edit link, the goal, how long it takes, where the questions are, and any fact you added. Offer one next step, such as making it shorter or rehearsing it. Start a live session only when the class is about to begin.

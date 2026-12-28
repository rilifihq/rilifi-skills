---
name: rilifi-live-quiz
description: Write and build a live RiLiFi quiz that people play together on their phones, with a PIN and a leaderboard. Use when someone wants a quiz night, class quiz, team trivia, a revision game, an icebreaker quiz or a knowledge check for a group, or wants a list of questions turned into a game, or asks for a RiLiFi quiz. Not for starting or hosting a quiz that is already made, a printed test or for one person studying alone.
---

# A quiz people enjoy playing

A good live quiz is read in three seconds from the back of a room, is fair, and has a few surprises.

## 1. Before you build

- Call `get_account` on the RiLiFi connector. If the RiLiFi tools are missing, tell the user to add and sign in to RiLiFi under Connectors on the plugin page, and offer the questions as text meanwhile.
- Look at `limits` in that reply. If no new item fits the plan (`activities.left` is 0), say so before you write anything and offer to change an existing item instead. Do not delete anything to make room. If more people are expected than `peoplePerSession`, say that too.
- Not said how many? Take 10 questions. That is about 10 minutes.
- Not said who plays? Choose from the topic, and say what you chose.
- A quiz inside a talk or lesson is not this: put `quiz` slides in the presentation, so people join once.

## 2. Write the questions

- One short sentence, best under 12 words. No "which of these is not".
- Be sure of every fact. Leave out anything that changes ("the tallest building now"), is disputed, or has two possible right answers. If the user gave a text, use only that text.
- Wrong answers are of the same kind as the right one and about as long. A volcano quiz offers four volcanoes, not three volcanoes and a river. No joke answers, no "all of the above".
- Put the right answer in a different place each time. Answers show in the order you send them.
- Order: start easy so everybody scores, hardest at about three quarters, end with one that is fun and that most can guess.
- Mix the kinds, so it feels like a game. In 10 questions: 6 or 7 normal choice, 1 true or false, 1 order or match, 1 slider. Section 3 has the shapes.
- Time (`seconds`): 15 to 20 for a short choice, 25 to 30 when there is much to read, 40 to 60 for order and match.
- Leave out `explanation` unless the user asks for explanations: players do not see it today. To explain answers on the screen, build a presentation with a content slide after each quiz slide.

## 3. The question kinds

These examples show the shape. Every question you write is about the user's topic.

```json
{ "text": "Which planet is closest to the Sun?", "seconds": 20, "options": [ { "text": "Mars" }, { "text": "Mercury", "correct": true }, { "text": "Venus" }, { "text": "Earth" } ] }
{ "text": "Pick the two gas giants.", "multi": true, "seconds": 25, "options": [ { "text": "Jupiter", "correct": true }, { "text": "Mars" }, { "text": "Saturn", "correct": true } ] }
{ "text": "A day on Venus is longer than its year.", "trueFalse": true, "answer": true }
{ "text": "Which gas do plants take in from the air?", "kind": "type", "options": [ { "text": "Carbon dioxide" }, { "text": "CO2" } ] }
{ "text": "Put these in order, oldest first.", "kind": "order", "seconds": 45, "options": [ { "text": "Printing press" }, { "text": "Steam engine" }, { "text": "Telephone" } ] }
{ "text": "Match the country and its capital.", "kind": "match", "seconds": 45, "options": [ { "text": "Peru", "match": "Lima" }, { "text": "Kenya", "match": "Nairobi" }, { "text": "Norway", "match": "Oslo" } ] }
{ "text": "How many bones does an adult human have?", "kind": "slider", "seconds": 25, "slider": { "min": 100, "max": 400, "step": 1, "answer": 206, "margin": 15 } }
```

- multi: say how many to pick. A wrong pick cancels a right one.
- type: one short word people can spell. The options are the answers you accept, 1 to 6, so add other usual spellings.
- order: 3 to 6 options. The list you send is the right answer, first to last, so never mix it yourself: RiLiFi mixes it for the players. No years or numbers in the options that give the order away.
- match: 2 to 6 pairs, both sides short, and no partner that fits two.
- slider: `margin` is how far off still counts as right. About 5 to 10 percent of the scale is fair.

## 4. Pictures

- A picture helps when it is part of the question ("Which city is this?") or shows its subject. It must not give the answer away, and it must really show that thing.
- Look in `search_photos` first. It has general photos, and you can use them right away in `imageId`.
- For one real place, animal or person use `add_image` with a picture or link from the user, or a link you opened yourself in this chat. Never write a picture address from memory: it is often dead or shows something else. Create the quiz first, then `add_image`, then `edit_questions` with the imageId. Only pictures whose licence allows it, and name the maker in the quiz description.
- No picture that fits? Leave it out. A wrong picture is worse than none.

## 5. Build it

1. One `create_item` call with format `rilifi.quiz.v1`. `get_formats` with names `["quiz"]` has an example.
2. For a party set `settings.music.on` to true. For a class or a test of knowledge consider `speedBonus` false, so slow readers are not punished.
3. Read the reply and fix every warning with `edit_questions`. Set `finished` to true on the last change.

## 6. Check before you show it

Read the quiz again as a player: is each marked answer right, is each order list in the right order from first to last, is only one right, is the place of the right answer mixed, does a picture or another question give an answer away?

## 7. Tell the user

Give the edit link, the number of questions, about how long it takes and which questions are the hard ones. Offer one change, such as easier or with a tie-break question. Go live only when the players are there: the PIN works only for that session.

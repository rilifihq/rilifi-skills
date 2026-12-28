---
name: rilifi-meeting
description: Build one RiLiFi deck that runs a whole team meeting, strategy workshop, all-hands or event, where people vote, ask and answer on their phones with one PIN. Use when someone plans a kickoff, planning session, retro, town hall, conference session, webinar or offsite and wants people to take part, or needs a live poll, Q&A, word cloud, wheel or feedback form for it. Not for steering a session that is already live, not for teaching a class, and not for a plain slide file nobody answers.
---

# A meeting where people take part

People join once. So everything that happens in one meeting goes in one deck: the slides, the votes, the questions, the quiz.

## 1. Before you build

- Call `get_account` on the RiLiFi connector. If the RiLiFi tools are missing, tell the user to add and sign in to RiLiFi under Connectors on the plugin page, and offer the run of show as text meanwhile.
- Look at `limits` in that reply. If no new item fits the plan (`activities.left` is 0), say so before you write anything and offer to change an existing item instead. Do not delete anything to make room. If more people are expected than `peoplePerSession`, say that too.
- Find what the meeting must decide or learn. If it is not clear, take the most likely one, say so and go on.
- Use the numbers, names and dates the user gave. Do not make any up. Where one is missing, leave a clear gap such as "Add the Q3 figure" and list it at the end.

## 2. Pick the right kind for each need

| What the host needs | Use |
|---|---|
| Warm the room up | `wordcloud` with one word, or an easy `choice` |
| Pick one option | `choice` |
| Put things in order, or choose the top 2 or 3 | `ranking` |
| How far people agree | `scale` with 2 to 5 statements |
| Ideas and reasons in their own words | `open` |
| Questions for the speaker | `qna`, and `qnaEnabled` so people can ask at any time |
| Check that a message landed, or some fun | `quiz`, then `leaderboard` |
| Who goes next, or a prize | `wheel` |
| Feedback after the meeting, over days | A separate form (`rilifi.survey.v1`), shared by link |
| Only one quick vote, no slides | A poll (`rilifi.poll.v1`), no deck |
| Several sessions or rooms on a day | `create_event`: a folder with one deck for each session |

## 3. Plan the time

- First live question within the first 3 minutes, so phones are out and joined.
- Something to do every 5 to 8 minutes after that. Two `open` slides in a row tire people: put a vote, a number or a short slide between them.
- Put the vote where the result is needed: before the discussion, not after it.
- Keep 15 to 20 percent of the time for questions.
- Finish with who does what by when, and a last slide with the thank you.
- Set `minutes` on the slides and `targetMinutes` in the settings so they match the length of the meeting.

## 4. Write questions that help to decide

- One thing in each question. "Is the plan clear and doable?" is two questions.
- Neutral words. "How well did the launch go?" and not "How great was the launch?".
- Options that do not overlap, with a way out such as "Not sure yet".
- For a hard topic ask about the work, never about a person.

## 5. Build it

1. Call `get_formats` with names `["presentation"]`. It lists the slide types, their fields and the ready-made designs you can use.
2. Every `title` and `content` slide gets a design in the first call: a `scene`, a `design` word, or a `canvas` with a `chart` of the real numbers or an `art` drawing. This includes the closing slides (decisions, who does what, thank you), which are easy to forget and are on the screen the longest. Use the same colours all through and no layout twice in a row. A deck with only words is not finished. Slides that collect votes can stay calm.
3. Put short `notes` on the slides: what to say, and what to ask when the result is on the screen.
4. Send the whole deck in one `create_item` call, fix everything the reply lists with `edit_slides`, also slides it calls plain, and set `finished` to true on the last change.

## 6. Tell the user

Give the edit link and the run of show as a short list with times, then anything they must fill in. Offer to rehearse it: a rehearsal counts nothing. Go live only when the meeting starts, because the PIN works only for that session.

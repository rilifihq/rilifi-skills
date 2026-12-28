# RiLiFi Skills

Five skills that help Claude make and run good live sessions in [RiLiFi](https://rilifi.com). Your audience answers on their phones with a link, a QR code or a PIN. They need no account and no app.

## What you can ask for

| Skill | Try this |
|---|---|
| Lesson | "Turn these notes into a 30-minute RiLiFi lesson with questions in between" |
| Live quiz | "Make a RiLiFi quiz about volcanoes for my class of 12-year-olds" |
| Meeting | "Build a one-hour RiLiFi kickoff for 40 people with a vote and a Q&A" |
| Live host | "Start my RiLiFi quiz and help me run it" |
| Results | "Which questions did my class get wrong most? Make a follow-up quiz" |

- **Lesson** plans the questions first, then builds the slides around them, with speaker notes.
- **Live quiz** writes clear questions, fair wrong answers and a mix of question kinds.
- **Meeting** puts slides, votes, questions and Q&A in one deck, so people join only once.
- **Live host** starts the session, follows who joins and answers, moves on when you say so, and helps with audience questions. On the Free plan you press the buttons and approve questions yourself on the screen.
- **Results** tells you what the answers mean and what to do next.

## Set up

1. Add this plugin in Claude.
2. On the plugin page, open Connectors, add RiLiFi and sign in. No account yet? A free one needs only your email and a 6-digit code.
3. Ask for one of the things above.

Step by step help: [rilifi.com/help/ai-apps](https://rilifi.com/help/ai-apps)

## What the RiLiFi tools can do

The plugin uses the RiLiFi connector. When you ask, its tools can do this in your RiLiFi account:

- **Create and change:** items, folders, your name and your language.
- **Publish:** start a live session or open a form. Anyone with the link or PIN can answer.
- **Send:** email an invitation to each person you add to a folder.
- **Change access:** add people to a folder, change what they may do, or remove them.
- **Delete:** slides, questions, whole items, and folders with everything in them. This cannot be undone. Deleting an item or a folder shows a preview first.
- **Run a session:** move it forward, end it, and approve or remove audience questions.
- **Read:** your items, results and reports. People appear as Person 1, Person 2 unless you allow names.

The tools cannot make payments or change your password, email, plan or billing.

## What data it uses

The skills are text only. They run no code and send nothing by themselves. When you ask Claude to make or read something, Claude uses the RiLiFi connector at `https://api.rilifi.com/mcp` with your RiLiFi sign-in. It sends the content you asked for, such as questions and slides, can search photos or add a picture from a link, can read your items and results, and can start, steer and end a live session when you ask. What Claude may do is set by the permissions you choose at sign-in, and you can disconnect at any time in RiLiFi under Settings, Apps.

- [Privacy](https://rilifi.com/privacy)
- [Terms](https://rilifi.com/terms)

## Help

Write to hello@rilifi.com or use [rilifi.com/contact](https://rilifi.com/contact).

## License

MIT, see [LICENSE](LICENSE). The RiLiFi name and logo are not part of the license.

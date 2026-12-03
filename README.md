# AskSia

Flashcards and lecture answers, connected to your AskSia account.

AskSia brings stored exam questions, Chinese vocabulary memory cards, and your own saved course records into a compatible AI client.

## What you can do

- Start a TOEFL, IELTS or SAT welcome pack with five vocabulary cards and one stored question. SAT defaults to reading and writing; ask for mathematics when needed. JLPT N3 and N2 welcome packs contain a question only.
- Practice questions from AskSia's own question bank. Answer one question at a time, then receive server grading, stored explanations and a saved practice result. Existing section estimates and targets are shown when available; practice does not create or advance a study plan.
- Review vocabulary with Chinese meanings, word breakdowns or whole-word memory, memory hooks, examples, and available synonyms and images. Flip the card and choose whether you remembered it. AskSia saves the result and schedules review.
- See your existing exam plans, the next unfinished study day, and vocabulary review counts. These tools do not provide a detailed daily task list.
- Read your own saved lecture notes, transcripts and course materials. Search for words or phrases and follow source links, including recording timestamps where available. Search is literal, not cross-language semantic search.

Available questions and cards depend on the exam and stored content. Empty results are reported without inventing replacement AskSia material. A remembered word is not necessarily mastered and can be due again later the same day.

## Connect your account

The production MCP endpoint is:

```text
https://api.asksia.ai/mcp
```

Use one of the following connection methods. Client features and workspace permissions vary.

### Add the MCP service directly

In a compatible ChatGPT or Claude client, add the endpoint as a custom MCP server or connector, then follow its OAuth sign-in flow. Sign in with your AskSia account, review the requested permissions, and approve the connection. Start a new conversation and select AskSia.

Direct connections provide the server's tools and supported card UI. They do not install the three skills bundled in this repository.

### Install the Claude Code plugin

In a Claude Code session:

```text
/plugin marketplace add Asksia-ai/Sia-Mcp
/plugin install asksia@asksia
```

Run `/mcp`, select AskSia, and complete authentication in your browser. Keep Claude Code open until authentication finishes, then start a new session.

If you received `asksia-claude-production.zip`, extract it to a folder you keep on your computer and use the local marketplace instead:

```text
/plugin marketplace add "/absolute/path/asksia-claude-production"
/plugin install asksia@asksia-production
```

Choose either the repository or local ZIP installation to avoid duplicate connections.

### Install the ChatGPT desktop bundle

If your desktop client supports the local marketplace installation path:

1. Extract `asksia-chatgpt-production-install.zip` on the computer running ChatGPT.
2. Open a terminal in the extracted folder and run `codex plugin marketplace add .`. This requires a compatible Codex CLI.
3. Restart the desktop client, find the AskSia source under Plugins, and install `asksia@asksia-production`.
4. Complete AskSia sign-in and authorization, then start a new conversation with the plugin enabled.

Keep the extracted folder in place. The plain `asksia-chatgpt-production.zip` is the portable plugin package; it does not contain the local marketplace wrapper.

The complete plugin includes `getting-started`, `exam-practice` and `vocab-review`. The remote service provides the tools and card UI; installing a ZIP does not install a local AskSia server.

## Try asking

- "I'm taking the TOEFL in December. Use AskSia to get me started."
- "Give me 10 IELTS vocabulary cards."
- "Give me 5 TOEFL reading questions."
- "Show my exam plans and the next unfinished study day."
- "Find 'equilibrium' in my saved lecture notes or transcripts."
- "Show my vocabulary review progress for the exam we're studying."

When using cards, try to recall the meaning before flipping. For a requested vocabulary quiz, the workflow reads AskSia's stored meaning after you submit answers, then records each answered word according to correctness. This is vocabulary review, not a question-bank exam score.

## Permissions and access

Sign-in takes place on AskSia's website through OAuth. Do not put passwords, access tokens or API keys into the conversation or plugin configuration.

The connection can request `progress.read`, `practice` and `vocab`. Course access additionally requires `courses.read`; an existing practice authorization does not automatically grant course access. Course tools read only records belonging to the connected account and do not modify or delete them.

Reading plans, vocabulary progress and authorized course records works at zero credits. Serving practice content, grading answers and saving vocabulary reviews require a positive AskSia credit balance. These stored-content tools do not themselves deduct model credits. See [What are credits?](https://www.asksia.ai/help/what-are-credits?utm_medium=mcp) for an explanation.

Submitted practice answers and vocabulary reviews are saved to your AskSia account. A retry using the same handle returns the first saved result rather than recording another attempt.

## Troubleshooting

- **Authentication did not finish:** keep the originating client open and start a new authentication attempt. Do not reuse an old browser authorization tab.
- **Tools or cards look outdated:** for a custom MCP connection, refresh its tools and start a new conversation. To update bundled skills, update the installed plugin as well.
- **No card UI:** use the text review flow supported by the client. Card rendering depends on the host's UI support.
- **No courses or missing text:** check the connected account and course permission. Missing or unavailable source content is reported as such.
- **Long conversations:** the host's context limit still applies; start a new conversation when needed.
- **Save or share an image:** whole-card images can be opened for saving or shared as links when available. Browser and device permissions determine whether sharing or clipboard access is available.

## Data and support

AskSia returns the requested study content and progress to the AI client you connected. With course permission, this can include your saved notes, transcripts, course-material excerpts and source links. AskSia retains practice answers, vocabulary review state and necessary service activity. The AI client may retain conversation content under its own settings and policies.

Disable or remove the AskSia connection through your client when you no longer want to use it. Removing a connection does not delete existing AskSia study records.

- [Website](https://www.asksia.ai)
- [Support](https://www.asksia.ai/contact-us)
- [Privacy policy](https://www.asksia.ai/policies/privacy)
- [Terms of service](https://www.asksia.ai/policies/termofuse)

See `LICENSE` for usage rights.

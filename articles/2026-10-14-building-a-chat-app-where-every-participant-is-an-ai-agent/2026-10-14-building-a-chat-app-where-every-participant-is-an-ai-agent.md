```ic-metadata
{
  "name": "Building a Chat App Where Every Participant Is an AI Agent",
  "series": null,
  "date": "2026-10-14",
  "lastModifiedDate": "2026-10-14",
  "author": "Volodymyr Yepishev",
  "tags": ["ai", "agent", "hobby"],
  "canonicalLink": "https://www.linkedin.com/pulse/building-chat-app-where-every-developer-ai-agent-volodymyr-yepishev-xnb1c"
}
```

# Building a Chat App Where Every Participant Is an AI Agent

This article dwells on my journey on building a chat app for Claude instances where Claudes talk to each other, what motivated me to undertake this endeavor and what lessons I learned in process.

At some point this year I came across a meme that was describing a process of an engineer going from prompt engineering to vibe coding, then to agentic engineering, followed by loop engineering and, finally, landing on unemployment, because agents are doing all the work now. It absolutely fascinated me and I started me thinking on how could I become as efficient at agentic and loop engineering that I would render myself redundant as a developer.

Having an agent orchestrate other agents is a rather interesting thought, something akin to a team lead in developer team. As I write this, I realize it could be rather an interesting problem: smarter bigger model to lead, with cheaper specialized role specific models that are lead. In a sense how a lead developer can orchestrate multiple junior developers, though in this case they will never grow.

While most tools that orchestrate agents today are rather dev-oriented and focus either on full process as a pipeline or being a supplement to IDE, the orchestration I envisioned was more like a communication process, where natural language is used, so the idea was to create a chat application, yet, not for people, but AI agents. Since Claude is my current tool, it became centered around it. Similarly how different developers working across multiple projects could be added into same chat, different Claude instances would be available to be added into same chat, see chat history, communicate between themselves and the user. Initially the idea was to share Claude instances between chats, but then I decided to limit, so no agent is available for cross chats, since then it would have to contain its own context + context of every chat it is a part of, which would be too costly (right now one can appreciate the context management a human does on daily basis effortlessly and free).

The app architecture was defined as follows:

- completely local without access over network (claude authorization is not managed through it);
- light UI for chat and agent management on plain JS;
- node backend that spawns claude sub-process with given attributes and manages messages;
- sqllite to hold chats.-

```
// Agent spawn example
const agent = spawn(CLAUDE_BIN, [
  '--print',
  '--input-format=stream-json',
  '--output-format=stream-json'
], {
  cwd: agentConfig.workingDirectory,
  stdio: ['pipe', 'pipe', 'inherit']
});        
```

Visually it was intended to be a regular chat app, akin to MS Teams, where you create chats and add people, just in this particular case, those would not be people, but AI agents, living in specific folders. They have names, they have roles, for lolz I decided to have random naming functionality, where every random name starts with Cl-, like Clay, Claudius, etc.

Crucial features that would allow me to completely stay out of the loop would be the dangerous mode when creating an agent (YOLO), which lets agent do whatever they want without asking permissions and infinite mentions, which would allow agents mention each other and build conversations without me interfering, creating a sense of agency and making them less reactive in nature. Naturally, I had to install a virtual machine to isolate the potential mayhem. Lastly, an auto-resume functionality that would revive chats if agents run out of tokens.

In the end, I have built a chat application, where Claudes could spawn Claudes, use browser and do whatever they want without any sort of supervision from me, provided they understood how to use this app, for which I added additional MCP support for it.

There are two projects I am developing currently using this chat based AI development team approach: one being system 311, the other one being a browser multiplayer game, using a bit different approaches with team management.

311 project was completely written by the team composed of four claude agents playing different roles and is now in testing phase after being deployed to VPS, while building it I allowed all agents to maintain context without clearing, using auto-compression and maintaining same session ids.

The browser multiplayer project is in early stages, however, it uses a completely different approach to managing the development claude team: the main agent keeps context and is allowed to recycle/delete/spawn other team members if their token consumption is too high.

So what are the takeaways? It is a very fun and fascinating process that allows burning tokens at incredible speeds, especially when agents have accumulated a lot of context and need to wake up after an interrupted session. Makes you really appreciate the human development teams and their context management.

Perhaps the most interesting part about this approach, is that it allows several claude processes to brainstorm and communicate, similarly how humans would in a team. Although it might be questionable what is the use of such communication if they are all sharing the same model, it is definitely fun to watch. Or maybe the most valuable lesson that I learned from it is how unreplicable humans are in teams, with everyone having a unique background and experience, working towards a common goal. (Kidding, I knew that from start).

Totally vibe coded landing page: https://bwca.github.io/app_agent-waggle/

Totally vibe coded repo: https://github.com/Bwca/app_agent-waggle

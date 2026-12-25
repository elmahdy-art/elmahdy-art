# Mohamed Elmahdy

I'm a graphic designer in Washington DC, and I worked for the World Bank from 2023 to 2026, mostly on publications. AI has been part of my production work since 2024. In December 2026 I finished Virginia Tech's [Applied Agentic AI certificate program](https://badges.parchment.com/public/assertions/TQ6Io6Y8RkeefGAic9ivXQ), and this page is where I keep what I build with it.

Claude Code writes most of the code here. I decide what gets built and check the results.

## The report that passed itself

My course capstone is a team of four AI agents that researches a market and writes a launch plan. I built it twice, in CrewAI and in n8n, starting from the course's code. On the first run a script scored the research and handed its numbers to the agent writing the report, with an instruction to use them. The report came out with four passes.

| | The report said | The script found |
|---|---|---|
| Questions answered | 13 of 13 | 7 of 13 |
| Good sources | 8 of 13 | 4 of 14 |
| Links | 0 broken | 3 that no search had returned |
| Time | under 15 minutes | 20.4 minutes |

Now code writes that table. Unanswered questions go back to the researcher once, and a finding gets cut if none of the tools returned its link. In the next seven full runs every link came from the tools, though only two of the seven hit all four targets. Those runs also used a stronger model, so some of the gain comes from that.

[See the agents](https://github.com/mAhDy505/market-research-agents)

## One job, six ways

This job search agent reads postings, checks them against a candidate's rules and writes a short list. It never sends an application. I built the same one in LangChain, LangGraph, CrewAI, AutoGen and n8n, plus a plain Python version of the steps that need no AI. In the free test all five AI versions sort the jobs the same way, and CrewAI sends 64% more text than LangChain to do it. On a real run, a Qwen model on my own PC put all nine test postings on the right list.

[See the six versions](https://github.com/mAhDy505/one-job-six-ways)

## Job desk

Job desk is a job search system that anyone can run on their own computer. You fill in a form about the work you want, and it reads the public job pages of the employers you name, keeps a short list and says why it ruled out the rest. It has a tracker and a memory for your rules, and all of it stays in plain files in one folder. It never applies for you.

[See Job desk](https://github.com/mAhDy505/job-desk)

## A portfolio that AI assistants can read

My design portfolio, [elmahdy.art](https://elmahdy.art), has its own MCP server. Connect an assistant to it and you can ask about my projects, my experience or any page on the site.

```
claude mcp add --transport http elmahdy https://elmahdy.art/mcp
```

[See how it works](https://github.com/mAhDy505/portfolio-mcp)

## Fonts

Two display fonts, drawn from scratch in code. Inverso hangs its letters from the line instead of standing them on it. No cops looks like a ransom note, with six clippings of every letter. They come with a page where you can type in both, copy a text version and download the files.

[See the fonts](https://github.com/mAhDy505/font-library)

## Design work

Most of what I make is still design. The projects are on [elmahdy.art](https://elmahdy.art) and [Behance](https://www.behance.net/elmahdy), and I'm on [LinkedIn](https://www.linkedin.com/in/mohamedelmahdy). You can write to me at mo@elmahdy.art.

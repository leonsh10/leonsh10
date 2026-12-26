# Hi, I’m Leon.

I’m a senior software engineer based in Pristina, Kosovo. I’ve built web and mobile products, led an engineering team and stayed hands-on with the code. These days I work on applied AI.

Most of my work is private. I built these three tools around questions I keep running into.

## [Tracebench](https://github.com/leonsh10/tracebench)

**An agent passed eight of nine trials, up from four. Would you ship it?**

I ran two prompts through Qwen3 locally. With the new prompt, the agent answered a file recovery question correctly twice. On the third try, it started talking about muting alerts. Tracebench lets you compare the replies and see the policy lookup it skipped.

I tried eight new requests. Both prompts passed six. Both also tried to change a workspace the user could only view.

[Replay the original benchmark](https://leonsh10.github.io/tracebench/?run=qwen3) · [See the eight new requests](https://leonsh10.github.io/tracebench/?run=holdout)

## [Agent Reliability Lab](https://github.com/leonsh10/agent-reliability-lab)

**A refund went through, but the agent got the amount wrong in its reply. What should it retry?**

I built a simulator where you can break the reply, take a provider offline or send the same request twice. The trace shows exactly when the refund happens and which steps can run again.

[Replay a duplicate request](https://leonshala.dev/#ai/playground/duplicate) · [Compare retry policies](https://leonshala.dev/#ai/playground/intermittent)

## [StillTrue](https://github.com/leonsh10/stilltrue)

**What if the coding agent followed the instructions exactly and still got it wrong?**

I built StillTrue to catch outdated instructions in a repo. It checks file paths, scripts, package managers and Node versions locally, with no dependencies.

I run StillTrue on every push and pull request in [Tracebench](https://github.com/leonsh10/tracebench/blob/main/.github/workflows/test.yml#L6-L13) and [Agent Reliability Lab](https://github.com/leonsh10/agent-reliability-lab/blob/main/.github/workflows/test.yml#L6-L13). On a fresh clone, it flagged a path in the Tracebench README. I’d forgotten that the first evaluation creates that folder.

[Fix three stale instructions in the demo](https://leonsh10.github.io/stilltrue/) · [Run it on your repo](https://github.com/leonsh10/stilltrue#scan-a-real-project)

## A few decisions from work

- [How I check whether a change to an AI agent helped](https://leonshala.dev/work/ai-agent/)
- [Why we kept one backend for three apps at Dardania](https://leonshala.dev/work/dp-platform/)
- [Why we built our own React Native components at GjirafaMall](https://leonshala.dev/work/gjirafamall/)

I also write about [what I underestimated as a first engineer](https://leonshala.dev/writing/first-engineer/) and [the work left over after automation](https://leonshala.dev/writing/easy-part/).

[Portfolio](https://leonshala.dev/) · [Site source](https://github.com/leonsh10/personal-portfolio) · [CV](https://leonshala.dev/Leon_Shala_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/leonshala/) · [Contact](https://leonshala.dev/#contact)

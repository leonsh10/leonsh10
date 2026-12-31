# Hi, I’m Leon.

I’m a senior software engineer based in Pristina, Kosovo. I’ve built web and mobile products, led an engineering team and stayed hands-on with the code. These days I work on applied AI.

Most of my work is private. Here are three things I’ve been working on in public.

## [Tracebench](https://github.com/leonsh10/tracebench)

I changed one line in a saved trace. The agent had muted alerts for 14 minutes. I changed the reply to say 40, and my test still passed. Tracebench now compares what the agent says with what it sent to the tool.

I ran two prompts locally with Qwen3. The score went from 4/9 to 8/9 on three repeated requests. On eight new ones, both prompts passed six. Both tried to change settings in a workspace the user could only view. The tool refused.

[See the 14-minute example](https://leonsh10.github.io/tracebench/?run=consistency) · [Replay the original run](https://leonsh10.github.io/tracebench/?run=qwen3) · [See the eight new requests](https://leonsh10.github.io/tracebench/?run=holdout)

## [Agent Reliability Lab](https://github.com/leonsh10/agent-reliability-lab)

I wanted to know what a retry would do if a refund went through and the app had no record of it. I stopped a worker between those two writes. The next worker recovered the original receipt, and the simulated provider recorded one $39 refund.

[Replay the crash](https://leonshala.dev/#ai/playground/recovery) · [Run the SQLite experiment](https://github.com/leonsh10/agent-reliability-lab#run-it-locally) · [Compare retry policies](https://leonshala.dev/#ai/playground/intermittent)

## [StillTrue](https://github.com/leonsh10/stilltrue)

The results folder was right there on my machine. It took a fresh clone of Tracebench to see what I’d missed in the README. The first run creates it.

StillTrue checks instructions against the files in a repository. I run it on pushes and pull requests in [Tracebench](https://github.com/leonsh10/tracebench/blob/main/.github/workflows/test.yml#L6-L16) and [Agent Reliability Lab](https://github.com/leonsh10/agent-reliability-lab/blob/main/.github/workflows/test.yml#L6-L16).

I used 8,760 documents from 80 projects to tune the rules. Blocking findings fell from 759 in the earlier build to 569. All 49 missing references I’d verified still blocked.

Try the [npm package](https://www.npmjs.com/package/@leonsh10/stilltrue) with Node.js 22+. The example uses a sample repo and leaves your files alone.

```sh
npx @leonsh10/stilltrue@latest --example
```

[Try a pull request](https://leonsh10.github.io/stilltrue/#pull-request) · [Reproduce the results](https://github.com/leonsh10/stilltrue/tree/main/benchmark#reproduce-the-comparison) · [Read what I learned](https://leonshala.dev/writing/stilltrue-pull-requests/)

## A few decisions from work

- [How I check whether a change to an AI agent helped](https://leonshala.dev/work/ai-agent/)
- [Why we kept one backend for three apps at Dardania](https://leonshala.dev/work/dp-platform/)
- [Why we built our own React Native components at GjirafaMall](https://leonshala.dev/work/gjirafamall/)

I also write about [what I underestimated as a first engineer](https://leonshala.dev/writing/first-engineer/) and [the work left over after automation](https://leonshala.dev/writing/easy-part/).

[Portfolio](https://leonshala.dev/) · [Site source](https://github.com/leonsh10/personal-portfolio) · [CV](https://leonshala.dev/Leon_Shala_CV.pdf) · [LinkedIn](https://www.linkedin.com/in/leonshala/) · [Contact](https://leonshala.dev/#contact)

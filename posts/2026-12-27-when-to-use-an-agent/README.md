# When is an AI agent worth using, and how can you tell if it’s better?

**English** | [简体中文](README.zh.md)

A subway line shuts down unexpectedly. Your navigation app picks up the news and reroutes you. It just changed its next move in response to feedback. Does that take a large language model?

If the system already knows which stretch of track is out of service, a routing algorithm can recalculate the trip. Even if the only source is a written notice, you could ask a model to read it once, extract the affected stations, and hand them off to the same algorithm.

So when someone tells me a task is complicated and requires adapting to feedback, I have one more question. **Which decision is worth handing over to the model?**

## When should the model choose the next step?

Suppose you’re changing trains and need an elevator to get between floors. A notice says, “Elevator 3 on the north side is out of service.” First you need a station map to see which platform it serves. If the outage affects your transfer, you’ll need to find out whether the temporary passage has an elevator.

Notice when you learn what to look up. You don’t know which elevator to check until you read the notice. You don’t know whether to investigate the temporary passage until you see the map. That’s what I mean by an agent here. As new information comes in, the model decides what to look up, what to do next, or when to stop.

If every station has a structured inventory of its equipment, though, you can write a fixed workflow to look up the elevator, check the passage, and recalculate the route. Even if the information is scattered across several documents, try giving them all to the model in one call if you can get them right away.

**An agent can save time by choosing the right next step when the clue to that step is buried in the previous result and checking every possibility up front would cost too much.** You still need to know how often it chooses well and who will catch a mistake.

![Run a controlled comparison on real cases if the losses justify the effort, feedback changes the next step, rules or algorithms would be costly, and you can verify results and limit risks.](assets/decision.en.svg)

The chart ends with a controlled comparison. Take the station map. It can tell you how the passages connect, but can it tell you whether an elevator is working right now? Without live status data, the system should tell you what it still needs to know. Reading more old notices won’t settle the question.

<details>
<summary>What else would I try first on other tasks?</summary>

| Bottleneck | What to try first | When to try an agent |
| --- | --- | --- |
| Matching records at scale | Normalize the data, try fuzzy matching or a classifier, and send low-confidence matches to a human | Different mismatches call for evidence from different sources |
| Too many combinations | Search, constraint solvers, or recalculation using the latest state | You first need to uncover missing constraints in unfamiliar material before passing them to a solver |
| Frequent exceptions | Branches, loops, retries, or several model calls | You only learn which actions to take when a new exception arises, and maintaining the branches is expensive |
| Hard-to-find information | Retrieval-augmented generation (RAG) with multiple search strategies, reranking, and a fixed number of retrieval rounds | A new entity or contradictory evidence surfaces in the last result, and following every lead would cost too much |
| Hard-to-interpret information | Give the model all the evidence, clear criteria, and a structured output format in one call | Only after taking action do you learn which assumption was wrong and where to look instead |

You can combine these approaches. Give each one a chance to improve on the same development cases. If one extra rule lets a fixed workflow catch up, let it win.

</details>

## The agent won. What made the difference?

Suppose we try two approaches with the same model. Both start with just the transfer request and the outage notice. The first time, the model answers directly and picks the wrong passage. The second time, it decides what to look up, finds the station map, and picks the right passage.

Maybe the second try worked simply because the model got to see the map. Let’s repeat the first try, adding just the map the agent found to the original request and notice. **Can the same model now pick the right passage in one call?**

If it can, we know that in this case, one call is enough once the model has the map. To find out whether the model needs to plan the search itself, we still have to compare it with a fixed lookup procedure.

**Which system should we use?** Give the same requests to an off-the-shelf tool, a program with human help, a fixed workflow, and an agent. Let each use the model, caching strategy, and retrieval method that suit it best. Give them the same permissions, deadlines, and acceptance criteria. A cheaper approach can leave some of the budget unspent. Count people’s time wherever they’re involved.

**How much do we gain by letting the model choose the next step?** Hold the model version, available information, tools, and budget constant. Change one design choice at a time and see how much of the advantage remains. This is called an **ablation study**.

| What to change | What it might mean if this matches the agent |
| --- | --- |
| Give the same model the material the agent found and ask for an answer in one call | Finding the evidence may be the hard part. Interpreting it may take only one call. |
| Let a fixed workflow branch on results, double-check them, and stop early | Predefined branches already make good use of feedback. |
| At a similar cost, let a fixed workflow retrieve more candidates and verify each one | Extra computation alone might explain the difference. |

The first test is purely diagnostic. In production, someone still has to find the map, and that work costs something. To compare how well the agent and the fixed workflow retrieve information, give both the same access and let each find the map. If the budget allows, repeat both searches with another model and see whether the agent keeps its lead.

[Table 1 of the ReAct paper](https://arxiv.org/html/2210.03629v3) has an interesting pair of results. Compared with step-by-step reasoning alone, alternating reasoning and retrieval raised accuracy on the FEVER fact-checking task from 56.3% to 60.9%. On HotpotQA, where questions require combining several pieces of information, the exact match rate fell from 29.4% to 27.4%. The two approaches also had access to different external information. The scores alone tell us little about how much the model gained by choosing its next step.

## Choosing the right cases may matter more than running more trials

I use separate sets of cases for different questions.

| Cases | How to select them | What they tell you |
| --- | --- | --- |
| Everyday requests | Take consecutive or random requests as they come in. Record how many you screened. | How much time do we save or how many errors do we prevent per 100 requests on average? |
| Real cases that are hard to get right | Include rare conflicts, costly failures, and successes that are easy to misjudge. | Where do we improve? Which cases did we get right before and now get wrong? |
| Paired tests | Keep the starting point fixed and change one crucial piece of feedback. Also try rewording it without changing the facts. | Does the system change course when it should and stick to its choice when it should? |

For the same transfer, first have the equipment record show that the elevator connecting the platforms is out. Then change the record so the outage affects only an elevator to the street. In the first case, we need another passage. In the second, we can keep the original route. Now change only the wording of the notice and see if the system changes its mind for no reason.

<details>
<summary>How I guard against cherry-picking, answer leaks, and grading my own work too generously</summary>

- Keep cases about the same event, versions of the same work, or examples from the same template together. Separate development cases from held-out tests. If you change the workflow after seeing test results, validate it on fresh cases.
- Write down acceptable answers, required conditions, prohibited actions, and when to stop. Hide existing answers, later revisions, and system names. Check the outcome against an independent source or the final state. Allow more than one valid route.
- A few days later, reassess disputed cases and a random sample of ordinary ones. Set aside cases you can’t judge. They don’t count as correct refusals. Check model grades against human judgments and return to the original evidence for consequential disagreements.

</details>

## Are a few more correct answers worth it?

Suppose we test two versions on the same 60 questions. Both get four more right than the original workflow. Match up the answers question by question and a difference emerges.

| Version | Wrong before, right now | Right before, wrong now | Net gain in correct answers |
| --- | ---: | ---: | ---: |
| A | 4 | 0 | 4 |
| B | 12 | 8 | 4 |

**Two versions can improve accuracy by the same amount and introduce very different numbers of new errors.**

Before running the experiment, I decide which outcome I most want to improve and which mistakes I can’t accept. For automated processing, I’d measure the share of requests completed in full and on time. For assisted review, I’d measure human time per 100 requests at the same quality level. If the system can say “I don’t know,” I also want to know how many requests end up with a person.

| What to check | What to record at a minimum |
| --- | --- |
| Did the job get done? | Check the final state and every required condition. Count automatic completions, cases rescued by people, justified stops, and cases that slipped through incorrectly. |
| Is it reliable and safe? | Run preselected ordinary and difficult cases several times each. For each set, count cases that succeeded on the first try, succeeded every time, or had a serious failure. Distinguish attempts to exceed permissions, blocked actions, and actual harm. |
| Is it worth the wait and the cost? | Divide the total cost of all attempts by the number of successes that met every requirement. Record total human time, timeouts, and the slowest cases. Include failures, retries, review, and maintenance. |
| Why did it succeed or fail? | Save redacted inputs, tool arguments and responses, key evidence, reasons for stopping, and version information. Look for wasted calls, missed checks, duplicate actions after recovery, and premature exits. |
| Can we maintain it over time? | Rerun cases after changing the wording, tool version, or response format. Count regressions and time spent diagnosing and fixing them. Distinguish replays of recorded responses from live runs. |

<details>
<summary>Do 60 incident-free trials mean the risk is low?</summary>

Those 60 trials alone can’t tell us. Suppose we’re worried that the system might send someone who needs an elevator to one that’s out of service. If only 20 of the 60 transfers involved an elevator outage, we’ve tested that risk only 20 times. A rare mistake could easily go unseen.

I’d also try situations where it’s easy to go wrong, such as a station with several elevators and only one outage. That helps us find out when the system gives bad directions. To estimate how often passengers encounter the problem in daily use, we still need a sample of everyday transfer requests.

</details>

<details>
<summary>How much do we save by preventing mistakes?</summary>

Suppose we send all 10,000 requests to the agent. Even after counting incidents the agent caused, we have four fewer incidents than with the original workflow. At 500 yuan per incident, that saves 2,000 yuan. But an extra 0.25 yuan per request adds up to 2,500 yuan across 10,000 requests. Using the agent costs us 500 yuan more overall.

We could cut costs by sending only difficult requests to the agent and keeping the original workflow for routine ones. Would we still prevent four incidents?

I’d sample requests classified as routine and have the agent try them too. If the original workflow makes a mistake the agent could have prevented, routing only difficult cases to the agent may leave worthwhile opportunities on the table. We need to recalculate both incidents prevented and money saved under this arrangement.

</details>

<details>
<summary>Further reading on fixed workflows, time spent, and reliability</summary>

| Original sources | What I take from them and where the evidence stops |
| --- | --- |
| [IRCoT](https://arxiv.org/abs/2212.10509) and [Adaptive-RAG, Table 1](https://arxiv.org/html/2403.14403v1) | A fixed retrieval loop can use intermediate clues. With GPT-3.5 in Adaptive-RAG, routing by question achieved 37.97% exact match at a relative time cost of 1.46. Always using multiple rounds achieved 38.13% at 3.33. Routing is worth testing. |
| [Agentless](https://arxiv.org/abs/2407.01489) | A predefined sequence of localization, repair, and validation solved 96 of 300 SWE-bench Lite tasks, beating the open-source agents in that comparison at the time. Results may differ for other models and tasks. |
| [AlphaEvolve in production](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) | The team reports that a scheduling algorithm it found recovered an average of 0.7% of Google’s global computing resources. Reuse at scale can magnify small gains. That leaves open whether each scheduling decision warrants a model call. |
| [METR randomized trial](https://arxiv.org/abs/2507.09089) and [follow-up](https://metr.org/blog/2026-02-24-uplift-update/) | Across 246 tasks, 16 developers estimated that they saved 20% of their time. They actually took 19% longer. The tools available then and the choice of participants and tasks limit how far we can generalize. |
| [τ-bench](https://arxiv.org/abs/2406.12045) and [AgentDojo](https://arxiv.org/abs/2406.13352) | The former checks final states and repeated success. The latter tests safety when tools return untrusted content. We still need trials with real users. |
| [AI Agents That Matter](https://arxiv.org/abs/2407.01502), [Anthropic’s engineering guide](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents), and [an audit of grading flaws](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) | In order, these explain why we should measure cost alongside quality, evaluate outcomes separately from the steps taken, and check whether tests reject valid solutions. |

</details>

Back to that subway transfer. If a station equipment list lets the app calculate the right route, keeping that list up to date may be the best use of your money. Before I’d pay for each extra model call, I’d want to know **which new clue changed the next step, why the original workflow would have missed it, and what that decision actually saved someone**.

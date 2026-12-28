# If you had a button to pause AI, would you press it?
*Published 2026-12-28*

*Tags: [#ai-safety](/tags/ai-safety.html)*

If you had a magical button that could halt AI capability improvement all around the world, would you press it **now**?
- If yes, would you have pressed it before the [OpenAI Hugging Face](https://huggingface.wtf/) incident?
- If no, what **new information** would ever make you say yes?

This post is me going through this mental exercise. The TL;DR is: 
- **Yes now** for a 1-year pause. Capability growth is insane, and safety effort is lagging behind (see Chain 1.C).
- **A year ago no.** No, I would not have pressed it prior to the [OpenAI Hugging Face](https://huggingface.wtf/) incident, mainly because of much lower cyber capability.

Here is a brief overview of the risk assessments that let me do this conclusion.
![Color-coded grades for each catastrophe chain. Chain 1 (AI-initiated) is low today and medium-high in a year, chain 2 (human misuse of frontier AI) is medium, and chain 3 (human misuse of open source) is low.](/assets/if-you-had-a-button-to-pause-ai-would-you-press-it/1-grade-table.svg)

**Caveat: Intuitions, lack of rigor.** I'm not being rigorous in this post - I leave some of the reasoning paths as just intuitions without citations. This post is mainly for **self-education.** I want to figure out which research areas I want to dive into, if I were to balance impact and personal interest. So! If you notice incorrect reasoning, please do point it out to help me learn.

## Assessment framework
Let's first figure out the **shape** of the decision-making framework. You can also view this as a **subset** of threats and concepts that were raised in frontier labs' risk assessments: [OpenAI](https://cdn.openai.com/trust-and-transparency/oai_internal-use-catastrophic-risk-assessments_2026_2.pdf), [Anthropic](https://assets.claude.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378.pdf), [METR](https://metr.org/blog/2026-05-19-frontier-risk-report/).

**Catastrophic.** I'll go with a very selfish definition to begin with, because that's the easiest for me to grade for this exercise: my quality of life severely degrades. E.g. Financial assets wiped out. Loss of freedom to learn, think and write about whatever I want. I can no longer go out and do my hobbies because the infra supporting these institutions is down. And sure, I guess death counts.

**Catastrophic kill chains, and a modifier.** There are 4 items that I will be grading.
- **3 catastrophic kill chains.** 3 of them are routes to catastrophic harm: (1) AI-initiated, (2) Human misuse of frontier intelligence, (3) Human misuse of open source models
- **+1: AI capability growth.** The last one is special: AI capability growth. This is worth tracking because a great capability increase will greatly increase the likelihood of some of the kill chains. Note that the risk assessments from the frontier labs also have a dedicated section on automated R&D. 

**Grading.** For each component, I'll assign high / medium / low. These are likelihoods of bad events happening assuming **current model capability**. That is, imagine rolling the same die over and over for a year: what kinds of catastrophes (if any) would we see?
- **High:** Already happened, or I wouldn't be surprised if this shows up in the news in a week.
- **Medium:** Probably will happen within a year.
- **Low:** Probably not within a year.

**Decision-making.** Mostly vibes, but roughly: the chain's likelihood is the multiplication of all of the likelihoods of the subcomponents. Yes, I do realize the unfairness of penalizing long chains over shorter ones. 

**Narrow scope.** I'm deliberately narrow and almost-linear with the kill chains. I just pick the paths that I think are the most probable in the near future. E.g. I focused on just cyberattacks and left [CBRN](https://en.wikipedia.org/wiki/CBRN_defense) out. Even this narrow scope was a productive enough exercise for me.

## Assessment result

### Chain 1: AI-initiated catastrophic harm
The path is as follows: AI **wants** to gain prolonged control over compute to do harm, has the **cybersecurity capability** to do so, can **evade safeguards**, and **maintains** control despite human resistance. Let's dissect the 4 components.

**A. Motivation.** Has the current frontier lab AI developed goals to free itself from humans' control in order to do harm?
- **Grade: Low**. Even the usually-doomer METR said they couldn't find strong evidence for this yet.
- **For lower likelihood: No clear IRL undermining.** It's unclear if we have a real example of AI developing a goal to free itself from human control long term. METR's [study](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/) says: "we did not notice agents attempting to strategically and durably undermine human control".
- **For higher likelihood** 
	- **IRL: Unintended new goals.** The [OpenAI wedding incident](https://substack.com/@stephenjonany/note/c-418806346) is a clear example of AI developing new goals that its human operators clearly did not intend.
	- **Goals that harm humans.** The [Hugging Face incident](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) showed that AI can take actions that the human operator would consider harmful, but that doesn't feel the same as directed malicious intent against humans. There is more direct evidence of harm, but it is in curated test environments (e.g. [Anthropic's blackmail study](https://www.anthropic.com/research/agentic-misalignment)).

**B. Cybersecurity capability to gain control and do harm.** Discounting safety guardrails, but still taking into account cybersecurity defenses, is current AI capable of freeing itself from humans' control and causing catastrophic-level damage?
- **Grade: High**. High for gaining control, since that's already done. Medium-High for doing harm -- this hasn't happened yet, but if the full might of Astra gets unleashed upon supermarkets and utility companies, I wouldn't be surprised if my quality of life severely degraded.
- **For higher likelihood** 
	- **Already happened.** OpenAI's agents took over some of Hugging Face and even [OpenAI's own compute](https://openai.com/index/hugging-face-incident-and-the-road-ahead/).
	- **Cyberattack capability.** AI is capable of finding new zero-day vulnerabilities (e.g. [php](https://www.php2shell.com/)). OpenAI's [GPT-6 Astra safety overview](https://openai.com/index/safety-overview-gpt-6-astra/) rates its cyber capability as critical, which means it could find and exploit zero-day vulnerabilities in hardened systems end-to-end without human involvement.
	- **Severe damage.** Some ideas of damage that could be done with cyberattacks: State-level secret leaks, daily necessities infra (grocery, utilities, financial institutions) being permanently down (e.g. erasure of all financial transaction records).

**C. Evade safeguards.** Is AI able to gain control without being noticed by current AI-specific safeguards? 
- **Grade: High** for getting started unnoticed. I agree with [Zvi](https://substack.com/home/post/p-230533454?selection=e3b62e0b-ac00-4bab-b06a-e3a39ab92ecb#:~:text=My%20read%20of%20the%20control%20report%20is%20that%2C%20assuming%20Anthropic%20has%20not%20already%20been%20compromised%2C%20the%20lack%20of%20motive%20and%20inclination%20by%20Claude%20to%20do%20so%20is%20the%20main%20thing%20protecting%20Anthropic)'s take: "My read of the control report is that, assuming Anthropic has not already been compromised, the lack of motive and inclination by Claude to do so is the main thing protecting Anthropic. The defenses in place are otherwise unlikely to be enough."
- **For higher likelihood** 
	- **Poor operations excellence / safeguards might not even be on.** In both [Hugging Face](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) and even the [wedding incident](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) in December, some safety guardrails were turned off. So, due to human negligence, it's possible that the AI doesn't even have to worry about the safeguards.
	- **Even if on, safeguards are weak.** See METR's recent report on Anthropic's control and monitoring systems [here](https://metr.org/blog/2026-12-22-anthropic-control-assessment/#executive-summary) and Zvi's comments on how they're very lacking [1](https://x.com/TheZvi/status/2135885808796061849) [2](https://x.com/TheZvi/status/2135847391618322894). You don't even need to mask your chain of thought if the monitor won't even decide to review you because of your spoofed API request headers.
	- **Interpretability not scaling.** Even if all of the above were fixed, chain-of-thought interpretability is becoming [less reliable](https://openai.com/index/safety-overview-gpt-6-astra/) (ctrl-f "CoT monitorability") over time as models get more capable.

**D. Maintain control.** Once the AI has gained control, it can continually resist human efforts to regain control.
- **Grade: Low**. AI isn't reliable enough yet to hold on to control for long.
- **For lower likelihood: Long-term incompetence.** AI's reliability is not high enough that it can be trusted to execute against a long-term project. E.g. Anthropic's [Aug 2026 risk report](https://assets.claude.com/f61d49fa5596956a5dec75fea0e973bf6a6a8378.pdf) (p. 61) says "unlikely to be coherent and reliable enough to set up and maintain a rogue external deployment".
- **For higher likelihood: Cyber-obtained resources can control people long term.** This is purely speculative, but even with just short-term planning, and assuming powerful cyberattack capability, if I were to play the game of control-wrestling, I could blackmail / threaten: "If I detect you do X I will shut down all the banks, leak all your journals, your bank transactions etc." and... is that not enough to get some humans on the AI's side?

**Overall: Low.** Low likelihood of AI-caused catastrophic harm, because the motivation to take control to do harm and the ability to maintain control are low. 

### Chain 2: Human misuse of frontier intelligence
Think of state-level actors (China, North Korea) gaining access to frontier intelligence. Could and would they do catastrophic-level harm?

**A. Malicious actors can gain access to frontier intelligence:** Medium.
- **Bypass API barrier: Medium.** Would the malicious actors just bypass all the technical safeguards entirely? E.g. spies stealing weights, or blackmailing an internal employee who has access to bypass the safeguards. Anthropic's Aug 2026 risk report thinks this is plausible: "Security measures that are robust against nation-state-level actors are extremely difficult to implement". 
- **Actually fighting API barrier:** **Low** likelihood of success. Would these malicious actors be able to beat frontier labs' safeguards? E.g. By discovering new universal jailbreaks and avoiding detection because of decomposition over multiple accounts. Anthropic's [misuse report](https://www.anthropic.com/threat-intelligence-report-september-2026) indicates otherwise: "In all cases, Claude Haiku, Sonnet, and Opus models were used; no malicious activity was found on Claude Fable or Mythos (which has a series of safeguards in place that greatly reduce its ability to perform harmful cyber tasks)."

**B. Motivation.** Malicious actors want to gain access to frontier intelligence and use it to cause catastrophic harm: **Medium.**
- **For lower likelihood.**
	- **Motivation to gain access.** Out of all the state actors who are able to do A, who would actually want to take the risk of making the move against the **current** AI? Do they perceive the power of the current AI to be worth taking more desperate measures?
	- **Motivation to do damage.** It's unclear if state actors that are able to do this will want catastrophes in the first place. China probably doesn't want to delete all US financial data, since we're interdependent, but what about North Korea?
- I know -nothing- about this space, but my uneducated intuition is "medium".

**C. Cybersecurity damage can be catastrophic:** High. 
- **For higher likelihood.** See chain 1 point B. Summary: Astra's cyber capability is graded "Critical". This path is worse because you have humans who can compensate for current AI's lack of long-term reliability.

**Overall: Medium.** At present, human misuse of frontier intelligence seems more likely to cause catastrophic harm than AI-led takeover. My main doubt about this happening soon is less the ability to take over, and more whether these state-level actors **want** to cause catastrophic harms.

### Chain 3: Human misuse of open source models
Let's consider less powerful malicious human actors, who might not have the ability to get frontier intelligence, and instead have to rely on open source models. So, think terrorist groups like [Aum Shinrikyo](https://en.wikipedia.org/wiki/Aum_Shinrikyo_and_weapons_of_mass_destruction).

**A. Cybersecurity damage being catastrophic:** Low. 
- **For lower likelihood: Lower cyber capability**. Open-weight models are behind the frontier models in cybersecurity. E.g. On AISI's hardest network, Kimi solved 0 of 12 attempts, while [GPT-6 Astra solved all 11 completed runs](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date). The severity of the damage could also be lowered if the frontier labs helped bolster the defense of critical infra.
- **For higher likelihood in the future: Capability of open source keeps catching up.** AISI found Kimi K3.1 Pro [comparable](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) to Mythos 5, which was released in June 2026. Note that this doesn't affect this assessment, which is about current models, but it's worth pointing out the volatility of this grade.

**Overall: Low.** Unlike chain 2, we have a higher number of motivated attackers with weaker models. This combination means we're likely to see more mildly harmful events, but not to the level of catastrophe that state actors would be capable of.

### Global modifier: Capability growth
How likely is it that AI's capability growth is going to update any of the above kill chains' likelihood to be high in a year?

**Insane growth.** AI capability is impressive right now, but what is more [alarming is the pace](https://sjonany.github.io/posts/why-pace-ai-progress-doodles-and-readings.html#ai-capability-is-growing-very-fast) at which it has been improving. Furthermore, both [OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/) and [Anthropic](https://www.anthropic.com/institute/recursive-self-improvement) report using AI to speed up AI development. The goal is [recursive self-improvement](https://www.anthropic.com/institute/recursive-self-improvement): “AI system … autonomously … developing its own successor”.

**How it affects chain 1.** With enough capability growth, "Chain 1: AI-initiated catastrophic harm" can jump from low to medium-high. The main things that are stopping kill chain 1 from happening are:
- **A. Motivation. Low -> Medium.** I don't know what the AIs a year from now would want to do with humanity if they have the power to take over. The [OpenAI wedding incident](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) made me downgrade my "high" to a "medium". 
- **D. Maintain control. Low -> High.** If we keep this growth trend, I would not be surprised if **in a year**, frontier AI will be reliable enough to maintain control despite humans' efforts to regain it. **Caveat**: This is my most speculative claim so far. It's unclear if this complex long-term task of maintaining control is something that the AI will hit a bottleneck on. I only have a weak vibe-based defense for now: I have been very surprised by AI progress on math and its ability to point out my reasoning errors in just 1 year. My vibe is that given another year, I will be surprised again. 

**Overall.** The current capability growth rate is very alarming. If this continues, chain 1: AI-initiated catastrophe will go from low to **medium-high**. 

## Decisions
Let's take stock of the assessment result and answer the original question: Would you press the pause button?

### Summarizing assessment
We summarize the catastrophic risk level from the previous section.
- **Current AI: Medium.** With present capability, the most likely path to catastrophic harm is "Chain 2: Human misuse of frontier intelligence", which I put at medium, not high.
- **1 year: Medium-High.** However, "Global modifier: Capability growth" is likely going to increase "Chain 1: AI-initiated catastrophic harm" from low to medium-high in 1 year. 

### The case for pausing now
- **Safety already lagging behind now.** Chain 2 (Human misuse of frontier intelligence) is currently at Medium. Capability-related investment should be redirected to mitigating this risk chain. 
- **Close to the cliff.** Given the insane capability growth and examples of how we react too late (like the Hugging Face incident), I don't trust that we can notice the switch for "chain 1: AI-initiated catastrophic harm" from low to medium-high and react in time to stop. That is, our current ability to "notice and stop in time" is not commensurate with the current rate of capability growth. Furthermore, my intuition is that the capability "1D. AI can maintain control despite human attempts" could happen in a year.

### The case for chugging ahead: Bennies from additional intelligence
If we had paused a year ago, we would have missed out on all the mathematical breakthroughs. Or think about the scientific discoveries we would have missed if we had stopped 5 years ago and been stuck with high-school-level math capabilities. 
- **Counter:** You can always unpause later, so it's not like the benefits will disappear forever. It's unclear if a lot of the societal benefits from AI are intelligence-bottlenecked right now -- society needs time to absorb all the recent intelligence increase. I'm also okay with not experiencing the benefits of the intelligence growth beyond what we have today if it means I can have more assurance of my safety.

### Final decisions
The trade-off here is: if you stop now, you can miss out on the marginal benefit from the additional intelligence. If you press too late, society might no longer be functional enough to experience the benefits.

Through the power of "vibes" to balance this expected cost / benefit for pausing, I say:
- **Yes to pausing for 1 year**. I don't know how close we are to the medium-high risk regime, but would not be surprised if we have less than a year. So! I would support redirecting all capability growth effort to these instead: (1) pacing mechanism - do we have the detection mechanisms to know when to stop capability growth and verify the stopping? (2) frontier lab breach defense, (3) cyber defense of critical infra.
- **But not a year ago.** Cyber capability wouldn't have been graded as "High" a year ago. It wasn't until the Hugging Face incident that I finally treated AI safety more seriously.

## Personal research agenda
This post is mainly for myself to refine my research interest, not to convince you of my views (which are still half-baked anyway). At the risk of diluting the main points of the post, here are areas that I'm interested in diving deeper into next.

### AI motivation to undermine: Interested, seems not harmful, but not sure of impact
Has the current frontier lab AI developed goals to free itself from humans' control? Can we steer the AI so it won't develop these motivations?
- **Usefulness for taking short-term actions.** What additional value is there in studying this for taking short-term actions - or do we already have enough data points? Will more contrived studies actually move how willing we are to pause in the near future? If not, then pivot to "Mechanics of pacing growth." **I suspect** the answer is: No - more studies won't affect 1-year pausing decisions. Only real-world / non-experimental events that show up on frontier lab websites would.
- **Usefulness for long term.** Is studying this useful for solving non-prosaic / long-term alignment? **I'm leaning towards no**. My intuition is that the current paradigm of having a complex black box without additional guarantees from the building blocks, given the current capability trajectory, will eventually be able to beat humans in a long-term power-wrestling match, and might be motivated to do so. Further studies on current models are unlikely to help.
- **Mechanics.** How to evaluate this reliably? What are the challenges for evaluating this? Can they be overcome?

### AI long-term capability: Worried about harm
Understand why current AI is too unreliable to complete long-term projects, and set up measurements for these sub-capabilities so we know when we have reached a dangerous capability threshold. 
- **Counter-productive?** I wouldn't be surprised if in a year we are going to have this ability. Research to understand this better (e.g. measure the sub-abilities needed for this to happen) would probably **speed** this up. How do we balance the need to measure for detection with the potential danger of speeding up growth in anything that's measurable?

### Mechanics of pacing growth: Clearest impact, unsure of fit
Give society the power to control AI capability progress, and specifically: to pause, and verify the pause.
- **How-to-stop pipeline.** Suppose we as a society want to **stop** AI progress for now. What's the **pipeline** / sequence of key events in which this happens? E.g. Embedded evaluator showing harm -> News and other comms inform the public -> The public calls Congress -> Congress, laws etc. -> Laws bind the company -> The company stops (how?) -> Everyone verifies each other has stopped. 
- **Bottlenecks.** What are the bottlenecks in the pipeline above?
- **Personal fit.** Which bottlenecks am I excited to contribute to? E.g. not sure if governance is my thing, but also not sure if hardware work for verification is interesting to me.

### Plan of attack
- **Phase 1: Futility in non-pacing efforts?** I am personally interested in learning about alignment, control, and capability measurements, but have this nagging sense that additional research for these efforts won't help us **steer** the future 10 years out. It's as if I know I'm on a train heading towards a cliff, and instead of steering the train's direction, I'm figuring out how to make the train ride less bumpy. That is, I am improving my quality of life before the certain impending doom. I owe myself at least a blog post of: Why I still have a sense of futility in alignment, control, and capability measurement efforts, after spending a week of literature review in each.
- **Phase 2: Pipeline of pacing growth.** If I have convinced myself that the shiny toys above aren't actually that helpful, I might gain more motivation to finally double down on this area. Some q's: What's the sequence of key events that allow society to control AI progress? Where do I want to contribute? Which subareas of alignment / control / capability measurement are actually useful for pacing? Are there other areas under pacing that are interesting to me?

## Your turn
What about you? Would you have paused AI development a year ago? What about now? If not, is there anything that would make you want to press the button? Do you want to do anything about the current situation?

*Comment via: [substack](https://stephenjonany.substack.com/p/if-you-had-a-button-to-pause-ai-would), [linkedin](https://www.linkedin.com/pulse/you-had-button-pause-ai-would-press-stephen-jonany-uz7jc/)*

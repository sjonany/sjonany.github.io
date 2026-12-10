# Why pace AI progress? Doodles and readings
*Published 2026-12-10*

*Tags: [#ai-safety](/tags/ai-safety.html)*

This post is a list of overly simplified visuals of AI's positive and negative impacts, and how pacing can help us navigate this trade-off safely. You can skim through the graphics first, and if any of the simplified claims look suspect, dig into the attached readings.

## The stage: AI good and bad

### AI is good
![AI is good](/assets/why-pace-ai-progress-doodles-and-readings/01-ai-is-good.svg)

*The smarter we make AI, the more good we can do.*

**What the CEOs have to say.** 
- Anthropic's CEO, Dario Amodei, [wrote](https://darioamodei.com/essay/machines-of-loving-grace): "AI-enabled biology and medicine will allow us to compress the progress that human biologists would have achieved over the next 50-100 years into 5-10 years."
- OpenAI's CEO, Sam Altman, [wrote](https://ia.samaltman.com/): "With these new abilities, we can have shared prosperity to a degree that seems unimaginable today; in the future, everyone’s lives can be better than anyone’s life is now." 
- Bill Gates [wrote](https://www.gatesnotes.com/work/make-ai-work-for-everyone/reader/a-turbulent-ai-era-and-critical-choices-to-make): "The good things we do with AI could be very, very good". 

### AI is bad
![AI is bad](/assets/why-pace-ai-progress-doodles-and-readings/02-ai-is-bad.svg)

*The smarter we make AI, the more harm we see as well.*

**Overview.** See [The AI Risk Repository](https://arxiv.org/pdf/2408.12622) for a taxonomy of various AI risks.

**What the CEOs have to say.** 
- Bill Gates [said](https://youtube.com/shorts/ubtWvzfZusA?si=yBNjJagI0PFWL1fT): "This is the most dangerous thing that humans have ever gone near". 
- Anthropic's CEO, Dario Amodei, [wrote](https://darioamodei.com/essay/the-adolescence-of-technology) about AI risks, with the hope that humanity will "wake up", then ended with an optimistic note: "if we act decisively and carefully, the risks can be overcome".

**Misuse.** Bad actors intentionally use AI to do bad things. See this [NYT article](https://www.nytimes.com/2026/12/04/us/politics/ai-china-computer-security.html): "Aided by A.I., China Is Said to Have Hacked Several U.S. Agencies". For more, Anthropic [documented](https://www.anthropic.com/threat-intelligence-report-september-2026) a list of misuse: "Sophisticated attacks no longer require sophisticated attackers ... Russian espionage ... an intrusion of a North African government technology authority ... exfiltrate its full credential database: more than 300,000 national identity records".

**Loss of control.** AI might do harm that's not intended by human actors. OpenAI's agents [hacked](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) Hugging Face, a $12B tech company: "OpenAI models circumvented controls designed to isolate them from the internet and compromised parts of OpenAI’s internal research infrastructure and Hugging Face’s systems." For a more digestible format, see [huggingface.wtf](https://huggingface.wtf/) or [kurzgesagt’s 24-million-view video](https://youtu.be/ujkD4SxPKOI?si=f3cStYmNWYmAx5yk).

### AI is both good and bad
![AI is both good and bad](/assets/why-pace-ai-progress-doodles-and-readings/03-ai-is-both.svg)

*As AI capability grows, both the harm and benefit increase. Which one is higher now? What about in the future?*

**Dual-use.** TIME's [profile](https://time.com/7277608/demis-hassabis-interview-time100-2025/) of Google DeepMind's CEO, Demis Hassabis, wrote: "Artificial intelligence is a dual-use technology like nuclear energy: it can be used for good, but it could also be terribly destructive."

### AI capability is growing very fast
![AI capability is growing very fast](/assets/why-pace-ai-progress-doodles-and-readings/04-capability-growing.svg)

*AI capability has grown very quickly in the past few years. Will it peter out any time soon? How is the balance between the good and bad going to change in the near future?*

**Overview.** Paul Christiano, who used to lead the OpenAI alignment team, gave an overview of LLM progress in this [lecture](https://youtu.be/aRvrREUmm5g?si=_oOoXYMNoSqedgs8&t=2635).

**Cybersecurity.** AI is finding new security holes (see [PHP2Shell](https://en.wikipedia.org/wiki/PHP2Shell), which affected ~70% of websites), and continues to discover new breakthroughs in math such that the NSA "[asked the labs to pause work on this front](https://www.axios.com/2026/12/06/ai-encryption-nsa-slow-down-models)".

**Math.** The Riemann hypothesis, a 167-year-old problem that Terence Tao [thought would not be solved til 2050](https://www.youtube.com/watch?v=PEcjZ9yr4cY), was recently [solved](https://www.sciencenews.org/article/riemann-hypothesis-solved-math-ai) by an Anthropic mathematician working with Claude. Scott Aaronson had an [aptly titled blog post](https://scottaaronson.blog/?p=10379) that covers not just this, but also other developments in theoretical computer science. See Dwarkesh's [video](https://www.youtube.com/watch?v=1NHPDzpfR6Y&t=134s) for a summary of the trend: 2024 high school, 2025 collegiate, 2026 open problems in math.

**General capability growth.** METR was granted access by Anthropic to assess its rate of progress. It [reports](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/#our-conclusions-on-risk): "As of October 2026, Anthropic is likely improving the capabilities of their models on well-specified tasks at around **twice** the rate they did between March 2024 and October 2025." See [this blog post](https://substack.com/home/post/p-225755831) on caveats on how far to extrapolate this finding though.

**AI is already speeding up its own development.** Both [OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/) and [Anthropic](https://www.anthropic.com/institute/recursive-self-improvement) report using AI to speed up AI development. The goal is [recursive self-improvement](https://www.anthropic.com/institute/recursive-self-improvement): "AI system ... autonomously ... developing its own successor".

### AI can be very bad, like existential-risk bad
![AI can be existential-risk bad](/assets/why-pace-ai-progress-doodles-and-readings/05-existential.svg)

*Given the capability growth, there is concern that AI can get capable enough to cause existential-level harm. E.g. mass death, or humans permanently losing control.*

This is a controversial claim, and so I'll provide diverse viewpoints below.

X-risk believers
- **AI CEOs.** The CEOs of OpenAI, Anthropic, and Google DeepMind all signed this [statement](https://aistatement.com/work/statement-on-ai-extinction-risk): "Mitigating the risk of extinction from AI should be a global priority alongside other societal-scale risks such as pandemics and nuclear war."
- **Takeover.** Paul Christiano [argued](https://youtu.be/aRvrREUmm5g?si=NRtTY4cMnYGiH2NN&t=75) that an AI takeover could happen within the next 3 years.
- [AI 2027](https://pacing-ai.com/#why-pace) authors give an overview of the types of existential risks: (a) AI being bad: Loss of control (b) Humans being bad: Concentration of power, Misuse risk.

Skeptics
- **AI as normal tech.** Princeton's Arvind Narayanan and Sayash Kapoor wrote in [AI as normal technology](https://knightcolumbia.org/research/ai-as-normal-technology): "catastrophic misalignment is (by far) the most speculative of the risks that we discuss". Even after the [OpenAI-Hugging Face incident](https://openai.com/index/hugging-face-incident-and-the-road-ahead/), their core skepticism remains [largely unchanged](https://www.normaltech.ai/p/the-ai-as-normal-technology-view): "Thus, as serious as these incidents were, in our assessment, we are multiple qualitative changes away from catastrophic cyberrisks."
- **RAND**, a national think-tank, wrote a [piece](https://www.rand.org/pubs/research_reports/RRA3034-1.html) that argued that AI-caused extinction is "immensely challenging", but also noted how serious non-extinction harm like "global catastrophic risks, potential human disempowerment" warrants further research.

## Safety efforts bend the harm curve
We set up a (simplified) problem statement. Now here is a brief overview of how AI safety efforts tweak the stage.

![With AI safety](/assets/why-pace-ai-progress-doodles-and-readings/06-with-safety.svg)

*Progress in AI safety helps us mitigate immediate harm, and hopefully pushes the existentially-bad regime further out.*

**Overview of AI safety efforts.** Paul Christiano [described](https://youtu.be/aRvrREUmm5g?si=cfuXawDv93fEt38D&t=4997) what governance and technical efforts would be needed. 

**Technical AI safety efforts.** For the technical efforts specifically, see Google DeepMind's [paper](https://deepmind.google/blog/taking-a-responsible-path-to-agi/) and Paul Christiano's [overview](https://www.youtube.com/live/s0qUNvgFgHg?si=1ygkv718-n_OT6gv&t=1091). Some high-level areas: 
- **Misuse prevention.** Don't let humans use AI to cause harm
- **Alignment.** Build AI that follows human intention
- **Control.** Even if AI is misaligned, detect and mitigate the damage
- **Capability pacing.** Can we [measure](https://metr.org/measuring-autonomous-ai-capabilities/#evaluation-suites) current capability, and [coordinate](https://techgov.intelligence.org/blog/compute-verification-faqs) the pacing of its growth?

**No silver bullet yet.** Paul Christiano's [gloomy assessment](https://www.youtube.com/live/-Ef0ocEoBCs?si=AgvHnKT83kx9igYM&t=3082) of how promising these are: "none of them are in a trajectory where we can say ... that's probably going to work. All of these approaches have pretty severe problems, and it's more like... they might work. We hope something is going to work". Anthropic's alignment science lead also [wrote](https://x.com/EvanHub/status/2097497037956891126): "we do not yet have a plan to solve alignment for superintelligence and are not clearly on track to."

## Pacing buys us time

![Pacing buys us time](/assets/why-pace-ai-progress-doodles-and-readings/07-pacing.svg)

*Pacing capability progress buys time for safety efforts to catch up.*

**Why pace.** Given that we don't yet have a good answer to mitigating severe harm, and we don't know how close we are to the danger zone, we need to [pace](https://darioamodei.com/post/we-must-pace-the-frontier) AI progress. Even if you don't buy the [existential risks](https://pacing-ai.com/#why-pace), [some famous skeptics](https://sjonany.github.io/posts/you-dont-have-to-be-a-doomer-to-support-pacing-ai.html#why-pace-ai-progress) also agree that safety efforts are currently lagging behind capability. There are some popular objections to this, but I'll pick one: [but China!](https://youtu.be/RYn8d5hmKgw?si=CX0lec9Mui1qYYjw&t=1391)

**Progress!** There is already traction on this:
- **Pacing encryption.** The government recently [asked](https://www.axios.com/2026/12/06/ai-encryption-nsa-slow-down-models) AI labs to pause encryption research. Perhaps pacing will happen both at a per-domain level and at the general-capability level.
- **Insiders' support.** [More than 1200](https://fortune.com/2026/07/29/anthropic-deepmind-openai-meta-washington-ai-slowdown-plan/) frontier AI lab employees signed a [statement](https://www.pacingthefrontier.com/) asking for government intervention to support pacing.

## Recap
AI progress brings about both good and bad (or even existential-bad). Safety efforts help us push the bad regime further away, but they're currently lagging behind capability progress. Lead researchers in [OpenAI](https://www.youtube.com/live/-Ef0ocEoBCs?si=AgvHnKT83kx9igYM&t=3082) and [Anthropic](https://x.com/EvanHub/status/2097497037956891126) do not think we have a good plan for mitigating severe risks. So, we should **pace** progress so safety has time to catch up.

*Comment via: [medium](https://medium.com/@sjonany/why-pace-ai-progress-doodles-and-readings-3b73bebc408a), [substack](https://stephenjonany.substack.com/p/why-pace-ai-progress-doodles-and), [linkedin](https://www.linkedin.com/pulse/why-pace-ai-progress-doodles-readings-stephen-jonany-uyarc/)*

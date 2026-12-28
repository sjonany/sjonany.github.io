# Practical hallucination mitigation strategies
*Published 2026-03-18*

*Tags: [#computing](/tags/computing.html)*

I read the latest papers on hallucination, and here I try to distill the key points that are applicable for most production use cases — where you only have access to a blackbox API.

**Summary.** We can mitigate hallucinations by changing the following: the input, the output format, or the thinking process.

- **Input.** Patch the knowledge gap so we give LLMs less of a reason to fabricate new claims. Give the LLM access to tools like web search or [RAG](/posts/improving-rag-performance.html).
- **Output.** Do source attribution / include citations. This helps both machines and humans to verify claims.
- **Thinking process.** Introduce multi-stepped workflows. (1) Plan which citations to use first, before worrying about generating (2) Add a post-generation verification step.

Let’s dive deeper!

## Literature notes

**Overview.** [Huang et al. (2025)](https://arxiv.org/abs/2311.05232) is the most comprehensive resource on hallucination. If you only read one paper, I would recommend just this one — it dissects the different types of hallucinations, then suggests mitigation strategies for each. I will now expand on the pre- and post-generation tricks.

**Pre-generation trick / Plan-then-generate.** [Slobodkin et al. (2024)](https://arxiv.org/abs/2403.17104) argued that we should have a dedicated first step for collecting citations, then grounding the generation process on those citations. Here is an overview of the steps, with an illustrative prompt.

- **Content selection.** *“Given &lt;snippet ID: snippet content&gt; pairs, and the &lt;query&gt;, please return the snippet IDs that are relevant to the query”*
- **Sentence-level planning.** *“Given this list of relevant snippets: &lt;snippet ID: snippet content&gt;, please **cluster** them so they will form cohesive sentences. Also re-order them so they make sense as an ordered list of paragraphs E.g. [{“cluster”:[1,2,5]}, {“cluster”:[7,8]} …]”*
- **Sentence-by-sentence generation.** This one was surprising to me. Instead of generating a full answer in one go, the paper’s main approach was to iteratively build up the paragraphs. This is slower than just asking to generate the entire answer in one go, but does have these benefits: (1) cohesion (2) exact output citation localization — you know exactly which citation was used for each sentence without needing to use special characters in the output text. Here’s an illustrative prompt: *“Given that we have &lt;this partial document prefix&gt; generated, and this is the next sentence to generate &lt;cluster information w/ citations&gt;, please generate the next sentence.”*

**Post-generation trick / verification.** The [CoVE](https://arxiv.org/abs/2309.11495) paper is a great example of this. After your generation, you ask the model (possibly a different one from the one used for the initial generation) to verify. CoVE’s approach is: (1) generate verification questions (2) answer each one (3) re-generate the updated draft taking into account the verification results. What’s interesting is that even if we use the **same model**, without an external knowledge base, the paper showed that adding this additional verification step can help boost performance.

## Was the mini literature review useful?

To be honest, I don’t think I’ll be changing any of my existing designs. Most of the above (multi-stepped planning, generation, and verification) would have been considered by anyone who carefully designs a system with attributions in mind. Furthermore, what I’m interested in are the **exact prompts**, but most papers don’t share them, and the few that do don’t focus on running experiments across different prompting styles — which is understandable because prompt tuning isn’t the focus of the papers.

All in all, at least this exercise gave me **confidence** that I do not have a glaring blindspot, but I’m still on the look out for companies like Perplexity to share a whitepaper and include the exact prompts (unlikely, but one can only hope!).

## References

- Huang et al. (2024) [A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions](https://arxiv.org/abs/2311.05232)
- Slobodkin et al. (2024) [Attribute First, then Generate: Locally-attributable Grounded Text Generation](https://arxiv.org/abs/2403.17104)
- Dhuliawala et al. (2023) [Chain-of-Verification Reduces Hallucination in Large Language Models](https://arxiv.org/abs/2309.11495)

*Comment via: [medium](https://medium.com/@sjonany/practical-hallucination-mitigation-strategies-771ed64b8285)*

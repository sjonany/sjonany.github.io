# AI-executable natural-language contracts
*Published 2025-12-22*

*Tags: [#computing](/tags/computing.html)*

**TL;DR:** When building AI products that take vague human language as input (e.g. in legal contracts), you need **multiple layers of specification** to coexist. The lowest, most prescriptive layer is needed for consistent, high-quality behavior. The higher, vaguer standards are needed to align with less-technical stakeholders.

## The Problem: Vague vs. Prescriptive

Say you want an AI to perform a standard task, like responding to customer support chats. Your prompting style likely lands somewhere on a spectrum of **prescriptiveness**:

- **Level 1: Vague Standards.** “Just be nice, helpful, and act like a normal customer service representative.”
- **Level 2: Highly Prescriptive.** “First, classify the user’s intention into one of these 10 categories (see examples). Then, for each category, follow these specific guidelines: `<per-category guideline>`.”

**The Question:** Where should you land? And do we really have to choose just **one point** on this spectrum? To answer this, let’s look at how other mature disciplines handle the translation of human intent into execution.

## Analogy 1: Software Engineering

In traditional software engineering, we rarely jump from a vague idea directly to machine code. We rely on a stack of translation layers where each layer adds specificity:

1. **Directive:** A Director says “Build a chatbot.”
2. **Product Requirement Doc (PRD):** I work with a PM to define the high level requirements and functionalities to support.
3. **Functional Spec:** We define in detail the behavioral edge cases.
4. **Design Doc:** I align with other engineers on the technical architecture to implement the functional spec.
5. **Code:** Finally, I write the instructions the machine actually executes.

**The Insight:** We don’t view these documents as redundant. The PRD is for the PM and the code is for the machine. As we go down the stack, we make **choices** about what the eventual product behavior should be. This is **not** something that you want to outsource to LLMs — because you know the product requirements best, and these decision rationales aren’t usually immediately obvious unless you have thought through and discussed with your team members.

## Analogy 2: Legal Engineering

Law is perhaps a better analogy for LLMs than coding because it involves text that must be interpreted. Legal engineers have long debated how to make contracts “executable.”

- **Computable Contracts:** [Surden (2012)](https://scholar.law.colorado.edu/faculty-articles/148/) argues for a layer of “computable contracts” that are precise and machine-readable. More recently, [Kant et al., (2025)](https://arxiv.org/abs/2502.17638) and [Goodenough et al., (2024)](https://law.stanford.edu/publications/words-or-code-first-is-the-legacy-document-or-a-code-statement-the-better-starting-point-for-complexity-reducing-legal-automation/) have explored using logic programming languages like Prolog and Epilog to encode legal rules.
- **[Ricardian Contracts:](https://en.wikipedia.org/wiki/Ricardian_contract)** This concept argues that we need **both** the high-level natural language version for the court of law and the computable version for the machine to coexist and be cryptographically bound.

One version is for human understanding and dispute resolution. The other is for efficient, deterministic execution.

## Cross-Analysis

Just from these two disciplines, we see some common insights:

**1. Multiple levels must coexist.** Having multiple levels of specification isn’t overhead, but necessary architecture. **(a) Different stakeholders.** For one, you might have different stakeholders who are used to discussions in a certain layer. E.g. in courts, you would use high-level prose with a certain linguistic standard. **(b) Steering at different abstraction levels.** Or even within the same stakeholders, you might want to **steer** / make decisions at different abstraction levels. E.g. as an engineer, I want to align with my team on the design choices first, before writing code. And sometimes after writing the code, and experimenting, I might want to update the design choice.

**2. The lowest level must be low enough to meet [consistent quality] requirements, but high enough to be easily editable.** The most prescriptive level must be detailed enough such that (1) **consistent quality** is met with high confidence. That is: the system builder knows for various inputs, what kinds of outputs would be produced, and have high confidence that these outputs meet the quality bar (which they have clearly defined). At the same time, this level of prescription must be **(2) intelligible** enough that the stakeholders who want to **update** it can do so with reasonable cognitive cost. E.g. in this age of LLM, we probably don’t want to write assembly code for most use cases anymore.

**3. Transformation between layers requires human choice.** Each step down the ladder, say from PRD to Design Doc, is a **choice** over a space of possibilities. Even within a single design doc, we weigh options and select one. This act of choosing requires human deliberation. We should **not** outsource this for LLMs to make snap judgements on execution time.

**4. Automatic transformation between layers is possible, but you have to be prescriptive on the schema of the layers and the transformation first.** Some aspects of the transformation *can* be automated by LLMs, but only after you have schematized the lower layer. You define the rigid workflow, and the LLM just fills in the parameters. For example, if the high-level directive is “bake a chocolate cake,” you don’t ask the LLM to invent the recipe. Instead, you define a rigid lower-level workflow: *“Mix &lt;powder&gt;, add flour, then bake at &lt;temperature&gt;.”* The LLM’s job is strictly to extract the variables — `[cocoa powder, 175°C]` — from the intent. You prescribe the logic; the LLM handles the data. This helps you meet the **consistent quality** requirement.

## Conclusion

You know, I have always wondered about why the conclusion can’t just be the TL;DR. So here it is again:

When building AI products that take vague human language as input (e.g. in legal contracts), you need **multiple layers of specification** to coexist. The lowest, most prescriptive layer is needed for consistent, high-quality behavior. The higher, vaguer standards are needed to align with less-technical stakeholders.

*Comment via: [medium](https://blog.blockmagnates.com/ai-executable-natural-language-contracts-1669373b1428)*

---
title: "How AI and Domain Experts Can Turn Judgment into Rules"
date: 2026-11-30 00:30:00 +0000
summary: >-
  Experts cannot hand over all of their rules, and procedures do not contain them.
  A drafted rule run against real cases is a better question. Two loops follow:
  one to reproduce expert judgment, one to improve it against outcomes.
standfirst: "A discussion: draft the rule, then ask the expert — two loops for turning judgment into rules"
tags: [workflows, evaluation, expertise, agents]
thumb: /assets/img/expert-rules-cover.webp
image: /assets/img/expert-rules-cover.webp
image_width: 1376
image_height: 768
image_alt: "Illustration: Draft the rule, then ask the expert. Loop 1, Surface: collect cases, AI drafts rules, run on new cases, expert corrects. Loop 2, Diagnose: check real outcomes, find what both missed, noise or missing information, propose a change. A café expert in the centre confirms every rule and every change. Below, the output is pre-approved paths: Path A and Path B are automated, and at a misty boundary a person decides. The expert confirms each condition once; changes inside it skip the double check."
---

<figure>
  <a href="/assets/img/expert-rules-cover.webp" aria-label="Open the full-size illustration">
    <img src="/assets/img/expert-rules-cover.webp" width="1376" height="768" loading="eager" fetchpriority="high" decoding="async"
         alt="Two loops around a café expert. Loop 1, Surface: collect cases, AI drafts rules, run on new cases, expert corrects; repeat until it matches. Loop 2, Diagnose: check real outcomes, find what both missed, noise or missing information, propose a change; outcomes raise the ceiling. The expert decides and confirms every rule and every change. Below, the output is pre-approved paths: Path A and Path B are automated, and at the boundary a person decides. Confirm each condition once; changes inside it skip the double check, and the boundary stays with people.">
  </a>
  <figcaption>The whole method on one page: one loop makes judgment explicit, one makes it better, and the expert confirms every change. A conceptual illustration.</figcaption>
</figure>

When we bring AI into a step that depends on judgment, we usually start in one of two places. We transcribe the procedure, or we ask the expert to tell us the rules.

Both give us something useful. Neither gives us the rules.

The procedure records what is done, not the conditions under which an experienced person does something different. The expert knows those conditions, but often cannot list them on request. And whatever we collect is checked against the cases we happen to have seen. A rule that looks complete may simply not have met the case that breaks it yet.

I meet this every time I write a skill for an AI assistant. The first version reads well, the first test cases pass, and then a case arrives that the instructions never anticipated. The missing rule was not missing from the expert's head. It was missing from what anyone thought to say.

The practical response is to reverse the order of the conversation:

**Do not ask the expert for the rules. Draft the rules, run them on cases, and ask the expert where they are wrong.**

A drafted rule is a better question than "what do you do?" It is concrete enough to disagree with. This essay develops that idea into two loops that work together, and then shows how conditions the expert has confirmed once can let local improvements go ahead without a fresh check of every case. The empirical findings come from the papers cited. The two-loop design is a proposed working method; its benefit has to be tested in the setting where it is used.

## 1. Why asking for the rules is not enough

A study of LLM evaluation tools makes the problem visible. Shankar and colleagues asked nine practitioners to define criteria for judging model outputs and to grade outputs against them ([Shankar et al., 2024](https://arxiv.org/abs/2404.12272)).

Three findings matter here.

- **Rules surfaced while grading, not before.** One participant who graded examples first said they could not have extracted all the rules from the prompt; grading revealed rules the prompt never contained. Another suggested everyone should be required to look at a set of examples before writing any criteria (p.8).
- **The criteria kept moving.** People needed criteria to grade outputs, but grading outputs was how they formed the criteria. The authors call this *criteria drift* and conclude that criteria cannot be fully fixed before people see outputs (p.2, p.9).
- **The same rule meant different things.** Two participants held an apparently identical rule about hashtags. One meant "never extract the entity"; the other meant "extract it, but drop the symbol". The same implementation agreed with one person's grades and not the other's (p.10).

The study is small, and its participants were developers rather than domain specialists. But the pattern is familiar to anyone who has turned judgment into instructions: expertise is easier to show than to state, and it shows most clearly in disagreement with a specific case.

That has a direct consequence. Rule extraction is not a one-time interview. It is a loop that runs on cases, and its result is only as stable as the cases it has covered.

## 2. Loop 1 — surface: reproduce the expert's judgment

The first loop uses drafted rules to bring current expertise into the open.

1. **Collect cases with decisions.** Include the expert's decision and, where available, a short note on why. Deliberately include cases the expert found hard or where two experts disagreed.
2. **Let AI draft candidate rules from those cases.** Each rule should state its condition, its decision, and the cases it is based on.
3. **Run the rules on cases they were not drafted from.**
4. **Show the expert the disagreements**, one case at a time: here the rule says X and you said Y. Which is right, and what condition is missing?
5. **Record the expert's answer as a rule change**, with a status: proposed, confirmed by the expert, or retired. AI redrafts; the expert confirms.
6. **Repeat until the rules reproduce the expert on new cases**, and the remaining disagreements are understood rather than unexplained.

Two design choices make this loop work.

**Show the expert cases, not abstract criteria.** In an ethnography of a team building an LLM tool with education specialists, the specialists sometimes lost track of whether they were judging the system or judging the criteria ([Szymanski et al., 2026](https://arxiv.org/abs/2602.14357), p.9–10). A disagreement on a concrete case removes that ambiguity.

**Let the expert see the effect of a change immediately.** In the same study, criteria edits could not be tested live, so experts made only minor wording changes rather than structural ones; one asked explicitly to edit and watch the scores change in real time (p.8, p.10). Shankar's participants hit the same wall: when grading revealed a new kind of failure, they could not add a criterion without starting the process again, and the authors conclude that criteria and implementations need to be iterated together (p.2, p.9).

The exit condition of Loop 1 is not "the expert approved the rule list". It is "the rules agree with the expert on cases neither of us chose in advance, and we know why they disagree on the rest". At that point we have shown that the judgment can be made explicit. We have not shown that it is right.

## 3. Loop 2 — diagnose: improve against outcomes

Reproducing an expert is the right target only if the expert is always right. Usually that is the question.

A study of bail decisions shows why the two need to be separated ([Kleinberg et al., 2018](https://www.nber.org/papers/w23180)). The authors trained their main model on what happened to released defendants, not on what judges decided (p.16). They also trained a second model to predict the judges' own decisions from the same information.

That second model, a reproduction of the judges, beat the judges it was trained on (p.36). It did so for every individual judge, so it was not simply averaging across many people (p.36–37). The authors' reading is that much of the variation in judges' decisions behaved like noise rather than private information (p.35–37).

But the reproduction got only about halfway towards the gains of the model trained on outcomes (p.36).

Both halves of that result matter:

- **Making judgment explicit already helps**, because a written rule applies the same way twice. That is the value of Loop 1.
- **Imitation has a ceiling.** Moving past it requires comparing decisions with outcomes. That is Loop 2.

Loop 2 asks a different question from Loop 1: not "does the rule agree with the expert?", but "where do the rule and the expert both disagree with what actually happened?" Each disagreement is then classified. Some are noise to remove. Some reveal information the rule lacks. Some show that the outcome measure itself is incomplete.

That last category needs care. The same paper is explicit that outperforming a decision-maker on one measured outcome does not prove the decision-maker wrong, because they may be serving goals the measure omits (p.8, p.29). The authors chose bail partly because those omitted goals are narrow there (p.8). They also note that outcomes are often observed only for cases that went one way, which makes the historical record a filtered sample (p.9).

A third study shows how quickly the goal itself can shift. In an ethnography of a corporate data science team, a business goal of better "lead quality" was translated, step by step, into a series of narrower measurable stand-ins, ending at a single score threshold. Each translation changed the problem being solved. The authors describe it as a chain of proxies ([Passi & Barocas, 2019](https://arxiv.org/abs/1901.02547), p.8).

So Loop 2 needs two written artefacts before it starts: the outcome it will use, and the chain of stand-ins between that outcome and the real objective, with a note on what each step leaves out.

## 4. How the two loops work together

Each loop fails on its own.

- **Loop 1 alone** freezes current practice, including its inconsistencies.
- **Loop 2 alone** optimises a measure without the expert's knowledge of what the measure misses, and without the explicit rules that make a change testable.

Together they form one cycle:

| | Loop 1 — surface | Loop 2 — diagnose |
|---|---|---|
| Question | Does the rule reproduce the expert? | Where do rule and expert both miss the outcome? |
| Evidence | Expert decisions on cases | Outcomes, where they can be observed |
| Produces | Explicit, confirmed rules | Proposed changes, with the cases that motivate them |
| Who decides | The expert confirms each rule | The expert confirms each change; outcomes decide which changes are worth proposing |
| Shows | The judgment can be made explicit | Where the explicit judgment can be improved |

Loop 2's proposals return to Loop 1 as new cases. The expert sees the evidence and confirms, rejects, or refines the change, and the confirmed rule set becomes the new baseline.

The expert's role changes, but it does not shrink. They stop being the source of a rule list and become the person who decides which rules are true.

A simple example makes the division of labour concrete. A café manager decides whether each pour-over is good enough to serve.

In **Loop 1**, we collect cups the manager has already judged, each with a pass or fail and a one-line reason. AI drafts rules about water temperature, brew time and taste, and we run them on new cups. Where the rules and the manager disagree, the manager explains, and a rule nobody had written down appears: light roasts may brew for less time and still pass. The rules now reproduce the manager.

In **Loop 2**, we look at outcomes: cups sent back, and customers who return. A pattern appears that neither the rules nor the manager predicted. Some cups the manager rejected for temperature were cups customers liked. The temperature limit is stricter than the outcome requires. That proposal goes back to the manager, who confirms a looser limit, and the confirmed rule becomes the new baseline.

<figure>
  <img src="/assets/img/expert-rules-two-loops-coffee.webp" width="1200" height="700" loading="lazy" decoding="async"
       alt="Two loops side by side. Loop 1, Surface: collect judged cups, AI drafts rules, run the rules on new cups, the manager corrects them cup by cup; repeat until the rules reproduce the manager. Loop 2, Diagnose: compare with outcomes, find where both are wrong, decide whether it is noise or missing information, and propose a rule change that goes back to the manager to confirm.">
  <figcaption>Loop 1 makes the manager's judgment explicit. Loop 2 tests it against outcomes, and its proposals return to the manager for confirmation. A hypothetical example.</figcaption>
</figure>

## 5. Sufficient conditions let local changes skip the double check

In both loops, every change goes back to the expert. That is safe, but it does not scale. If each proposed improvement needs a fresh case-by-case review, the expert becomes the bottleneck, and the method stops at the speed of one person's attention.

Sufficient conditions are what remove that bottleneck.

In logic-based explanation, a *sufficient reason* for a decision is a minimal set of facts about a case that guarantees the decision, whatever the other facts are ([Darwiche & Hirth, 2020](https://arxiv.org/abs/2002.09284), p.2). The phrase "whatever the other facts are" is the property that matters here.

Suppose the expert has confirmed, once, that a set of conditions is sufficient for a decision. Every case that meets those conditions then has its decision settled in advance, by the expert's own knowledge. A change that acts only on those cases (a simpler rule, a faster route, an automatic decision) does not need the expert to double-check each case again. The guarantee was given when the condition was confirmed.

A confirmed sufficient condition therefore works like a **pre-approval**:

- The expert reviews the condition once, not every case it covers.
- Inside the condition, a local optimisation can go ahead without a new review.
- Outside it, any change still goes back to the expert.

Each confirmed condition marks out a region where improvement is safe on its own terms. The process can then be optimised locally, one region at a time, instead of being redesigned as a whole.

An everyday decision shows the shape. Suppose an assistant helps me decide which emails to answer personally today, and I want it to do more without checking every choice it makes.

- **Path A:** it is an automated notice. One condition settles it: no reply.
- **Path B:** a colleague asks me a direct question. That settles it the other way: reply today.
- **Path C:** the email names a deadline of today. That also settles it: reply today.

Once I have confirmed these three conditions, the assistant can act on them without asking me each time: archive the notices, put B and C at the top of the list. If I later improve how Path B is handled, for example by drafting the reply automatically, I do not need to re-check Path A or Path C. The middle is different. I am copied in, the question may or may not be for me, and the tone is unclear. No confirmed condition covers those emails, so any change there still comes back to me.

<figure>
  <img src="/assets/img/expert-rules-sufficient-paths-email.webp" width="1200" height="640" loading="lazy" decoding="async"
       alt="Emails arranged from clearly no reply to clearly reply today. The ends are covered by conditions the expert has confirmed once, which are pre-approved and need no case-by-case check: Path A, an automated notice means no reply; Path B, a colleague asks me a direct question, and Path C, the deadline is today, both mean reply today. The middle band is the boundary, which still goes to a person.">
  <figcaption>Confirmed conditions work as a pre-approval: cases they cover, and local changes to how those cases are handled, need no case-by-case check. Two independent conditions lead to the same decision. The boundary still goes to a person. A hypothetical example.</figcaption>
</figure>

The guarantee has limits, and they follow from three properties of sufficient conditions.

**They are strongest at the extremes.** On a public tabular dataset, a single feature was enough to settle a model's prediction at either end of its range, while cases in the middle needed additional conditions (Ribeiro et al., [2018](https://homes.cs.washington.edu/~marcotcr/aaai18.pdf), p.3). Near the decision boundary, sufficient conditions became long and narrow; the paper's example needed nine conditions and covered almost nothing else (p.8). Pre-approval therefore saves the most review at the ends and almost none near the boundary, where the double check stays.

**There is usually more than one.** A decision can have several sufficient reasons, sometimes very many (Darwiche & Hirth, p.2). Saying a decision was made "because of X" is only strictly correct when X is the only one (p.4). Each condition needs its own confirmation, and pre-approval for one does not extend to another. A compact summary of a rule set can also miss other routes to the same decision (p.5).

**Some conditions cannot be removed.** A condition that appears in every sufficient reason is necessary: change it alone and the decision changes (p.3). A local optimisation must leave these conditions intact. If it alters one, the pre-approval no longer applies and the change goes back to the expert.

Finally, the guarantee is only as good as the evidence behind it. A sufficient condition found in a model or a rule set is sufficient *for that model or rule set*: Anchors' guarantee is stated with respect to the model and the sampling distribution, not to real-world outcomes (Ribeiro et al., p.4). A condition distilled from expert experience becomes a reliable pre-approval only after Loop 2 has checked it against outcomes. It should be re-checked on a sample of cases when the inputs or the outcomes change.

When confirming a condition with the expert, two questions recover what a compact rule list tends to lose:

- What else would lead to the same decision?
- Which of these conditions, if it changed alone, would change your answer?

## 6. Example: a skill that screens papers for a literature review

Suppose we are writing a skill that decides whether a research paper should be included in a literature review. The expert is the researcher who owns the review.

**Loop 1.** We collect fifty papers the researcher has already screened, with their include/exclude decisions and one-line reasons. AI drafts candidate rules: exclude papers without empirical results; include peer-reviewed studies on the target population; exclude duplicates of a later version. We run the rules on twenty further papers. The researcher disagrees on four. One reveals an unstated rule: a preprint is acceptable if it is the only source for a method the review must cover. That rule is added, marked as confirmed, and linked to the case that produced it.

**Loop 2.** Months later, the outcome is visible: which included papers were actually used in the review, and which excluded papers a second reviewer flagged as missing. Two excluded papers turn out to matter. Both were excluded by the "no empirical results" rule, and both were theoretical papers the review depended on. The rule is too broad. The proposed change goes back to the researcher, who confirms a narrower version.

**Paths.** "Duplicate of a later version → exclude" is a sufficient condition that held in every case and against every outcome. Once the researcher has confirmed it, it can be automated, and the researcher no longer needs to check each duplicate. "Peer-reviewed study on the target population → include" holds at the clear end of the range. Partial-population studies and preprints remain near the boundary, and they stay with the researcher.

The skill becomes reliable one path at a time. It does not become reliable by having its instructions written more carefully on day one.

## 7. What this asks of each side

For the person building the AI system:

- Draft rules early and treat them as questions.
- Track which cases each rule rests on, and how much of the case space has been seen.
- Present disagreements case by case, and make the effect of a change visible quickly.
- Write down the outcome measure and the chain of stand-ins before optimising anything.

For the domain expert:

- Correct concrete cases rather than writing abstract criteria.
- Own each rule: confirm, refine, or retire it.
- Decide which outcome disagreements are noise, which are missing information, and which are gaps in the measure.

For both: agree how the expert's knowledge will be used. In the ethnography above, specialists described handing over their working knowledge with some unease, and the authors recommend telling experts explicitly how their contributions will be used and keeping them in recurring review rather than treating them as data providers (Szymanski et al., p.10, p.12). The same study shows how easily experts drift out of the loop: when expert review proved tiring, developers took it over themselves (p.9). Recurring checkpoints are what keep the expert's confirmation real.

## 8. Limits

The evidence behind this essay is useful but narrow. The evaluation study had nine participants, all developers, working on a short task. The two ethnographies each followed a single team. The bail study's conclusions rest on conditions that many workflows will not meet: a clear objective, observable outcomes, and a narrow set of omitted goals. The logic-based results apply exactly to rule-like decision functions, and only approximately to models and people.

The two-loop method and the path-by-path approach are proposals that combine these findings. Whether they reduce errors and review effort in a particular workflow has to be measured there, against the existing process as a baseline.

The underlying claim is more modest and, I think, more durable: expertise shows itself in disagreement with a specific case. A drafted rule is the cheapest way to create that disagreement.


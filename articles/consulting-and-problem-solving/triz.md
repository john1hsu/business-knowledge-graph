---
id: kt:triz
type: Framework
title: "TRIZ: Altshuller's Contradiction-Based Method for Inventive Problem Solving"
aliases: [triz, theory of inventive problem solving, theory of solving inventive problems, teoriya resheniya izobretatelskikh zadach, triz methodology]
domain: consulting-and-problem-solving
summary: >-
  A systematic problem-solving method developed in the Soviet Union by Genrich Altshuller from the
  study of patents, which treats hard design problems as contradictions between parameters and
  resolves them with a standard set of 40 inventive principles indexed by a contradiction matrix;
  used in engineering and new product development and criticized as complex to learn and thinly
  tested empirically.
broader: [kt:structured-problem-solving, kt:innovation-management]
related: [kt:root-cause-analysis, kt:stage-gate-process, kt:kepner-tregoe-method, kt:business-model-canvas]
relations:
  - {predicate: createdBy, object: kt:genrich-altshuller}
  - {predicate: appliesTo, object: kt:new-product-development}
  - {predicate: exemplifiedBy, object: kt:samsung-electronics}
  - {predicate: alternativeTo, object: kt:brainstorming}
  - {predicate: contrastsWith, object: kt:design-thinking}
sources:
  - id: s1
    title: "Tool 13: TRIZ (Toolkit on New Product Development and Inventions in the Public Domain)"
    publisher: World Intellectual Property Organization (WIPO)
    url: https://www.wipo.int/export/sites/www/tisc/en/docs/tisc-toolkit-triz-description.pdf
    type: intergovernmental
    accessed: 2026-11-29
  - id: s2
    title: "A metodologia criativa TRIZ analisada por meio de um estudo em patentes"
    publisher: Exacta (Universidade Nove de Julho), via Redalyc
    url: https://www.redalyc.org/pdf/810/81049426012.pdf
    type: academic
    accessed: 2026-11-29
  - id: s3
    title: "Evaluating TRIZ with and without LLM support: an experimental study on engineering problem-solving"
    publisher: Proceedings of the Design Society (Cambridge University Press)
    url: https://www.cambridge.org/core/product/09B3955101E1013E73E8EB6C528DAE56/core-reader
    type: peer-reviewed
    accessed: 2026-11-29
  - id: s4
    title: "TRIZ"
    publisher: The Pennsylvania State University, Creativity site
    url: https://creativity.psu.edu/project/triz
    type: academic
    accessed: 2026-11-29
  - id: s5
    title: "A review of TRIZ its benefits and challenges in practice"
    publisher: R&D Today (RADMA)
    url: https://rndtoday.co.uk/?p=552
    type: organization
    accessed: 2026-11-29
  - id: s6
    title: "The World According to TRIZ"
    publisher: Bloomberg
    url: https://www.bloomberg.com/news/articles/2006-05-30/the-world-according-to-triz
    type: news
    accessed: 2026-11-29
created: 2026-11-29
---

# TRIZ

**TRIZ** is the Russian acronym for what is usually translated as the "Theory of Inventive Problem Solving": a systematic approach to problem solving developed by Genrich Altshuller and his colleagues, made up of principles, methods and tools meant to work across industries.[^s4] Where open-ended brainstorming relies on free association, TRIZ starts from the premise that inventive problems recur across fields, so a solution already found in one industry can be abstracted and reused in another.[^s1][^s2] WIPO's product-development toolkit presents it as a structured way to generate ideas when a design cannot improve on several measures at once, such as a phone battery that would last longer only by becoming heavier and costlier.[^s1]

## Origin

Altshuller (1926–98) worked as a patent inspector, and in 1946 published the article whose Russian title gave the method its name.[^s6] A 2016 study in the Brazilian journal *Exacta* places him in the patent department of the Soviet Navy in the 1940s and reports that he and his collaborators examined roughly 40,000 patent documents, later extended to hundreds of thousands, looking for repeated patterns of invention; from this he concluded that most engineering problems had already been solved somewhere else.[^s2] WIPO likewise describes TRIZ as grounded in an analysis of invention patterns across the world's patent literature.[^s1] A summary of Ilevbare, Probert and Phaal's 2013 review in *Technovation* notes that TRIZ emerged from Russia in the 1960s and has since spread to more than 35 countries, where it is taught in universities and applied in product development.[^s5]

## How it works

The core idea is the **contradiction**: improving one feature of a system worsens another. TRIZ standardizes such conflicts using a list of 39 engineering features (for example weight, power, device complexity or quantity of substance), any of which can be the feature to improve or the one that degrades.[^s1] A **contradiction matrix** crosses improving features against worsening ones, and each cell points to a few of the **40 inventive principles**, generic solution patterns such as segmentation, merging, universality, dynamics or parameter changes.[^s1] The *Exacta* authors add the method's philosophical base of ideality, contradiction, resources and functionality, plus a knowledge base of physical effects and a formal problem-definition procedure.[^s2]

WIPO's toolkit sets out five steps: describe the problem precisely; name the contradiction to be removed; search patents and other literature for solutions to similar contradictions; pick a generic solution from the suggested principles; and adapt it into a specific design, bringing in outside experts if needed.[^s1] Its worked example, a biofuels mini-refinery, maps a conflict between quantity of material and device complexity to principles such as merging and vibration, which in turn lead to an image-based particle-sizing technique borrowed from mining.[^s1] A popular commercial use is **patent breaking**: using TRIZ to find weaknesses in an existing patent and invent a patentable way around it.[^s4]

## Evidence and critiques

Ilevbare and colleagues surveyed people who had tried TRIZ with mixed success; respondents valued the structure it gives thinking and idea generation, but reported obstacles ranging from the method's complexity to organizational and cultural resistance, leading the authors to recommend it to firms with the means and patience to learn it.[^s5] Rigorous outcome evidence is limited. A 2026 randomized experiment with 113 engineering students found that novices struggled most with abstracting a problem into a contradiction and back into a concrete solution; adding a large language model to the contradiction matrix eased perceived difficulty but improved expert-rated design quality on only one of three problems, and the authors could not tell whether ideas came from TRIZ principles or general engineering knowledge.[^s3] WIPO cautions that TRIZ output is at best a set of design recommendations to be weighed against other tools, and that resolving one contradiction can create new ones.[^s1]

## In practice

Citing a TRIZ Canada list, the *Exacta* paper counts more than 50 large companies using TRIZ, including AMD, BMW, Bosch, HP, Intel, Motorola, Philips, Renault and Samsung, and reports that Samsung adopted it extensively, bringing in Russian specialists, according to 2013 press coverage.[^s2] Bloomberg reported in 2006 that blue-chip American firms were adopting the method while it also attracted skeptics.[^s6]

## Connections

TRIZ is a form of **structured problem solving** and a tool of **innovation management**.[^s1][^s4] It was created by **Genrich Altshuller**,[^s6] and WIPO positions it inside the design stage of **new product development**, before a development gate in a **stage-gate process**, alongside tools such as the **business model canvas**.[^s1] It is a structured **alternative to brainstorming**,[^s1] and it **contrasts with design thinking**: TRIZ draws solutions from patent-derived engineering patterns, without psychological methods, rather than from user empathy.[^s2] Like **root-cause analysis** and the **Kepner-Tregoe method** it imposes a defined procedure on a problem, but it aims at inventing a new solution rather than diagnosing a cause.[^s1] **Samsung** is its most cited corporate adopter.[^s2]

## Sources

[^s1]: World Intellectual Property Organization, "Tool 13: TRIZ", *Toolkit on New Product Development and Inventions in the Public Domain*, WIPO, 2024 (CC BY 4.0). https://www.wipo.int/export/sites/www/tisc/en/docs/tisc-toolkit-triz-description.pdf (accessed 2026-11-29)
[^s2]: Alexsandro Cardoso Carvalho, Jailson Souza de Jesus and Luc Quoniam, "A metodologia criativa TRIZ analisada por meio de um estudo em patentes", *Exacta* 14(4), 2016, pp. 579–591, doi:10.5585/ExactaEP.v14n4.6583. https://www.redalyc.org/pdf/810/81049426012.pdf (accessed 2026-11-29)
[^s3]: "Evaluating TRIZ with and without LLM support: an experimental study on engineering problem-solving", *Proceedings of the Design Society* 6 (DESIGN 2026), Cambridge University Press, pp. 507–516, doi:10.1017/pds.2026.10409. https://www.cambridge.org/core/product/09B3955101E1013E73E8EB6C528DAE56/core-reader (accessed 2026-11-29)
[^s4]: The Pennsylvania State University, "TRIZ", Creativity (technique entry). https://creativity.psu.edu/project/triz (accessed 2026-11-29)
[^s5]: R&D Today, "A review of TRIZ its benefits and challenges in practice", 11 May 2016, summarizing I. M. Ilevbare, D. Probert and R. Phaal, *Technovation*, 2013. https://rndtoday.co.uk/?p=552 (accessed 2026-11-29)
[^s6]: "The World According to TRIZ", Bloomberg, 30 May 2006. https://www.bloomberg.com/news/articles/2006-05-30/the-world-according-to-triz (accessed 2026-11-29)

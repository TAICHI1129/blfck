# Linguistic evolution model

## Purpose and scientific status

The Beginner's Language Family Cultivation Kit is an exploratory, stochastic teaching simulator. It is not a reconstruction engine and does not predict the history of a particular real language. Its purpose is to demonstrate plausible mechanisms of language change while keeping the assumptions visible.

A simulated cycle represents 100 years for presentation purposes. The three-minute cycle at normal speed is a user-interface convention, not an empirically established universal rate of language change. Event weights are design parameters, not measured cross-linguistic probabilities.

## Diachronic phonology

The sound-change engine is inventory-aware and environment-conditioned:

- It operates on IPA segment sequences, including selected multi-character affricates.
- Candidate changes are only enabled when the relevant segments and conditioning environments occur in the current language's lexicon.
- A selected regular sound law applies to every matching occurrence in the lexical forms in that cycle, rather than independently selecting words at random.
- Conditioned consonant changes are recorded as allophonic developments, while unconditioned vowel shifts/mergers and selected segment deletions can alter the contrastive inventory. This avoids treating every predictable surface variant as a new phoneme immediately.
- Rules are applied sequentially to the outputs of earlier rules. The order and simulated date are recorded, so later changes can feed or bleed earlier patterns, although the engine does not yet classify all rule-order relations automatically.
- Phoneme inventories are reconciled against observed lexical forms after contrastive changes. A segment is not removed from the inventory if it remains elsewhere in the lexicon.
- The current pathways include intervocalic voicing and lenition, final devoicing, nasal place assimilation, palatalization before front vowels, sibilant retraction, vowel raising and lowering, vowel merger, cluster epenthesis, and final cluster reduction.

This is a rule-based approximation of diachronic phonology, not a complete phonetic model. Allophonic variants are recorded, but the later phonologization of those variants after loss of a conditioning environment is not yet modeled. The engine also lacks continuous acoustic trajectories, coarticulation, contrastive feature hierarchies, syllable-level prosody, and full feeding/bleeding diagnostics. Lexical diffusion is a distinct process from regular sound change and is not currently simulated as a separate probabilistic diffusion model.

### Phoneme energy, local instability, word boundaries, and phonotactic occupancy

The current engine also stores a heuristic energy value from 0 to 1 for each phoneme. Lower values increase a segment's contribution to the selection pressure for a sound-change rule; higher values reduce it. Initial values are generated from broad segment classes and articulatory features, with illustrative defaults such as /i/ below /y/ and /v/ below /b/. Values persist in each language's phoneme inventory rather than being recalculated on every cycle.

Energy is a simulator parameter, not a measured physical quantity or a universal scale of articulatory effort, acoustic intensity, markedness, or perceptual salience. Its purpose is to let the model represent relative segmental susceptibility without claiming that one scalar captures all phonetic causes of sound change.

Each lexical entry stores an initial and final boundary marker, both represented internally as `#`. During sound-change evaluation, every word is tokenized as `# + segments + #`; the markers are not emitted as part of the displayed IPA form. A boundary marker has only the feature `[voice: 0]`. It is a computational context symbol, not a spoken phoneme.

Local instability is calculated between adjacent segments from differences in selected features. A mismatch such as `[voice: 1]` next to `[voice: 0]` contributes to instability. The engine combines the target segment's lower-energy susceptibility with the mean instability at its left and right edges to adjust the relative weight of candidate sound-change rules. This affects which rule is selected for a cycle; once selected, the rule applies regularly to all matching environments, except for the separately modeled vowel-merger diffusion probability.

These values and weights are heuristic design choices. They are not empirically calibrated probabilities, and feature mismatch alone does not imply that a real language must undergo a sound change.

The lexicon also receives a phonotactic-occupancy estimate. Forms are grouped by their consonant/vowel shape, and the simulator estimates the number of possible sequences for each observed shape from the current consonant and vowel inventory sizes. The ratio of distinct attested forms to this estimated capacity is transformed into a bounded pressure value. Higher occupancy increases the chance of an additional sound-change event in a cycle, with at most one extra event, as well as modestly adjusting candidate-rule weights. This is deliberately an approximation: it does not yet encode all syllable templates, positional restrictions, phoneme frequencies, morphological boundaries, or phonotactic constraints. A high occupancy is therefore a modeled source of pressure, not a claim that a language must change or that its speakers consciously avoid homophones.

### Internal phoneme representation and manual inventory gardening

Lexical forms are stored as hyphen-delimited phoneme tokens with explicit word-boundary sentinels, for example `#-pʰ-a-n-ts-*`. The interface renders the same sequence by concatenating its phoneme tokens and hiding the delimiters and sentinels. This allows multi-character phonemes and modified IPA symbols to remain atomic in internal operations. Older undelimited forms are migrated during normalization using the legacy tokenizer; consequently, ambiguous multi-character segments in old exports cannot always be recovered perfectly.

The user can manually graft a recognized vowel or consonant into one selected language inventory, or prune an existing phoneme from that language. These are branch-local interventions and are recorded in the language-family history. The interface keeps at least one vowel and one consonant in the inventory so the current word generator remains defined. When a phoneme is pruned, occurrences in lexical and grammaticalization forms are replaced by the nearest remaining segment of the same broad class where possible; otherwise they are deleted, and an emptied lexical form is regenerated from the remaining inventory. This is an editorial simulation control, not a claim that historical sound change normally proceeds by deliberate individual deletion.

## Grammaticalization

The grammar engine uses explicit lexical sources and developmental stages rather than randomly changing a language's typological label. Current illustrative pathways include:

- Motion verbs developing future or imminent aspect meanings.
- Completion verbs developing completive aspect meanings.
- Desire verbs developing prospective meanings.
- Spatial nouns developing adpositional meanings.

A pathway is represented in stages: lexical construction, clitic, and affix. The record retains its source, target function, form, stage, and history. The current interface records these developments but does not yet generate full sentences or inflectional paradigms, so the pathway is a model of grammatical development rather than a complete grammar generator.

## Lexical semantics and contact

Semantic extension is represented as polysemy: the earlier sense is retained while a related sense is added. This avoids incorrectly replacing the old meaning whenever a new sense develops. Lexical innovation adds new lexical entries.

Borrowing is modeled separately from inheritance. A donor form is approximately adapted to the recipient language's vowel and consonant inventories and is marked with its donor. Borrowing is horizontal transfer and must not be interpreted as a family-tree descent event. This is still a simplified contact model: it has no settlement geography, social network, bilingualism rate, prestige, substrate/superstrate distinction, or borrowing hierarchy by semantic domain.

## Branching and chronology

A daughter language initially inherits the parent's state at separation. Later changes are applied independently to each living branch. The tree therefore depicts vertical inheritance and divergence. Contact borrowing is recorded as a separate event and does not create a false genealogical edge.

Sound changes are recorded in their order of application. This provides a basic relative chronology, but the engine does not yet infer all possible feeding, bleeding, counterfeeding, and counterbleeding relations or automatically solve a constraint graph of relative dates.

## Important limitations

The following are not yet implemented and should not be mistaken for established capabilities:

1. Acoustic-phonetic simulation with articulatory and perceptual trajectories.
2. Full phonological feature geometry, syllabification, stress assignment, and phonotactic constraint learning. The current occupancy estimate is a coarse C/V-shape capacity approximation, not full phonotactic learning.
3. Allophonic variation followed by phonologization and phonemic split.
4. A dedicated lexical-diffusion model in which a change spreads gradually through lexical items.
5. Morphological paradigms, analogy, suppletion, reanalysis of constructions, and syntactic change in generated utterances.
6. Corpus-based semantic change and contextual inference.
7. Population-based contact networks, dialect continua, mixed languages, and calibrated borrowing rates.
8. Empirically estimated rates and probabilities for individual change types.
9. Automated reconstruction and phylogenetic inference from cognate sets.

The morphological labels on the seed are broad descriptive profiles. Natural languages can combine isolating, agglutinative, and fusional properties in different parts of their grammar; the labels are not mutually exclusive natural kinds.

## Research bibliography

### Sound change and historical phonology

1. Chen, Matthew Y., and William S-Y. Wang. “Sound change: Actuation and implementation.” *Language* 51(2), 1975, pp. 255–281. [JSTOR DOI](https://doi.org/10.2307/412854). Introduces lexical diffusion and discusses phonetic pressures in the implementation of sound change.
2. Dresher, B. Elan. “Rule-Based Generative Historical Phonology.” In *The Oxford Handbook of Historical Phonology*, 2015, pp. 501–521. [DOI](https://doi.org/10.1093/oxfordhb/9780199232819.013.026). Discusses rules, derivations, phonological representations, and historical rule interactions.
3. “Estimating historical probabilities of natural and unnatural processes.” *Phonology*, 2020. [Cambridge Core](https://www.cambridge.org/core/journals/phonology/article/estimating-historical-probabilities-of-natural-and-unnatural-processes/CAC83CE585B82836CBC0D3A4BCDF17EB). Addresses how typological evidence can inform estimates of historical sound-change probabilities.
4. Hudson, Toby, Jonathan Wei, and John Coleman. “Using acoustic-phonetic simulations to model historical sound change.” *Diachronica* 41(3), 2024, pp. 355–378. [DOI](https://doi.org/10.1075/dia.23019.hud). Presents acoustic-phonetic simulation using audio proxies and interpolation.
5. Marr, Clayton, and David Mortensen. “Large-scale computerized forward reconstruction yields new perspectives in French diachronic phonology.” *Diachronica* 40(2), 2023, pp. 238–285. [DOI](https://doi.org/10.1075/dia.20027.mar). Demonstrates computerized forward reconstruction and diagnostics over lexical derivations.
6. “Phonologization.” In *The Oxford Handbook of Historical Phonology*. [Oxford Academic](https://academic.oup.com/edited-volume/34562/chapter-abstract/293279691). Discusses the development of phonological contrasts from phonetic variation.
7. “RelChronVis: an interactive web application for visualizing the relative chronology of language changes.” 2024. [DOI](https://doi.org/10.1007/s42803-024-00086-1). Explains feeding, bleeding, counterfeeding, and counterbleeding relations in relative chronology.

### Grammar, meaning, contact, and phylogeny

8. “Grammaticalization and linguistic typology.” In *The Oxford Handbook of Linguistic Typology*, 2012, pp. 105–117. [DOI](https://doi.org/10.1093/oxfordhb/9780199586783.013.0009). Emphasizes cross-linguistic variation in grammaticalization pathways.
9. Gardani, Francesco. “Borrowing matter and pattern in morphology. An overview.” *Morphology* 30, 2020, pp. 263–282. [DOI](https://doi.org/10.1007/s11525-020-09371-5). Distinguishes borrowing of forms from borrowing of grammatical patterns.
10. Traugott, Elizabeth Closs. “Semantic Change.” *Oxford Research Encyclopedia of Linguistics*, 2017. [DOI](https://doi.org/10.1093/acrefore/9780199384655.013.323). Surveys mechanisms and patterns of semantic change.
11. “Addressing Polymorphism in Linguistic Phylogenetics.” *Transactions of the Philological Society* 122(2), 2024, pp. 191–222. [DOI](https://doi.org/10.1111/1467-968X.12289). Models multiple lexical forms for a single meaning and the roles of semantic shift and borrowing.
12. Gardani, Francesco. “Contact and Borrowing.” In *The Cambridge Handbook of Romance Linguistics*, 2022. [Cambridge Core](https://www.cambridge.org/core/books/abs/cambridge-handbook-of-romance-linguistics/contact-and-borrowing/CB55B0DBE8FFA18BDB3DE0EE2F5C6127). Reviews contact settings and the distinction between matter and pattern borrowing.

## Design principle

When the evidence supports multiple possible outcomes, the simulator should expose that uncertainty rather than present one pathway as inevitable. A rule being typologically attested does not mean it is inevitable, equally likely in every language, or appropriate in every phonological system. The model should grow by adding explicit mechanisms and testable assumptions, not by accumulating arbitrary random transformations.

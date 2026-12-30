# Evolution model and references

This project is an educational stochastic simulator, not a predictor of any particular real language. Its rules are explicit and inspectable; probabilities are illustrative parameters rather than empirically calibrated rates.

## Sound change

Sound changes are represented as conditioned operations over lexical forms, rather than as independent random edits to individual words. A selected operation is applied consistently wherever its phonological environment is met in the lexicon. The current implementation includes:

- Intervocalic voicing and lenition
- Final devoicing and final-stop loss
- Nasal place assimilation
- Palatalization before front vowels
- Sibilant retraction
- Rhotacism and intervocalic fricative weakening
- Vowel raising and lowering, and vowel merger
- Epenthesis, cluster reduction, and initial prothesis

The simulator records the change and the number of lexical items affected. Sound changes are not assumed to be exceptionless in every conceivable setting: lexical diffusion, analogy, borrowing, and sporadic change are distinct phenomena and are not interchangeable with regular sound laws. The present engine models a simplified subset of these processes.

## Other language change

Grammatical change is represented through constrained pathways such as case syncretism, grammaticalization of distinctions, reanalysis of number and noun-class systems, changes in tense-aspect, word order, adpositions, and morphological profile. Lexical change includes semantic extension represented as polysemy, lexical innovation, and borrowing between related living branches. Borrowed forms are adapted approximately to the recipient's phoneme inventory. Branches inherit their parent's state at separation and subsequently evolve independently. Contact borrowing is horizontal and therefore is not represented as descent in the family tree.

The model deliberately does not claim that a single universal rate or sequence governs all languages. The three-minute cycle is a user-interface timescale: one completed cycle represents approximately one hundred simulated years. This is a visualization parameter, not a claim that all sound changes take a century.

## Research references

1. Coleman, John. “Acoustic-phonetic modelling of historical and prehistoric sound change.” University of Oxford, LabPhon 15 presentation. [PDF](https://www.phon.ox.ac.uk/jcoleman/LabPhon15_Revised_abstract_4.pdf)
2. Dresher, B. Elan. “Rule-Based Generative Historical Phonology.” In *The Oxford Handbook of Historical Phonology*, 2015, pp. 501–521. [DOI](https://doi.org/10.1093/oxfordhb/9780199232819.013.026)
3. Sims-Williams, Patrick. “Mechanising Historical Phonology.” *Transactions of the Philological Society* 116(3), 2018, pp. 555–573. [DOI](https://doi.org/10.1111/1467-968X.12138)
4. “Detecting Regular Sound Changes in Linguistics as Events of Concerted Evolution.” *Current Biology* 25(1), 2015, pp. 1–9. [DOI](https://doi.org/10.1016/j.cub.2014.10.064)
5. Piwowarczyk, Dariusz. “Computational Approaches to Linguistic Chronology and Subgrouping.” In *The Indo-European Language Family*, 2022. [Chapter PDF](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/4A7B80EB7C1ADDA08CB4421A01FDF0D7/9781108499798c3_33-51.pdf/computational_approaches_to_linguistic_chronology_and_subgrouping.pdf)
6. “Addressing Polymorphism in Linguistic Phylogenetics.” *Transactions of the Philological Society*, 2024. [DOI](https://doi.org/10.1111/1467-968X.12289)

## Known limitations

The current model uses a compact inventory of change pathways and illustrative event probabilities. It does not yet implement a full feature geometry, phonetic trajectories, sociolinguistic diffusion, population contact networks, detailed paradigms, or empirically fitted rates. The morphological labels summarize broad profiles and should not be interpreted as mutually exclusive types in natural languages. The tree represents descent and dialect separation, not a complete account of language contact or mixed languages.

7. Traugott, Elizabeth Closs. “Semantic Change.” *Oxford Research Encyclopedia of Linguistics*, 2017. [DOI](https://doi.org/10.1093/acrefore/9780199384655.013.323)
8. Ceuppens, Hilke, and Hendrik De Smet. “When does semantic change lead to semantic loss? Metaphor vs inference-driven metonymy.” *Journal of Historical Linguistics*, published 8 June 2026. [DOI](https://doi.org/10.1075/jhl.24047.ceu)
9. “Networks uncover hidden lexical borrowing in Indo-European language evolution.” *Proceedings of the Royal Society B* 278, 2011, pp. 1794–1803. [DOI](https://doi.org/10.1098/rspb.2010.1917)

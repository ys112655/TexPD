# TexPD

TexPD: LLM-based Textonic Relationship Learning for Partial Discharge Pattern Recognition with Veridical Morphic Representation

## 📑 Abstract

Periodic stripe interference can obscure the patterns that distinguish discharge types in phase-resolved partial discharge (PRPD) maps. We observe that each discharge mechanism has a characteristic phase–amplitude pattern and that some local cues remain visible even when stripes obscure other regions. These observations motivate TexPD, a framework that learns the correspondence between local visual evidence and the physical mechanisms of discharge.

The Semantic Prototype Generation (SPG) module converts physical descriptions generated offline by a large language model (LLM) into fixed class prototypes. The Knowledge-Grounding Module (KGM) selects and combines local visual features and matches them to these prototypes. On the OFNPD-Clean and OFNPD-Noise holdout sets, TexPD improves accuracy by 3.2% and 5.4%, respectively, relative to a linear probe using the same frozen visual backbone.

The source code for TexPD will be publicly released upon acceptance.

## 🌟 Key Contributions

1) We introduce **Textonic Relationship Learning** for partial discharge pattern recognition. It connects local phase–amplitude patterns in PRPD maps to the physical mechanisms that produce them.
2) We develop two complementary modules for **Veridical Morphic Representation**. SPG provides a fixed semantic reference for each discharge type, while KGM adapts the contribution of local regions to the evidence visible in each map.
3) We evaluate TexPD on paired clean and stripe-degraded maps. Using the same visual backbone and data split in both conditions, we observe a larger relative accuracy gain under stripe interference.

## 📊 Datasets

- **OFNPD-Clean** contains 5,282 PRPD maps across four discharge types: floating, internal, metal-particle, and surface discharge.
- **OFNPD-Noise** pairs each clean map with a stripe-degraded version created using field-acquired stripes and calibrated synthetic reinforcement.

Both versions share the same split of 4,450 training maps and 832 holdout maps. The holdout split was also used to select the fusion weight.

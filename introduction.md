# 1. Introduction

## 1.1 The disease and the gene

Arterial tortuosity syndrome (ATS) is a rare autosomal recessive connective-tissue disorder in which the large and medium-sized arteries become elongated, tortuous and stenotic, with a propensity for aneurysm formation (Ritelli et al., 2014; Ekhator et al., 2023). It is caused by biallelic pathogenic variants in *SLC2A10* (chromosome 20q13.12), which encodes the facilitative glucose transporter GLUT10 (Coucke et al., 2006). The clinical picture has been refined steadily. Callewaert et al. (2008) characterised 12 additional families with 16 patients and a natural history less severe than first reported, and Ritelli et al. (2014) reviewed about 100 patients carrying 21 causal mutations and again concluded that the first years of life are the most critical. Beyens et al. (2018) described 40 further families (50 patients) and reviewed 52 earlier patients, highlighting diaphragmatic hernia and infant respiratory distress syndrome alongside the vascular findings. By 2023 only 106 genetically confirmed individuals had been reported (Esmel-Vilomara et al., 2023). The disease is therefore extremely rare, and each new variant has to be interpreted from very little case data.

The molecular mechanism is still unsettled. Coucke et al. (2006) reported that GLUT10 deficiency alters angiogenesis and is associated with upregulation of the TGF-β pathway in the arterial wall, linking ATS to Loeys-Dietz syndrome. Beyens et al. (2018), however, found no increased TGF-β signalling in skin or end-stage diseased vascular tissue. A later review proposed that GLUT10 transports dehydroascorbic acid between cell compartments, supporting collagen and elastin cross-linking, redox balance and epigenetic regulation, but concluded that the steps linking GLUT10 activity to arterial malformation remain largely unknown (Boel et al., 2021). Because the mechanism cannot yet be used to decide which changes disable the protein, the genetic evidence behind each variant classification is the main guide for diagnosis and counselling.

## 1.2 Variant databases and the role of population frequency

Variant classifications are held mainly in ClinVar, a public archive to which clinical laboratories, research groups and expert panels submit interpretations that are aggregated by variant (Landrum et al., 2018). Landrum and Kattman (2018) stress that aggregation makes agreement and disagreement between submitters visible, and that expert-panel review gives the highest standard of evidence. Population allele frequencies come from gnomAD, a large reference of exome and genome sequences (Karczewski et al., 2020). The ACMG/AMP standards use population frequency as evidence in both directions: an allele that is too common for the disorder supports a benign call (criteria BA1 and BS1), while absence from population databases supports pathogenicity (Richards et al., 2015). The underlying expectation is purifying selection: alleles that cause a severe, fully penetrant disease stay rare, while benign alleles can become common.

## 1.3 Problems and challenges

Comparing the two resources for a recessive disease is less straightforward than it looks.

1. **Recessive inheritance.** Healthy heterozygous carriers are expected in population data, so a pathogenic allele need not be vanishingly rare. Carriers are not always entirely unaffected: heterozygotes showed no vascular anomalies in one family series (Callewaert et al., 2008), but ocular findings were reported in some carriers in another (Alharbi et al., 2023).
2. **Identifiers and genome builds.** ClinVar lists each variant under GRCh37 and GRCh38 and uses different identifiers from gnomAD, so a naive merge can mismatch variants or double count them.
3. **Absent variants.** Many ClinVar variants are private, family-specific mutations that are genuinely absent from a population database.
4. **Circularity.** ClinVar and gnomAD are not independent. Laboratories commonly call a variant benign *because* it is common in gnomAD, so part of any agreement between the two is built in.

## 1.4 How this work addresses them

We restrict ClinVar to GRCh38, merge on genomic coordinates with an rsID fallback and report the match rate as a result, keep variants absent from gnomAD as allele frequency 0 and not discard them, use a non-parametric test suited to zero-inflated frequencies, and test directly whether the result survives removal of frequency-driven benign calls. To our knowledge the complete ClinVar-curated *SLC2A10* variant set has not been compared with gnomAD frequencies in this way.

## 1.5 Objective and hypotheses

The objective is to test whether ClinVar classifications of *SLC2A10* variants are consistent with their gnomAD population frequencies. The question is whether pathogenic/likely pathogenic (P/LP) variants have lower gnomAD allele frequencies than benign/likely benign (B/LB) variants.

- **H₀:** the allele-frequency distributions of P/LP and B/LB variants do not differ.
- **H₁:** P/LP variants have lower allele frequency than B/LB variants (one-sided Mann-Whitney U test, α = 0.05).

A secondary aim is to identify individual variants whose label and frequency do not fit together.

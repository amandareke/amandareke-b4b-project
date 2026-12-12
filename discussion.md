# 4. Discussion

## 4.1 What the results mean

The direction of the main result agrees with purifying selection: *SLC2A10* variants classified pathogenic or likely pathogenic are rarer in gnomAD than variants classified benign or likely benign (p = 0.0088, rank-biserial r = 0.20), and P/LP variants stay lower in every one of the 14 sensitivity tests (r > 0 throughout). The effect, however, is small to moderate and the distributions overlap heavily. The medians of all three classes sit around 10⁻⁶, so the separation comes from the upper tail: B/LB variants reach AF = 0.41, whereas no P/LP variant exceeds 1.7 × 10⁻⁴. For the many ultra-rare or absent variants, frequency cannot distinguish a rare pathogenic variant from a rare benign one.

The sensitivity analysis shows that part of the agreement is built in. Removing very common benign calls (AF > 0.05 or > 0.01) changes little, but removing B/LB variants with AF > 0.001 (17 of 296) reduces the effect to r = 0.15 (p = 0.037), and removing those above 0.0002 (26 of 296, so that no remaining B/LB variant is more common than any P/LP variant) makes it non-significant (p = 0.073). Only 6–9% of benign variants were removed, so the weaker result is not just a smaller sample. This is the pattern expected if some benign calls were made because of gnomAD frequency, which is consistent with ACMG criteria BA1 and BS1 (Richards et al., 2015). Restricting to variants with two or more review stars left only 20 P/LP variants, which is too few to draw a conclusion (p = 0.073 for all variants and 0.047 for gnomAD-present variants). These are sensitivity checks of the single original hypothesis, not new hypotheses, and no multiple-testing correction was applied to the main result.

The recessive inheritance of ATS explains why frequency cannot be a strict filter. The most frequent P/LP variant, c.1334del (p.Gly445fs), is seen 277 times in gnomAD (AF = 1.7 × 10⁻⁴), but never as a homozygote. Under random mating, about 1 person in 34 million would carry two copies and 1 in 2,914 would be a carrier. That is compatible with a disease with about 100 known patients, so the pathogenic label is consistent with its frequency (Table in Section 3.7). A single allele count of 277 would look alarming for a dominant disease but is expected for a recessive one.

## 4.2 A flaw in the merge, and its effect

The Results chapter (Section 3.6) reports an error in the merge that we found while preparing this book. When a variant had no coordinate match, the fallback joined on dbSNP rsID without checking the alleles. Of the 31 variants matched this way, 9 are genuine (deletions whose position differs by 1 bp between ClinVar and gnomAD, including c.1334del), but 22 are SNVs at the same position with a *different* alternate base that merely share an rsID at a multi-allelic site. Those 22 were assigned the allele frequency of another allele. Repeating the main test with unverified matches treated as absent gives p = 0.0119 (r = 0.19) for all variants and p = 0.0136 (r = 0.25) for gnomAD-present variants. The conclusion is therefore unchanged in direction, and the headline numbers shift only modestly.

The same error produced one misleading example. The most frequent VUS by the original merge, c.1154C>T (p.Ala385Val), appears to have AF = 7.1 × 10⁻³, which would make it far too common to cause ATS. That frequency belongs to the C>G allele at the same position (rs79849424). The C>T allele has no allele-verified gnomAD record, and the apparent reclassification argument for it is **not supported** by these data. The headline analysis in this report keeps the original merge, as planned and reported, and Section 3.6 gives the verified-allele results next to it. If the work were repeated, the verified rule would be the primary analysis.

## 4.3 What worked and what did not

**Worked.** The programmatic pipeline was simple and reproducible, and no manual downloads were needed. Filtering ClinVar to GRCh38 before merging avoided double counting and build mismatch (ClinVar lists 772 GRCh37 and 767 GRCh38 rows for this gene). Keeping absent variants as AF = 0 kept 224 variants in the analysis, and the 39% absence rate in P/LP versus 31% in B/LB is itself informative. The non-parametric test suited the zero-inflated, right-skewed data, and the log-scale plot made the tail visible.

**Did not work, or was weaker than planned.** Matching on rsID as a fallback was the wrong tool for multi-allelic sites (Section 4.2). Frequency alone does not separate the classes for ultra-rare variants. The review-quality filter was less useful than hoped: no variant in the table has the status "reviewed by expert panel" or "practice guideline", so the 2+ star filter in practice means "multiple submitters, no conflicts" and removes 34 of 54 P/LP variants.

**Lessons learned.** (1) Validate every fallback join against the alleles, not only the identifier, and check a few matches by hand before trusting the totals. (2) When two databases share information, test for circularity before interpreting agreement. (3) Report the match rate and the sensitivity checks together with the main p-value, because a single p-value overstated the strength of the evidence here. (4) For a recessive disease, interpret frequency through expected carrier and homozygote counts, not as a fixed threshold.

## 4.4 Limitations

- **Small P/LP group.** Only 54 variants (33 present in gnomAD), so confidence intervals are wide, and many include 0 once benign calls are filtered.
- **Database overlap.** ClinVar benign calls may rest on gnomAD, which the sensitivity analysis only partly removes. Whether a given benign call used gnomAD cannot be read from the ClinVar summary file.
- **Carriers, not patients.** gnomAD is not ascertained for ATS and is not designed to contain affected individuals, so it measures carrier-level frequency only. Carrier estimates assume random mating, and consanguinity or founder effects (Callewaert et al., 2008) would raise homozygote frequencies above these expectations.
- **Matching.** Absent variants may include variants that exist in gnomAD under a different representation (for example, shifted indels), although coordinate matching was exact for 497 variants.
- **No predicted data.** All conclusions rest on measured database records; no structure or language-model predictions were used.

## 4.5 Future work

1. Use the verified-allele merge as the primary analysis, and compare ClinVar and gnomAD records with a normalisation tool so shifted indels match automatically.
2. Check flagged VUS with gnomAD homozygote counts and ancestry-specific (popmax) frequencies, now that the false VUS example has been removed.
3. Stratify variants by consequence (loss of function versus missense), since loss-of-function variants are the clearest ATS mechanism.
4. Repeat the analysis as more multi-submitter and expert-panel classifications accumulate, to get a better-powered, less circular comparison.
5. Add annotation from the resources suggested during review: UniProt Variant Viewer, OMIM, GeneCards and UCSC Genome Browser variant tracks, to place variants in protein domains and link them to reported patients.

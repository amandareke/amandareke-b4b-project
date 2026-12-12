# 5. Summary and References

## 5.1 Summary

Arterial tortuosity syndrome is an extremely rare recessive arterial disease caused by loss of the glucose transporter GLUT10 (*SLC2A10*), and each variant has to be interpreted from very little case data. Variant classifications in ClinVar should fit population frequencies in gnomAD, because severe recessive alleles are expected to be rare. We tested this for all 752 classified *SLC2A10* variants by merging ClinVar (GRCh38) with gnomAD v4.1 through public, programmatic retrieval, and comparing allele frequencies of pathogenic and benign variants with a one-sided Mann-Whitney U test.

The agreement is real but modest. P/LP variants are rarer than B/LB variants (p = 0.0088, r = 0.20), but the difference depends largely on a few common benign variants that may have been labelled using gnomAD: removing them leaves the same direction but a non-significant result (p = 0.073, r = 0.12). A validation of the merge found that 22 of 31 rsID-fallback matches paired different alleles, which changes the numbers only modestly (p = 0.012) but removes a misleading example VUS. A well-chosen pathogenic variant, c.1334del, shows why frequency is not a strict filter for a recessive disease: it is seen 277 times, only as carriers, and is compatible with a disease of about 100 known patients.

The significance of the work is a worked, reproducible check of ClinVar against population data for one rare-disease gene, with its weaknesses stated. Future work should use allele-verified merging, stratify by consequence, add protein and disease annotation, and repeat the comparison as better-reviewed classifications accumulate.

## 5.2 References

Alharbi, S. S., Algorinees, R. M., & Alshehri, M. A. (2023). Ophthalmic manifestations of arterial tortuosity syndrome: Case series of patient and carriers. *Cornea, 42*(4), 476–481. https://doi.org/10.1097/ICO.0000000000003226

Beyens, A., Albuisson, J., Boel, A., Al-Essa, M., Al-Manea, W., Bonnet, D., … Callewaert, B. (2018). Arterial tortuosity syndrome: 40 new families and literature review. *Genetics in Medicine, 20*(10), 1236–1245. https://doi.org/10.1038/gim.2017.253 (Correction: *Genetics in Medicine, 21*(8), 1894–1895. https://doi.org/10.1038/s41436-018-0035-3)

Boel, A., Veszelyi, K., Németh, C. E., Beyens, A., Willaert, A., Coucke, P., Callewaert, B., & Margittai, É. (2021). Arterial tortuosity syndrome: An ascorbate compartmentalization disorder? *Antioxidants & Redox Signaling, 34*(11), 875–889. https://doi.org/10.1089/ars.2019.7843

Callewaert, B. L., Willaert, A., Kerstjens-Frederikse, W. S., De Backer, J., Devriendt, K., Albrecht, B., … De Paepe, A. M. (2008). Arterial tortuosity syndrome: Clinical and molecular findings in 12 newly identified families. *Human Mutation, 29*(1), 150–158. https://doi.org/10.1002/humu.20623

Coucke, P. J., Willaert, A., Wessels, M. W., Callewaert, B., Zoppi, N., De Backer, J., … De Paepe, A. (2006). Mutations in the facilitative glucose transporter GLUT10 alter angiogenesis and cause arterial tortuosity syndrome. *Nature Genetics, 38*(4), 452–457. https://doi.org/10.1038/ng1764

Ekhator, C., Devi, M., Barker, C., Safdar, S., Irfan, R., Malineni, J., … Saddique, M. N. (2023). Arterial tortuosity syndrome: Unraveling a rare vascular disorder. *Cureus, 15*(9), e44906. https://doi.org/10.7759/cureus.44906

Esmel-Vilomara, R., Valenzuela, I., Riaza, L., Rodríguez-Santiago, B., Rosés-Noguer, F., Boronat, S., & Sabaté-Rotés, A. (2023). Arterial tortuosity syndrome: Phenotypic features and cardiovascular manifestations in 4 newly identified patients. *European Journal of Medical Genetics, 66*(9), 104823. https://doi.org/10.1016/j.ejmg.2023.104823

Karczewski, K. J., Francioli, L. C., Tiao, G., Cummings, B. B., Alföldi, J., Wang, Q., … MacArthur, D. G. (2020). The mutational constraint spectrum quantified from variation in 141,456 humans. *Nature, 581*(7809), 434–443. https://doi.org/10.1038/s41586-020-2308-7

Landrum, M. J., & Kattman, B. L. (2018). ClinVar at five years: Delivering on the promise. *Human Mutation, 39*(11), 1623–1630. https://doi.org/10.1002/humu.23641

Landrum, M. J., Lee, J. M., Benson, M., Brown, G. R., Chao, C., Chitipiralla, S., … Maglott, D. R. (2018). ClinVar: Improving access to variant interpretations and supporting evidence. *Nucleic Acids Research, 46*(D1), D1062–D1067. https://doi.org/10.1093/nar/gkx1153

Richards, S., Aziz, N., Bale, S., Bick, D., Das, S., Gastier-Foster, J., … Rehm, H. L. (2015). Standards and guidelines for the interpretation of sequence variants: A joint consensus recommendation of the American College of Medical Genetics and Genomics and the Association for Molecular Pathology. *Genetics in Medicine, 17*(5), 405–424. https://doi.org/10.1038/gim.2015.30

Ritelli, M., Chiarelli, N., Dordoni, C., Reffo, E., Venturini, M., Quinzani, S., … Colombi, M. (2014). Arterial tortuosity syndrome: Homozygosity for two novel and one recurrent *SLC2A10* missense mutations in three families with severe cardiopulmonary complications in infancy and a literature review. *BMC Medical Genetics, 15*, 122. https://doi.org/10.1186/s12881-014-0122-5

**Data.** NCBI ClinVar `variant_summary.txt.gz` (file dated 30 November 2026) and gnomAD v4.1 (`gnomad_r4`, GRCh38), both public and retrieved programmatically.

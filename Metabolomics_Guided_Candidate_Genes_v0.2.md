# Metabolomics-Guided Candidate Genes for Plant Cellular Repair and Recovery Capacity

**Proposed by:** Michelle Medeiros Moura Ferreira  
**Date:** 2026-12-25  
**Version:** 0.2 — exploratory research proposal

## 1. Background

Xu et al. (2022) investigated metabolic responses of Arabidopsis thaliana to abiotic stress and subsequent recovery, including heat, cold, water deficit and high light. Their experimental framework motivates the investigation of molecular signatures that distinguish stress responses from recovery capacity.

This document proposes a complementary, metabolomics-guided candidate panel. It does not modify the original frozen 12-gene PlantCellTwin panel developed by Lissandra Kruse Fuganti.

## 2. Research hypothesis

Can molecular signatures predict when accumulated cellular damage begins to exceed plant repair and recovery capacity, before severe or irreversible damage occurs?

## 3. Candidate genes and biochemical rationale

The following candidates are inferred from biochemical pathways discussed in our preliminary reading of Xu et al. They are not newly discovered genes, nor are they validated differential-expression results from that study.

| Gene | AGI locus | Functional rationale |
|---|---|---|
| GSH1 | AT4G23100 | Glutathione synthesis, first step |
| GSH2 | AT5G27380 | Glutathione synthesis, second step |
| GR1 | AT3G24170 | Glutathione reduction |
| GR2 | AT3G54660 | Organelle glutathione reduction |
| OAS-TL A1 | AT4G14880 | Cytosolic cysteine synthesis |
| OAS-TL B | AT2G43750 | Plastid cysteine synthesis |
| OAS-TL C | AT3G59760 | Mitochondrial cysteine synthesis |
| CSY4 | AT2G44350 | Mitochondrial citrate synthase |
| CSY5 | AT3G60100 | Mitochondrial citrate synthase |
| mMDH1 | AT1G53240 | Mitochondrial malate dehydrogenase |
| mMDH2 | AT3G15020 | Mitochondrial malate dehydrogenase |
| GAD1 | AT5G17330 | GABA synthesis |
| GAD2 | AT1G65960 | GABA synthesis |
| BAM1 | AT3G23920 | Beta-amylase; starch mobilization |
| BAM3 | AT4G17090 | Beta-amylase; starch mobilization |

All 15 loci are exploratory candidates. Isoform selection prioritizes the three established cysteine-synthesizing OAS-TL isoforms and mitochondrial CSY and MDH isoforms; this is not an exhaustive family survey. BAM1 denotes beta-amylase, not the homonymous receptor kinase. Purine metabolism remains exploratory without selected loci.

## 4. Priority: glutathione and redox homeostasis

The preliminary discussion of Xu et al. highlighted cysteine and reduced glutathione (GSH). We propose examining glutathione synthesis and recycling together, rather than interpreting individual transcript changes as evidence of antioxidant capacity. Where available, quantify GSH, GSSG and their ratio, alongside oxidative damage and physiological recovery measurements. Confirm metabolite identities, direction of change, contrasts and statistical support in the original supplementary data before drawing conclusions.

## 5. Proposed comparative analysis

| Dataset | Modality | Proposed use |
|---|---|---|
| OSD-7 | Transcriptomics | Spaceflight-associated expression |
| OSD-476 | Transcriptomics | Lunar regolith-associated expression |
| OSD-314 | Transcriptomics | Gravity and illumination responses |
| OSD-16 | Proteomics | Protein detection and differential abundance |
| Xu et al. (2022) | Metabolomics and physiology | Stress and post-stress recovery framework |

1. Verify the original article and supplementary metabolite tables, including treatment-specific effects and uncertainty.
2. Use the specified AGI loci; resolve protein accessions and document isoforms and subcellular localization.
3. Define and version the complementary panel before testing it in independent data.
4. Analyze each dataset separately, respecting tissue, genotype, developmental stage, platform, controls and experimental design. Report effect sizes and multiple-testing-adjusted significance where applicable.
5. Map detected proteins in OSD-16; distinguish non-detection from lack of differential abundance.
6. Integrate evidence at the pathway level. These studies do not provide matched multi-omics measurements from the same plants.
7. Test candidates in independent datasets with measured post-stress outcomes. Assess survival, growth and physiological recovery separately.
8. For predictive validation, use graded stress intensities and durations, multiple recovery time points, and early molecular measurements preceding outcomes. A single endpoint cannot establish a recovery threshold.

## 6. Expected output and limitations

A versioned candidate evidence table, with gene identifiers, metabolite associations, dataset-specific effect sizes, statistical support, protein detection and recovery evidence. No claim of predictive performance, irreversible damage, or a validated tipping point is made at this stage. The source article and supplementary files could not be independently retrieved during preparation of this version; all article-specific observations remain provisional pending verification.

## 7. References and data resources

- Xu et al. (2022). *Metabolic signatures of Arabidopsis thaliana abiotic stress responses elucidate patterns in stress priming, acclimation, and recovery*. https://doi.org/10.1007/s44154-022-00034-5
- NASA OSDR: https://osdr.nasa.gov/bio/repo/data/studies/OSD-7/
- NASA OSDR: https://osdr.nasa.gov/bio/repo/data/studies/OSD-476/
- NASA OSDR: https://osdr.nasa.gov/bio/repo/data/studies/OSD-314/
- NASA OSDR: https://osdr.nasa.gov/bio/repo/data/studies/OSD-16/
- PlantCellTwin: https://github.com/lissandrakruse/PlantCellTwin
- PlantCellTwin-CrossStressor: https://github.com/lissandrakruse/PlantCellTwin-CrossStressor

### Gene annotation sources

- NCBI Gene: https://www.ncbi.nlm.nih.gov/gene/828409 and https://www.ncbi.nlm.nih.gov/gene/832797 (GSH1/2).
- Noctor et al.: https://doi.org/10.1111/pce.12726 (GR1/2).
- Cysteine metabolism review: https://doi.org/10.1199/tab.0154 (OAS-TL isoforms).
- Citrate synthase study: https://pmc.ncbi.nlm.nih.gov/articles/PMC1167550/ (CSY4/5).
- NCBI Gene: https://www.ncbi.nlm.nih.gov/gene/841757 (mMDH1/2).
- GAD1: https://www.ncbi.nlm.nih.gov/gene/831599 ; GAD2: https://digital.library.adelaide.edu.au/server/api/core/bitstreams/e64b1ab4-2f4e-4c45-823a-ad50a90fb32f/content (supplementary table 2).
- BAM1: https://www.ncbi.nlm.nih.gov/gene/821975 ; BAM3: https://doi.org/10.3389/fpls.2015.00376 (table 2).

## 8. Contributions

This preliminary complementary research concept is proposed by Michelle Medeiros Moura Ferreira, building on the Plant AWG discussion and Lissandra Kruse Fuganti's recommendation to evaluate independent recovery datasets. Further contributions and analytical decisions should be documented collaboratively. Authorship and licensing of future shared outputs remain to be agreed.

# Hi, I'm Pritom (Nishith Ranjon Roy)

**PhD student in Statistics at Baylor University** (Biostatistics and Data Science concentrations). I build Bayesian hierarchical models for clinical-trial decisions, design large simulation studies, and train deep-learning models on biomedical signals and images.

🔎 **Looking for a Summer 2027 internship** in statistics, biostatistics, or data science.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-pritom65-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pritom65/)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Publications-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=HjqFwTUAAAAJ)
[![Email](https://img.shields.io/badge/Email-Pritom__Roy1%40baylor.edu-193764?logo=gmail&logoColor=white)](mailto:Pritom_Roy1@baylor.edu)

## At a glance

- 🧪 **Clinical trials:** multivariate Bayesian model in Stan that predicts the probability a planned Phase 3 trial succeeds, borrowing evidence across related studies (industry collaboration, code not public)
- 🧬 **Statistical genetics:** parallel simulation engine that measures the power lost when a GWAS uses the wrong genetic model (first-author paper in preparation)
- 🫀 **Deep learning:** ECG classification on 21,000+ records (macro AUROC 0.915 with only 30K parameters) and a GAN paper on electron-microscopy images
- 🤝 **Consulting:** 15+ projects at Baylor's Statistical Consulting Center, from analysis plan to final report and presentation

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**ECG classification on PTB-XL**](https://github.com/pritom65/ptbxl-ecg-classification) | Multi-label diagnosis from 12-lead ECGs. VAE and *k*-means show the classes aren't separable without labels; a BiGRU with temporal attention reaches **macro AUROC 0.915 with 30K parameters**, within 0.015 of the best published benchmark | Python, PyTorch |
| [**GAN with skip-patch discriminator**](https://github.com/pritom65/ms_thesis_UARK) | MS thesis and [arXiv paper](https://arxiv.org/abs/2404.00558): a two-stage GAN that generates electron-microscopy images with their segmentation masks, using a new multi-scale discriminator | Python, PyTorch |
| [**GWAS power under model misspecification**](https://github.com/pritom65/GWAS-Simulation-Study) | Parallel simulation framework measuring the power lost when a SNP is tested under the wrong genetic model | R, future/furrr |
| [**Bayesian hierarchical modelling in Stan**](https://github.com/pritom65/bayesian-hierarchical-stan) | Fifteen Stan models from beta-binomial to correlated random slopes, each with diagnostics, posterior predictive checks and LOO comparison | Stan, CmdStanR, R |
| [**Spatio-temporal kriging of PM2.5 in Houston**](https://github.com/pritom65/pm25-houston-kriging) | Interpolates hourly air quality from EPA monitors; joint space-time kriging **cuts cross-validated RMSE by about a third** over spatial kriging alone | R, gstat, mgcv, sf |
| [**Predicting pre-diabetes under class imbalance**](https://github.com/pritom65/prediabetes-class-imbalance) | Four classifiers compared across five resampling strategies with tuned tidymodels workflows | R, tidymodels, themis |
| [**Long-memory time series (ARFIMA)**](https://github.com/pritom65/arfima-long-memory) | Derivations and a fitted example for fractionally integrated models, in the time and frequency domains | R |

## Toolkit

- **Statistics:** Bayesian hierarchical models, MCMC (HMC/NUTS), mixed and zero-inflated count models, survival analysis, power and simulation studies, spatial and spatio-temporal models, time series
- **Machine learning:** CNNs, GRUs and attention, VAEs, GANs, U-Nets, tree-based models, class-imbalance methods
- **Languages and tools:** R (tidyverse, tidymodels, glmmTMB, Shiny), Stan (CmdStanR), Python (PyTorch, scikit-learn, pandas), SQL, Git, Quarto, LaTeX

## Education

- **PhD, Statistics**, Baylor University, 2024 – 2028 (expected)
- **MS, Statistics and Analytics**, University of Arkansas, 2024. Thesis: [GAN with Skip Patch Discriminator for Biological Electron Microscopy Image Generation](https://scholarworks.uark.edu/etd/5414/)
- **BS, Statistics**, University of Dhaka, 2021

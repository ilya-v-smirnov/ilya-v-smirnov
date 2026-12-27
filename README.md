# Ilya Smirnov, PhD

**PhD immunologist · Immunoassay & antibody assay development · R/Shiny tools for assay data analysis · UK**

I am a cell biologist and immunologist with experience in monoclonal antibody development, immunoassays, cell-based assays, and quantitative data analysis. Alongside experimental research, I build practical software tools that help scientists analyse data, automate repetitive workflows, and produce reproducible results.

My main interests are **antibody development, assay development, cell biology, and scientific data analysis**. I work primarily with **R/Shiny** and **Python**, combining experimental expertise with statistical modelling and visualisation.

## Selected projects

### [Linearity App](https://github.com/ilya-v-smirnov/Linearity-App)

**Standard-curve analysis for microplate assays.** An open-source R/Shiny app that turns plate-reader absorbance into dilution-adjusted concentrations with 95% confidence intervals for ELISA, BCA and Griess assays. It supports editable 96- and 384-well layouts and compares six calibration models, including 4PL and 5PL.

The app checks replicate precision, quality controls and dilution linearity. It flags wells outside the run-specific quantification range, which by default spans the lowest and highest accepted calibrator concentrations in that run. It exports results to Excel and reports to Word or PDF. Analyses can be saved and reopened with their settings and exclusions.

[Open the online app](https://isapps.shinyapps.io/Linearity-App/) · [View screenshots and find the built-in IL-6 ELISA example](https://github.com/ilya-v-smirnov/Linearity-App#overview)

*Focus: immunoassays · quantitative analysis · R/Shiny*

### [Kinetic MUNANA App](https://github.com/ilya-v-smirnov/Kinetic-MUNANA-App)

**Enzyme kinetics and antibody-function analysis.** An R/Shiny application for kinetic MUNANA experiments, including estimation of initial reaction velocities, Michaelis–Menten parameters (Km and Vmax), confidence intervals, and comparison of experimental groups.

This tool was developed as part of a peer-reviewed study on influenza A neuraminidase and antibody function:

* **Publication:** [Kinetic MUNANA assay reveals functionally relevant antibody epitopes on Influenza A virus neuraminidase](https://doi.org/10.1038/s44298-025-00123-y)
* **Online app:** [Kinetic MUNANA App](https://angeletti-lab.shinyapps.io/kinetic-munana-app/)

*Focus: enzymology · antibody research · nonlinear regression · R/Shiny*

### [Lab Dilution Planner](https://github.com/ilya-v-smirnov/dilution-maker)

**Dilution planning and solution preparation.** This R/Shiny app generates step-by-step instructions for single and multi-step dilutions. It converts between mass and molar concentrations and accounts for reagent purity when calculating how much powder to weigh.

Users can generate recipes for several concentrations and volumes at once or build a serial dilution from a saved recipe using a fixed factor or a list of target concentrations. The app rounds volumes to the selected pipettes’ increments and checks that each transfer fits the volume available. It also stores stock details locally, totals reagent use across recipes and exports instructions to **Word** and **Excel**.

The test suite includes **594 automated checks**.

[View screenshots](https://github.com/ilya-v-smirnov/dilution-maker#features) · [See a worked dilution series](https://github.com/ilya-v-smirnov/dilution-maker#dilution-series)

*Focus: laboratory workflow automation · dilution calculations · R/Shiny*

### [Acorn Image](https://github.com/ilya-v-smirnov/acorn-image)

**Microscopy image analysis for cell-based assays.** A Python desktop program that measures wound area and mean width in wound-healing (scratch) assays, counts cells, including cells that touch, and estimates confluence in JPEG micrographs.

Images can be processed one at a time or a whole folder at once with the same settings. The program outlines what it has measured on each image so that the result can be checked, and exports the measurements with the settings used to CSV. I wrote it in 2019 to measure endothelial cell migration and the adhesion of monocytic cells to endothelium, and updated it in 2026 with AI coding assistance. Sample images for all three tasks are included.

[View screenshots and instructions](https://github.com/ilya-v-smirnov/acorn-image#tasks) · [Read about the experiments](https://github.com/ilya-v-smirnov/acorn-image/blob/master/docs/project-summary.md)

*Focus: image analysis · cell-based assays · Python*

## Expertise

* **Experimental:** monoclonal antibodies, ELISA and related immunoassays, flow cytometry, cell culture, cell-based assay development
* **Quantitative:** statistical modelling, nonlinear regression, experimental data visualisation, assay data processing
* **Programming:** R, Shiny, Python, scientific workflow automation

## Research and contact

* [ORCID](https://orcid.org/0000-0002-1341-825X)
* [GitHub repositories](https://github.com/ilya-v-smirnov?tab=repositories)

*These repositories reflect my personal scientific programming work. Project-specific validation, limitations, and usage instructions are documented in the individual repositories.*


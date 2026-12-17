# Synergistic_Effect_Bimetallic_Nanoparticles
# Bimetallic Au–Ag Nanoparticle Catalysis: Kinetic Modeling & Synergy Analysis


An automated Python pipeline for kinetic analysis of heterogeneous catalytic reactions over monometallic (Au, Ag) and bimetallic alloy (\(\text{Au}_3\text{Ag}\), \(\text{AuAg}\), \(\text{AuAg}_{3}\)) nanoparticles. The toolkit evaluates apparent activation energies (\(E_{a}\)) across distinct temperature regimes, quantifies bimetallic synergistic effects, and generates publication-ready multilingual visualizations (English, Russian, Spanish).

# Key Features

• Two-Regime Arrhenius Segmentation: Automatically fits separate linear regimes (Low_T kinetic regime vs. High_T mass-transfer/mechanism-shifted regime) with standard error propagation.
• Quantitative Synergy Assessment: Evaluates the Synergy Factor (\(S\)) by comparing experimental bimetallic catalytic activity (\(K_{\text{AuAg}}\)) against the linear additive baseline of pure monometallic counterparts:
\(S=\frac{K_{\text{Au}_{x}\text{Ag}_{1-x}}}{x_{\text{Au}}K_{\text{Au}}+x_{\text{Ag}}K_{\text{Ag}}}\)
where \(S > 1\) confirms positive bimetallic synergy.
• Composition–Activity Profiling: Generates "volcano-type" plots across the full molar fraction range (\(x_{\text{Au}} \in [0, 1]\)) with experimental error bars (\(\pm 1\sigma\) from parallel runs).
• Multilingual Support (EN / RU / ES): Dynamically switches plot labels, table headers, and exported Excel reports using an integrated translation sheet.

# Results Preview


# 1. Multi-Regime Arrhenius Analysis

Following standard heterogeneous catalysis methodology, Arrhenius plots (\(\ln K\) vs. \(1000/T\)) are segmented into low-temperature (governed by \(\text{O}_{2}\) activation) and high-temperature regimes:

# 2. Bimetallic Synergy: Activity vs. Composition

Comparison of specific catalytic activity \(K\) across alloy compositions against the additive baseline:


1. Clone the repository and install dependencies:bash
git clone https://github.com/VarvaraKlein/Synergistic_Effect_Bimetallic_Nanoparticles/blob/main/Synergistic_Effect_Au_Ag.ipynb
pip install -r requirements.txt
Используйте код с осторожностью.
3. Configure parameters in the script:
Set the path to your Excel dataset and select the output language ('en', 'ru', or 'es'):python
INPUT_FILE = 'data/AuAg_CO_oxidation_benchmark.xlsx'
LANG = 'en'
Используйте код с осторожностью.
4. Run the analysis:
Execute the notebook or script to generate statistical summaries and high-resolution figures in the results/ directory.

# Data Source & Attribution

• Benchmark Dataset: The included dataset (AuAg_CO_oxidation_benchmark.xlsx) is a synthetic benchmark modeled after experimental kinetic parameters for low-temperature CO oxidation over \(\text{Au}_x\text{Ag}_{1-x}\) alloy nanocatalysts reported by Liu et al., J. Phys. Chem. B 2004, 108 (40), 15641–15647 (DOI: 10.1021/jp044938g), incorporating simulated experimental variance across parallel runs.
• Custom Data Compatibility: The pipeline accepts any user-provided .xlsx workbook structured with Samples, Kinetics, and Translations sheets.

# ODyan
Continuous Opinion Dynamics Architecture (CODA) is a systematic and extensible computational framework for understanding the emergence of collective opinion patterns in complex social networks.

The Computational Opinion Dynamics Architecture (CODA) is a Python-based computational framework designed to investigate how individual opinions evolve, interact, and aggregate within social networks. The project provides an integrated environment for implementing, simulating, and comparing opinion dynamics models under different network structures and parameter configurations.

The framework incorporates three opinion dynamics approaches: the Deffuant–Weisbuch (DW) model, the Hegselmann–Krause (HK) model, and a proposed Centrality-Weighted Influence Model (CWIM). While DW and HK represent established approaches to modelling social influence and opinion convergence, CWIM introduces a heterogeneous influence mechanism in which an individual's influence depends on both network centrality and opinion similarity. This mechanism allows the framework to examine how structural prominence and social affinity jointly shape opinion evolution.

CODA supports computational experiments across multiple network topologies.

# Experimental Configuration and Random-Number Procedure
The numerical experiments accompanying the research study use the following configuration:

Number of agents: 200 (nominal network size)

Network topologies: Erdős–Rényi (ER), Barabási–Albert (BA), Watts–Strogatz (WS), and Stochastic Block Model (SBM)

CWIM sensitivity analysis: 240 parameter–network configurations

Replications: 20 simulation runs per configuration

Total CWIM sensitivity runs: 4,800

Comparative benchmark: DW, HK and CWIM across four network topologies, with 20 runs per model–network combination

Total benchmark runs: 240

The implementation initializes the Python and NumPy pseudorandom-number generators using a global seed of 42. Network generation uses a fixed network seed of 42. Initial opinion profiles are generated from a uniform distribution over [0,1] during successive simulation runs. 

The pseudorandom-number generator state advances as the notebook executes. Consequently, the sequence of generated initial conditions and stochastic interactions depends on the execution order. The archived CSV files provide the numerical outputs associated with the reported experiments.

# Topics
opinion-dynamics · computational-social-science · agent-based-modeling · social-network-analysis · network-science · simulation · python  · collective-behavior · computational-modeling

# Citation Policy

If you use CODA (Computational Opinion Dynamics Architecture), or any substantial part of its implementation, in academic research, publications, reports, or other scholarly outputs, you are requested to cite the software and its associated research publication.

Please use the DOI associated with the specific version of CODA that you have used. Where relevant, also cite the associated research paper to acknowledge the conceptual and methodological contributions underlying the framework.

Software citation: Saikat Das. (2026). saikatd17/ODyan: ODyan v1.4.1 - Initial Archived Version (Version v1.4.1) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25330401

Concept DOI (all versions): https://doi.org/10.5281/zenodo.25330400

Version-specific DOI (v1.4.1): https://doi.org/10.5281/zenodo.25330401

Research publication: Upcoming

Please retain the applicable copyright and licence notices when redistributing or modifying the software.

Kätzel, D., & Kullmann, D. M. (2015) [[Optogenetic and Chemogenetic Tools for Drug Discovery in Schizophrenia]]. In _Drug Discovery for Schizophrenia_ (pp. 234-272). <sup>[:beginner:doi](http://dx.doi.org/10.1039/9781782622499-00234)</sup>
---

- Kätzel acknowledges [Karl Deisseroth](https://en.wikipedia.org/wiki/Karl_Deisseroth) for time in his lab, so looked like a worthwhile read to begin this project with.

- Book intro:

> Since the development of pharmacotherapy by antipsychotics in the 1950s, only a few major innovations have been made in drugs for schizophrenia, pointing to a general stagnation of the field. Drug Discovery for Schizophrenia covers new insights in the field of schizophrenia with an aim to advance scientists' and clinicians' understanding in this area and to fuel drug discovery.

## Chapter intro

- Schiz, ASD, &c interface b/w neuro and psych diso's 
- evience ⇒ struct abnormalities in brains, but symptoms only  understood via func of __large distributed neural circuits__ ∴ "touches on the frontiers of knowledge of the fundamental workings of the brain"
  - ~explains poor understanding of pathyophysiological mech. and ltd treatment options
  - until recently, ability to study nervous tissue at circuit level has been ltd, changed via optical and chemical remote control of neuronal firing, using light-sensitive / chemically gated, heterologously expressed ion channels + pumps (opto and chemogenetics)
  - just a few years: func of indiv cells in intact computing neural circuits demonstrated with "unprecedented directness"  
  
  > Optogenetic actuators targeted to the appropriate cell types can, for example, improve behavioural deficits in rodents that model conditions such as anxiety, anhedonia or Parkinsonian bradykinesia upon optical illumination of the tissue. Similar manipulations in either normal or genetically modified animals are likely to shed light on schizophrenia, both by revealing the origins and mechanisms of its symptoms and by identifying cellular targets for their treatment. Within this endeavour, the dissection of negative and cognitive symptoms is an especially important challenge. These include anhedonia, avolition and apathy, as well as deficits in concentrating, problem-solving ability and learning, and respond poorly to current treatments. They also represent the greater share of the disease burden (not least because they are chronic), and correlate with poor outcome. Furthermore, they are more accessible to behavioural phenotyping in animal models of the disease than positive symptoms.

- reveal origins and mechanisms of symptoms of schizophrenia
  - ID symptoms (origins, mechanisms)
  - ID cellular targets
- ...within this, dissection of -ve and cognitive symptoms is especially important
  - e.g. anhedonia, avolition and apathy, as well as concentration deficits, problem-solving ability and learning
  - chronic, represent greater share of disease burden
  - correlate w/ poor outcome
  - __more accessible to animal models of disease than +ve symptoms__

> This chapter will describe various ways in which optogenetics and chemogenetics can be deployed to aid drug discovery for schizophrenia, focusing on hands-on advice on how to implement those tools in the lab.

## Genetically targeted manipulation of neural activity

- Neural circuits [their cell types] differ in epxression of TFs, adhesion proteins, receptors, ligands that guide formation [incomplete info on them, but some genetic var known]
  - cell type-specific promoters for artificial genetic material
    - can encode exogenous ion channels, pumps/receptors activatable by light or an otherwise _pharmacologically inert_ compound, "__we have arrived in the world of opto- and chemogenetics__ (optical/chemical remote activation/inhibition of neural activity

- power from combination of _remote activation_ + _genetic targetting_
- chemical, pharmacological, electrical stimulation/inhib. of brain areas inferior ∵ classical methods of intervention don't allow cell type discrim., /compartments, ∴ hard to tell which neurons & pathways responsible for effects at organism[-measurable] level

> The idea of targetting optical circuit manipulations genetically was originally expressed by Francis Crick

- first optogenetic actuator by Gero Miesenbock
- first directly light-gated actuator was from algal opsin: indep. labs, Hegemann and Spudich coined channelrhodopsin 2 (ChR2) by Georg Nagel, Ernst Bamberg et al. 

- using ChR2 and other opsins, Deisseroth and Boyden pioneered optogenetics in rodents, paved way to use in preclin
- chemogenetics 'developed in shadow of optogenetics'

> Chemogenetic actuators feature a bidirectionally-specific key-lock mechanism, synthetic agonist does not act on any endeogenous receptor

- synthetic [modified] receptor affected by no endogenous molecule (∴ lacks basal activity)

- Has advantages over optogenetics (not stated)

- Ehud Isacoff and Dirk Trauner developed opto- chemo-genetic parallel, _SPARK_ (synthetic photoisomerisable azobenzene-regulated potassium channel) (2004), followed by light-gated exc. and inhib. GluRs

> 	Fig. 10.1 Optogenetic and chemogenetic actuators. The principal concepts of the most widely used optogenetic activators (a–c) and inhibitors (d–f) as well as chemogenetic activators (g, h) and inhibitors (i, j) are displayed. For optogenetic tools, the most commonly used colour of light of excitation (mostly corresponding to the peak in the excitation spectrum) is indicated by the colour of the font. (a) Microbial opsins, mostly various derivatives of ChR2, are directly light-gated ion channels. (b) Heterologously expressed ionotropic receptors can be gated by uncaging their ligand (green). (c, f) Optochemical-genetic ionotropic receptors are gated by photoswitchable tethered ligands. Directly light-gated proton (d) or chloride (e) pumps are the primary tools for optogenetic inhibition. Chemogenetic activation or inhibition can either be achieved indirectly via modified G-protein coupled reeptors (g, i), or directly via synthetic or heterologously expressed ion channels (h, j). GR, green receiver; ATP, adenosine-tri-phosphate; GlyR-FA/AG, double-point mutated glycin-insensitive glycin-receptor.

![](https://raw.githubusercontent.com/lmmx/shots/master/2016/Aug/opto-chemogenetic-actuators.gif)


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

## Optogenetic activation

- ChR2 is the principal optogenetic tool for activiating neurons (incl. many variants)
  - 1st light-gated IC developed
  - original version had very low single channel conductance
  - point mutations increased conductance and variety of genetic methods to increase gnxpr levels
  - reliable to drive cells with spike-timing precision to freq's near highest firing rates seen _in vivo_ (200 Hz in some fast-spiking neurons)

> The sensitivity of such opsins to light can be expressed as quantum efficiency and channel conductance, but for practical applications it is often easier to refer to the light power required to bring ChR2-expressing neurons to firing threshold. Because light is rapidly attenuated and scattered in the brain, depending on its wavelength, this requirement needs to take into account the distance from the light source and its colour. Moreover, neurons differ in their intrinsic excitability and degree of expression of ChR2. As a rough guide, 5–10 ms pulses of blue (peak activation 473 nm, although light in the range 405–488 nm can be used) laser-light of 5–10 mW total optical power are sufficient to drive action potentials in neurons up to 0.5–1.0 mm away (e.g. from the end of the optical fibre inserted into the brain36) in vivo.

Some ChR2-derived opsins remain in a conducting state (after the light pulse has terminated), known as “stabilized step-function opsins” (SSFOs)

- less useful for temporally precise manipulation of neuronal excitability  
- more like chemogenetic activation, but triggered by a light pulse: a blue (473 nm) light pulse of 2–5 s will open SSFO-channels of the state-of-the-art version ChR2 “CS/DA” (C128S/D156A) for at least 30 min.37,38 SSFOs have two advantages. Firstly, the light sensitivity is increased by two orders of magnitude, because they effectively integrate photons, so that tissue further away from the light source can be activated. Secondly, animals can be disconnected from the optical fibre after the initial pulse and, for example, inserted into an operant box for behavioural tests. Moreover, SSFOs can be switched off by brief illumination with yellow light.

- SSFOs' light sensitivity increased by __2 orders of magnitude__ cf. ChR2
  - "efficiently integrate photons" ∴ tissue further from light course can be activated
  - can be 'switched off' with brief pulse of yellow light

- 3rd flavour are 'red shifted' ChR's

>  two versions of the opsin C1V1 (a chimera of the proton channel channelrhodopsin-1 (ChR1) and the red-shifted Volvox ChR1)) are commonly used: C1V1TT E122T/E162T (faster) and E122TT (stronger, more red-shifted).[37](http://dx.doi.org/10.1038/nature10360) Even more red-shifted and more light-sensitive opsins have recently been published: ReaChR[39](http://dx.doi.org/10.1038/nn.3502)and Chrimson.[35](http://dx.doi.org/10.1038/nmeth.2836) The advantages of the red-shift are threefold. Firstly, red light is scattered less in tissue[36](http://dx.doi.org/10.1016/j.neuron.2011.06.004) and hence can penetrate deeper, permitting a larger excitation volume (some permit excitation even through the closed mouse skull). Secondly, in combination with ChR2 or SSFOs expressed in a distinct cell type, two populations of cells can be controlled independently within the same experiment. Thirdly, due to the much slower deactivation kinetics (at similar or larger conductance levels), it allows activation in the two-photon mode, i.e. permits single-cell resolution,[40](http://dx.doi.org/10.1038/nmeth.2215), [41](http://dx.doi.org/10.1038/nmeth.2249) which for ChR2 is possible only with complicated optics.

- Further optogenetic actuators, used less frequently, include ligand-gated ICs gated by freely floating “uncageable” (P2X2/TRPV1) or tethered photoswitchable LiGluR ant/agonists (which are added to tissue at exp start) 
  
### Chemogenetic activation  

- G<sub>q</sub>-coupled modified human muscarinic receptor 3 hM3Dq is “arguably tool of choice” [as of 2015] 
    - Rendered insensitive to natural ligand ACh by changing 2 aa but activated by clozapine-N-oxide 
    - CNO is normally pharmacologically inert clozapine metabolite… unlike ChR2, hM3Dq doesn’t give cation conductance, but exerts excitatory action indirectly through PLC and Ca ([Alexander 2009](http://dx.doi.org/10.1016/j.neuron.2009.06.014))

- Also vanilloid receptor (rare, but Cre-expressible throughout body)... activated by chem. actuator capsaicin 
  

### Optogenetic inhibition

  

- The suite of genetically targetable inhibitors largely mirrors that of exciters 
- The 1st optogenetic inhib was mut K+ channel, SPARK, no longer used ∵ constitues a leak-current 
  

...via [Fluke Corporation](http://www.fluke.com/fluke/uses/comunidad/fluke-news-plus/articlecategories/electrical/leakagebasics):

  

&gt; In any electrical installation, some current will flow through the protective ground conductor to ground. This is usually called leakage current. Leakage current most commonly flows in the insulation surrounding conductors and in the filters protecting electronic equipment around the home or office. So what's the problem? On circuits protected by GFCIs (Ground Fault Current Interrupters), leakage current can cause unnecessary and intermittent tripping. In extreme cases, it can cause a rise in voltage on accessible conductive parts.

  

- ...A few years later, the light-driven Cl piump NpHR or [Halorhodopsin](https://en.wikipedia.org/wiki/Halorhodopsin) was developed 
    - Gradinaru et al., (Deisseroth lab) 
        - ([2009](http://dx.doi.org/10.1016/j.cell.2010.02.037)) eNpHR: a Natronomonas halorhodopsin enhanced for optogenetic applications 
        - ([2010](http://dx.doi.org/10.1007/s11068-008-9027-6)) Molecular and Cellular Approaches for Diversifying and Extending Optogenetics 

    - ^ above paper referred to as ‘[Optogenetics 3.0](http://www.sciencedirect.com/science/article/pii/S0092867410002928)’ in the editorial 
        - “The functions of ChR2 and NpHR are complementary, which enables bidirectional control of neuronal activity. “ 

    - Together suite of papers describe how to avoid aggregation, toxicity etc 

  

Halorhodopsin (NpHR) is currently the most widely used tool for optogenetic silencing only surpassed in performance by the Jaws chloride pump ([2014](http://dx.doi.org/10.1038/nn.3752))

- All tools commercially available as [adeno-associated viruses](https://en.wikipedia.org/wiki/Adeno-associated_virus) (AAVs) 
  

### Chemogenetic inhibition

  

Again, on the chemical side, 2 inhibition strategies:

- Metabotropic signalling via a G_i-coupled modified human muscarinic receptor 4 (hM4Di) “which is activated again by CNO, but not by ACh” 
- Downstream cascade has ≥3 potential means for silencing neuronal activity:  
    - Activation of G-protein coupled inwardly rectifying K+ channels ([GIRK](https://en.wikipedia.org/wiki/G_protein-coupled_inwardly-rectifying_potassium_channel)) via the βγ -subunit, a decrease of cAMP levels and inhib of presynaptic Ca2+ channels ⇒ attentuation of synaptic transmission as observed for native M4 receptors 
        - [Shirey 08](http://dx.doi.org/10.1038/nchembio.2007.55), [Stachniak 14](http://pubs.rsc.org/en/content/coiresolver?coi=1%3ACAS%3A528%3ADC%252BC2cXhtFyjtLzE), [Katzel 14](http://dx.doi.org/10.1038/ncomms4847) 
        - Hyperpolarisation of GIRK opening may reduce but not totally abolish spiking… action on Ca2+ channels may shut down syn transmission esp when hM4Di receptors are expressed highly in the pre-synapse (more important of 2 effects maybe) 

    - 2nd way is ligand-gated Cl channels, from 2-partite Glu and ivermectin-gated Cl channel of C. elegans, more practical tools emerged both based on mammalian Gly receptors [or more convenient iteration] 
        - … difficult, systemic injections needed, components not widely available 

### Silencing of synaptic transmission

  

As just mentioned, silencing syn output is an alt strategu to silencing neuronal activity 

- Global hM4Di activation both hyperpolarises neurons and affects syn output: 
    - the 2 actions can in principle be dissociated… 
        - Wouldn’t interfere with presyn neuron, and can potentially modify distinct projections from a population of presyn neurons independently by local infusion of the agonist 

  

&gt; To date, it is unclear how well-suited commonly used light-gated chloride and proton pumps are for silencing of synaptic transmission: their hyperpolarizing effects might be too weak to abolish synaptic transmission effectively. However, more powerful, third or fourth generation optogenetic silencers might prove useful in that respect, as illustrated by a pioneering study using eNpHR3.0.Another alternative is the use of light-gated G-protein-coupled receptors (GPCRs). One of the pioneering publications in the field of optogenetics demonstrated that the native rat rhodopsin 4, a Gi/o-coupled GPCR, leads to activation of potassium and inactivation of voltage-gated calcium channels in the same way as native M2 and M4 receptors, and that it can inhibit both neuronal activity and synaptic transmission.

  

&gt; Other tools to silence synaptic transmission rely on the destruction of components of the synaptic release machinery, and hence lack temporal precision in the order of seconds, minutes or hours. In the context of schizophrenia-related research, the most notable application of this strategy is the use of virally expressed tetanus-toxin light chain (which cleaves vesicle-associated membrane protein 2), specifically in parvalbumin-positive interneurons of the dorsal hippocampus, to demonstrate the necessity of these neurons for spatial working, but not reference, memory ([Murray 2011](http://dx.doi.org/10.1038/nn.2751)).

  

### Ablation of cells

  

- Targeted [ablation](https://en.wikipedia.org/wiki/Cell_ablation) [note: laser or toxin-promoter genetic insert ⇒ tissue death] of a population of cells is “less attractive” given “refined and temporally controlled approaches” described, but may be “the most straightforward method to demo the necessity of a specific type for a certain psychological/physiological function” [without later intervention] 
- Success at this achieved with diphtheria toxin A or dipht toxin receptor from a genomic locus 
  

### Optochemical genetics and optical pharmacology

  

- Some of the first optogenetic actuators relied on mammalian ICs, optically controlled at the time by uncaging of their agonist (e.g. P2X2, TRPV1) or photoisomerisation of a linker, which would move the agonist in and out of the binding pocket (e.g. SPARK). 
- The photoisomerisation strategy using “photoswitched tethered ligands” (attached to artificially introduced AAs) has high temporal resolution (cf. microbial opsins) and doesn’t need continuous supply of caged agonist 
    - Johannes, and Trauner (2014) "[The in vivo chemistry of photoswitched tethered ligands.](http://www.sciencedirect.com/science/article/pii/S1367593114000921)" Current opinion in chemical biology 21 (2014): 121-127.” 

- ...once the tether is established by bioconjugation, used just like regular optogenetics 
    - ∴ developed further ⇒ optochemical genetics: usually native ICs modified to contain reactive AA (usually Cys) and transfected to cell types of interest 
    - &gt; The PTL is applied as a second component, which consists of the agonist of the native channel, a photoswitch (usually an azobenzene) and a reactive group (e.g. [maleimide](https://en.wikipedia.org/wiki/Maleimide)) to connect to the reactive residue introduced at the right position of the channel to allow the agonist to bind to the binding pocket. Using this principle, a fast, light-gated excitatory ionotropic glutamate-receptor termed LiGluR ([Volgraf 2006](http://dx.doi.org/10.1038/nchembio756)), light-gated metabotropic glutamate receptors 2, 3 and 6, light-gated Kv1.3, Kv3.1, Kv3.4 and Kv7.2 potassium channels and an inhibitory potassium-conducting glutamate receptor termed HyLighter ([Janovjak 2010](http://dx.doi.org/10.1038/nn.2589)) have been developed. 

- Not just tools for their own sake but to investigate the function of “a particular receptor in a particular cell type within operating neural circuits.” 
    - PTLs can attach to unmodified ICs as well as artificially introduced AAs, incl. AChR, TRPV1, K+ channels... 
    - These may be useful as “a kind of optically switchable pharmacology, if native receptors are to be switched rapidly within a single experiment.” 
  
---

<sup>`TODO:finish`</sup>

- Up to start of 10.2.8 (Optogenetic Interference with Subcellular Signalling)
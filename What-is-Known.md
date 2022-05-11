This section includes literature on what is known about the SARS-CoV helicase (nsp13), its role in the viral life cycle, its mechanism of action, and potential allosteric pockets & inhibitors. This section will be reviewed and updated periodically with recent literature in order to keep an up-to-date overview of this potential antiviral target.   

Two sites of interest identified in the PANDDA analysis from Joe Newman at Oxford are the RNA-binding site located between the Rec1A (yellow) and Rec2A (pink) and those at a possible allosteric pocket at the N-terminus of the RecA2 domain (pink). These sites are shown in the PyMOL figure below with the bound fragments shown in each site, generated from the PDB files from the original paper:
![image](https://user-images.githubusercontent.com/92033163/167805272-23f320e2-80b7-4b54-ae31-d717a5500582.png)

RNA-site fragments:

![image](https://user-images.githubusercontent.com/92033163/167805562-b6f8a6f0-aed0-4274-86a6-ab9f1a2fc6ea.png)

Potential allosteric pocket fragments:

![image](https://user-images.githubusercontent.com/92033163/167805709-38432da5-fab8-4abf-a21b-89737a0bfc69.png)


![image](https://user-images.githubusercontent.com/92033163/165919005-db51f1f7-66bc-45c1-be4d-4739aa5c2dbe.png)
![image](https://user-images.githubusercontent.com/92033163/165919139-ac751993-8517-4864-be92-fdaab87b80cf.png)
![image](https://user-images.githubusercontent.com/92033163/165919593-badefdb0-bf56-4160-bdb9-281d40eca202.png)


**Fig 1.** 3D model of the SARS-CoV-2 helicase homodimer (nsp13). Chain A = blue, Chain B = pink. Residues surrounding the pocket of interest are GL-498, ARG=502, ASN-503, PRO-504, and GLU-591. PDB ID: 5XRL. 


## Section 1) Literature on potential druggable allosteric pockets of SARS-CoV-2 Helicase (nsp13)


### Molecular dynamics simulations of the flexibility and inhibition of SARS-CoV-2 NSP 13 helicase.
**B.A. Raubenolt et al. Journal of Molecular Graphics and Modelling 112 (2022) 108122.**
**https://doi.org/10.1016/j.jmgm.2022.108122**

This 2022 molecular dynamics paper claims to have identified four potential allosteric binding pockets between domains 1A and 2A, in a region away from the ATP and the nucleic acid active sites. 

**Key points of interest:**

* The catalytic function of the helicase (nsp13) is to separate double-stranded nucleic acids; the protein hydrolyses nucleoside triphosphate molecules (most often ATP), a chemical reaction that ultimately produces the mechanical energy required for the helicase to change conformations during each step of the unwinding process. 
* The flexibility of the protein, essential to its function, also might make helicases a challenge for structure-based drug design. 
* Inhibitor design could benefit from a better understanding of the flexibility of the helicase both with and without an inhibitor present. 
* Molecular dynamics simulations (Replica Exchange with Dynamical Scaling, REDS) method is used to predict alternative structures that the protein adopts, revealing the large-scale motion of the SARS-CoV-2 NSP 13 helicase.
* The large-scale motion of the protein involves movement of the 2A domain, relative to the other domains, including the neighbouring domain 1A - a possible means to suppress the flexibility of the helicase might include designing an inhibitor to bind at the interface between domains 1A and 2A, in a region away from both the ATP binding site and the nucleic acid binding channel. 
* To restrict the motion of domain 2A, the inhibitor would ideally reside at a site with residues that are involved in domain motion but moving in opposite directions, as in a hinge or shear motion. The molecule would potentially inhibit the motion by interacting with the residues that need to move in opposite directions. 

* The analysis of the domain motion reveals potential allosteric sites - 4 out of 17 drug binding sites identified using P2Rank were found at the interface between domains 1A and 2A. 
* To further quantify the motions of nsp13, a principal component (PC) analysis was done.
* The PC map analysis suggests that pockets 3 and 4 might be good targets for a non-competitive inhibitor, which could limit the flexibility of domain 2A - if an inhibitor could make simultaneous contact with residues SER264, ALA267, and ASN268 on domain 1A and LUS460 and LYS 462 on domain 2A, it could reduce the movement of both PC1 and PC2. In pocket 3, an inhibitor in contact with ASN265 and ARG442 might reduce the movement of PC2. 
* The druggability of the pockets was assessed through virtual screening - docking into pocket 3 gave the most promising binding scores, with a top-scoring compound making hydrogen bonds with ASN265, THR440, and ARG442, in addition to hydrophobic interactions between the benzyl group and ALA446, VAL449, and the methyl group on THR440, thereby making significant contacts with residues on both domains 1A and 2A. 

**Conclusions:**

1. The simulations revealed that the NSP13 helicase, both with and without an inhibitor at the ATP site, is highly flexible. 

2. The largest structural changes involve the motion of domain 2A, relative to the other domains - 43% of the fluctuations of the protein is captured in the first two principal components, both of which involve large-amplitude motion of domain 2A. 

3. The flexibility of the helicase might be altered with an inhibitor to bind at the interface between domains 1A and A, in a region away from the ATP and the nucleic acid active sites. 

4. Four potential drug-binding pockets were identified between domains 1A and 2A. 

5. Using both the suitability of the pocket for drug binding and the indication that it is involved in domain motion, one pocket was identified as a promising allosteric binding site. 

6. The proposed allosteric site is in a different location on the protein than some previously proposed allosteric sites for SARS-CoV and SARS-CoV-2 NSP13 helicase. 

7. X-ray crystallographic fragment screening previously identified a possible allosteric site between the 1A and 2A domains (F. Von Delft et al. Nat. Commun. 12 (2021) 4848. - this site (as determined from the 5RMB and 5RMF structures) makes contact with the residues GLN281, LYS 430, PRO434, and PHY437 on domain 1A, and residues TYR457, ASP458, and LYS460 on domain 2A. These residues are in a similar region to one of these binding pockets (pocket 3) identified from the molecular dynamic simulation.  
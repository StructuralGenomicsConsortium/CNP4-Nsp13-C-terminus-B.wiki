This section includes literature on what is known about the SARS-CoV helicase (nsp13), its role in the viral life cycle, its mechanism of action, and potential allosteric pockets & inhibitors. This section will be reviewed and updated periodically with recent literature in order to keep an up-to-date overview of this potential antiviral target.   

NSP13 contains 5 domains, a N-terminal Zinc binding domain (ZBD, grey) that coordinates 3 structural Zinc ions, a helical “stalk” domain (orange), a beta-barrel 1B domain (pink) and two “RecA like” helicase subdomains 1A (yellow) and 2A (green) that contain the residues responsible for nucleotide binding and hydrolysis. 

The ATP-binding site can be seen occupied by the ANP-bound nsp13 monomer (PDB ID 7NN0), and is situated at the cleft between the Rec1A and Re2A domains:
 
![image](https://user-images.githubusercontent.com/92033163/168617049-9a1d6289-f5b3-4c3a-b853-12c84964f304.png)
![image](https://user-images.githubusercontent.com/92033163/168617504-5831d0dc-6aef-4140-b5a0-d2559787b9e5.png)

Another structure (PDB ID 2XZO) shows the relative positions of the ATP and RNA binding sites:

![image](https://user-images.githubusercontent.com/92033163/168631822-cfe6f0c0-5dc6-4761-8bf6-c9e33ef6f8ba.png)

Two sites of interest identified in the PANDDA analysis from Joe Newman at Oxford are the RNA-binding site located between the Rec1A and Rec2A, and also those fragments at a possible allosteric pocket at the N-terminus of the RecA2 domain. These sites are shown in the PyMOL figure below with the bound fragments shown in each site, generated from the PDB files of the nsp13 homodimer from the original paper: https://doi.org/10.1038/s41467-021-25166-6
For simplicity's sake, only the B chain is shown here, whilst those fragments bound to the A chain have been left in but the A chain itself is removed. The .py ZIP file for the nsp13 homodimer with fragments bound can be found here and visualised using the free software, PyMOL.

**PyMOL zip file:** 
[nsp13 homodimer with fragments bound ZBD grey, Stalk orange, 1B pink, Rec1A yellow, RecA2 green.zip](https://github.com/StructuralGenomicsConsortium/CNP4-Nsp13-C-terminus-B/files/8686467/nsp13.homodimer.with.fragments.bound.ZBD.grey.Stalk.orange.1B.pink.Rec1A.yellow.RecA2.green.zip)

![image](https://user-images.githubusercontent.com/92033163/168250783-749c5323-6840-474d-88b5-ccd9f38a889d.png). 

ATP-site fragments, with native phosphate anions (red/orange spheres):

![image](https://user-images.githubusercontent.com/92033163/168250317-0ce3bf9a-f20c-4628-98ca-72b6c621ea21.png)

Potential allosteric pocket fragments:
![image](https://user-images.githubusercontent.com/92033163/168284753-6ca6c340-bed3-4514-a2ad-cfeff9c9bcd6.png)


![image](http
[nsp13 B chain only with fragments; ZBD green, Stalk peach, 1B purple, Rec1A yellow, RecA2 pink.zip](https://github.com/StructuralGenomicsConsortium/CNP4-Nsp13-C-terminus-

![image](https://user-images.githubusercontent.com/92033163/165919593-badefdb0-bf56-4160-bdb9-281d40eca202.png)


**Fig 1.** Residues surrounding the pocket of interest are GL-498, ARG=502, ASN-503, PRO-504, and GLU-591. PDB ID: 5XRL. 

## Section 1) Background papers on the nsp13 
Delicate structural coordination of the Severe Acute Respiratory Syndrome coronavirus Nsp13 upon ATP hydrolysis
Nucleic Acids Research, Volume 47, Issue 12, 09 July 2019, Pages 6538–6550,
https://doi.org/10.1093/nar/gkz409

## Section 2) Literature on potential druggable allosteric pockets of SARS-CoV-2 Helicase (nsp13)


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
![](https://github.com/jayatsandia/svp/blob/master/images/OpenSVP.png)

# System Validation Platform

The System Validation Platform (SVP) is a open-source Python tool used to automate laboratory experiments with multiple, interoperable devices.  

The software platform includes the ability to script actions for multiple hardware devices using a library of device drivers and abstraction layers. Abstraction layers and drivers have been created for PV simulators, grid simulators, distributed energy resources (DER), data acquisition systems, hardware-in-the-loop systems, load banks, and switches [SVP Energy Lab](https://github.com/jayatsandia/svp_energy_lab/tree/master/Lib/svpelab). This architecture allows the same test logic (SVP scripts) to be run at multiple laboratories with different equipment.

### Background 
The software was originally developed under a Cooperative Research and Development Agreement (CRADA) between Sandia National Laboratories and SunSpec Alliance<sup>[1](#PVSC_automation)</sup>. This platform has since been expanded by the [ISGAN](https://www.iea-isgan.org/) [Smart Grid International Research Facility Network (SIRFN)](https://www.iea-isgan.org/our-work3/wg_5/) to include a range of equipment drivers and test scripts for conducting DER interoperability and electrical characterization experiments. 

Take a look at this [summary poster](https://www.researchgate.net/publication/365186787_International_Development_of_Evaluation_Platforms_for_Electrical_and_Interoperability_DER_Certifications) for more information. 

### Use Cases
The SVP has been used to: 
* Evaluate/refine DER certification test protocols defined in 
    * IEEE 1547.1-2020<sup>[2](#1547)</sup>
    * Underwriters Laboratories 1741 Supplement A<sup>[3](#1741SA)</sup>
    * A test protocol for IEC TR 61850-90-7<sup>[4](#61850)</sup>
* Perform DER interoperability experiments<sup>[5](#IOP)</sup>
* Conduct converter component reliability experiments<sup>[6](#Reliability)</sup>
* As a DERMS for voltage regulation experiments<sup>[7](#ESC)</sup> and DERMS for cybersecurity simulation environments<sup>[8](#cyber)</sup>

Want to know if your lab hardware has support in the SVP?  Check the [[Equipment]] or look through the code in the [SVP Energy Lab](https://github.com/jayatsandia/svp_energy_lab/tree/master/Lib/svpelab).

### Installation

Look at the options in the [[installation section|Installation]]. 

### Running

Look at the [[GUI]] instructions. 

### Writing Scripts/Drivers

See the descriptions of each in the side panel. 

### GUI Screenshot

![](img/script_parameters.PNG)

**Footnotes**:

<a name="PVSC_automation"><sup>1</sup></a>J. Johnson and B. Fox, "[Automating the Sandia advanced interoperability test protocols](https://www.researchgate.net/profile/Jay-Johnson-11/publication/300016073_Automating_the_Sandia_Advanced_Interoperability_Test_Protocols/links/5708258c08ae2eb9421be1aa/Automating-the-Sandia-Advanced-Interoperability-Test-Protocols.pdf)". In Proceedings of the 40th IEEE PVSC, Denver, CO, USA, 8–13 June 2014; pp. 8–13.

<a name="1547"><sup>2</sup></a>N. Ninad, E. Apablaza-Arancibia, M. Bui, J. Johnson, S. Gonzalez, W. Son, et al., "[Development and evaluation of open-source IEEE 1547.1 test scripts for improved solar integration](https://www.researchgate.net/publication/336145412_Development_and_Evaluation_of_Open-Source_IEEE_15471_Test_Scripts_for_Improved_Solar_Integration)", Proc. 36th Eur. Photovoltaic Sol. Energy Conf. Exhib. (PVSEC), pp. 952-957, Sep. 2019.

<a name="1741SA"><sup>3</sup></a>J. Johnson, E. Apablaza-Arancibia, N. Ninad, D. Turcotte, A. Prieur, R. Ablinger, et al., "[International development of a distributed energy resource test platform for electrical and interoperability certification](https://ieeexplore.ieee.org/document/8547588)", Proc. IEEE 7th World Conf. Photovoltaic Energy Convers. (WCPEC) Joint Conf. 45th IEEE PVSC 28th PVSEC 34th EU (PVSEC), pp. 2492-2497, Jun. 2018.

<a name="61850"><sup>4</sup></a>J. Johnson, R. Bründlinger, C. Urrego and R. Alonso, "[Collaborative development of automated advanced interoperability certification test protocols for PV smart grid integration](https://www.researchgate.net/publication/300015983_Collaborative_Development_Of_Automated_Advanced_Interoperability_Certification_Test_Protocols_For_PV_Smart_Grid_Integration)", Proc. Eur. Photovoltaic Sol. Energy Conf. Exhib. (PVSEC), pp. 1-7, 2014.

<a name="IOP"><sup>5</sup></a>J. Johnson, B. Fox, K. Kaur and J. Anandan, "[Evaluation of Interoperable Distributed Energy Resources to IEEE 1547.1 Using SunSpec Modbus, IEEE 1815, and IEEE 2030.5](https://ieeexplore.ieee.org/document/9570300)," in IEEE Access, vol. 9, pp. 142129-142146, 2021.

<a name="Reliability"><sup>6</sup></a>J. Flicker, J. Johnson, P. Hacke, and R. Thiagarajan, “[Automating Component-Level Stress Measurements for Inverter Reliability Estimation](http://dx.doi.org/10.3390/en15134828),” Energies, vol. 15, no. 13, p. 4828, Jul. 2022.

<a name="ESC"><sup>7</sup></a>J. Johnson et al., "[Distribution Voltage Regulation Using Extremum Seeking Control With Power Hardware-in-the-Loop](https://ieeexplore.ieee.org/abstract/document/8478426)," in IEEE Journal of Photovoltaics, vol. 8, no. 6, pp. 1824-1832, Nov. 2018.

<a name="cyber"><sup>8</sup></a>J. Johnson, I. Onunkwo, P. Cordeiro, B.J. Wright, N. Jacobs and C. Lai, "[Assessing DER network cybersecurity defences in a power-communication co-simulation environment](https://ietresearch.onlinelibrary.wiley.com/doi/full/10.1049/iet-cps.2019.0084)," IET Cyber-Physical Systems: Theory & Applications, 5, pp. 274-282, 2020.

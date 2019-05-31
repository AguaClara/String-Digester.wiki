# Challenges for the Spring Digester Team

Our goal is to develop a new wastewater treatment technology that is 
* more compact than conventional systems (has a shorter residence time)
* lower cost to build
* uses less energy

String digesters are expected to have a residence time of a few minutes rather than the hours of retention time that are required for activated sludge treatment systems. Activated sludge requires ([Energy for aeration from Table 3 in Total Energy Consumption for Municipal Wastewater Treatment, 1978](https://nepis.epa.gov/Exe/ZyNET.exe/9100SR0P.txt?ZyActionD=ZyDocument&Client=EPA&Index=1976%20Thru%201980&Docs=&Query=&Time=&EndTime=&SearchMethod=1&TocRestrict=n&Toc=&TocEntry=&QField=&QFieldYear=&QFieldMonth=&QFieldDay=&UseQField=&IntQFieldOp=0&ExtQFieldOp=0&XmlQuery=&File=D%3A%5CZYFILES%5CINDEX%20DATA%5C76THRU80%5CTXT%5C00000018%5C9100SR0P.txt&User=ANONYMOUS&Password=anonymous&SortMethod=h%7C-&MaximumDocuments=1&FuzzyDegree=0&ImageQuality=r75g8/r75g8/x150y150g16/i425&Display=hpfr&DefSeekPage=x&SearchBack=ZyActionL&Back=ZyActionS&BackDesc=Results%20page&MaximumPages=1&ZyEntry=2#)) 404 kW*hr/Mgal of electricity to power the blowers for aeration. This energy requirement is equivalent to lifting the wastewater 40 meters. In contrast the string digester will not need any blowers for oxygen and the height of the string digester will likely be similar to the depth of activated sludge tanks. Thus the energy required for pumping the wastewater will be similar for activated sludge and string digesters. 

## Background

A team in CEE 3530 researched [loopy yarn and demonstrated that it was superior to a smooth string](https://github.com/monroews/CEE3530/blob/master/Projects/2019/1Project.pdf). These results make it clear that the goal of the string is to hold as much water as possible so that there is greater surface area of water for diffusion of oxygen. They also demonstrated that it was relatively easy to transfer 200 mg/L of oxygen into the water droplets on the string. Enough oxygen diffused into the water in a 2 m length of string to overcome a 200 mg/L chemical oxygen demand while the water was flowing at 7 uL/s. 

# Technology development steps

1. Identify a string that has a high capacity to hold water to maximize the water surface area for oxygen diffusion (done)
1. Verify that a string digester would be significantly more compact than a trickling filter (We have some preliminary calculations. We may need to treat wastewater before assessing this.)
1. Develop a method to distribute wastewater to an array of strings so that the flow rate can be high enough to facilitate dissolved oxygen measurements.
1. Design a sensor chamber for a dissolved oxygen probe that minimizes the required sample flow rate.
1. Build a string digester array including the flow distribution system and test it for ability to [aerate water using the methods developed by the team in CEE 3530]https://github.com/monroews/CEE3530/blob/master/Projects/2019/1Project.pdf)
1. deploy a string digester at the Ithaca Wastewater Treatment Facility 
1. pilot a string digester in Honduras

## Flow distribution system

Our top priority for the next phase of this research is to develop a method to operate a matrix of strings so that we can treat higher flow rates and thus make it easier to measure the performance.

Distributing flow to a huge matrix of strings is a significant engineering challenge. The flow rate per string is approximately 10 uL/s. Thus we need 100,000 strings to treat 1 L/s. A town of 10,000 people would produce a flow of approximately 30 L/s and thus would need 3 million strings. Each of those strings needs to have 10 uL/s of flow delivered to it. 

### Potential methods to deliver 10 uL/s of wastewater to each string in an array of strings
Given that the residence time is a few hundred seconds it will be necessary to provide a pulse of water to each string every few 10s of seconds. 
1. Rotating arm with nozzles to deliver water to many strings (similar to [center pivot irrigation systems](https://www.youtube.com/watch?v=ND4ZDNud5i4))
   * We prefer to minimize moving parts and this system requires a rotating water seal that will be prone to failure
   * The requirement of delivering water to every string every few 10s of seconds would require a very high rotation rate
   * The rotating arm requires many orifices and they all need to be large enough to not clog
1. Orifices to deliver flow to each string
   * The orifices would need to be very small diameter (likely less than 1 mm) and thus clogging would cause rapid failure
1. capillary action wicking from an open trough of water
   * The amount of water wicked by each string will likely vary significantly as biofilms grow on the strings and change both their surface properties and pore structure

We need to use large flow passages to prevent clogging. We need tiny flow rates per string. Achieving small flow rates with large orifices would require a very small head and that it is impossible to fabricate to that level of precision. We could use larger flow rates if we could pulse the flow (borrow the tipping bucket idea). Another idea we could borrow is the ability to have a jet of water hit an obstacle to create a film of water. This film could interact with rings of strings. The jet could pulse and the diameter of the mushroom jet would vary with the jet velocity. A small container with a required cross sectional area vs height could be filled quickly with water and then the mushroom jet would gradually decrease in size as the container empties. This could dose a series of concentric rings of strings. 

![thin water film](http://www.saferain.com/images/stories/saferain/catalogo/en/fountain_nozzles/fountain-nozzle_mushroom-jet.jpg)



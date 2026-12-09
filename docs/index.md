---
icon: lucide/rocket
---
# Introduction
I graduated from an MSc in applied mathematics specialized in statistics, probability and computer science (2022), and also, from an MSc in fluid mechanics (2024).

<div style="text-align: justify">I was previously working as a research and development machine learning engineer in <a href="https://www.inria.fr/en/flowers-ai-humans-curiosity-learning-cognitive-science">Flowers AI & CogSci Lab</a> at the French National Institute for Research in Digital Science and Technology (Inria).
I aspire to work on inter-disciplinary research projects involving computer science, applied mathematics and/or fluid mechanics, and that favor healthcare, climate or the development of sustainable technologies.</div>

Contact: [ludovic.matar@yahoo.com](mailto:ludovic.matar@yahoo.com).

:fontawesome-brands-linkedin:{ .linkedin}: [linkedin.com/in/ludovicmatar](https://linkedin.com/in/ludovicmatar)
# Work Experience
<h2> <img src="inria.png"
  width="50"
  style="float:left;"></h2>
## Feb 2025 - Nov 2026. R&D machine learning engineer - Flowers AI & CogSci Lab - Inria
### University of Bordeaux, France
* I developed machine learning models based on diversity search algorithms to identify causes of interference occurring in simulated multi-core embedded architectures. 

* [read slides](presentation_interference_project.pdf){:target="_blank"} about a recent approach.

* I mentored a 6 months end-of-study internship for extending the open source library [adtool](https://github.com/flowersteam/adtool). [Read slides](adtool_pres.pdf). From the 1st of April to the 30th of September 2026.


* <div style="text-align: justify">My research activity allowed me to work on algorithms for exploring complex system behaviors, and more precisely, on how to build maps from outcomes to causes. For context, in critical real-time systems, the shift to multi-core architectures introduces complexities known as inter-core interference. Sources of interference are hard to predict, as their occurrence depends on input programs, and  arises from complex non-linear interactions between a large number of components that cannot be predicted. </div>
* <div style="text-align: justify">I developed a diversity-search method to explore a simulated embedded architecture. It implements an agent that self-generates representations of interference as goals and infers program pairs to achieve them.
Consequently, diversity-search could successfully uncover the space of possible interferences and achieve broader behavioral coverage within a limited experimental budget, compared to traditional pseudo-random program generation methods. I provided guidance for identifying the components that caused them based on statistics of the database obtained from the method.
The designed sampling distribution within the algorithm architecture called *Intrinsically goal exploration process (imgep)* allows the discovery of many more distinct interference behaviors than steady sampling distributions. On the top line, the example run illustration shows that imgep finds many more interference than every other sampling distribution. </div>

<img src="images/resource_combinations.png" alt="resource_combinations" width="200"/>   <img src="images/stats_behaviors.png" alt="stats_behaviors_evolution" width="400"/>
 <img src="images/Coverage_time_deltas.png" alt="Coverage_time_deltas" width="200"/>    <img src="images/imgep.png" alt="imgep" width="400"/>


<br/>
<br/>
<br/>

<h2> <img src="cea.svg"
  width="50"
  style="float:left;"></h2>
## March - August 2024 - Research Intern - Laboratory of Artificial Intelligence and Data Science - CEA
###  Saclay, France
<img class="side-illustration side-illustration--left" src="images/boiling_crisis.png" alt="Trajectory of a shadowgraphy video in the autoencoder's two-dimensional latent space" width="1000"/>
Description: Trajectory of a high speed shadowgraphy video in the 2D latent space of the autoencoder network.

* <div style="text-align: justify">I developed machine learning models to characterize inherent mechanisms of heat exchange until the boiling crisis. The method built upon computer vision and a symbolic regression approach was used on infrared videos to extract latent space systems of differential equations capturing relevant dynamics between fields such as heat flux and temperature. </div>
* Works provided tools for the a PhD project in the Laboratory of Modeling and Simulation in Fluid Mechanics and were used to synthetize an abstract for the 12th International Conference on Multiphase flow. 

* [read my master's thesis](MatarLudovicRapportDeStageCEA.pdf){:target="_blank"}

* [read my defense slides](MatarLudovicPresentationStage.pdf){:target="_blank"}




<br/>
<br/>
<h2> <img src="renault.png"
  width="50"
  style="float:left;"></h2>
## May - September 2023 - Research Intern - Renault SAS 
###  Guyancourt, France
<img class="side-illustration side-illustration--left" src="images/Back_field.png" alt="Pressure field behind a simulated car" width="250"/>
<img class="side-illustration side-illustration--left" src="images/Profile_fields.png" alt="Simulated pressure profile around a car" width="300"/>

One visualizes a simulated flow behind a car. The adimensionned pressure field is approximated by the first mode of a Proper orthogonal decomposition.

* <div style="text-align: justify">Model reduction is a highly discussed topic in the industry. The research internship proposed to develop statistical methods for predicting Cx, in order to simplify calculations. It is a matter of obtaining simpler predictive algorithms, which are less time-consuming and sometimes more robust.
For a given shape modification, we want to predict the aerodynamic drag coefficient of vehicles. Drag is the force that opposes the movement of a vehicle as it moves; it is due to the friction of fluid particles in the air. The coefficient Cx is commonly used in the automotive industry for performance and consumption benefits.
My contribution was the study of dimensionality reduction techniques for obtaining a reduced space when exploiting CFD data and help to synthesis a linear algebra based solution involving optimal transport.</div>

* [read my thesis](rapport_de_stage_renault.pdf){:target="_blank"}

* [read my defense slides](Presentation_stage_Renault.pdf){:target="_blank"}

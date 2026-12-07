---
icon: lucide/rocket
---
# Introduction
I graduated from an MSc in applied mathematics specialized in statistics, probability and computer science (2022). I also graduated from an MSc in fluid mechanics (2024).

I was previously working as a Research and Development Machine Learning Engineer in [Flowers AI & CogSci Lab](https://www.inria.fr/en/flowers-ai-humans-curiosity-learning-cognitive-science) at the French National Institute for Research in Digital Science and Technology (Inria).
I aspire to work on inter-disciplinary research projects involving computer science, applied mathematics and informatics, and that favors healthcare, climate or the development of sustainable technologies.

Contact: [ludovic.matar@yahoo.com](mailto:ludovic.matar@yahoo.com).

:fontawesome-brands-linkedin:{ .linkedin}: [linkedin.com/in/ludovicmatar](https://linkedin.com/in/ludovicmatar)
# Work Experiences
<h2> <img src="inria.png"
  width="50"
  style="float:left;"></h2>
## French National Institute for Research in Digital Science and Technology - R&D machine learning engineer
### Feb 2025 - Nov 2026. Flowers AI & CogSci Lab. Inria Center at the University of Bordeaux, France
* I developed machine learning models based on diversity search algorithms to identify causes of interference occurring in simulated multi-core embedded architectures. 

* [read slides](presentation_interference_project.pdf){:target="_blank"} about some of my recent approaches.

* Previous work on arxiv: *[Application of curiosity driven exploration methods for hardware interference identification Ludovic Matar, Clement Moulin-Frier, Pierre-Yves Oudeyer](https://arxiv.org/abs/2609.08729)*

* I mentored a 6 months end-of-study internship for extending the open source library [adtool](https://github.com/flowersteam/adtool). [Read slides](adtool_pres.pdf). From the 1st of April to the 30th of September 2026.


* Description: 
My research activity allowed me to work on algorithms for exploring complex system behaviors, and more precisely, on how to build maps from outcomes to causes. For context, in critical real-time systems, the shift to multi-core architectures introduces complexities known as inter-core interference. Sources of interference are hard to predict, as their occurrence depends on input programs, and  arises from complex non-linear interactions between a large number of components that cannot be predicted. 
I developed a diversity-search method to explore a simulated embedded architecture. It implements an agent that self-generates representations of interference as goals and infers program pairs to achieve them.
Consequently, diversity-search could successfully uncover the space of possible interferences and achieve broader behavioral coverage within a limited experimental budget, compared to traditional pseudo-random program generation methods. I provided guidance for identifying the components that caused them based on statistics of the database obtained from the method.
The designed sampling distribution within the algorithm architecture called *Intrinsically goal exploration process (imgep)* allows the discovery of many more distinct interference behaviors than steady sampling distributions. On the top line, the example run illustration shows that imgep finds many more interference than every other sampling distribution.

<img src="images/resource_combinations.png" alt="resource_combinations" width="200"/> |  <img src="images/stats_behaviors.png" alt="stats_behaviors_evolution" width="400"/>
 <img src="images/Coverage_time_deltas.png" alt="Coverage_time_deltas" width="200"/>  |  <img src="images/imgep.png" alt="imgep" width="400"/>


<br/>
<br/>
<br/>

<h2> <img src="cea.svg"
  width="50"
  style="float:left;"></h2>
## French Alternative Energies and Atomic Energy Commission - Research Intern
### March - August 2024 - Laboratory of Artificial Intelligence and Data Science. Saclay, Île-de-France, France
<img class="side-illustration side-illustration--left" src="images/boiling_crisis.png" alt="Trajectory of a shadowgraphy video in the autoencoder's two-dimensional latent space" width="1000"/>

* I developed machine learning models to characterize inherent mechanisms of heat exchange until the boiling crisis.
* Works provided research tools for the Laboratory of Modeling and Simulation in Fluid Mechanics (CEA).
* Computer vision methods were used on infrared videos to extract latent space systems of differential equations capturing relevant dynamics by symbolic regression approaches. I used architectures such as CNNs, RNNs combined with autoencoders.


* [read my master's thesis](MatarLudovicRapportDeStageCEA.pdf){:target="_blank"}

* [read slides](MatarLudovicPresentationStage.pdf){:target="_blank"}

* My works were used to synthesis an abstract for the 12th International Conference on Multiphase flow :
* [Boiling phenomena analysis using machine learning. Elie Roumet, Ludovic Matar, Raksmy Nop, Geoffrey Daniel, Clément Gauchy, Nicolas Dorville, Marie-Christine Duluc](https://cea.hal.science/cea-05283483v1)

* Description: Trajectory of a high speed shadowgraphy video in the 2D latent space of the autoencoder network


<br/>
<br/>
<h2> <img src="renault.png"
  width="50"
  style="float:left;"></h2>
## Renault SAS - Research Intern
### May - September 2023. Guyancourt, Île-de-France, France
<img class="side-illustration side-illustration--left" src="images/Back_field.png" alt="Pressure field behind a simulated car" width="250"/>
<img class="side-illustration side-illustration--left" src="images/Profile_fields.png" alt="Simulated pressure profile around a car" width="300"/>

One visualizes the rear of a simulated flow behind a car. The adimensionned pressure field is approximated by the first mode of a Proper orthogonal decomposition.

* Model reduction is a highly discussed topic in the industry. The research internship proposed to develop statistical methods for predicting Cx, in order to simplify calculations. It is a matter of obtaining simpler predictive algorithms, which are less time-consuming and sometimes more robust.
For a given shape modification, we want to predict the aerodynamic drag coefficient of vehicles. Drag is the force that opposes the movement of a vehicle as it moves; it is due to the friction of fluid particles in the air. The coefficient Cx is commonly used in the automotive industry for performance and consumption benefits.
My contribution was the study of dimensionality reduction techniques for obtaining a reduced space when exploiting CFD data and help to synthesis a linear algebra based solution involving optimal transport.

* [read thesis](rapport_de_stage_renault.pdf){:target="_blank"}

* [read slides](Presentation_stage_Renault.pdf){:target="_blank"}

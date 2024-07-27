# Introduction
> A **F**ramework for **A**gent-**B**ased Modeling with **M**achine **L**earning **A**gents

FABMLA is a framework that allows for Agent-Based Modeling powered by Machine Leanring in [Unity3D](https://unity.com/)

FABMLA creates a real-time, 3D, ABM training environment and offers three key advantages: 

(1), its [Unity Machine Learning Agents Toolkit](https://github.com/Unity-Technologies/ml-agents) (ML-Agents) implementation provides deep learning capabilities. Additionally, the properties of FABMLA and ML-Agents are exposed within the framework, encouraging the creation of complex, environment-reactive, and interactive agents. 

(2), FABMLA supports generalization — its abstract nature obfuscates internal methods, enabling compatibility with any agent behavior or type. 

(3), its integration with Unity3D provides unique features, allowing utilization of in-built Unity features such as 3D rendering, AI pathfinding, and physics engines which are the backbones to 3D simulations. Additionally, those familiar with Unity3D environment and `C#` should find FABMLA straightforward.

The innerworkings of FABMLA is inspired by the architecture of [ABMU](https://github.com/cheliotk/unity_abm_framework); the core concept we introduce is _Steps_, an approach that enables behavior to be repeated throughout an episode, a single iteration of a simulation. For example, an agent could move in a certain direction each _Step_ based on a custom algorithm. 

# Core Software Architecture
UML Diagram | Description
--- | ---
<img src="https://github.com/user-attachments/assets/9884ae9c-d4e5-4798-813d-69d90d6a1a6a" alt="Framework Diagram" style="width:1500px;"/> | Our framework contains two core classes: Agent and Controller. The Agent class is responsible for managing a singular agent within a simulation, largely controls steps and observations. The Controller class is a singleton module responsible for managing the overall simulation, it conducts high-level tasks.
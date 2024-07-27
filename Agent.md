# [Agent](https://github.com/ArvickC/FABMLA/blob/main/Assets/ABMAgent.cs) Class
The `Agent` class manages a singular agent in a simulation. With FABMLA as a base, custom agents can be designed to fit the needs of a simulation without a deep understanding of simulation management.

# Usage
When creating a custom, simulation-specific agent, you should inherit this class and design it to fit the needs of a simulation, as below:
```C#
using Unity.MLAgents;
class SpecificAgent : ABMAgent {}
```
## Properties
The `Agent` class includes properties that are required to be overridden. These include `vectorObservationSpaceSize`, `vectorStackSize`, and `behaviorName`. You can override them using the convention below:
```C#
class SpecificAgent : Agent {
    public override int vectorObservationSpaceSize => 1; // Vector size of observations
    public override int vectorStackSize => 1; // Amount of stacks of observations
    public override String behaviorName => "SpecificAgent"; // Name of behavior
}
```

### Controller Reference
The `Agent` class also includes a reference to the scene [`Controller`](https://github.com/ArvickC/FABMLA/blob/main/Assets/ABMController.cs) class. To access this property use the variable `controller`. For example:
```C#
Debug.Log(controller.agentAmount); // Log the amount of agents in the scene
```

### Actions Buffer
The final core property of the `Agent` class is the `actions` buffer. This buffer contains the actions outputted by the NN brain and are intended to be used in the [`Step()`](https://github.com/ArvickC/FABMLA/wiki/Agent#Step) method. Using the `actions` buffer is the same convention as in [ML-Agents](https://github.com/Unity-Technologies/ml-agents):
```C#
float x = actions.ContinuousActions[0];
```

## Methods
The `Agent` class contains methods intended to be overridden to develop custom agents.

### Initialize()
The `Initialize()` method is called when the Agent is initialized in the scene. Examples of using this function could be retrieving a component. The convention to override this method is as follows. It is important to include `base.Initialize();` as the parent function completes tasks vital to the FABMLA process.
```C#
public override void Initialize() {
    base.Initialize(); // Important to keep
    rb = this.GetComponent<Rigidbody>(); // Retrieves Rigidbody component
}
```

### OnEpisodeBegin()
The `OnEpisodeBegin()` method is called when an episode of the simulation begins. This is useful to set the position of your agent in the scene. The convention to override this method is as follows:
```C#
public override void OnEpisodeBegin() {
    ResetAgent(); // Method reset's agent velocity and position
}
```

### CollectObservations(VectorSensor sensor)
The `CollectObservations(VectorSensor sensor)` method collects observations for your agent. More information on this method can be found [here](https://unity-technologies.github.io/ml-agents/Learning-Environment-Design-Agents/#agentcollectobservations). The convention to override this method is as follows:
```C#
public override void CollectObservations(VectorSensor sensor) {
    sensor.AddObservation(this.transform.localPosition);
}
```

### Step()
The `Step()` method applies the saved `actions` from the NN brain to the agent. The use of this method is similar to the [`OnActionRecieved()`](https://unity-technologies.github.io/ml-agents/Learning-Environment-Design-Agents/#actions-and-actuators) method from [ML-Agents](https://github.com/Unity-Technologies/ml-agents). The convention to use this method is as follows. It is important to include `base.Step();` as the parent function completes tasks important for the functionality of FABMLA.
```C#
public override void Step() {
    base.Step(); // Important to keep

    Vector3 controlSignal = Vector3.zero;
    controlSignal.x = actions.ContinuousActions[0];
    controlSignal.y = actions.ContinuousActions[1];
    controlSignal.z = actions.ContinuousActions[2];
    rb.AddForce(controlSignal * 10f); // Move agent
}
```

## Source code
To dive deeper into FABMLA, and understand the innerworkings of the `Agent` class, see the [source code](https://github.com/ArvickC/FABMLA/blob/main/Assets/ABMAgent.cs).
# Overview
This page is a tutorial. It will you through the basics of FABMLA and ML-Agents, and how to replicate our [1SimpleNavigation](https://github.com/ArvickC/FABMLA/tree/main/Assets/1SimpleNavigation) example in a step-by-step fashion. For a detailed description of FABMLA as a whole, visit the other pages of this wiki.

This example instantiates a number of agents (depicted by the user). The goal of the Agent (seen as white) is to navigate towards a target (seen as yellow). 

![1SimpleNav](https://github.com/user-attachments/assets/4166b688-a9c1-4031-809c-cd814a512fa8)

# Getting Started
## Installation
Before beginning this tutorial, ensure you have correctly installed ML-Agents and FABMLA. Refer to our [installation instructions](https://github.com/ArvickC/FABMLA?tab=readme-ov-file#installation-and-getting-started) for more information.

## Environment Setup
### Setting the scene
Create a new scene in Unity3D, and name this scene "1SimpleNavigation". Setup the `Main Camera` and `Directional Light` as preferred. Our settings are as follows:

Main Camera | Directional Light
--- | ---
<img width="329" alt="image" src="https://github.com/user-attachments/assets/528cc8f6-0210-44ee-9381-1da5d9b5bb35"> | <img width="329" alt="image" src="https://github.com/user-attachments/assets/3fbf6248-7bb9-4107-a374-b1214ddd09a3">

### Creating Assets
Boundary Material | Target Material
--- | ---
Create a new material, and call it "Bounds". Adjust the colors and material to your preference. However, ensure the material is transparent. Our example uses the following settings: | Create a new material, and call it "Target". Adjust the color of this material to your preference. Our example uses the following settings:
<img width="329" alt="image" src="https://github.com/user-attachments/assets/125538ce-f79a-4965-ad7c-51f74b4982c1"> | <img width="329" alt="image" src="https://github.com/user-attachments/assets/504d69b6-a4a1-47cc-ad5a-b3dda4acba7b">

# Agent
## Setup
Create a new script, and call it "SimpleNavAgent.cs". Delete the given methods and implement the [`ABMAgent`](https://github.com/ArvickC/FABMLA/wiki/Agent) class. The `ABMAgent` class requires to define some [properties](https://github.com/ArvickC/FABMLA/wiki/Agent#properties).

As we discuss in the [following section](https://github.com/ArvickC/FABMLA/wiki/1SimpleNavigation-Example#discussion-goals-actions-and-observations), our `vectorObservationSpaceSize` must equal 6. Since we only want 1 stack of observations, `vectorStackSize` must equal 1. Finally, we should set the `behaviorName` to "SimpleNavAgent" (this will be useful when training the agent). For more information on these properties see [BehaviorParameters](https://docs.unity3d.com/Packages/com.unity.ml-agents@2.0/api/Unity.MLAgents.Policies.BehaviorParameters.html). The `SimpleNavAgent` class should look as the following:

```C#
using System;
using System.Collections;
using System.Collections.Generic;
using Unity.MLAgents.Sensors;
using UnityEngine;

public class SimpleNavAgent : ABMAgent {
    public override int vectorObservationSpaceSize => 6;
    public override int vectorStackSize => 1;
    public override String behaviorName => "SimpleNavAgent";
}
```

## Discussion: Goals, Actions, and Observations
The goal of this Agent is to navigate to the target. In order to do so, the agent must complete the following features:

1. The agent must move in _all_ directions of 3D space.
2. The agent must observe its position (Vector3)
3. The agent must observe the target position (Vector3)

The Agent is observing 2 Vector3s -> the `vectorObservationSpaceSize` must equal 6.

Now that we know the fundamentals of the agent, we must understand its initial state. In this example, the agent will be initialized to the world position of `(0, 0, 0)` with **no** velocity.

## Initialization
Previously, we discussed the initial state of the Agent:

1. Positioned at `(0, 0, 0)`
2. `0` velocity

To move the agent, we will use a Rigidbody. We will also need to reference this Rigidbody in our `Agent` class. Create a `private Rigidbody rb` variable and get the component in the Initialization method.
> NOTE: You must include `base.Initialize();`! For more information visit [Initialize()](https://github.com/ArvickC/FABMLA/wiki/Agent#initialize)

The `SimpleNavAgent` class should look like the following:
```C#
public class SimpleNavAgent : ABMAgent {
    // ...
    private Rigidbody rb;

    public override void Initialize() {
        base.Initialize();
        rb = this.GetComponent<Rigidbody>();
    }
}
```

To manage the initial states of our agent class, let's create a separate `private void ResetAgent()` function. In this function, reset the current `localPosition` to `(0, 0, 0)` and set our Rigidbody's `velocity` and `angularVelocity` to 0. The function should now look like:
```C#
private void ResetAgent() {
    this.transform.localPosition = Vector3.zero;
    rb.velocity = Vector3.zero;
    rb.angularVelocity = Vector3.zero;
}
```

Our agent must "reset" at the start of every episode. Override the [`OnEpisodeBegin()`](https://github.com/ArvickC/FABMLA/wiki/Agent#onepisodebegin) function and call the `ResetAgent()` function.
```C#
public override void OnEpisodeBegin() { ResetAgent(); }
```

### QUICK CHECK
After following this section, your `SimpleNavAgent` class should look like the following
```C#
public class SimpleNavAgent : ABMAgent {
    public override int vectorObservationSpaceSize => 6;
    public override int vectorStackSize => 1;
    public override String behaviorName => "SimpleNavAgent";
    private Rigidbody rb;

    public override void Initialize() {
        base.Initialize();
        rb = this.GetComponent<Rigidbody>();
    }

    public override void OnEpisodeBegin() { ResetAgent(); }
}
```

## Observations
Previously, we discussed the agent's need to observe:
1. its position (Vector3)
2. target position (Vector3)

Override the [`CollectObservations(VectorSensor sensor)`](https://github.com/ArvickC/FABMLA/wiki/Agent#collectobservationsvectorsensor-sensor) method and add the following observations: 

1. `this.transform.localPosition` - agent's position
2. `((SimpleNavController)controller).target.transform.localPosition` - target's position

> NOTE: We have not created the `SimpleNavController` class, however, we will look at this in a [later section](https://github.com/ArvickC/FABMLA/wiki/1SimpleNavigation-Example#Controller)

After doing this, our `CollectObservations()` method should look like:
```C#
public override void CollectObservations(VectorSensor sensor) { // Total -> 3 + 3 = 6
    sensor.AddObservation(this.transform.localPosition); // Vector3 -> 3
    sensor.AddObservation(((SimpleNavController)controller).target.transform.localPosition); // Vector3 -> 3
}
```

## Actions
To execute actions in FABMLA, we must override the [`Step()`](https://github.com/ArvickC/FABMLA/wiki/Agent#step) method. As previously discussed, our agent needs the ability to move in all three axes of 3D space. To do this, we will allow our agent to make three continuous actions (one for each axis). We will store these actions in a vector, and apply that vector to our Rigidbody's velocity.
> NOTE: When overriding the `Step()` function, we must keep `base.Step();`. For more information, see [`Step()`](https://github.com/ArvickC/FABMLA/wiki/Agent#step).

```C#
public override void Step() {
    base.Step();
        
    Vector3 controlSignal = Vector3.zero;
    // 3 continuous actions
    controlSignal.x = actions.ContinuousActions[0];
    controlSignal.y = actions.ContinuousActions[1];
    controlSignal.z = actions.ContinuousActions[2];
    rb.AddForce(controlSignal * 10f);
}
```

## Summary
In this section, we created the `agent` class of our Simple Navigation simulation and discussed its behavior. The final agent class should look like [this](https://github.com/ArvickC/FABMLA/blob/main/Assets/1SimpleNavigation/SimpleNavAgent.cs).

# Controller
## Setup
Create a new script, and call it "SimpleNavController.cs". Delete the given methods and implement the [`ABMController`](https://github.com/ArvickC/FABMLA/wiki/Controller) class.

As we discuss in the [following section](https://github.com/ArvickC/FABMLA/wiki/1SimpleNavigation-Example#discussion-goals-actions-and-observations-1), we want the episode to end if the agent goes out of bounds, in this case, we need a radius - which we will set to 5. We also need to reset the position of our target, in this case, we need a reference to it. The `SimpleNavController` class should look as the following:
```C#
public class SimpleNavController : ABMController {
    public float boundsRadius = 5f;
    public GameObject target;
}
```

## Discussion: Goals, Actions, and Observations
The goal of this Controller is to manage components within the simulation. In order to do so, the controller must:

1. Randomize the position of the target each episode
2. Reward the agent based on its position to the target
3. End the episode and reward the agent if the agent reaches the target
4. End the episode if the agent goes out of bounds
5. End the episode if the agent reaches max step count

## Setup Episode
Previously, we discussed the `SimpleNavController`'s responsibility of randomizing the position of the target each episode. With our reference to the `target` gameobject, we can override the [`SetupEpisode()`](https://github.com/ArvickC/FABMLA/wiki/Controller#setupepisode) method and randomize the target. 

Let's create a `RandomRadius(float margin)` function to pick a random position within the radius with a `margin`.
```C#
public float RandomRadius(float margin) {
    return UnityEngine.Random.Range(-boundsRadius+margin, boundsRadius-margin);
}
```

We can now use this method in our `SetupEpisode()` method:
```C#
protected override void SetupEpisode() {
    target.transform.localPosition = new Vector3(RandomRadius(1.5f), RandomRadius(1.5f), RandomRadius(1.5f)); // Spawn Randomly
}
```

## Rewarding our Agent
Previously, we discussed rewarding our agent based on its proximity to the target. To do this, we must determine the distance between our agent and the target. Let's write a function `Distance(ABMAgent a, Vector3 t)`:
```C#
private float Distance(ABMAgent a, Vector3 t) {
    return Vector3.Distance(a.transform.localPosition, t);
}
```

We can now use this method when overriding the [`CalculateReward(ABMAgent a)`](https://github.com/ArvickC/FABMLA/wiki/Controller#calculaterewardabmagent-agent):
```C#
protected override void CalculateReward(ABMAgent agent) {
    agent.AddReward(1f / (Distance(agent, target.transform.localPosition)+0.1f));
}
```

## Episode Management
The final responsibility for our controller is to end the episode on the following cases:
1. End the episode and reward the agent if the agent reaches the target
2. End the episode if the agent goes out of bounds
3. End the episode if the agent reaches max step count

Let's override the [`EndCase()`](https://github.com/ArvickC/FABMLA/wiki/Controller#endcase) method and add our cases. 

The first case is if our agent reaches the target. We should loop through our [`agents`](https://github.com/ArvickC/FABMLA/wiki/Controller#agents-reference) list and check if their distance to the target is under a certain threshold (`<1.5f`). Luckily, we created a `Distance()` method earlier, let's use this in our check.
```C#
protected override void EndCase() {
    bool isEnd = false;
    agents.ToList().ForEach(a => {
        if(isEnd) return;

        if(Distance(a, target.transform.localPosition) < 1.5f) { a.AddReward(1.0f); isEnd = true; EndAll(); } // Reached target
    });
}
```

The next case we have to handle is if our agent goes out of bounds. We can also use our `Distance()` method for this, and check the distance from `(0, 0, 0)` against the `boundsRadius`.
```C#
if(Distance(a, new Vector3(0, 0, 0)) > boundsRadius) { isEnd = true; EndAll(); } // Out of bounds
```

The last case we must handle is if the max step count is reached. We can utilize the `StepCount` property and `MaxStep` property:
```C#
if(a.MaxStep > 0 && a.StepCount >= a.MaxStep) { isEnd = true; EndAll(); } // Max stepcount reached
```

All together, the method should look like:
```C#
protected override void EndCase() {
    bool isEnd = false;
    agents.ToList().ForEach(a => {
        step = a.StepCount;
        if(isEnd) return;

        if(a.MaxStep > 0 && a.StepCount >= a.MaxStep) { isEnd = true; EndAll(); } // Max stepcount reached
        if(Distance(a, new Vector3(0, 0, 0)) > boundsRadius) { isEnd = true; EndAll(); } // Out of bounds
        if(Distance(a, target.transform.localPosition) < 1.5f) { a.AddReward(1.0f); isEnd = true; EndAll(); } // Reached target
    });
}
```

> NOTE: All of the above cases used `EndAll();` to learn more about this method, see [here](https://github.com/ArvickC/FABMLA/wiki/Controller#endall).

## Summary
In this section, we created the `Controller` class of our Simple Navigation simulation and discussed its behavior. The final controller class should look like [this](https://github.com/ArvickC/FABMLA/blob/main/Assets/1SimpleNavigation/SimpleNavController.cs).

# Set the scene
Now that we have developed the parts of our simulation, it is time to put everything together. We set the Camera and Directional light in a [previous section](https://github.com/ArvickC/FABMLA/wiki/1SimpleNavigation-Example#environment-setup). Note: in this tutorial, we are going to be utilizing [ProBuilder](https://unity.com/features/probuilder). While this is **not required**, it does help with the environment development process, especially with more complex environments.

## Bounds Box
Create a new ProBuilder Cube and rename it to "Bounds Box". Previously, we set our [`boundsRadius`](https://github.com/ArvickC/FABMLA/wiki/1SimpleNavigation-Example#setup-1) to `5f`, this means the size of our Bounds should be double that. Set the size of this cube to 10x10x10. 

We want our bounds to be centered, to do this, select "Center Pivot" in the ProBuidler window and adjust the transform of the Bounds Box to `(0, 0, 0)`.

<img width="329" alt="image (9)" src="https://github.com/user-attachments/assets/7b2b29f2-e9a0-4aac-8e64-01d00b97cf33">

Finally, we want to adjust the material and collider of this box. We want _nothing_ to collide with our bounds, in this case, disable the "Mesh Collider" component. To set the material, change the material in the "Mesh Renderer Component".

The Components of the "Bounds Box" should look like:

<img width="329" alt="image" src="https://github.com/user-attachments/assets/bef34153-cdaf-419a-9497-a83979e5430d">

## Target
Create a **Unity3D** cube and adjust its material. Set its transform position to `(0, 0, 0)`. If it comes with a "Box Collider" component, ensure this is _disabled_. Since all target management is conducted in our [Controller](https://github.com/ArvickC/FABMLA/wiki/1SimpleNavigation-Example#Controller), this is all we need to do for our target.

<img width="329" alt="image" src="https://github.com/user-attachments/assets/5676ff4b-2f5d-4e97-a6f3-142f92bf2fa8">

## Agent
Our Agent will be a simple sphere. Create a **Unity3D** sphere and set the transform position to `(0, 0, 0)`. If it comes with a "Sphere Collider" component, ensure this is _disabled_. 

### Rigidbody
As discussed [earlier](https://github.com/ArvickC/FABMLA/wiki/1SimpleNavigation-Example/#initialization) our Agent will use a Rigidbody component for its movements; add this component to our agent. Since gravity is not needed in this simulation, ensure it is _disabled_additionally, since our rotation is not making any rotational actions, _freeze_ our agent's rotation on all axes.

<img width="329" alt="image" src="https://github.com/user-attachments/assets/d3da3c74-ab6c-4e4d-8a94-40138c96e550">

### Agent Scripts
Add our custom [`SimpleNavAgent.cs`](https://github.com/ArvickC/FABMLA/wiki/1SimpleNavigation-Example/#agent) script to our Agent, this should also depend on a [`BehaviorParameters.cs`](https://docs.unity3d.com/Packages/com.unity.ml-agents@2.0/api/Unity.MLAgents.Policies.BehaviorParameters.html), if this is not added automatically, add the `BehaviorParameters` component. For our Agent to make decisions, we need a `DecisionRequester`, add this to the Agent as well. Our Agent should now have the following components: `MeshRenderer`, `Rigidbody`, `DISABLED: Sphere Collider`, `BehaviorParameters`, `SimpleNavAgent`, and `DecisionRequester`. All components can have default settings except for the [Rigidbody](https://github.com/ArvickC/FABMLA/wiki/1SimpleNavigation-Example/#rigidbody) and [BehaviorParameters](https://github.com/ArvickC/FABMLA/wiki/1SimpleNavigation-Example/#BehaviorParameters).

### BehaviorParameters
Next, we have to configure our [`BehaviorParameters`](https://docs.unity3d.com/Packages/com.unity.ml-agents@2.0/api/Unity.MLAgents.Policies.BehaviorParameters.html). Previously, we [discussed](https://github.com/ArvickC/FABMLA/wiki/1SimpleNavigation-Example/_edit#actions) having **3** continuous actions and **0** discrete actions. Add these settings to our `BehaviorParameters`. Lastly, ensure the Behavior Type is on `Default`.

<img width="317" alt="image (10)" src="https://github.com/user-attachments/assets/db3280cc-cb00-4a3e-a6f1-7dc2525f55b5">

### Prefab
To make our agent a _Prefab_, drag our GameObject into the Assets folder, it should turn blue in the Hierarchy (as below). Once this is complete, you can delete the Agent from the scene.

<img width="197" alt="image" src="https://github.com/user-attachments/assets/2bc72ed4-d33e-465d-8d31-d2d947637c18">

## Controller
Our Controller will be an empty gameobject. Create this and set the transform position to `(0, 0, 0)`. Ensure it does not come with any component. Add the [`SimpleNavController`](https://github.com/ArvickC/FABMLA/wiki/1SimpleNavigation-Example/#controller) script. Fill the variables through the Unity GUI. The final component should look like:

<img width="325" alt="image" src="https://github.com/user-attachments/assets/273a644b-3b66-4f78-94d0-ca5df7981e71">

# Training
That is everything complete with FABMLA! The last step is to train your agent, you can do this by following [these instructions](https://github.com/bascoul/Ml-Agents/blob/master/docs/Training-ML-Agents.md#training-ml-agents), you can copy the [`config`](https://github.com/ArvickC/FABMLA/blob/main/config/simplenavagent.yaml) file for similar results, or [create your own](https://unity-technologies.github.io/ml-agents/Training-Configuration-File/). Note: The behavior name in this example is `SimpleNavAgent` as depicted in our [`Agent`](https://github.com/ArvickC/FABMLA/wiki/1SimpleNavigation-Example/#setup) script.

![SimpleNav](https://github.com/user-attachments/assets/30af297f-ea54-42fb-b92d-270f89843dd7)
# [Controller](https://github.com/ArvickC/FABMLA/blob/main/Assets/ABMController.cs) Class
The `Controller` class is a standalone module that manages the system and environment. It executes high-level tasks such as initialization, instantiation, and synchronization. Similar to the Agent class, custom controllers are developed with FABMLA’s template. This allows FABMLA to handle the underlying sub-processes, while the controller handles behaviors fitted to the simulation.
> For example, in a spatial sciences simulation, the controller can declare certain qualities of the solar system, such as the amount of planets, initial distance of planets, gravity strength, and environmental influences and FABMLA manages agent registration, agent-stepping, reward distribution, and episode management.

# Usage
When creating a custom, simulation-specific controller, you should inherit this class and design it to fit the needs of a simulation, as below:
```C#
public class SpecificController : ABMController {}
```

## Properties
The Agent class includes properties that are required to be defined. These include `simulationAgent` and `agentAmount`. Both properties **must** be defined through Unity3D's GUI. The `simulationAgent` property is a reference to the _Prefab_ of an agent — it **must** contain the `Agent` class. The `agentAmount` is the number of agents the controller summons.

<img width="329" alt="image" src="https://github.com/user-attachments/assets/0dc8e992-9d61-4260-82b6-ef87383ebd88">

### `Agents` Reference
The Agent class also includes a reference to all [agents](https://github.com/ArvickC/FABMLA/wiki/Agent) in a scene. To access this property use the list `agents`. For example:
```C#
agents.ToList().ForEach(a => {
    a.AddReward(1.0f); // Add 1 reward to *each* agent
});
```

## Methods
The `Controller` class contains methods intended to be overridden to develop custom controllers.

### SetupEpisode()
The `SetupEpisode()` method is called at the start of each episode. It is intended to manage all items within the simulation except the [Agent](https://github.com/ArvickC/FABMLA/wiki/Agent). To initialize an agent at the start of an episode, see the [OnEpisodeBegin()](https://github.com/ArvickC/FABMLA/wiki/Agent#onepisodebegin) in the [`Agent`](https://github.com/ArvickC/FABMLA/wiki/Agent) class. If using a [Logger](https://github.com/ArvickC/FABMLA/wiki/Logger), it is important to keep `base.SetupEpisode();` as the parent function handles connections with the `Logger` class. The convention to override this class is as follows:
```C#
protected override void SetupEpisode() {
    base.SetupEpisode(); // Using logger, must keep this line
    target.transform.localPosition = RandomLocation() ; // Set target location randomly
}
```

### CalculateReward(ABMAgent agent)
The `CalculateReward()` method is called at the end of _each_ [_Step_](https://github.com/ArvickC/FABMLA/wiki/Agent#Step) and is intended to calculate the reward of _each_ agent. It is important to note that you **do not need** to use this method, you can calculate rewards in other conventions such as in our [4CoopPuzzle](https://github.com/ArvickC/FABMLA/tree/main/Assets/4CoopPuzzle) example. The convention to override this method is as follows:
```C#
protected override void CalculateReward(ABMAgent agent) {
    agent.AddReward(1f / (Distance(agent, target.transform.localPosition)+0.1f)); // Reward agents based on distance to target
}
```

### EndCase()
The `EndCase()` method is, similar to the [`CalculateReward()`](https://github.com/ArvickC/FABMLA/wiki/Controller#CalculateRewardABMAgent-agent) is called at the end of _each_ [_Step_](https://github.com/ArvickC/FABMLA/wiki/Agent#Step). This method is responsible for declaring cases in which the episode should end. This method, for example, can be used to end the episode if max steps are reached or an agent goes out of bounds. To end the episode, call the [`EndAll()`](https://github.com/ArvickC/FABMLA/wiki/Controller#endall) method. The convention to use this method is as follows:
```C#
protected override void EndCase() {
    bool isEnd = false;
    agents.ToList().ForEach(a => { // For each agent
        if(isEnd) return;
 
        if(a.MaxStep > 0 && a.StepCount >= a.MaxStep) { isEnd = true; EndAll(); } // Max stepcount reached
        if(Distance(a, new Vector3(0, 0, 0)) > boundsRadius) { isEnd = true; EndAll(); } // Out of bounds
    });
}
```

### Log()
The `Log()` method is [Logger](https://github.com/ArvickC/FABMLA/wiki/Logger) specific; if you are not using a Logger, you do not need to override this method. This method returns a `String` intended to be logged to the console and/or a file. This method is called at the end of each episode. The convention to override the file is as follows:
```C#
protected override String Log() {
    return $"{step},{reachedTarget}"; // Log step count and if the target was reached in CSV format
}
```

## Advanced Methods
The methods below are advanced methods, while a custom controller has the ability to override these methods, it is important that altering these methods change the core functionality of FABMLA. Be careful when overriding these methods.

### Start()
This method summons agents to the scene. It is called once the scene is set up. Removing `base.Start();` removes the agent summoning. The following example is from our [3PongSelfPlay2D](https://github.com/ArvickC/FABMLA/blob/main/Assets/3PongSelfPlay2D/Pong2DController.cs) example:
```C#
protected override void Start() {
    // Removed base.Start();
    // Must create own methods to summon agents
    Spawn(Team.Blue, out blue);
    Spawn(Team.Purple, out purple);

    blue.speed = agentSpeed; purple.speed = agentSpeed; // Set agent speeds

    ball.speed = ballSpeed; // Set ball speed
    ball.controller = this; // Reference controller
    
    SetupEpisode(); // Setup Episode
}
```

## Useful Methods
The `Controller` class contains a couple of method useful to reference in (or outside of) your custom controller class.

### EndAll()
```C#
protected void EndAll()
```
Ends the simulation for all agents within a simulation.

### ClearAgents()
```C#
protected void ClearAgents()
```
Clears **all** agents from a simulation. It deregisters them from the `agents` list and removes the gameobject from the scene.

### ClearAgent(ABMAgent agent)
```C#
public void ClearAgent(ABMAgent a)
```
Clears **a specific** agent from a simulation. It deregisters them from the `agents` list and removes the gameobject from the scene.

### CheckToEndEpisode()
```C#
public void CheckToEndEpisode()
```
Checks to end the current episode by calling the [`EndAll()`](https://github.com/ArvickC/FABMLA/wiki/Controller#endall)

### SetTeamId(ABMAgent a, int id)
```C#
public void SetTeamId(ABMAgent a, int id)
```
Sets the `teamId` of a specific agent to `id`.

## Source code
To dive deeper into FABMLA, and understand the innerworkings of the `Controller` class, see the [source code](https://github.com/ArvickC/FABMLA/blob/main/Assets/ABMController.cs).
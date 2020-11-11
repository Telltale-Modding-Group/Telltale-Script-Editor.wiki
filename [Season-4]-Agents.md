These are the many functions in relation to agents that can be found in S4 in the archive "WDC_pc_ProjectSeason4_data".

NOTE: Some of these are vague or their true function or return type has yet to be known. We will do our best to describe them but experimentation and more research is necessary to determine what these functions/values actually do.

# **Agents**
**Summary: Agents are akin to 'GameObjects' which can represent characters, props, or scenery. Essentially they are containers for almost any type of object.**

## Agent Transformations
These are transformation functions for agent types (position, rotation).
### Get Values
***AgentGetPos(agent)***
- **agent** is the given agent.
- **returns** the position or 'pos' vector (x, y, z) of the given agent.

***AgentGetRot(agent)***
- **agent** is the given agent.
- **returns** the rotation or 'rot' vector (x, y, z) of the given agent.

***AgentGetQuat(agent)***
- **agent** is the given agent.
- **returns** the quaternion of the given agent.

***AgentGetWorldPos(agent)***
- **agent** is the given agent.
- **returns** the world position or 'pos' vector (x, y, z) of the given agent.

***AgentGetWorldRot(agent)***
- **agent** is the given agent.
- **returns** the world rotation or 'rot' vector (x, y, z) of the given agent.

### Set Values

***AgentSetPos(agent, pos)***
- **agent** is the given agent.
- **pos** is the new position vector (x, y, z).
- **function** that sets the position of an agent.

***AgentSetRot(agent, rot)***
- **agent** is the given agent.
- **rot** is the new rotation vector (x, y, z).
- **function** that sets the rotation of an agent.

***AgentSetWorldPos(agent, pos)***
- **agent** is the given agent.
- **pos** is the new position vector (x, y, z).
- **function** that sets the world position of an agent.

***AgentSetWorldRot(agent, rot)***
- **agent** is the given agent.
- **rot** is the new rotation vector (x, y, z).
- **function** that sets the world rotation of an agent.

### Vectors

***AgentLocalToWorld(agent, pos)***
- **agent** is the given agent.
- **pos** is the given vector.
- **returns** a vector that is transformed from local space to world space.

***AgentGetForwardVec(agent, true)***
- **agent** is the given agent.
- **true** is unknown at this time.
- **returns** the forward vector of the given agent.

***AgentGetRightVec(agent, true)***
- **agent** is the given agent.
- **true** is unknown at this time.
- **returns** the right vector of the given agent.

### Other Functions

***AgentTurnTowards(agent, speed, pos)***
- **agent** is the given agent.
- **speed** is a float value defining the speed at which the agent turns.
- **pos** is the position vector (x, y, z) of where the agent turns toward.
- **function** that turns the given agent towards the given position at the given speed.

***AgentFacePos(agent, pos)***
- **agent** is the given agent.
- **pos** is the position vector (x, y, z) where the agent will face towards.
- **function** that rotates an agent to face the given position.

***AgentGetAnglesTo(target, pos)***
- **target** is unknown.
- **pos** is the position vector (x, y, z)
- **function** is unknown as of this time.
# GAME_PROGRAM-EX--7
EXP:7 - Implement the AI chasing when AI see the player
```
Name: THAMARAISELVI V
Reg no: 212225040467
Date: 02-12-2026
```
## AIM:
To create an AI character in Unreal Engine that roams randomly within a NavMesh area and chases the player when they come within a certain range, using Behavior Trees, Blackboard, and AI Perception.

## PROCEDURE:

STEPS

1.Setup Navigation Add a NavMeshBoundsVolume to your level and scale it to cover the roamable area. Press P to confirm the green nav area is visible (indicating navigable space).

2.Create AI Character Create a Blueprint character (e.g., BP_AIEnemy ) with a skeletal mesh and AIController class. Create an AI Controller Blueprint (e.g., BP_AIController ) and assign it to the character.

3.Enable AI Perception In BP_AIController , add an AIPerception component. Configure a Sight sense (set detection range, lose sight range, peripheral vision angle). Bind OnPerceptionUpdated to update a blackboard value (e.g., CanSeePlayer and PlayerActor ).

4.Set Up Blackboard Create a Blackboard with the following keys: TargetLocation (Vector) PlayerActor (Object) CanSeePlayer (Bool)

5.Create Behavior Tree (BT_AI) Structure it like this: AI Random Roam with Chase - Unreal Engine
Custom Task: Find Random Location Create a new BTTask_BlueprintBase to get a random reachable point using: Set the result to the TargetLocation blackboard key.

6.Test the AI Add a player character to the level. Place the AI enemy in the map and assign its controller and behavior tree. Press Play: the AI should roam when the player is far and chase the player when within sight. UNavigationSystemV1::GetRandomReachablePointInRadius()

7.The AI character roams randomly within a defined area. When the player enters its sight range, the AI stops roaming and begins to chase the player until the player is out of sight, after which it resumes roaming.

## OUTPUT:

<img width="880" height="449" alt="image" src="https://github.com/user-attachments/assets/8f9d53b1-bf76-45d8-ac01-e11669fde327" />


<img width="876" height="748" alt="image" src="https://github.com/user-attachments/assets/dba6d472-75dc-4e1c-ae47-240a68ca2eca" />


<img width="876" height="748" alt="image" src="https://github.com/user-attachments/assets/1f611ab3-e1b0-41cf-bea5-331ab33f0e2a" />

## RESULT:
The AI character roams randomly within a defined area. When the player enters its sight range, the AI stops roaming and begins to chase the player until the player is out of sight, after which it resumes roaming.




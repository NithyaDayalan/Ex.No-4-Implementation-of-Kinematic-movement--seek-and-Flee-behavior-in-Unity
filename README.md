## Ex.No-4-Implementation-of-Kinematic-movement--seek-and-Flee-behavior-in-Unity

### DATE : 12/05/2026
### REGISTER NUMBER : 212223240110

### AIM :
To write a program to simulate the process of seek and Flee behavior in Unity without NavigationMeshAgent.

### Algorithm :
1. Create a New Unity Project by Open the Unity Hub and create a new 3D Project,Name the project (e.g., SeekBehaviorDemo).
2. Create the Moving Object In the Hierarchy, right-click → 3D Object → Cube (or Sphere). Rename it to Seeker and Reset its position:Select the Seeker, go to Inspector → Transform → Set Position to (0,0,0).
3. Create the Target Object Right-click in the Hierarchy → 3D Object → Sphere (or any other shape). Rename it to Target. Move it away from Seeker, e.g., set Position to (5, 0, 5). Select the Target, add a Material, and change the color. (if needed)
4. Adding the Seek Behavior Script Create the Script-In the Project Window, go to the Assets folder. Right-click → Create → C# Script.
5. Write a script for seek behavior and save it
6. Attach the Script Select Seeker in the Hierarchy - Drag & Drop the SeekBehavior script onto the Inspector Panel. Drag & Drop the Target from the Hierarchy into the "Target" field in the script component.
7. Write a script for flee behavior and attach it to target
8. Run the game
9. Stop the program

### Program :
```
using UnityEngine;

public class SeekBehavior : MonoBehaviour
{
    public Transform target;
    public float speed = 5f;

    void Update()
    {
        if (target == null) return;

        Vector3 direction = (target.position - transform.position).normalized;

        transform.position += direction * speed * Time.deltaTime;
    }
}
```

### Output :
#### Before Seek : 
<img width="1918" height="1021" alt="Screenshot 2026-05-14 005407" src="https://github.com/user-attachments/assets/ecf04c9a-6e62-449e-9d93-4625361c65f3" />

#### After Seek : 
<img width="1918" height="1017" alt="Screenshot 2026-05-14 005505" src="https://github.com/user-attachments/assets/d129ac85-5147-4dee-956c-057f59624017" />

### Result :
Thus the simple seek behavior was implemented successfully.

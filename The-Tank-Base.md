The tank model is a stripped version of the tank prefab used in the Unity Tanks tutorial.
To allow a minimal implementation all of the Colliders have been removed and replaced with 2 colliders 
The first is a simple box collider - this is the collider used for physical interaction with the enviroment such as hitting walls.
In addition a simple Sphere collider has been added as a trigger for interactions with the power ups 

To fully explore different options with the agents object 3 you can find 3 base prefabs in under Tanks/Prefabs/Tank
1. TankBase - The basic model with its dust trails Partical systems, and a canvas showing the energy state of the tank
2. TankMovable - The basic model with added colliders, and scripts allowing control of the movment of the tank. This prefab allows testing the movment of the tank in the enviroment by using the A,S,W,D keys on your keyboard. 
3. TankAgent - The fully qualified Tanks Agent as used in the final scene

# Scripts
## TankMotor.cs 

The Tank motor is the script responsible of moving the tank - 
You can control its vertical speed from the Unity IDE using

`public float maxSpeed = 12f;// How fast the tank moves forward and back.`

And its vertical speed using 

`public float turnSpeed = 180f;`

This class is intended to allow simple replacment of the movment of the tank with out affecting the agent itself 
For Simplicity the movment is a basic rigidbody movement, done in FixedUpdate - you are encouraged to switch this function and use different movment schemes to see how the agent responds


```csharp
public void FixedUpdate()
    {
        if (stopped)
            return;
        float turn = turnInput * turnSpeed * Time.deltaTime;
        // Apply this rotation to the rigidbody's rotation.
        rigid.MoveRotation(rigid.rotation * Quaternion.Euler(0f, turn, 0f));

        ////apply forward velocity
        rigid.velocity = transform.forward * moveInput * maxSpeed;
        speed = rigid.velocity.magnitude;
    }
```

Every FixedUpdate - we rotate our tank according to our turnInput and set the forward velocity according to our curent forward direction and moveInput 

The second important function is 
```csharp
 internal void UpdateInput(float moveInput, float turnInput)
    {
        this.moveInput = moveInput;
        this.turnInput = turnInput;
    }
```

The UpdateInput function is used by the TankController class to direct set moveInput and turnInput - This allows setting the input to repeat itself every FixedUpdate until it is changed - As our agent may decide not to make a decision every step or FixedUpdate it is imperative that we hold the values so we can use them again  


## TankController.cs
The TankController - is the heart of the tank 
It tracks the tanks energy and lifespan and allows access to the tanks states such as velocity, totalDistance and energy status to outside classes 

```csharp
    public void FixedUpdate()
    {
        if (IsDead())
            return;
        UpdateEnergy();
        CalcDistance();
    }

    internal bool IsDead()
    {
        if (dead)
            return true;
        if (energy < settings.minEnergy)
        {
            Die();
            return true;
        }
        return false;
    }

    public void OnEpisodeEnd()
    {
        Die();
    }
  
    public void Die()
    {
        dead = true;
        motor.Stop();
        SetColor(Color.black);
    }
```

Every FixedUpdate - this component will check if the tank is Still alive update its energy state and calc how much distance the tank has covered 


The TankController tracks and updates the energy of its object in the following functions
```csharp

    internal void RechargeEnergy()
    {
        energy = Mathf.Min(energy + settings.energyRecharge, settings.maxEnergy);
    }

    private void UpdateEnergy() {
        energy -= settings.energyUsage * Time.fixedDeltaTime;
        // Set the slider's value appropriately.
        slider.value = energy;//
    }

```
In case the Tank has hit a PowerUp the RechargeEnergy function will be updated 
Every FixedUpdate the energyUsage described in the TankSettings will be subtracted from the energy until eventually 
energy < settings.minEnergy will return true and the Tank will die

The TankSettings class allows easy control of the tanks configuration and can be set using 
the following function

```csharp
    public void ConfigSetup(TankSettings ts)
    {
        settings = ts;
        motor.Setup(settings);
        GetComponent<SphereCollider>().radius = settings.triggerRadius;
    }
```

You can control the following fields 

```csharp
public class TankSettings
{
    [HeaderAttribute("Speed")]
    public float maxSpeed = 12f;      // How fast the tank moves forward and back.
    public float turnSpeed = 180f;    // How fast the tank turns in degrees per second.

    [HeaderAttribute("Energy")]
    public float energyUsage = 0.05f; // Amount of energy used every FixedUpdate
    public float energyRecharge = 1f; // Amount of energy recharged when hitting a powerUp

    public float minEnergy = -1f; // Minimal energy amount - beyond this the tank is considered dead
    public float maxEnergy = 1f;  // Maximum energy a tank can hold 

    [HeaderAttribute("Trigger")]
    public float triggerRadius = 1f; //The size of the trigger around the tank 
}
```

In addition to the basic control operations the TankController has the following function
 
 ```csharp
   public void OnEpisodeBegin(TankSettings tankSettings)
    {
        if (tankSettings != null)
            ConfigSetup(tankSettings);

        dead = false;
        energy = settings.maxEnergy;
        slider.value = energy;
        totalDistance = 0f;
        lastPosition = Vector3.zero;
        ResetColor();

        motor.Reset();

        gameObject.SetActive(true);
    }

    public void OnEpisodeEnd()
    {
        Die();
    }
```

Those of you familiar with the MLAgents package will recognize the name OnEpisodeBegin
I will explain this function later on when explaining the TankAgent class but in our case this function simply resets the state of the tank so it can start from a given state it accepts a TankSettings object that allows the caller to control the settings if it wants too (the paramater can be null and then it will simply use the previous settings) revives the tank and activates the object (incase we have deactivated it)

It is worth pointing out the the TankController tracks a paramater totalDistance for each episode  and allows access to information suzh as velocity and motor input fields - these are exposed inorder to allow rewards assigment to the Neural Network and will be discussed later on
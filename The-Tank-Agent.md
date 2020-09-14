# Agents and what their about

Before diving into the TankAgent class lets take a few minutes to review what a agent looks like in unity when using the MLAGents package.

As Explained a Agent is a object that can train or infer from a neural network and interact eith its enviroment accordingly 

## BehaviourParamters
All agents will have the BehaviourParamters component attached to their GameObject 

![](rrrr)

Setting up a Agent is extremly simple and so lets go over the different options we have 

* Behaviour Name - The name of the behaviour you are about to train - The MLAgents uses a config file for configuring the NeuralNetwork and the name should coincide with the Behaviour name in this file. If it can not find it in the yaml file it will use default values - We will discuss this more whe nwe discuss this configuration file

* Vector Observations - Neural Network input data. Called Observations to refference this is how a Agent encodes the enviroment into the neural network this may be a bit missleading - As we saw a n/eural network can be see as a mathimatical function that recevieves input and produces a output - the Observations are the input into this function - The Neural networks currently emplyed by unity demand a constant amount of input (in this case 4 floats)  if the input supplied is smaller it will pad the input with zeroes if it is larger it will cut the input - changin this value will demand retraining of the model.
Picking what we send as Observations is one of the most critical decisions we must make when constructing a MLAgent - the more data we send the more complex the input of the function will be and the longer it will take to learn if at all however if we do not send enough data the Agent may not have all the data needed to produce a sutiable output - in addition it is very important not to send missleading data as this may work in the case we are training but be irrelevant in other cases
We will discuss this further when we inspect the Tanks Agents code 

* Stacked Vectors - allows a type of memory as this will resend the last x Observations insted of only sending the current one 
It can be used to allow the neural network to respond to things like motion if we send the location of the last 4 observations the motion vector can be achievied - we will not be using this in this tutorial and will keep it at 1 

* Vector Actions - this controls the output of the Neural network 
we can choose between Continuos - in which case we will get a float[Space Size] array as the output of the fucntion where all  floats will be in the range of [-1, 1]
or we can choose the Discrete option ![](blabal)
in this case we will receive a float[Branches Size] array where each float is a whole number between 0 and the Branch X Size
Using discrete actions has many advantages and we will discuss one of its main advantages in the agents code however unfortunatly Unity does not allow mixing both contiuos and Discrete actions so you will have to pick one method for all of the input variables [A solution for this would be split brains, this is explored on the main branch of this git and is not in the scope of this tutorial]

* Model - A Already traind Model to use as inference 
* Inference Device - CPU/GPU - GPU will run the inference model on the GPU of your computer speeding the procces up- Setting this up is much more complicated and we will simply use the CPU option that is more than adiquate for our purposes 

* Behaviour Type ![](fdfsfd)
1. Default - If run in training mode the agent will be fed from a training neural network - in other case the agent will respond to ethier user input or use the inference model if supplied 
2. Heuristic Only - The Agent will repons only to direct user input fed through the Heuristic function explaind later on - No Training will be done
3. Inference Only - The Agent will run in inference mode and work autonimisly - you must supply a model in this case  - No Training will be done

* TeamId - Allows teams and self play - not covered in this tutorial
* Use Child Sensors - wether to use sensors attached to child objects or not 


## The Agent
Every BehaviourType must have a agent componenet attached 
It holds one paramter max steps and should implement the following functions 
```csharp
 public override void Initialize()
    {

    }

    public override void OnEpisodeBegin()
    {
    }

    public override void CollectObservations(VectorSensor sensor)
    {
    }

    public override void OnActionReceived(float[] vectorAction)
    {
    }

    public override void Heuristic(float[] actionsOut)
    {
    }


    public override void CollectDiscreteActionMasks(DiscreteActionMasker actionMasker)
    {
    }
```

Hopefully by now some of these function names are starting to make sense but it is time to start really understanding the way agents work 

## Episodes and Steps 

### Steps
The MLAgent cycle is called a step - each step the agent can make observations about the envoriment around him - and send them to the neural network 
It can then request actions preform those actions and if needed adjust the rating (score) of the neural network 

however the agent does not have to do all this every step a agent can decide only to run through its cycle when it is its turn in a multiplayer game as it has no reason to send information and gather actions if it can no make them 

controlling this cycle can be done using functions exposed through the Agent class such as 

```csharp
public void RequestDecision ();
public void RequestAction ();
```

The package has a component that helps out with this synchronization called DecisionRequester
and by attaching it to you object you can set the following 
```csharp
[Tooltip ("The frequency with which the agent requests a decision. A DecisionPeriod of 5 means that the Agent will request a decision every 5 Academy steps.")]
	public int DecisionPeriod = 5;

	[Tooltip ("Indicates whether or not the agent will take an action during the Academy steps where it does not request a decision. Has no effect when DecisionPeriod is set to 1.")]
	public bool TakeActionsBetweenDecisions = true;
```

In many cases such as our case this is the easieast way to controll the flow of steps 

### Episodes 
Agents need to learn and they learn by making mistakes and adjusting their neural network 
A agent can not learn using steps as it is unlikly any information can be gathered from a single step 
for this we have episodes
Episodes can be viewed as a gameplay - the agent plays a game and then evaluates its outcome with other games it played 
once it has played enough games it can start choosing the better results and adjusting its game play accordingly 

A Episode ends when the EndEpisode is called - this can happen by eethier calling this function directly from you code or reaching the MaxSteps set for the agent 

## The TankDriverAgent class

```csharp
     public override void Initialize()
    {
        area = GetComponentInParent<TanksAreaBase> (); - get the area component will be explained when in the enviroment page
        tank = GetComponent<TankController>(); - grab the tank controller 
    }
```

```csharp
 public override void OnEpisodeBegin()
    {
        Debug.Log("OnEpisodeBegin");

        //handle the last episodes stats ///EndEpisode will not always get called such as in a case that we reached max steps 
        if (stats != null)
            SendStats(); // We will explain the stats in the tensorboard page
        reward = 0f; // used for local debuging so we can track the score - this can be achived in different ways 
        if (area.GetDriverRewards() != null) // make sure our reward structure is intialized 
            driverRewards = area.GetDriverRewards(); // rewards are subscribed from the area to allow us to correspond with enviroment changes 
        area.ResetAgent(this.gameObject); // reset the agents position in the area 

        tank.OnEpisodeBegin(area.GetTankSettings()); // call the tankController OnEpisodeBegin to intialize the tank settings 
        stats = new TankDriverStats(Academy.Instance.StatsRecorder); // intitalize the stats used for tensorboard tracking 

        dead = false;
    }
```
> You can notice that we reset the position of the tank each time this is to make sure we do not fall into overfitting and will be explained when we review the enviroment 

```csharp
    public override void Heuristic(float[] actionsOut)
    {
        actionsOut[0] = Input.GetAxis(movementAxisName);
        actionsOut[1] = Input.GetAxis(turnAxisName);
    }
```
The heuristic function is a way to retreive input for the neuralNetwork directly from the user 
In this case we use the W,S keys for the vertical move and the A,D keys for the Horizontal change 
these values will be fed into the OnActionReceived function

This function is usually not used when training but allows us to debug our code as well s create samples for the NeuralNetwork to learn form 
```csharp
 public override void OnActionReceived(float[] vectorAction)
    {
        if (dead)
            return;
        tank.OnActionReceived(vectorAction[0], vectorAction[1]);
    }
```
When ever we receive a action we send it to the tankController - it will then be sent to the motor and the tank will move accordingly 

```csharp
    public override void CollectObservations(VectorSensor sensor)
    {
        Vector3 invVel = this.transform.InverseTransformVector(tank.GetVelocity()); 
        sensor.AddObservation(invVel); // vec 3 floats
        sensor.AddObservation(tank.energy); // 1 float

        HandleDriverRewards(); // call the reward function to grade the neural network

    }
```
In this instance I have decided to send 4 floats as input into the NeuralNetwork 
We send our velocity (inverse according to our transform)
And our energy 
This is enough to train our agent however changing the information here by adding information will allow the agent to know more about the enviroment and maybe make better decisions 

> This is not all the input sent to the NeuralNetWork  if we only sent this information the tank would be blind as we sent no information about the enviroment - more information will be sent using the 3DRaySensor explained later on 


```csharp
 public void PostReward(float r)
    {
        reward += r;
        AddReward(r);
    }

 private void HandleDriverRewards()
    {
      
        //time
        PostReward(driverRewards.timeRewardFactor * Time.fixedDeltaTime);

        //Energy
        PostReward(tank.energy * driverRewards.energyRewardFactor * Time.fixedDeltaTime);

        //Angle change
        float aAng = Mathf.Abs(tank.GetTurnInput());
        if (aAng > 10f)
            PostReward(driverRewards.turnRewardFactor * (aAng / 180f) * Time.fixedDeltaTime);

        //Speed
        if (tank.GetSpeed() > 0)
           PostReward(driverRewards.forwardRewardFactor * tank.GetSpeed() * Time.fixedDeltaTime);

        //Distance
        PostReward(driverRewards.distRewardFactor * tank.GetSpeed() * Time.fixedDeltaTime);

    }
 public void OnCollisionStay(Collision collision)
    {
        if (collision.collider.gameObject.tag == "wall")
        {
            PostReward(driverRewards.collisionReward * Time.fixedDeltaTime);
        }
    }

    public void OnEnergyRecharge()
    {
        tank.RechargeEnergy();
        stats.powerUps++;
        PostReward(driverRewards.powerUpReward);
    }
```

The rewards grade the neuralnetwork by giving it a positive or negetive reward 
The purpose of this Tutorial is to create a dynamic structure we can test with different rewards and so I encapsulated the rewards into the reward class 

```csharp
public class TankDriverRewards
{
    public float collisionReward = -0.1f;
    public float turnRewardFactor = -0.2f;
    public float forwardRewardFactor = 0.5f;
    public float distRewardFactor = 0.01f;
    public float timeRewardFactor = 0.005f;
    public float energyRewardFactor = 1f;
    public float powerUpReward = 1f;
    public float winReward = 1f;
}
```
you can try different types of rewards and assign different rewards values to these rewards 
In general I have named rewards that will be multiplied by a Time.fixedDeltaTime as XXXRewardFactor and self standing rewards  as XXXReward
when we discuss the results and tweaking of this project we will dive into what he rewards maydo to our agents training 
for now it is enough to understand that these rewards will propegate to the neuralnetwork and grade our results 

Some of the rewards are given every time we are called from CollectObservations through the HandleRewards function
Others are distributed as needed through OnCollisionStay and  OnEnergyRecharge 


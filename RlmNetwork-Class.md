## class RlmNetwork ##

- Controls Network Creation and RLM objects training state.

---

# Constructor #


    RlmNetwork(IRlmRneuronProcessor gpu = null)


- default constructor, creates “RyskampNeuralNetworks” database
- accepts IRlmRneuronProcessor parameter
    - the IRlmRneuronProcessor is an interface to be used for gpu classes.
    - Built in on the code is the RlmAleaGpu

<br>

    RlmNetwork(IRlmDbData rlmDbData, bool persistData = true, IRlmRneuronProcessor gpu = null)

- accepts IRlmDbData parameter and persistData Boolean to determine if data
will be saved.
- IRlmDbData is an interface used by your DB Provider. When making your own class for your BD Provider, you will need to inherit an implementation of the IRlmDbData, which is the BaseRlmDbData
    - We already have a few built in Implementations for usual DB Providers like:
        -   RlmDbDataPostgreSqlServer
        -   RlmDbDataSqlServer

---
# Methods and Properties #
## void NewNetwork ##

- Sets up a new network and sets the network as current network to use in training.

**Syntax:**


    NewNetwork(string name, List<rlm_io> inputs, List<rlm_io> outputs = null)

**string name**

- Your preferred network name
 
**List&lt;rlm_io&gt; inputs**
 
- List of input types for your created network
 
**List&lt;rlm_io&gt; outputs**
 
- List of output types for your created network


## bool LoadNetwork ##



- Loads selected network’s data (input types, output types, training data, network settings) 
from the Database into memory lists.

- Is used as an indicator if there’s a need to 
create a new network.

- Returns true if network is successfully loaded.

Syntax:

    LoadNetwork(string name)

**string name**

- the network you prefer to load

Alternate Syntax:


    LoadNetwork()

- Loads the first network in the database, sorted by ID

## Int64 SessionStart ##

- Sets the state of the session to started

- Returns the Session ID of the current session

- Cannot be used again prior to SessionEnd()

**Syntax:**


    SessionStart()


## void SessionEnd ##
- Halts the current session

- Updates current session’s score and Time Stop Property of the session

**Syntax:**


    SessionEnd(double FinalSessionScore)
**double FinalSessionScore**

- the score of the current session

## void ScoreCycle ##

- Saves cycle information to database and updates with the score

**Syntax:**


    ScoreCycle(int64 CycleID, double CycleScore)
**int64 CycleID**

- Unique identifier of the Cycle

**double CycleScore**

- Score the engine attained this cycle

## void ResetRandomizationCounter ##
- resets the randomization of the RLM back to the original start randomness after each training set.

## int NumSessions ##
- The set number of sessions

## int StartRandomness ##
- The starting percentage of randomness to be used by the engine

## int EndRandomness ##
- The last percentage of randomness where the engine halts

## double MaxLinearBracket ##
- Maximum value set for the range of Linear Type Training

## double MinLinearBracket ##
- Minimum value set for the range of Linear Type Training

## void TrainingDone ##
- Notifies the RLM that the current training/prediction sessions are finished and you will no longer use the RLM Network instance. 

- Also, it allows the DataPersistence events to work properly so this must be called at the very end.

## void SetDataPersistenceProgressInterval ##
- Changes the interval time that the DataPersistenceProgress event is triggered. Default time is 1000ms (1 second)

**Syntax:**

    network.SetDataPersistenceProgressInterval(int milliseconds);


- milliseconds is the amount of time you set the progress interval that the event is triggered


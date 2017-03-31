## class RlmCycles ##
- handles processing of training data

# Methods and Properties #

## RlmCyclecompleteArgs RunCycle ##
- starts training

**Syntax:**


    RlmCyclecompleteArgs RunCycle(RlmNetwork rnnNet, int64 sessionID, List<RlmIOWithValue> input_values, bool Learn, List< RlmIOWithValue> output_values = null, double cyclescore = 0.000, IEnumerable<RlmIdea> ideas = null)

**RlmNetwork rnnNet**

- current network being used

**int64 sessionID**
 
- unique identifier for the session being started

**List<RlmIOWithValue> input_values**

- Inputs with stored values

**bool Learn**

- Indicator that if true, will start training, if false, will run prediction

**List< RlmIOWithValue> output_values**

- Outputs with stored values

**double cyclescore**

- Score of the current cycle

**IEnumerable<RlmIdea> ideas**

- Gives bias to the RLM on what to output

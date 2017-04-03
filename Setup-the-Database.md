Now that you’re done [setting up the references](https://github.com/useaible/RyskampLearningMachine/wiki/Setting-Up-References) we will need to start coding.

The first item that needs to be setup is the network object, in which the [rlm_network](https://github.com/useaible/RyskampLearningMachine/wiki/RlmNetwork-Class) class is used. This class controls the network creation as well as the RLM Objects training state.

If setting up with no database yet, you could use a default constructor which will automatically create a **“RyskampNeuralNetworks”** database.


    var rlmNet = new RlmNetwork();

Above shows us setting up a new network object named rlmNet. This will then create an **“RyskampNeuralNetworks”** database which will be tied to the created network.

If you already have a database setup, you can instead use the constructor with the database name string parameter.
 

    var rlmNet = new RlmNetwork("MyDatabaseName");

This will create a new a new network object and with it, the new database with the name **MyDatabaseName**.

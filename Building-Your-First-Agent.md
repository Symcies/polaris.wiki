In this tutorial, we will go over how to make a POLARIS simulation from scratch.

Begin by opening the Visual Studio solution produced at [Getting Started](https://github.com/anl-tracc/polaris/wiki/Getting Started)

Next, under the "apps" filter - go to the Test_Application and open Test.cpp, you should see the following

```cpp
#include "Core\Core.h"

using namespace polaris;

struct MasterType
{
};

int main()
{
}
```

So, what we intend to accomplish is to create 2 simple agents which says their name and the current iteration.

The first step is to define the agent like so:

```cpp
using namespace polaris;

// you can also just use the macro "implementation" before struct to get the same behavior
template<typename MasterType,typename InheritanceList = NULLTYPELIST>
struct Agent : public Polaris_Component<MasterType,INHERIT(Agent),Execution_Object>
{

};

struct MasterType
{
};

int main()
{
}
```

There are already some unconventional things which we will cover briefly:
* MasterType is a directory of sorts which gives all Polaris Components to all other Polaris Components at compile time
* In order to get the event scheduling mechanisms, you need to inherit from Polaris_Component
* Polaris_Component is a template class which wants to know:
 * What the MasterType is
 * Polaris objects know their full identity at compile time, this is tracked in the type "InheritanceList" and communicated to the Polaris_Component by using the **INHERIT()** macro
 * What type of POLARIS object, in this case an Execution_Object because we want it to have event scheduling

So, the next step is to add our behavior

```cpp
#include "Core\Core.h"

using namespace polaris;

template<typename MasterType,typename InheritanceList = NULLTYPELIST>
struct Agent : public Polaris_Component<MasterType,INHERIT(Agent),Execution_Object>
{
	// you can also use declare_event(EVENT_NAME) if you forget the signature
	static void Talk(Agent* _this,Event_Response& response)
	{
		cout << "My name is: " << _name << " the current iteration is: " << iteration() << endl;

		response.next._iteration = iteration() + 1;
		response.next._sub_iteration = 0;
	}

	void Setup(string& name)
	{
		_name = name;

		Load_Event(&Talk,0,0);
	}

	// we prefer member variables to be prefixed with an underscore
	string _name;
};

struct MasterType
{
};

int main()
{

}
```

Here we have a setup method and an event function. All events use the same signature - they return void and take as parameters pointer to the class and a reference to the specialized structure Event_Response.

The setup function loads the event into the execution engine and specifies the first iteration and sub-iteration it will be executed. Polaris commonly uses iteration to denote a clock ticking and sub-iteration to differentiate the different events which may occur during that clock tick. In this case the agent will go on the first iteration and the first sub-iteration (0,0).

Our event function does what we said we wanted it to do, the person will say their name and what the current iteration is. The iteration is one of several global variables available, accessible through getter functions.

The primary way for an agent to schedule themselves for the future is through the use of the Event_Response structure. This structure is set to go next at iteration = iteration()+1 and sub_iteration = sub_iteration().

Now that we have set up our agent, it is time to set up the simulation.

```cpp
#include "Core\Core.h"

using namespace polaris;

template<typename MasterType,typename InheritanceList = NULLTYPELIST>
struct Agent : public Polaris_Component<MasterType,INHERIT(Agent),Execution_Object>
{
	// you can also use declare_event(EVENT_NAME) if you forget the signature
	static void Talk(Agent* _this,Event_Response& response)
	{
		cout << "My name is: " << _name << " the current iteration is: " << iteration() << endl;

		response.next._iteration = iteration() + 1;
		response.next._sub_iteration = sub_iteration();
	}

	void Setup(string& name)
	{
		_name = name;

		Load_Event(&Talk,0,0);
	}

	// we prefer member variables to be prefixed with an underscore
	string _name;
};

struct MasterType
{
};

int main()
{
	// Simulation configuration is used to set the run parameters for the program
	Simulation_Configuration cfg;
	// use this to set up a single-threaded run, specifying the number of iterations and threads to use
	cfg.Single_Threaded_Setup(10);
	// initialize the run environment
	INITIALIZE_SIMULATION(cfg);

}
```

Setting up the simulation is fairly straightforward; before the simulation can be set up, Core needs to know a few details. The main relevant ones are how many threads to use and how many iterations to perform. Here we will use a default single threaded configuration which will run for 10 iterations. The configuration information is passed along through the use of the **INITIALIZE_SIMULATION()** macro.

Next, we should make our agents.

```cpp
#include "Core\Core.h"

using namespace polaris;

template<typename MasterType,typename InheritanceList = NULLTYPELIST>
struct Agent : public Polaris_Component<MasterType,INHERIT(Agent),Execution_Object>
{
	// you can also use declare_event(EVENT_NAME) if you forget the signature
	static void Talk(Agent* _this,Event_Response& response)
	{
		cout << "My name is: " << _name << " the current iteration is: " << iteration() << endl;

		response.next._iteration = iteration() + 1;
		response.next._sub_iteration = sub_iteration();
	}

	void Setup(string& name)
	{
		_name = name;

		Load_Event(&Talk,0,0);
	}

	// we prefer member variables to be prefixed with an underscore
	string _name;
};

struct MasterType
{
	typedef Agent<MasterType> agent_type;
};

int main()
{
	// Simulation configuration is used to set the run parameters for the program
	Simulation_Configuration cfg;
	// use this to set up a single-threaded run, specifying the number of iterations and threads to use
	cfg.Single_Threaded_Setup(10);
	// initialize the run environment
	INITIALIZE_SIMULATION(cfg);

	MasterType::agent_type* bob = Allocate< MasterType::agent_type >(1);

	bob->Setup(string("Bob"));

	MasterType::agent_type* sally = Allocate< MasterType::agent_type >(2);
	
	sally->Setup(string("Sally"));
}
```


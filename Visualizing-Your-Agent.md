We will start with the code we used in this tutorial: [Building Your First Agent](https://github.com/anl-tracc/polaris/wiki/Building Your First Agent)

```cpp
#include "Core\Core.h"

using namespace polaris;

template<typename MasterType,typename InheritanceList = NULLTYPELIST>
struct Agent : public Polaris_Component<MasterType,INHERIT(Agent),Execution_Object>
{
	static void Talk(Agent* _this,Event_Response& response)
	{
		cout << "My name is: " << _this->_name << "; the current iteration is: " << iteration() << endl;

		response.next._iteration = iteration() + 1;
		response.next._sub_iteration = sub_iteration();

		if(_this->uuid() == 1)
		{
			Agent* sally = Object_Lookup<Agent>(2);
			cout << "Found: " << sally->_name << endl;
		}
	}

	void Setup(string& name)
	{
		_name = name;

		Load_Event(&Talk,0,0);
	}

	string _name;
};

struct MasterType
{
	typedef Agent<MasterType> agent_type;
};

int main()
{
	Simulation_Configuration cfg;
	cfg.Single_Threaded_Setup(10);
	INITIALIZE_SIMULATION(cfg);

	MT::agent_type* bob = Allocate< MT::agent_type >(1);

	bob->Setup(string("Bob"));

	MT::agent_type* sally = Allocate< MT::agent_type >(2);
	
	sally->Setup(string("Sally"));

	START();

	TERMINATE_SIMULATION();
}
```

Antares uses a layer-based visualization system which groups similar shapes into a single layer. We will start out by making a layer for agents and add the requisite boiler plate code to MasterType define Antares classes. It should be pointed out that there is usually one layer per type rather than one layer per object which is why Antares_Layer was defined as a static member as opposed to a regular one.

```cpp
#include "Antares\Antares.h"

using namespace polaris;

template<typename MasterType,typename InheritanceList = NULLTYPELIST>
struct Agent : public Polaris_Component<MasterType,INHERIT(Agent),Execution_Object>
{
    static void Talk(Agent* _this,Event_Response& response)
    {
        cout << "My name is: " << _this->_name << "; the current iteration is: " << iteration() << endl;

        response.next._iteration = iteration() + 1;
        response.next._sub_iteration = sub_iteration();

        if(_this->uuid() == 1)
        {
            Agent* sally = Object_Lookup<Agent>(2);
            cout << "Found: " << sally->_name << endl;
        }
    }

    void Setup(string& name)
    {
        _name = name;

        Load_Event(&Talk,0,0);
    }

	static void Setup()
	{

	}

    string _name;

	static Antares_Layer<typename MasterType::antares_layer_type>* _agent_layer;
};

template<typename MasterType,typename InheritanceList>
Antares_Layer<typename MasterType::antares_layer_type>* Agent<MasterType,InheritanceList>::_agent_layer;


struct MasterType
{
	// Antares boiler plate code
	typedef Conductor_Implementation<MasterType> conductor_type;
	typedef Control_Panel_Implementation<MasterType> control_panel_type;
	typedef Time_Panel_Implementation<MasterType> time_panel_type;
	typedef Information_Panel_Implementation<MasterType> information_panel_type;
	typedef Canvas_Implementation<MasterType> canvas_type;
	typedef Antares_Layer_Implementation<MasterType> antares_layer_type;
	typedef Layer_Options_Implementation<MasterType> layer_options_type;
	typedef Attributes_Panel_Implementation<MasterType> attributes_panel_type;
	typedef Control_Dialog_Implementation<MasterType> control_dialog_type;
	typedef Information_Page_Implementation<MasterType> information_page_type;
	typedef Splash_Panel_Implementation<MasterType> splash_panel_type;

    typedef Agent<MasterType> agent_type;
};
```

In order to instantiate the layer we need to use a special allocate statement "Allocate_New_Layer". The next step is to let Antares know what sort of layer this is by passing it an Antares_Layer_Configuration object. There are a number of default setups, the simplest to work with is probably: Configure_Dynamic_Points - which will allow the layer to draw points of a single color and size (configurable using the member cfg.head_color and cfg.head_size_value respectively).

```cpp
	static void Setup()
	{
		_agent_layer = Allocate_New_Layer<MT>(string("Agents"));

		Antares_Layer_Configuration cfg;
		cfg.Configure_Dynamic_Points();

		_agent_layer->Initialize<NT>(cfg);
	}
```

Antares expects the developer to push new geometric information at a regular iteration frequency (defined by storage_period and storage_offset). By default, it is expected every iteration so let's update our agent's behavior to tell the layer what their current position is and how to draw them. We will use the pre-set Point_Element structure from Primitives.h to define the agent's position. Next, all points should be run through the Scale_Coordinates function so that Antares can place them on the canvas correctly. Finally, the element is pushed to the layer using Push_Element.

```cpp
    static void Talk(Agent* _this,Event_Response& response)
    {
		Point_Element my_position;

		my_position._point._x = 5;
		my_position._point._y = 5;

		Scale_Coordinates<MT>(my_position);

		_vehicles_layer->Push_Element<Regular_Element>(&my_position);

        cout << "My name is: " << _this->_name << "; the current iteration is: " << iteration() << endl;

        response.next._iteration = iteration() + 1;
        response.next._sub_iteration = sub_iteration();

        if(_this->uuid() == 1)
        {
            Agent* sally = Object_Lookup<Agent>(2);
            cout << "Found: " << sally->_name << endl;
        }
    }
```

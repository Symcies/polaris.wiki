When perusing the existing POLARIS source code, you will likely find a peculiar way of structuring classes which is used throughout the code. We call this the implementation-prototype pattern. Like all the other style guidelines, following this pattern is optional, but we have found it useful and recommend it where appropriate for developing extensible and modular code.

###Layout
A conventional interface looks something like this:

```cpp
struct Agent
{
	virtual void Do_Stuff() = 0;
};

struct Agent_Base : public Agent
{
	virtual void Do_Stuff(){}
};
```

And client code using it might look something like this:

```cpp
void Client_Do_Stuff(Agent* bob)
{
	bob->Do_Stuff();
}
```

A prototype-implementation pair looks like this:

```cpp
template<typename ComponentType>
struct Agent
{
	void Do_Stuff(){ ((ComponentType*)this)->Do_Stuff; }
};

struct Agent_Implementation
{
	void Do_Stuff(){}
};
```

And client code using it might look something like this:

```cpp
void Client_Do_Stuff(Agent<agent_type>* bob)
{
	bob->Do_Stuff();
}
```

The key idea here is that agent_type may be defined far away from where it is used (usually in *MasterType*). It serves as a qualitative identifier for an object type which gets disseminated throughout the code base.

###Analysis

The prototype-implementation pattern is not superior to the traditional abstract interface pattern, it simply accomplishes similar objectives and has different strengths and weaknesses.

####Performance

Each time a virtual functions is called, the processor must do a look up in a virtual table and load the correct function pointer for the class and call that function.

This hurts performance in two ways. The first is direct - looking up a memory location and calling a function pointer is slower than simply calling a function whose location is known. The second is indirect - a major compilation optimization is via inlining function calls; due to the lack of knowledge about which function to call at compile time, virtual functions are not eligible for inlining.

These overheads can be relatively minor with modern CPU caching technologies, however the "fastest possible" code is not obtainable with heavy virtual function use in bottleneck code sections.

The prototype-implementation pattern is able to resolve everything at compile time meaning that no performance overhead is incurred.

####Changing an Underlying Type

The key advantage both virtual and prototype-implementation design bring is that they make code resistant to the underlying type being changed.

In this example, if we wanted to change Agent_Base to Other_Agent_Base the client doesn't need to do anything.

```cpp
struct Agent
{
	virtual void Do_Stuff() = 0;
};

struct Agent_Base : public Agent
{
	virtual void Do_Stuff(){}
};

struct Other_Agent_Base : public Agent
{
	virtual void Do_Stuff(){}
};

void Client_Do_Stuff(Agent* bob)
{
	bob->Do_Stuff();
}


int main()
{
	//Agent_Base bob;
	Other_Agent_Base bob;

	Client_Do_Stuff((Agent*)&bob);
}
```

The prototype-implementation pattern gives a similar advantage by re-writing the global definition of agent_type in MasterType:

```cpp
template<typename ComponentType>
struct Agent
{
	void Do_Stuff(){ ((ComponentType*)this)->Do_Stuff(); }
};

struct Agent_Implementation
{
	void Do_Stuff(){}
};

struct Other_Agent_Implementation
{
	void Do_Stuff(){}
};

struct MasterType
{
	//typedef Agent_Implementation agent_type;
	typedef Other_Agent_Implementation agent_type;
};

void Client_Do_Stuff(Agent<MasterType::agent_type>* bob)
{
	bob->Do_Stuff();
}


int main()
{
	//Agent_Implementation bob;
	Other_Agent_Implementation bob;

	Client_Do_Stuff((Agent<MasterType::agent_type>*)&bob);
}
```

Notice that this is not quite as good as virtual for certain situations and if you wish to have heterogeneous agents, it doesn't directly enable that strategy. However, it is significantly more resilient than simply encapsulating a private member in the public class space.

####Making Different Views

One thing prototypes ARE good for is obtaining different views of an object or applying the same view to many different objects:

```cpp
template<typename ComponentType>
struct Agent_Normal_View
{
	void Do_Stuff(){ ((ComponentType*)this)->Do_Stuff(); }
};

template<typename ComponentType>
struct Agent_Routing_View
{
	void Compute_Route(){ ((ComponentType*)this)->Compute_Route(); }
};

struct Agent_Implementation
{
	void Do_Stuff(){}

	void Compute_Route(){}
};

struct MasterType
{
	typedef Agent_Implementation agent_type;
};

template<typename TargetType>
void Service_Do_Stuff(Agent_Routing_View<TargetType>* bob)
{
	bob->Compute_Route();
}


int main()
{
	Agent_Implementation bob;

	Service_Do_Stuff((Agent_Routing_View<MT::agent_type>*)&bob);
}
```

Notice how by using a subset of the Agent API, the service function is able to communicate what aspects of the agent it wishes to manipulate.

Further, in this next sample notice how the server code does not need to be re-written when it is passed a class which is completely unrelated to agent but fulfills the same objectives:

```cpp
template<typename ComponentType>
struct Agent_Normal_View
{
	void Do_Stuff(){ ((ComponentType*)this)->Do_Stuff(); }
};

template<typename ComponentType>
struct Agent_Routing_View
{
	void Compute_Route(){ ((ComponentType*)this)->Compute_Route(); }
};

struct Agent_Implementation
{
	void Do_Stuff(){}

	void Compute_Route(){}
};

struct GPS_Device
{
	void Compute_Route(){}
};

template<typename AgentType>
void Service_Do_Stuff(Agent_Routing_View<AgentType>* bob)
{
	bob->Compute_Route();
}

struct MasterType
{
	typedef Agent_Implementation agent_type;
	typedef GPS_Device gps_type;
};


int main()
{
	//Agent_Implementation bob;
	//Service_Do_Stuff((Agent_Routing_View<MT::agent_type>*)&bob);

	MT::gps_type robobob;
	Service_Do_Stuff((Agent_Routing_View<MT::gps_type>*)&robobob);
}
```

It may occur to you that having the behavior in this second example can be very dangerous, what if Compute_Route means something different to a GPS than to a person and it is fundamentally incompatible? This is what concept checks are for - please refer to this guide: [Concepts (C++)](Concepts (C++))

####Adding Optional Fields

Another thing this pattern is good at doing is adding optional fields. In an abstract interface all methods are required to have a matching virtual function in whatever the base class is. In a prototype all methods are inherently optional until they are used in the final code.Optional fields are useful for designing high level specifications for classes which may then be flexibly implemented and for allowing similar classes to share the same interface. In this example, the agent can "Do_Stuff", but the GPS cannot - however they are both compatible with the service code.

```cpp
template<typename ComponentType>
struct Router
{
	void Do_Stuff(){ ((ComponentType*)this)->Do_Stuff(); }
	void Compute_Route(){ ((ComponentType*)this)->Compute_Route(); }
};

struct Agent_Implementation
{
	void Do_Stuff(){}

	void Compute_Route(){}
};

struct GPS_Device
{
	void Compute_Route(){}
};

template<typename AgentType>
void Client_Do_Stuff(Router<AgentType>* bob)
{
	//No Compilation Error!
	bob->Compute_Route();
}

struct MasterType
{
	typedef GPS_Device gps_type;
};

int main()
{
	MT::gps_type robobob;
	Client_Do_Stuff((Router<MT::gps_type>*)&robobob);
}
```

###Conclusion

There a number of other reasons why we made heavy use of the prototype-implementation design which may be consulted at: [Advanced Implementation Prototype Design](https://github.com/anl-tracc/polaris/wiki/Advanced-Implementation-Prototype-Design/).
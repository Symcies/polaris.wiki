When perusing the existing POLARIS source code, you will find a peculiar way of defining interfaces which is used throughout the code. We call this the implementation-prototype pattern. Like all the other style guidelines, following this pattern is optional, but we have found it useful and recommend it for developing extensible and modular code without reducing performance.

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

Other classes will likely be given pointers to Agent and the virtual function dispatch will sort out what the correct underlying class is.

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

The key idea here is that agent_type may be defined far away from where it is used (usually in *MasterType*). It serves as a qualitative identifier for an object type.



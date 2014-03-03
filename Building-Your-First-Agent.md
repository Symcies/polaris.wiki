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
 * Polaris objects know their full identity at compile time, this is tracked in the type "InheritanceList" and communicated to the Polaris_Component by using the INHERIT() macro
 * What type of POLARIS object, in this case an Execution_Object because we want it to have event scheduling

So, the next step is to add our behavior



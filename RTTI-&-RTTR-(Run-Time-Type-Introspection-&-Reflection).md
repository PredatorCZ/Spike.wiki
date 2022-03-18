**Headers:** reflector.hpp, reflector_io.hpp, reflector_xml.hpp\
**Unit tests:** reflector_*.inl, test_reflector.cpp

Reflector allows simple class reflection and de/serialization.\
It also allows to fully reflect enumerations.

## *Cannot see diagrams below? Switch to Dark Mode.*

![Reflector Basic Workflow Diagram](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/wiki/PredatorCZ/PreCore/resources/ref_bwd.puml)

![Reflector Relations](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.github.com/wiki/PredatorCZ/PreCore/resources/rf_rel.puml)

**Strengths:**

* Easy RTTI creation with ***REFLECT/MAKE_ENUM*** macros
* Loading/saving RTTI
* Built-in XML/Binary de/serializers
* Can apply other de/serializers with ease.
* Doesn't eat any class space (except ReflectorBase)
* Can have member alias and description in RTTI

**Disadvantages, that shall be fixed:**

* No reflection for heap containers (except std::string)
* No run-time class creation
* No RTTI saving for STL containers (possible, but unsafe) [won't be implemented]
* Method calling (like in RPC)

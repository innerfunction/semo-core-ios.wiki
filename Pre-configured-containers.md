Pre-configured containers (PCCs) are a Pttn based software pattern that is useful for describing software modules as Pttn containers.

A pre-configured container is a class which extends the standard IFContainer class and which encapsulates an internal, preset configuration which describes the module's internal runtime setup. The internal configuration is typically parameterized, with the parameter values being provided by the properties of the container itself.

The setup of a PCC works as follows:
* The PCC is first externally configured through its declared properties.
* The PCC then fully resolves its internal configuration by providing configuration parameter values from its properties.
* The internal configuration is then used to build the components contained by the PCC.
* The PCC contains a set of named components, the same as a standard container; and after configuration, some of these may be mapped to the properties of the PCC if the names match, allowing some of PCC's components to be made available to external components.

PCCs are very useful for building software modules which are composed of multiple sub-components. The module's configurable options are defined via the properties declared on its container. The module's components are fully encapsulated within the module container, but selected components can be made publicly accessible by being mapped to properties of the container. A module container is itself a component that can be instantiated and used from within another container.
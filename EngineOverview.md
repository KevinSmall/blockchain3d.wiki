# Engine Overview
At the very highest level, the application is constructed like this. The green-blue ticks show systems that are built:

![](./images/b3d-feature-overview.png)

Going a bit deeper into how the Unity app is structured, there are three distinct layers:

![](./images/b3d-feature-detail.png)

From the bottom up:

# Adaptor Layer
The adaptor layer is what communicates with the external world. It requests data from whatever data source is suitable for it. Data sources could be files, web APIs, local applications, whatever we can code for to provide data. The adaptor's job is to manage the data requests and convert the data into a common format called the **common data model**.

The adaptor layer is stateless, it doesn't cache anything and keeps no record of what data it has dealt with in the past. Each request it receives is treated as a new independent thing that it will blindly fulfil.

An adaptor belongs to a **family** which is the broadest grouping of data types. A family can be Bitcoin, Ethereum, Twitter etc. An adaptor is also linked to a **data provider** which is the data source. You can think of an adaptor as being defined by a combination of a family (which defines the data structures) and a data provider (which provides the data).

For example, look at these adaptors in the folder `Assets\B3d\Engine\Adaptors\Scripts`:

| Adaptor Name | Adaptor Family | Data Provider |
| --- | --- | --- |
| `AdaptorBtcDotInfo.cs` | Btc | blockchain.info |
| `AdaptorBtcOfflineFiles.cs` | Btc | Files in a Unity resources folder |

`AdaptorBtcDotInfo.cs` Implementation for Btc (family) that gets its data from blockchain.info (data provider)
`AdaptorBtcOfflineFiles.cs` Implementation for Btc (family) that gets its data from files in a Unity resources folder (data provider)

/type (or perhaps family) + a data provider (see terminology below). Adpators are easy to unplug and plug in a new one. Adaptors dont need to fulfill a whole request in one go, they can send multiple graph fragments to the cdm, it is the cdm that decides if/when a request is finally fulfilled.

NB: The design assumes in future multiple people using it together, multiplayer is possible. This is why adaptor calls that are made to check existence of a tx return data to the _caller_ in a callback (because this is a caller specific request) but adaptor calls to get data (into the world) dont return data to the caller, the data is pushed to the Cdm - because the Cdm then pushes the data into the (shared) world.

## Common Data Model (Cdm)
Cdm is the Common Data MOdel, our **modelled truth** (eg in Btc a txinput/txoutput pair is merged into a single txmixed - the rationale for doing this instead of keeping them as 2 separate edges is a) because it is more physics enginr friendly, and b) because they give us special info about an address getting change, and c) because then we have a global rule of 1 edge between nodes which sounds a handy rue for future)). It is generic, and handles any adaptor. It handles paging and caching.  It holds entire graph pool that we've received so far. It does not know world state, but it does know what it sent into the world view(s).  It sends our graph fragments as events, any listener can consume them.  Does the import/export of GraphML of the cdm pool (that has been sent ot the world).
To extend Cdm to support more types/familys, add derived classes CdmGraphxxx, CdmNodexxx, CdmEdgexxx. Edge and Nodes hold data, CdmGraph holds logic. Then offer this new option in CdmCore public Family Family = Family.Btc and edit CdmCore.Awake().

 in its entirety (or more, any excess is cached by the cdm)

NB: the Cdm holds its data (nodes and edges) in a GraphML like format in its CdmPool (type CdmGraph). Graph fragments are passed around (also of type CdmGraph) as classes not structs, so when eg a graph fragment is passed to the frontend, changing it in the frontend will affect the pool. This could change. Can I make attributes of CdmGraph read-only?
NB: Cdm typing (be it Btc, Eth) is handled by the Adaptors pushing in the appropriate subclassed objects *Btc, *Eth etc.  The CdmCore types its pool in a call .CreateNewGraph() that looks at the inspector value Family to type pool correctly - the Adaptors feeding data must match this type!!! Note CdmGraph is abstract, so won't be accidentally instatiated anyway.

## Frontend Layer
The frontend is a visualisation of the **modelled truth** contained in the Cdm.
Inside frontend         // TODO URHERE sort out GraphFactory 
         // FrontEndController uses string nodeid edgeid
         // GraphFactory uses strings in interface, gameobjects internally, it retains index of id/gameobject 
         // GraphFactory does the check for existence
         // TODO Graphfactory to do refresh (overwrite non blank values)
The frontend does not need to care about Btc edge merging, this is done by the Cdm. The frontend could have an edge arrive again with more info, but no merging or swapping around is needed.
 
// Terminology
nodes (can be any type, for all possible implementations)
edges (was called links, dont use anymore)



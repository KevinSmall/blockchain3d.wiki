## Contents
- [Engine Overview](#engine-overview)
- [Adaptor Layer](#adaptor-layer)
  - [Implementation](#implementation)
- [Common Data Model (Cdm)](#common-data-model-cdm)
  - [Implementation](#implementation-1)
- [Frontend Layer](#frontend-layer)
  - [Implementation](#implementation-2)
- [Other Characteristics](#other-characteristics)

# Engine Overview

The engine is split into three distinct layers: the **adaptor layer**, the **common data model** and the **frontend layer**.

![](./images/b3d-feature-detail2.png)

In the diagram above, the upper part (the `GraphFactory`) is scene-specific. This is also where the physics engine currently resides. The physics engine is not shown in the diagram, and it is not part of the engine yet (it is available in the demo scene called `world`). The lower part of the diagram is all provided by the engine in prefab `B3dEngineAllInOne`. Requests for graph data flow from left to right, and the graph data itself flows from right to left.

Now let's look at each layer in more detail. To follow the implementation of these in Unity, open the prefab `B3dEngineAllInOne` from folder `Assets\B3d\Assets\Prefabs`. Let's start by looking at the Adaptor Layer.

# Adaptor Layer
The adaptor layer is what communicates with the external world. It requests data from a data source. Data sources could be files, web APIs, local applications, whatever we can code for to provide data. The adaptor's job is to manage the data requests and convert the data into a common format called the **common data model**.

The adaptor layer is stateless, it doesn't cache anything and keeps no record of what data it has dealt with in the past. Each request it receives is treated as a new independent thing that it will blindly fulfil.

An adaptor belongs to a **family** which is the broadest grouping of data types. A family can be Bitcoin, Ethereum, Twitter etc. An adaptor is also linked to a **data provider** which is the data source. You can think of an adaptor as being defined by a combination of a family (which defines the data structures) and a data provider (which provides the data).

For example, look at these adaptors in the folder `Assets\B3d\Engine\Adaptors\Scripts`:

| Adaptor Name | Adaptor Family | Data Provider |
| --- | --- | --- |
| `AdaptorBtcDotInfo.cs` | Btc | blockchain.info |
| `AdaptorBtcOfflineFiles.cs` | Btc | Files in a Unity resources folder |

These adaptors provide bitcoin data from different data sources. One is online data sourced from blockchain.info, the other is offline data sourced from the Unity resources folder `Assets/B3d/Engine/Adaptors/Resources/`.

Let's look at the implementation of the adaptor layer.

## Implementation

Look at these components on the `B3dEngineAllInOne` prefab.

![](./images/unity_prefab_adaptor.png)

The AdaptorSelector wraps many adaptors, allowing easy switching from one adaptor to another (via script calls to `AdaptorSelector.SetChosenAdaptor()`, or via the dropdown list in inspector). Only one adaptor can be active at a time.

# Common Data Model (Cdm)
The Common Data Model, or **Cdm** is our **modelled truth**. The disparate formats of the various data sources are standardised and stored in a common data format based on [GraphML](http://graphml.graphdrawing.org/). The Cdm is generic and handles any adaptor from any family. The Cdm handles paging and caching. It holds the entire graph pool that we've received so far. It does not know what the "world state" is in the frontend layer. It sends out graph fragments as C# events and any listener can consume them.  

The Cdm is implemented with a small class hierarchy that allows for core functionality and family-specific functionality, see the [Other Characteristics](#other-characteristics) section later.

## Implementation

![](./images/unity_prefab_cdm.png)

In the inspector, the Cdm expects a reference to the game object containing the adaptor selector.

# Frontend Layer
The frontend is a visualisation of the **modelled truth** contained in the Cdm. The bulk of the Unity scene will constitute the frontend layer. All the pretty visuals and the physics engine are here. 

## Implementation

![](./images/unity_prefab_fe.png)

In the inspector, the frontend expects a reference to the Cdm being used, and a graph factory.

# Other Characteristics
Some of the characteristics of each layer are summarised in the table below:

| Layer | Frontend Layer | Common Data Model (Cdm) | Adaptor Layer |
| --- | --- | --- | --- |
| Family | Normally family specific, but doesn’t have to be. Casts the CdmNode and CdmEdge data from the Cdm to the desired family. The family must match the family of the adaptor being used.	| Independent of family. Operates on the base classes CdmGraph, CdmNode and CdmEdge. Any family-specific logic is handled by derived classes overriding methods. | Family specific. Operates on the CdmGraph*, CdmNode* and CdmEdge* derived classes. Eg a BTC bitcoin adaptor will use CdmGraphBtc, CdmNodeBtc, CdmEdgeBtc. |
| Caching | Not applicable.	| Yes. Requests for data will come from the cache here before asking adaptors. | No. Caching only happens in the Cdm. |
| Inspector Fields Available | The **Cdm** to use to send requests to, and to listen to events from. A **GraphFactory** that implements interface IGraphFactory. | The **Adaptor** to use to send requests to. | The **Cdm** to use to send graph data to. 	**Adaptor** specific fields, eg API keys, URLs. |

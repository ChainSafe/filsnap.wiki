Welcome to Filecoin snap wiki!


##### Contents  

* [Architecture](#architecture)  
* [Integration](#integration)
* [API Documentation](https://github.com/NodeFactoryIo/filecoin-metamask-snap/wiki/API-Documentation)

## Architecture

Filecoin Metamask snap is installed using [metamask-filecoin-adapter](https://www.npmjs.com/). Ussage flow is represented in the diagram below and described in more details inside [integration steps](#integration).

[[/images/metamask-filecoin-snap.png|Arhitecture overview]]

## Integration

### Prerequisites

- Add [metamask-filecoin-adapter](https://www.npmjs.com/) package to your project.

`npm i @nodefactory/metamask-filecoin-adapter`

- [_Optional_] Add [types for the adapter](https://www.npmjs.com/) to your project in case you will interact with snap specific API.

`npm i @nodefactory/metamask-filecoin-types`

---

### Integration steps

1) **Install snap**

2) **Invoke Filecoin Snap API**
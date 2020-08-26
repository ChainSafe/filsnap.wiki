Welcome to Filecoin snap wiki!

Filecoin [snap (plugin)](https://github.com/MetaMask/metamask-snaps-beta/wiki) enables [Filecoin network](https://filecoin.io/) inside Metamask and by doing this provides DAPPs easy integration.

> Wiki covers snap architecture and integration steps, as well as detailed API documentation.

##### Contents  

* [Architecture](#architecture)  
* [Integration](#integration)
* [API Documentation](https://github.com/NodeFactoryIo/filecoin-metamask-snap/wiki/API-Documentation)

## Architecture

Filecoin Metamask snap is installed using [metamask-filecoin-adapter](https://www.npmjs.com/package/@nodefactory/filsnap-adapter). Usage flow is represented in the diagram below and described in more details inside [integration steps](#integration).

[[/images/metamask-filecoin-snap.png|Arhitecture overview]]

## Integration

### Prerequisites

- Add [metamask-filecoin-adapter](https://www.npmjs.com/package/@nodefactory/filsnap-adapter) package to your project.

`npm i @nodefactory/metamask-filecoin-adapter`

- [_Optional_] Add [types for the adapter](https://www.npmjs.com/package/@nodefactory/filsnap-types) to your project in case you will interact with snap specific API.

`npm i @nodefactory/metamask-filecoin-types`

---

### Integration steps

1) **Install snap** by calling `enableFilecoinSnap` from `@nodefactory/metamask-filecoin-adapter` package. 

This will prompt the user to:
 - accept the snap installation
 - accept all snap permissions

This function accepts the configuration object for defining network properties, the same as `configure` method from [Filecoin Snap API](https://github.com/NodeFactoryIo/filecoin-metamask-snap/wiki/API-Documentation).
After successful installation, it will return `MetamaskFilecoinSnap` object ([see Architecture overview for details](#architecture)).

2) **Invoke Filecoin Snap API**

`MetamaskFilecoinSnap` object has an exposed method for obtaining API `getFilecoinSnapApi`. For more details about exposed API see [API documentation](https://github.com/NodeFactoryIo/filecoin-metamask-snap/wiki/API-Documentation).

Welcome to Filecoin snap wiki!

Filecoin snap (plugin) enables [Filecoin network](https://filecoin.io/) inside Metamask and by doing this provides DAPPs easy integration.

> Wiki covers snap architecture and integration steps, as well as detailed API documentation.

##### Contents  

* [Architecture](#architecture)  
* [Integration](#integration)
* [API Documentation](https://github.com/ChainSafe/filsnap/wiki/API-Documentation)

## Architecture

Filecoin Metamask snap is installed using [filsnap-adapter](https://www.npmjs.com/package/@chainsafe/filsnap-adapter). Usage flow is represented in the diagram below and described in more detail inside [integration steps](#integration).

[[/images/metamask-filecoin-snap.png|Arhitecture overview]]

## Integration

### Prerequisites

- Add [filsnap-adapter](https://www.npmjs.com/package/@chainsafe/filsnap-adapter) package to your project.

`npm i @chainsafe/filsnap-adapter`

- [_Optional_] Add [types for the adapter](https://www.npmjs.com/package/@chainsafe/filsnap-types) to your project in case you will interact with snap specific API.

`npm i @chainsafe/filsnap-types`

---

### Integration steps

1) **Install snap** by calling `enableFilecoinSnap` from `@chainsafe/filsnap-adapter` package. 

This will prompt the user to:
 - accept the snap installation
 - accept all snap permissions

This function accepts the configuration object for defining network properties, the same as `configure` method from [Filecoin Snap API](https://github.com/NodeFactoryIo/filecoin-metamask-snap/wiki/API-Documentation).
After successful installation, it will return `MetamaskFilecoinSnap` object ([see Architecture overview for details](#architecture)).

2) **Invoke Filecoin Snap API**

`MetamaskFilecoinSnap` object has an exposed method for obtaining API `getFilecoinSnapApi`. For more details about exposed API see [API documentation](https://github.com/ChainSafe/filsnap/wiki/API-Documentation).

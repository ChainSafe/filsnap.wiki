## Filecoin Snap API

<!--- configure -->
<details>
  <summary>
    <b>configure</b>
  </summary>
  <p></p>

  ```ts
  configure(configuration: Partial<SnapConfig>): Promise<void>;
  ```

  Configures snap for the specific network. It is possible to send custom configuration or select one from a set of predefined configurations by defining specific `network`.

  There are two predefined configurations for _testnet_ `"t"` and for _mainet_ `"f"`. If selecting a predefined configuration only `network` property is required.

  ```ts
  export interface SnapConfig {
    derivationPath: string;
    network: FilecoinNetwork;
    rpc: {
      token: string;
      url: string
    };
    unit?: UnitConfiguration;
  }
  ```

 It is also possible to choose a predefined configuration and only change some specific properties. In the example `SnapConfig` below we selected predefined configuration for _testnet_ network and only changed URL for RPC endpoint (`rpcUrl`), all other properties will be the same as in predefined configuration for _testnet_ network.

  ```ts
  {
    network: "t",
    rpc: {
      token: "",
      url: "test.rpc.url"
    },
  }
  ```

</details>

---

<!--- getPublicKey -->
<details>
  <summary>
    <b>getPublicKey</b>
  </summary>
  <p></p>

  ```ts
  getPublicKey(): Promise<string>
  ```

  Returns the public key for the generated account.

</details>

---

<!--- getAddress -->
<details>
  <summary>
    <b>getAddress</b>
  </summary>
  <p></p>

  ```ts
  getAddress(): Promise<string>
  ```

  Returns address for the generated account.

</details>

---

<!--- getBalance -->
<details>
  <summary>
    <b>getBalance</b>
  </summary>
  <p></p>

  ```ts
  getBalance(): Promise<string>
  ```

  Return balance for the generated account.

</details>

---

<!--- exportPrivateKey -->
<details>
  <summary>
    <b>exportPrivateKey</b>
  </summary>
  <p></p>

  ```ts
  exportPrivateKey(): Promise<string>
  ```

  Return private key for the generated account.

  _This method will invoke Metamask prompt to confirm action_

</details>

---

### Messages

Sending a message is a two-step process (sign message, send message). First, create `SignedMessage` using `signMessage` method then send a signed message using `sendMessage` method. Additionally it is possible to estimate gas parameters with `calculateGasForMessage` method.

<!--- estimateMessageGas -->
<details>
  <summary>
    <b>calculateGasForMessage</b>
  </summary>
  <p></p>

  ```ts
  calculateGasForMessage(message: MessageRequest, maxFee?: string): Promise<MessageGasEstimate>
  ```

  The function accepts message request object and additional optional parameter for maximum allowed fee (if omitted this will be set to 0.1 FIL)

  ```ts
  interface MessageRequest {
    to: string;
    value: string;
    gaslimit?: number;   // leave empty
    gasfeecap?: string;  // leave empty
    gaspremium?: string; // leave empty
    nonce?: number;      // leave empty
  }
  ```

  Returns `MessageGasEstimate` with estimated values for gas parameters for the provided message, see below.
  
  ```ts
  interface MessageGasEstimate {
    gaslimit: number;
    gasfeecap: string;
    gaspremium: string;
    maxfee: string
  }
  ```

</details>

---

<!--- signMessage -->
<details>
  <summary>
    <b>signMessage</b>
  </summary>
  <p></p>

  ```ts
  signMessage(message: MessageRequest): Promise<SignMessageResponse>
  ```

  If gas parameters are left out then they will be filled with estimates (see `estimateMessageGas` function).

  ```ts
  interface MessageRequest {
    to: string;
    value: string;
    gaslimit?: number;
    gasfeecap?: string;
    gaspremium?: string;
    nonce?: number;
  }
  ```

  Returns `SignMessageResponse` with information on sign request status.
  ```ts
  interface SignMessageResponse {
    signedMessage: SignedMessage // signed message if sucesfull, null otherwise
    confirmed: boolean // information if user accepted to sign message
    error: Error // null if everything was sucessfull
  }
  ```

 If signing was successful you can find all message details and generated signature inside `signedMessage` prop, see below.
  
  ```ts
  interface SignedMessage {
    message: Message;
    signature: MessageSignature;
  }

  interface Message {
    to: string;
    from: string;
    nonce: number;
    value: string;
    gasfeecap: string;
    gaspremium: string;
    gaslimit: number;
    method: number;
    params?: string;
  }

  interface MessageSignature {
    data: string;
    type: number;
  }
  ```

</details>

---

<!--- signMessageRaw -->
<details>
  <summary>
    <b>signMessageRaw</b>
  </summary>
  <p></p>

  ```ts
  signMessageRaw(message: string): Promise<SignRawMessageResponse>
  ```

  ```ts
  interface SignRawMessageResponse {
    signature: string
    confirmed: boolean
    error: Error
  }
  ```

</details>

---

<!--- sendMessage -->
<details>
  <summary>
    <b>sendMessage</b>
  </summary>
  <p></p>

  ```ts
  sendMessage(signedMessage: SignedMessage): Promise<MessageStatus>
  ```

  ```ts
  export interface SignedMessage {
    message: Message;
    signature: {
      data: string;
      type: number;
    };
  }
  ```

</details>

---

<!--- getMessages -->
<details>
  <summary>
    <b>getMessages</b>
  </summary>
  <p></p>

  ```ts
  getMessages(): Promise<MessageStatus[]>
  ```
  
  Returns all messages saved inside the snap state (_all messages sent through Filecoin snap_) as `MessageStatus`. 

  ```ts
  interface MessageStatus {
    message: Message;
    cid: string;
  }
  ```
  It holds information about message parameters as `Message` and a unique code identifier for the message or **CID**.

  ```ts
  interface Message {
    to: string;
    from: string;
    nonce: number;
    value: string;
    gasfeecap: string;
    gaspremium: string;
    gaslimit: number;
    method: number;
    params?: string;
  }
  ```

</details>

---

## Filecoin snap API usage examples

#### Send message

```ts
// snap is already installed
const api = await metamaskFilecoinSnap.getFilecoinSnapApi();

const toAddress = "t1wnanhvadbski2fru4l4kry3x2hqq4jobzzic6dq"
const amountAttoFIL = "100000"

const gasEstimate = await api.calculateGasForMessage({
  to: toAddress,
  value: amountAttoFIL,
});

const partialMessage: PartialMessage = {
  to: toAddress,
  value: amountAttoFIL,
  gaslimit: gasEstimate.gaslimit,
  gasfeecap: gasEstimate.gasfeecap,
  gaspremium: gasEstimate.gaspremium,
}

const response: SignMessageResponse = await api.signMessage(partialMessage);
const messageCid = await api.sendMessage(response.signedMessage);

console.log(`Message sent with cid: ${messageCid["/"]}`);
```
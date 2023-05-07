# Proposal: OpNode a Standalone ERC-4337 Open Source Bundler
The following document is a proposal for a standalone [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337) Bundler node. We have carefully considered the motivation behind ERC-4337 and its priorities and have tailored our proposal to meet those requirements. This proposal document outlines our approach, methodology, roadmap for the project, and the expected outcomes and deliverables.

## Abstract
One of the crucial components of the ERC-4337 is bundlers, they are the infrastructure of Account Abstraction. The current ERC-4337 Bundler ecosystem needs bundler diversity and the ability to allow any actor to participate in the bundling process effortlessly. The more bundlers nodes participating in the Bundler network, the more decentralized and censorship-resistant the account abstraction layer can be. 

This proposal outlines the development of an open-source Bundler for ERC-4337. Bundler nodes that participate in the bundling of UserOperation need access to a diverse set of Bundler implementations. Having multiple Bundler options helps to increase the security, stability, and overall health of the account abstraction layer by reducing the risk of a single point of failure.

By taking advantage of the growing ecosystem around ERC-4337 and making an open-source bundler, we can support a decentralized, secure account abstraction layer, thus promoting the adoption of account abstraction for developers and users.

Overall, I am confident that the proposed account abstraction solution has the potential to make a significant impact on the Ethereum ecosystem, and I am excited to play an integral part in this effort. With your support, we can bring this project to life and help drive the continued growth and adoption of Ethereum.


Contributors: [V00D00-child](https://github.com/V00D00-child)
Project road Map: [see details below](##Project-StatusRoadmap-)

**Socials**
- [GitHub](https://github.com/OpNode)
- [Twitter](https://twitter.com/OpNode) 
- [Telegram](https://t.me/+eUGda3KIND4zMjRh)

## Objectives
This proposal aims to develop and deploy a functional ERC-4337 standalone bundler node to promote the adoption of Account Abstraction by making it easier for anyone to participate in the Bundler network. Specifically, the goals of this project include:
1. Developing an open-source ERC-4337 standalone Bundler written in [Typescript](https://www.typescriptlang.org/) distributed using a Docker image. 
2. Provide clear and comprehensive installation and debugging documentation for the Bundler software.
3. Ensure the Bundler software should fully comply with ERC-4337 and fulfill the core responsibilities:
    - Receiving verifying and simulating user operations from smart contract wallets via the alternative public mempool.
    - Manage the reputation of different entities - accounts, factories, paymasters, and signature aggregators.
    - Maintaining alternative public mempool of user operations over a P2P network with other bundlers.
    - Bundle multiple user operations into regular Ethereum transactions and submit them to Flashbot service for execution. Transactions are sent to Flashbot service instead of directly inserted into the public tx pool to avoid front-running.
4. Ensure the Bundler software acts as a standalone node that can be spun up and operated without running Ethereum execution/consensus clients.
5. Ensure that the Bundler software should be compatible with any ETH clients enabling it to fetch information about the accounts and the Ethereum network.
6. Testing the Bundler in real-world scenarios to ensure their functionality, reliability, and security.
7. Encouraging community involvement and collaboration by fostering an open-source development process that enables other developers to contribute to the project, customize the technology, and extend its capabilities.

To measure the success of this project, we will use the following metrics:
1. **Adoption rate**: Track the number of downloads of the Bundler Docker image.
2. **Feedback**: The quality and quantity of feedback from actors using the Bundler software, focusing on key usability, functionality, and documentation areas.
3. **Community involvement**: Track the level of community involvement and collaboration in the development process, including the number of contributions from external developers.
4. **Security**: The absence of critical vulnerabilities in the Bundler.

By achieving these objectives and measuring success through these metrics, we aim to significantly impact the Ethereum ecosystem and help drive its continued growth and adoption.

## Outcomes
Developing and deploying an ERC-4337 bundler will significantly benefit the greater Ethereum ecosystem.

It will simplify interacting with ERC-4337 smart contracts, making it easier for developers and users to adopt and utilize smart contract technology. Facilitating interaction with ERC-4337 will help promote the use of smart contracts accounts, a key goal of the Ethereum project to introduce features like Social Recovery.

Secondly, we will encourage community involvement and collaboration in the development process by providing an open-source bundler. Driving community will enable other developers to contribute to the project, customize the technology, and extend its capabilities, leading to a more vibrant and innovative ecosystem.

## Methodology
We need to develop a comprehensive plan that will enable us to effectively meet the project goals while considering all relevant factors and potential challenges. The following are some key factors that can aid us in the development of this plan:
1. Research the current state of ERC-4337 implementation and smart contract interaction to identify pain points and areas for improvement.
2. Research best practices for ERC-4337 bundler implementations to create a high-quality, user-friendly, and secure product.
3. Research and implement testing methodologies to ensure the functionality, reliability, and security of the bundler, SDK, and dapp.
4. Research and implement documentation and tutorials to make it easier to onboard developers to ERC-4337, customize it to meet their specific needs, and contribute to the open-source project.
5. Implement comprehensive testing methodologies, including unit tests, integration tests, and security audits, to ensure the Bundler's functionality, reliability, and security.
6. Development of clear and comprehensive documentation and tutorials to help onboard developers to get started with the technology, customize it to meet their specific needs, and contribute to the open-source project.
7. Collaboration and community involvement to ensure the success and sustainability of the project, including accepting feedback from the Ethereum community, engaging with developers and users, and getting contributions from the community to improve the technology.

The development process will follow an iterative approach, with regular checkpoints to ensure the project is on track and make necessary adjustments based on feedback from the community and the development team.

Overall, the methodology for achieving the project's objectives will be grounded in best practices for software development, user-centered design, and community-driven development, focusing on delivering a high-quality, secure, and user-friendly ERC-4337 Bundler that benefits the Ethereum ecosystem.

## High-level overview - ERC-4337
See our documentation here: https://opnode.io/docs/learn/erc4337-overview 

### What is ERC-4337
ERC-4337 is a new protocol feature that changes the bottom-layer transaction type; this proposal introduces a higher-layer transaction object called a UserOperation. Users can broadcast signed UserOperation objects into a separate mempool. A decentralized network of actors named `Bundlers` relays their transactions to block builders via a singleton smart contract instance called an `Entrypoint`. ERC-4337 also allows users to have their transaction fees subsidized by application developers and enable users to pay fees with ERC-20 token.

#### UserOperation Type
Users package up the action they want their account to take in an ABI-encoded struct called a UserOperation:

|        **Field**       |  **Type** |                                                             **Description**                                                             |
|:----------------------:|:---------:|:---------------------------------------------------------------------------------------------------------------------------------------:|
| `sender`               | `address` | The account making the operation                                                                                                        |
| `nonce`                | `uint256` | Anti-replay parameter; also used as the salt for first-time account creation                                                            |
| `initCode`             | `bytes`   | The initCode of the account (needed if and only if the account is not yet on-chain and needs to be created)                             |
| `callData`             | `bytes`   | The data to pass to the `sender` during the main execution call                                                                         |
| `callGasLimit`         | `uint256` | The amount of gas to allocate the main execution call                                                                                   |
| `verificationGasLimit` | `uint256` | The amount of gas to allocate for the verification step                                                                                 |
| `preVerificationGas`   | `uint256` | The amount of gas to pay for to compensate the bundler for pre-verification execution and calldata                                      |
| `maxFeePerGas`         | `uint256` | Maximum fee per gas (similar to [EIP-1559](https://eips.ethereum.org/EIPS/eip-1559) `max_fee_per_gas`)                                  |
| `paymasterAndData`     | `bytes`   | Address of paymaster sponsoring the transaction, followed by extra data to send to the paymaster (empty for self-sponsored transaction) |
| `signature`            | `bytes`   | Data passed into the account along with the nonce during the verification step                                                          |

### How does ERC-4337 work
There are five main components to ERC-4337: a `UserOperation`, `Bundler`, `EntryPoint Contract`, `Wallet(Account)`, and `Paymaster Contract`.

1. Wallet(Account)
    - Wallet contract - a contract representing a user smart contract account
    - Wallet Deployer - a contract(singleton) that creates a wallet contract
    - Wallet software - UX client app used to sign and send the UserOperation to the Bundler node.
2. UserOperation - A structure that describes a transaction(new transaction type) sent on a user's behalf. Users send UserOperation objects to a dedicated user operation mempool where Bundlers can listen and create bundle transactions.
    - Like a transaction, it contains sender, to, calldata, maxFeePerGas, maxPriorityFee, signature, and nonce.
    - Unlike a transaction, it contains several other fields.
    - Each account implementation defines the nonce and signature fields rather than defining them at the protocol level.
3. EntryPoint - A singleton smart contract instance that executes bundles of UserOperations as a standard transaction.
4. Bundler - A Bundler is a standalone node that listens to the user operation mempool(alternative mempool) and runs simulations to ensure UserOperations are valid(verify sig/handle gas fee). The Bundler packages multiple valid UserOperations into a regular Ethereum transaction and then sends the transaction to block builders or Flashbot services for execution via the Entrypoint contract handleOps() function.
5. Paymaster - This contract can pay for transactions instead of the wallet itself. Wallet contracts can choose Paymaster to sponsor or pay transactions themselves.


## Bundler High-level Architecture
Github repo: https://github.com/OpNode/opnode-bundler

Modular design is an approach that can greatly improve the software's structure, maintainability, and scalability when designing a software project. This approach involves breaking down a software system into smaller, independent modules or components, each with defined functionality. We will use a Modular design for the Bundler architecture to achieve encapsulated complexity. 

By adopting a Modular design approach, developers can focus on creating individual modules that perform a specific function or task and ensure that each module is loosely coupled and has minimal dependencies on other modules. Having developers focus on creating individual modules can reduce development time and simplify system scaling as new features are introduced, or requirements change.

Modular design can also improve code reuse, as modules can be shared across different applications or projects, saving time and effort. Additionally, using a modular design approach makes it easier to test each module in isolation, reducing the likelihood of introducing bugs or errors into the system.

Overall, Modular design is a powerful tool that can help to create maintainable, scalable, and efficient software projects, making it an essential practice for modern software development.

![standalone erc4337 bundler](https://hackmd.io/_uploads/Hy9Su0z4n.jpg)

1. Dapps allow users to send user operations from ERC-4337 compatible wallets to the ETH RPC API endpoint as JSON-RPC requests.
2. The Bundler node will broadcast received user operations and retrieves other user operations by connection to other bundlers' in the p2p network.
3. The Bundler node connects to an ETH client(execution client) to retrieve information about Ethereum accounts (balances, stake/deposit info, etc.). It will also use the ETH client to simulate user operation by making calls to the debug and trace namespace.
4. The Bundler node will retrieve user operations from the mempool, create bundle transactions, and send them to Flashbots service.
5. The Flashbots service will protect the bundle transaction from front-running and allow block builders to propose to the Ethereum network.

### Modes
OpNode supports out-of-the-box modes catering to various use cases and preferences.

1. **Mempool support**: Determines the visibility of the UserOperations. The private mode will make visible to the Bundler that receives the UserOperation, while the public mode will allow the UserOperation to be propagated through the p2p network of Bundler nodes.
2. **EVM network**: The networks that the Bundler supports.
3. **Block building strategy**: The strategy used by the Bundler to send bundled UseOpersation on-chain while protecting them from front-running.


| Mode    | Mempool support                  | EVM Networks        | Block building strategy                                                    |
|---------|----------------------------------|---------------------|----------------------------------------------------------------------------|
| private | Private mempool of UserOperation | Ethereum and Goerli | Integrates with flashbots to send bundled UserOperations to block builders |
| public  | p2p public mempool               | Ethereum and Goerli | Integrates with flashbots to send bundled UserOperations to block builders |


### Specification
See our documentation here: https://opnode.io/docs/Bundler/rpc-method 

## Project Status/Roadmap :rocket: 
This roadmap provides a comprehensive view of the project's timeline, including the major milestones, deliverables, and deadlines. It is a living document that will be updated regularly to reflect any changes or adjustments to the project plan.

We understand the importance of timely and efficient project delivery and have developed this roadmap with that in mind. Our team has carefully considered all the tasks and activities required for the successful completion of the project and has created a realistic timeline that assumes any potential challenges and risks.

### Stage 1
**Month 1-2**: Research and analyze existing ERC-4337 implementations, finalize the roadmap, and establish the team.

**Deliverables**: A finalized project roadmap, a comprehensive analysis of existing ERC-4337 implementations, and a fully formed project team.

**Status**:
- [x] Finalized roadmap
- [ ] Established team(in progress)
- [ ] Proposal peer review(in progress)
- [x] Contributing guidelines(in progress)
- [x] Socials
    - [x] Telegram(The best way to find a issue to work on): https://t.me/+eUGda3KIND4zMjRh
    - [x] Twitter: https://twitter.com/OpNode


### Stage 2
**Month 3-9**: Develop the ERC-4337 Bundler following best practices. Implement comprehensive testing methodologies, including unit tests, integration tests, e2e tests on test networks, and security audits.

**Deliverables**: A fully functional and tested ERC-4337 Bundler.

**Status**:
- [x] **JsonrpcHttpServer modules**
    - [x] start server
    - [x] stop server
    - [ ] Run preflight checks before starting up server
    - [ ] Register eth method handler
    - [ ] Register debug method handler
    - [ ] Configure logging
- [ ] **Config modules (global singleton class)**
    - [ ] Read config JSON file
    - [ ] Read mnemonic txt for signer wallet
    - [ ] Handle cli input arguments
- [ ] **RPC provider Module (global singleton class)**
    - [ ] Init [rpc provider](https://docs.ethers.org/v5/api/providers/jsonrpc-provider/) using ethers.js to call eth client
    - [ ] Init signer wallet using mnemonic
    - [ ] Init [flashbot provider](https://docs.flashbots.net/flashbots-auction/searchers/quick-start) to send bundle transctions
- [ ] **RPC provider Service**
    - [ ] Get provider from global Blockchain RPC provider Module
    - [ ] Handle all rpc calls(debug/tracr) to eth clients
- [ ] **eth RPC request Handlers**
    - [ ] eth_chainId
    - [ ] eth_supportedEntryPoints
    - [ ] eth_sendUserOperation
    - [ ] eth_estimateUserOperationGas
    - [ ] eth_getUserOperationReceipt
    - [ ] eth_getUserOperationByHash
    - [ ] Health check
    - [ ] Bundler Versioning
- [ ] **debug RPC request Handlers**
- [ ] **Validation module**
    - [ ] User operation simulations
    - [ ] validate UserOperation
- [ ] **MempoolManager module (global singleton class)**
    - [ ] Implementation of an in-memory non-priority queue. To avoid race conditions the enqueuing requests will behave in a [synchronous](https://www.npmjs.com/package/async-mutex) manner
    - [ ] Count mempool length
    - [ ] Add userOperation into the mempool, after validation
    - [ ] Check if there are already too many entries in mempool for a sender
    - [ ] Find item by sender nonce
    - [ ] Find item by hash
    - [ ] Remove userOperation from the mempool
    - [ ] Clear in-memory state of mempool(debugging only)
    - [ ] Dump mempool content(debugging only)
    - [ ] Internal Memory mempool, default configuration
    - [ ] External database mempool, optional configuration (private mode only)
- [ ] **ExecutionManager module**
    - [ ] collect UserOps from mempool into a bundle
    - [ ] Automatically attempt(every `xmins`) to send a bundle - Flashbot integration (autobundling interval declared at program start)
    - [ ] manully send bundle(debugging only, require autobundling to be configured off)
- [ ] **p2p module** (public mode only) [spec](https://github.com/JohnRising/4337-bundler-working-group/blob/p2p-specs/bundler-specs/p2p-interface.md)
- [ ] **CI/CD**
    - [ ] Docker image `v0.1.0`
    - [ ] Github action to build and deploy Docker image to image repo
    - [ ] Github action to automate MR builds
        - [ ] Require passing test
        - [ ] Require passing lint
    - [ ] Add [husky](https://typicode.github.io/husky/#/) with pre-commit lint and test
- [ ] **Deploy Bundler to Goerli**
- [ ] **Pass EIP4337 bundler compatibility tests - https://github.com/eth-infinitism/bundler-spec-tests**
- [ ] **Pass ERC-4337 Bundler API Specification - https://github.com/eth-infinitism/bundler-spec**
- [ ] **Additional enhancements:**
    - [ ] Managed service proposal with cloud Architecture
    - [ ] Support WebSocket transport


### Stage 3
**Month 10-11**: Development of clear and comprehensive documentation and tutorials to make it easier for developers to get started with the technology, customize it to meet their specific needs and contribute to the open-source project.

**Deliverables**: Comprehensive documentation and tutorials.

**Status**:
- [ ] Documentation site built on [Docusaurus](https://docusaurus.io/) (https://opnode.io/docs/intro)
    - [ ] Installation documentation
    - [ ] Set up bundler documentation
    - [ ] Bundler Architecture docs
    - [ ] Blog post
- [ ] Set up tutorial 
    - [ ] YouTube video
    - [ ] Blog post
        - [ ] [Medium](https://medium.com/)

### Stage 4
**Month 12-13**: Collaboration and community involvement to ensure the success and sustainability of the project, including accepting feedback from the Ethereum community, engaging with developers and users, and getting contributions from the community to improve the technology.

**Deliverables**: Active community engagement and contributions from the community to improve the technology.


## Resources

### ERC 4337
- [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337) 
- [Bundlerimplementation Golang](https://docs.stackup.sh/docs/packages/bundler/install)
- [Bundler implementation(Typescript)](https://github.com/eth-infinitism/bundler)
- [Bundler compatibility test spec](https://github.com/eth-infinitism/bundler-spec-tests)
- [High-level architecture(Rust)](https://hackmd.io/@Vid201/aa-bundler-rust) 
- [Bundler infrastructure](https://www.stackup.sh/)

### Ethereum Architecture
- https://ethereum.org/en/developers/docs/evm/
- https://ethereum.org/en/developers/docs/nodes-and-clients/
- https://ethereum.org/en/developers/docs/nodes-and-clients/run-a-node/

### JSON-RPC
- [JSON-RPC API](https://ethereum.org/en/developers/docs/apis/json-rpc/)
- [Infura- Ethereum RPCs, Methods and Calls](https://blog.infura.io/post/ethereum-rpcs-methods)
- [Explained - Remote Procedure Calls (RPC)](https://www.youtube.com/watch?v=QmhTjsOOrlw&t=854s)
- [Issues in RPC & How They're Resolved](https://www.youtube.com/watch?v=jH3RezOHROU)



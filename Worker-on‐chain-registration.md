Before you run a worker node, you need to register it on-chain using our web application. Here are the steps to do this:

1. Go to [https://app.subsquid.io/?testnet](https://app.subsquid.io/?testnet)

2. Connect your EVM wallet (we recommend using Metamask). Use the Primary address you provided in the DeForm application to sign the login message. 
<img width="552" alt="image" src="https://github.com/subsquid/subsquid-network-contracts/assets/13373081/974d02fd-e578-42fc-b7b6-a4a5fd25b691">

3. Go this link [https://app.subsquid.io/profile/workers/add](https://app.subsquid.io/profile/workers/add)
4. You should see a vesting contract owned by your primary wallet and pre-funded with tSQD
<img width="573" alt="image" src="https://github.com/subsquid/subsquid-network-contracts/assets/13373081/fecb644b-5f99-498b-9e0f-07402fcb553a">

5. Fill the form and submit it by signing a transaction. Use the PeerID of the worker you are registering.
6. Repeat the steps 3-5 if you want to run more workers
7. Go to "My Workers" tabs and wait until the status of all registered workers changes to "Active". Since the workers can only be activated at a beginning of an epoch, you may have to wait for a few minutes
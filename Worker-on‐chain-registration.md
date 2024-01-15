Before you run a worker node, you need to register it on-chain using our web application. Here are the steps to do this:

1. Go to https://app.subsquid.io, click "Switch to Network"
<img width="555" alt="image" src="https://github.com/subsquid/subsquid-network-contracts/assets/13373081/f898aad7-bca5-4dc8-b4d9-ed0d7cd0f3bd">

2. Connect the EVM wallet (we recommend using Metamask). Use the Primary address you provided in the DeForm application to sign the log in message. 
<img width="552" alt="image" src="https://github.com/subsquid/subsquid-network-contracts/assets/13373081/974d02fd-e578-42fc-b7b6-a4a5fd25b691">

3. Go to "Profile -> My Workers -> Add worker" ([Link](https://app.subsquid.io/profile/workers/add))
4. You should see a vesting contract owned by your primary wallet pre-funded with tSQD
<img width="573" alt="image" src="https://github.com/subsquid/subsquid-network-contracts/assets/13373081/fecb644b-5f99-498b-9e0f-07402fcb553a">

5. Run your worker and obtain PeerID
6. Fill the form and submit by signing a transaction
7. Repeat the steps 3-6 if you want to run more workers
8. Go to "My Workers" tabs and wait until the status of the registered workers turns to "Active". It may take several minutes (as it can only be activated from the epoch start) 
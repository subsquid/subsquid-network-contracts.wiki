Before you run a worker node, you need to register it on-chain using our web application. Here are the steps to do this:

1. Go to https://app.subsquid.io, click "Switch to Network"
<img width="428" alt="image" src="https://github.com/subsquid/subsquid-network-contracts/assets/13373081/e8bf8c81-9ee1-4af3-b58d-3183aa20a740">

2. Connect the EVM wallet (we recommend using Metamask). Use the Primary address you provided in the DeForm application to sign the log in message. 
<img width="427" alt="image" src="https://github.com/subsquid/subsquid-network-contracts/assets/13373081/023c6363-1db8-4814-be95-718a99957688">

3. Go to "Profile -> My Workers -> Add worker" ([Link](https://app.subsquid.io/profile/workers/add))
5. You should see a vesting contract owned by your primary wallet pre-funded with tSQD
<img width="573" alt="image" src="https://github.com/subsquid/subsquid-network-contracts/assets/13373081/fecb644b-5f99-498b-9e0f-07402fcb553a">

6. Run your worker and obtain PeerID
7. Fill the form and submit by signing a transaction
8. Repeat the steps 4-7 if you want to run more workers
9. Go to "My Workers" tabs and wait until the status of the registered workers turns to "Active". It may take several minutes (as it can only be activated from the epoch start) 
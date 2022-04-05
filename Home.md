Here is a sneak peak at an ideal automation flow (theoretically) with the upcoming update.

claim -> buy -> transfer -> swap (for gas)

I also need to do some testing to make sure everything does what I want it to do.

This update moves all of the main functions to the ContractController class, gives everything an overall more unified implementation, and provides complete/fail states for contract calls.
```ts
import { Env } from '../JsonImporter.js'
import ContractController, { Response } from './ContractController.js'

const claimBuyTransferSwap = async (

	contractController: ContractController,
	to: string,
	claim: boolean = false,
	buy: boolean = false,
	transfer: boolean = false,
	swap: boolean = false

) => {

	let balance = await contractController.getBalance() as Response< number >
	const numberOfNodes = await contractController.getNumberOfNodes() as Response< number >
	const hasClaimed = await contractController.hasClaimed() as Response< boolean >

	console.log( '====================' )
	console.log( `Address: ${ contractController.walletAddress }` )
	console.log( `Balance: ${ balance } CRN` )
	console.log( `Nodes: ${ numberOfNodes }` )

	if ( claim && hasClaimed.complete && hasClaimed.data === false ) {

		console.log( 'Claiming...' )

		if ( ! ( await contractController.claim() ).complete )
			console.log( 'Failed to claim' )

		else {

			balance = await contractController.getBalance() as Response< number >

			console.log( 'Finished claiming' )
			console.log( `Balance: ${ balance } CRN` )

		}

	}

	while ( buy && balance.complete && balance.data >= 20 ) {

		console.log( 'Buying node...' )

		if ( ! ( await contractController.buyNode() ).complete ) {

			console.log( 'Failed to buy node' )

			break

		} else {

			balance = await contractController.getBalance() as Response< number >

			console.log( 'Finished buying node' )
			console.log( `Balance: ${ balance } CRN` )

		}

	}

	if ( transfer && balance.complete && balance.data >= Env.TRANSFER_LIMIT + Env.SWAP_AMOUNT ) {

		const amount = balance.data - Env.SWAP_AMOUNT

		console.log( 'Transferring...' )

		if ( ! ( await contractController.transferCrn( amount.toString(), to ) ).complete )
			console.log( 'Failed to transfer' )

		else {

			balance = await contractController.getBalance() as Response< number >

			console.log( 'Finished transferring' )
			console.log( `Balance: ${ balance } CRN` )

		}

	}

	if ( swap && balance.complete && balance.data >= Env.SWAP_AMOUNT ) {

		console.log( 'Swapping...' )

		if ( ! ( await contractController.swapCrnForCro( Env.SWAP_AMOUNT.toString() ) ).complete )
			console.log( 'Failed to swap' )

		else {

			balance = await contractController.getBalance() as Response< number >

			console.log( 'Finished swapping' )
			console.log( `Balance: ${ balance } CRN` )

		}

	}

	console.log( '====================' )

}
```
After I confirm that everything is working, I'll probably add a DB for tracking transactions.
Before that, I'm thinking of adding certain observable properties and a loading state to contract calls.

Peak at the observables with the loading state.
```ts
import fs from 'fs'
import ContractController from './ethers_util/ContractController.js'
import { encryptPrivateKeys, decryptPrivateKeys } from './ethers_util/Functions.js'

fs.writeFileSync( 'PrivateKeys.json', JSON.stringify( encryptPrivateKeys( process.argv[ 2 ] || '' ) ), 'utf8' )

const privateKeys = decryptPrivateKeys( process.argv[ 2 ] || '' )
const mainAddress = privateKeys.splice( 0, 1 )[ 0 ]

if ( mainAddress === undefined ) {

	console.log( 'No private keys found.' )
	process.exit( 0 )

}

const mainContractController = new ContractController( mainAddress )

mainContractController.balance.addObserver( async response => {

	if ( response.loading ) console.log( 'Loading balance...' )
	else if ( response.complete ) console.log( `Balance: ${ response.data } CRN` )
	else console.log( 'Failed to load balance' )

} )

mainContractController.numberOfNodes.addObserver( async response => {

	if ( response.loading ) console.log( 'Loading number of nodes...' )
	else if ( response.complete ) console.log( `Number of nodes: ${ response.data }` )
	else console.log( 'Failed to load number of nodes' )

} )

mainContractController.getBalance()
mainContractController.getNumberOfNodes()
```
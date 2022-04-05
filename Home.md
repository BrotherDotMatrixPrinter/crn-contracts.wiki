Here is a sneak peak at an ideal automation flow (theoretically) with the upcoming update.

claim -> buy -> transfer -> swap (for gas)

I also need to do some testing to make sure everything does what I want it to do.

This update moves all of the main functions to the ContractController class and gives everything an overall more unified implementation.
```ts
import { Env } from '../JsonImporter.js'
import ContractController from './ContractController.js'

const claimBuyTransferSwap = async (

	contractController: ContractController,
	to: string,
	claim: boolean = false,
	buy: boolean = false,
	transfer: boolean = false,
	swap: boolean = false

) => {

	let balance = await contractController.getBalance()
	const numberOfNodes = await contractController.getNumberOfNodes()
	const hasClaimed = await contractController.hasClaimed()

	console.log( '====================' )
	console.log( `Address: ${ contractController.walletAddress }` )
	console.log( `Balance: ${ balance } CRN` )
	console.log( `Nodes: ${ numberOfNodes }` )

	if ( claim && hasClaimed === false ) {

		console.log( 'Claiming...' )

		if ( await contractController.claim() === -1 )
			console.log( 'Failed to claim' )

		else {

			balance = await contractController.getBalance()

			console.log( 'Finished claiming' )
			console.log( `Balance: ${ balance } CRN` )

		}

	}

	while ( buy && balance >= 20 ) {

		console.log( 'Buying node...' )

		if ( await contractController.buyNode() === -1 ) {

			console.log( 'Failed to buy node' )

			break

		} else {

			balance = await contractController.getBalance()

			console.log( 'Finished buying node' )
			console.log( `Balance: ${ balance } CRN` )

		}

	}

	if ( transfer && balance >= Env.TRANSFER_LIMIT + Env.SWAP_AMOUNT ) {

		const amount = balance - Env.SWAP_AMOUNT

		console.log( 'Transferring...' )

		if ( await contractController.transferCrn( amount.toString(), to ) === -1 )
			console.log( 'Failed to transfer' )

		else {

			balance = await contractController.getBalance()

			console.log( 'Finished transferring' )
			console.log( `Balance: ${ balance } CRN` )

		}

	}

	if ( swap && balance >= Env.SWAP_AMOUNT ) {

		console.log( 'Swapping...' )

		if ( await contractController.swapCrnForCro( Env.SWAP_AMOUNT.toString() ) === -1 )
			console.log( 'Failed to swap' )

		else {

			balance = await contractController.getBalance()

			console.log( 'Finished swapping' )
			console.log( `Balance: ${ balance } CRN` )

		}

	}

	console.log( '====================' )

}
```
After I confirm that everything is working, I'll probably add a DB for tracking transactions.
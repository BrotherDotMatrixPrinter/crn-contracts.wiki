Here is a sneak peak at an ideal automation flow (theoretically) with the upcoming update.

claim -> buy -> transfer -> swap (for gas)

The swapping function isn't done yet but it will look incredibly similar to the rest of the code.

I also need to do some testing to make sure everything does what I want it to do.

This update also comes with a bump in TS version, a default export for 'ethers_util/Functions.ts', a slimmed down 'ethers_util/ContractController.js', ESM instead of commonjs, and support for encrypting private keys with a password.
```ts
import ContractController from './ethers_util/ContractController.js'
import { decryptPrivateKeys } from './ethers_util/Functions.js'
import ContractFunctions, { retry } from './ethers_util/Functions.js'

const privateKeys = decryptPrivateKeys( process.argv[ 2 ] || '' )
const mainAddress = privateKeys.splice( 0, 1 )[ 0 ]

if ( mainAddress === undefined ) {

	console.log( 'No private keys found.' )
	process.exit( 0 )

}

const contractControllers = privateKeys.map( privateKey => new ContractController( privateKey ) )
const mainContractController = new ContractController( mainAddress )

const claimBuyTransferSwap = async (

	contractController: ContractController,
	retries: number,
	transfer: boolean = false,
	transferLimit: number = 10,
	swap: boolean = false,
	swapAmount: number = 1

) => {

	let balance = await ContractFunctions.getCrnBalance( contractController )
	let numberOfNodes = await ContractFunctions.getNumberOfNodes( contractController )
	const hasClaimed = await ContractFunctions.hasClaimedNodeRewards( contractController )

	console.log( '====================' )
	console.log( `Address: ${ contractController.wallet.address }` )
	console.log( `Balance: ${ balance } CRN` )
	console.log( `Nodes: ${ numberOfNodes }` )
	console.log( `Claimed: ${ hasClaimed }` )

	if ( ! hasClaimed ) {

		console.log( 'Claiming...' )

		if ( ! await retry( retries, () => ContractFunctions.claimNodeRewards( contractController ) ) )
			console.log( 'Failed to claim' )

	}

	if ( balance >= 20 && numberOfNodes < 100 ) console.log( 'Buying node...' )

	while ( balance >= 20 && numberOfNodes < 100 )
		if ( await retry( retries, () => ContractFunctions.buyNode( contractController ) ) ) {

			balance = balance - 20
			numberOfNodes = numberOfNodes + 1

		} else {

			console.log( 'Failed to buy node' )

			break

		}

	console.log( `Balance: ${ balance }` )
	console.log( `Nodes: ${ numberOfNodes }` )

	if ( balance - ( swap ? swapAmount : 0 ) >= transferLimit && transfer ) {

		console.log( 'Transferring...' )

		if ( ! await retry( retries, () => ContractFunctions.transferCrn( contractController, balance - swapAmount, mainAddress ) ) )
			console.log( 'Failed to transfer' )
		else balance = balance - swapAmount

		if ( swap ) console.log( 'Swapping...' )

		// TODO: Add swap

	}

	console.log( '====================' )

}

claimBuyTransferSwap( mainContractController, 5 )

for ( const contractController of contractControllers )
	claimBuyTransferSwap( contractController, 5, true )
```
After I confirm that everything is working, I'll probably add a DB for tracking transactions and switch to JSON for the private keys for automatic encrypting. It will make the file a bit more complex but it will be a nice QoL improvement.
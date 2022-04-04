Here is a sneak peak at an ideal automation flow (theoretically) with the upcoming update.

claim -> buy -> transfer -> swap (for gas)

I also need to do some testing to make sure everything does what I want it to do.

This update also comes with a bump in TS version, a default export for 'ethers_util/Functions.ts', a slimmed down 'ethers_util/ContractController.js', ESM instead of commonjs, support for encrypting private keys with a password, JSON constants, and more.
```ts
dress: ${ contractController.wallet.address }` )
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

		if ( ! await retry( retries, () => ContractFunctions.swapCrnForCro( contractController ) ) )
			console.log( 'Failed to swap' )

	}

	console.log( '====================' )

}

claimBuyTransferSwap( mainContractController, 5 )

for ( const contractController of contractControllers )
	claimBuyTransferSwap( contractController, 5, true )
```
After I confirm that everything is working, I'll probably add a DB for tracking transactions.
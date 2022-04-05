The newest update is up, here is a preview of what you can use:
```ts
import fs from 'fs'
import ContractController from './ethers_util/ContractController.js'
import { encryptPrivateKeys, decryptPrivateKeys, claimBuyTransferSwap } from './ethers_util/Functions.js'

// Encrypt plain text private keys and write to JSON
fs.writeFileSync( 'PrivateKeys.json', JSON.stringify( encryptPrivateKeys( process.argv[ 2 ] || '' ) ), 'utf8' )

const privateKeys = decryptPrivateKeys( process.argv[ 2 ] || '' )
const mainAddress = privateKeys.splice( 0, 1 )[ 0 ]

if ( mainAddress === undefined ) {

	console.log( 'No private keys found.' )
	process.exit( 0 )

}

// Access to every wallet and full read/write permission for contract functions
const contractControllers = privateKeys.map( privateKey => new ContractController( privateKey ) )
const mainContractController = new ContractController( mainAddress )

// Observables
mainContractController.balance.addObserver( async response => {

	// Loading/complete/fail states
	if ( response.loading ) console.log( 'Loading balance...' )
	else if ( response.complete ) console.log( `Balance: ${ response.data } CRN` )
	else console.log( 'Failed to load balance' )

} )

// Observables
mainContractController.numberOfNodes.addObserver( async response => {

	// Loading/complete/fail states
	if ( response.loading ) console.log( 'Loading number of nodes...' )
	else if ( response.complete ) console.log( `Number of nodes: ${ response.data }` )
	else console.log( 'Failed to load number of nodes' )

} )

// Implementation for simple flows
for ( const contractController of contractControllers )
	await claimBuyTransferSwap( contractController, mainAddress, true, true, true )

await claimBuyTransferSwap( mainContractController, mainAddress, true, true, false, true )
```
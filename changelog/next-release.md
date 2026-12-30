## Removed methods

The merkle distributor entities will be removed from the subgraph, so the methods that read them are removed from the SDK.
There is no replacement.

- `sdk.distributorRewards.getRewards`
- `sdk.distributorRewards.claim`
- `sdk.vault.getPeriodicDistributions`

## Removed contracts and types

- `sdk.contracts.special.merkleDistributorV2`
- `sdk.config.addresses.special.merkleDistributorV2`
- `StakeWise.ABI.MerkleDistributorV2`
- `StakeWise.Services.DistributorRewardsService`

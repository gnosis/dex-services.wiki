Although many practical examples can be found in our [e2e-test-suite](https://github.com/gnosis/dex-services/tree/master/test), here are some other potentially useful shell commands for interactive with the project.

## Archive Node

#### Collections

- accounts
- constants
- deposits
- withdrawals
- orders
- standing_orders

So, for example,

```bash
# echo "Dropping Deposits"
mongo dfusion2 --eval "db.deposits.drop()"

# echo "Dropping Withdraws"
mongo dfusion2 --eval "db.withdraws.drop()"

# echo "Dropping Orders"
mongo dfusion2 --eval "db.orders.drop()"

# echo "Dropping Standing Orders"
mongo dfusion2 --eval "db.standing_orders.drop()"

# echo "Remove non-trivial accounts"
mongo dfusion2 --eval "db.accounts.remove({ 'stateIndex': { \$gt: 0 } })"

```

## Ganache

In some scenarios, one might want to make snapshots of the block chain and revert back to them. Note the (temporary) reference here to [dex-contracts](https://github.com/gnosis/dex-contracts). In the future, there may be an npm-package called `ganache-snapshot`

```bash
SNAP_ID=$(truffle exec scripts/ganache/makeSnapshot.js | grep '0x')
echo "Snapshot ID - ${SNAP_ID}"

# echo "Revert Ganache to time of SnapShot"
cd dex-contracts
truffle exec scripts/ganache/revertSnapshot.js $SNAP_ID
```
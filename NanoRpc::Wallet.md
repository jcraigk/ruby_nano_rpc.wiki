# Wallet

`NanoRpc::Wallet` is used to interact with a Nano wallet and accounts contained within. To create a new instance, pass it a wallet id:

```ruby
wallet = NanoRpc.node.wallet('A3B9CF...')
=> #<NanoRpc::Wallet:0x007fa72419bc98, @node=#<NanoRpc::Node:0x007fa72419bbf8, @url="localhost:7076">>

wallet.balance
# => 1000
```

All wallet-specific [documented RPC actions](https://github.com/nanocurrency/nano-node/wiki/RPC-protocol) are provided as methods. There are also helper methods that ease interaction with the API.

## Helper Methods
* account_work(account:)
* add(key:[, work:])
* add_watch(accounts:)
* balance
* balances([threshold:])
* begin_payment
* change_password(new_password:)
* change_seed(new_seed:, count:)
* contains?(account:)
* create_account([work:])
* create_accounts([work:])
* destroy
* enter_password(password:)
* export
* frontiers
* hisatory(modified_since:)
* init_payment
* ledger
* locked?
* move_accounts(to:, accounts:)
* password_valid?(password:)
* pending_balance (alias: balance_pending)
* pending_balances([threshold:]) (alias: balances_pending)
* pending_blocks(count:[, threshold:, source:]) (alias: blocks_pending)
* receive_block(account:, block:)
* remove_account(account:)
* representative
* republish(count:)
* account_work_set(account:, work:) (alias: set_account_work)
* representative_set(representative:) (alias: set_representative)
* send_nano(from:, to:, amount:[, work:]) (alias: send_transaction)
* work
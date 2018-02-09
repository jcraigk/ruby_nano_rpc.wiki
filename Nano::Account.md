# Account

`Nano::Account` is used to interact with a Nano account. To create a new instance, pass it an account address:

```ruby
account = Nano::Account.new('xrb_3e3j5tkog48pn...')
# => #<Nano::Account:0x00007fa7243c54d8 @address="xrb_3e3j5tkog48pn...", @client=#<Nano::Client:0x007fa72419bbf8, @url="localhost:7076">>

account.balance
# => 100
```

All [documented RPC actions](https://github.com/clemahieu/raiblocks/wiki/RPC-protocol) are provided as methods. There are also helper methods that ease interaction with the API.

If a method requires only a single argument, the argument literal can be passed without the key.  For example, `history(3)` is the same as `history(count: 3)`.

## Standard Methods
* account_balance
* account_block_count
* account_info
* account_create(wallet:[, work:])
* account_history(count:)
* account_move(wallet:, source:, accounts:)
* account_key
* account_remove(wallet:)
* account_representative
* account_representative_set(wallet:, representative:)
* account_weight
* delegators
* delegators_count
* frontiers(count:)
* ledger(count:[, representative:, weight:, pending:, sorting:])
* validate_account_number
* pending(count:[, threshold:, exists:])
* payment_wait(amount:, timeout:)
* receive(wallet:, block:[, work: ])
* work_get
* work_set

## Helper Methods
* balance
* block_count
* history(count:)
* info
* key
* move(from:, to:)
* wallet_work_set(wallet:, work:)
* pending_balance (alias: balance_pending)
* pending_blocks(count:, threshold: nil, exists: nil) (alias: blocks_pending)
* remove(wallet:)
* representative
* representative_set(wallet:, representative:)
* weight
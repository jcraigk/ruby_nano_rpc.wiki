# Account

`NanoRpc::Account` is used to interact with a Nano account. To create a new instance, pass it an account address:

```ruby
account = NanoRpc.node.account('xrb_3e3j5tkog48pn...')
# => #<NanoRpc::Account:0x00007fa7243c54d8 @address="xrb_3e3j5tkog48pn...", @node=#<NanoRpc::Node:0x007fa72419bbf8, @url="localhost:7076">>

account.balance
# => 100
```

All account-specific [documented RPC actions](https://github.com/nanocurrency/nano-node/wiki/RPC-protocol) are provided as methods. There are also helper methods that ease interaction with the API.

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
* valid?
* weight
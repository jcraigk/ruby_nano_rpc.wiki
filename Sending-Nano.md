Once you have a `Nano::Wallet` containing `Nano::Accounts`, you're ready to send some Nano!  You should always pass the same `id` for a given transaction to ensure you don't send twice!

```ruby
wallet = NanoRpc.node.wallet('A39FJ08F...')
wallet.send_nano(
  from: 'xrb_someaddress123',
  to: 'xrb_someaddress456',
  amount: 100,
  id: 1
)
# => "0E86DD6AD4156B8B6A14D86B7E38670FA33362CA444A033B50260FFE0A6C1C9B"
```

You can also provide `NanoRpc::Account` objects instead of raw addresses:

```
account1 = NanoRpc::Account.new('xrb_someaddress123')
account2 = NanoRpc::Account.new('xrb_someaddress456')
wallet.send_nano(
  from: account1,
  to: account2,
  amount: 100,
  id: 1
)
```


That's it!  The node will respond with the resulting block.
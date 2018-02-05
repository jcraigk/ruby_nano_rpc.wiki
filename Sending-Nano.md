Once you have a `Nano::Wallet` containing `Nano::Accounts`, you're ready to send some Nano!  You need to know the `Wallet`'s `seed`.

*Work in progress*

```ruby
wallet = Nano::Wallet.new('A39FJ08F...')
wallet.send_nano(
  from: 'xrb_someaddress123',
  to: 'xrb_someaddress456',
  amount: 100
)
```
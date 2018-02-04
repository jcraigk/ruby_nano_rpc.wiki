Let's create a new wallet.  We just need to connect to our local node and ask it to create one.

```ruby
wallet = Nano::Node.create_wallet
```

Let's check the secret - careful, don't let others see this!

```ruby
wallet.seed
# => '000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F'
```

Let's create a few accounts on this wallet

```ruby
accounts = wallet.create_accounts(count: 3)
```

And check the address on the first one

```ruby
accounts.first.address
# => 'xrb_3e3j5tkog48pnny9dmfzj1r16pg8t1e76dz5tmac6iq689wyjfpi00000000'
```

And let's see what the balance is on the third one

```ruby
accounts.third.balance
# => 0
```

More coming...
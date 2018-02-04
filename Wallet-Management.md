To create a new wallet, we connect to our local node and ask it to create one.

```ruby
wallet = Nano::Node.create_wallet
```

Let's look at the secret - careful, don't let others see this!

```ruby
wallet.seed
# => '000D1BAEC8EC208142C99059B393051BAC8380F9B5A2E6B2489A277D81789F3F'
```

Now we create a few accounts.

```ruby
accounts = wallet.create_accounts(count: 3)
# or
accounts = wallet.create_accounts(3)
```

Look at the public address on the first account we just created.

```ruby
accounts.first.address
# => 'xrb_3e3j5tkog48pnny9dmfzj1r16pg8t1e76dz5tmac6iq689wyjfpi00000000'
```

What's the balance on the last one?

```ruby
accounts.last.balance
# => 0
```

Let's create a second wallet.

```ruby
wallet2 = Nano::Node.create_wallet
```

We'll move our first account into the second wallet.

```ruby
accounts.first.move(from: wallet.seed, to: wallet2.seed)
```

Now let's re-query our wallets to see their accounts:

```ruby
wallet.accounts.size
# => 2
wallet2.accounts.size
# => 1
account = wallet.accounts.first
account.address
# => 'xrb_3e3j5tkog48pnny9dmfzj1r16pg8t1e76dz5tmac6iq689wyjfpi00000001'
```


More coming...
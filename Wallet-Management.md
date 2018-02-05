To create a new wallet, we connect to our local node and ask it to create one. Careful with the seed; keep it secret, keep it safe.

```ruby
node = Nano::Node.new
# => #<Nano::Node:0x0000000001a44dd0 @client=#<Nano::Client:0x000000000100ef28 @host="localhost", @port=7076>>
wallet = node.create_wallet
=> #<Nano::Wallet:0x0000000001945a38 @seed="A0BD2ED02A3F4718FF241EB763B7EEE053B362311B15567EA9D8D547A6D695BF", @client=#<Nano::Client:0x000000000100ef28 @host="localhost", @port=7076>>
wallet.seed
# => 'A0BD2ED02A3F4718FF241EB763B7EEE053B362311B15567EA9D8D547A6D695BF'
```

Now we create a few accounts.

```ruby
accounts = wallet.create_accounts(count: 3)
 => #<Nano::Accounts:0x0000000001997630 @addresses=["xrb_1a6juq686ztbiduiuwcco7xg1kewhss6778co4n7pw3h7nne9dxed3rg57cy", "xrb_3j3cnbas9y3f9db7tb8jewmhrwfho8xuiwrhrkb9cofw5ydy7o8atcihmrj6", "xrb_18a3tdygaaeyt9kdtau3884z6o54kmfr3tcnmsxrbubpqkp5yxxw8fapdirb"], @client=#<Nano::Client:0x000000000100ef28 @host="localhost", @port=7076>>
```

Look at the public address on the first account we just created.

```ruby
account = accounts.first
# => #<Nano::Account:0x00000000013cb3a0 @address="xrb_1a6juq686ztbiduiuwcco7xg1kewhss6778co4n7pw3h7nne9dxed3rg57cy", @client=#<Nano::Client:0x000000000100ef28 @host="localhost", @port=7076>>
account.address
# => "xrb_1a6juq686ztbiduiuwcco7xg1kewhss6778co4n7pw3h7nne9dxed3rg57cy"
```

What's the balance and pending_balance on the last one?

```ruby
accounts.last.balance
# => 0
accounts.last.pending_balance
# => 0
```

Let's create a second wallet.

```ruby
wallet2 = node.create_wallet
# => #<Nano::Wallet:0x00000000013283a8 @seed="D396C705495B09C4BAAED0187FCFE09F7BE9AF44C72A7FC2D00E4E28C04B8EB2", @client=#<Nano::Client:0x000000000100ef28 @host="localhost", @port=7076>>
wallet2.seed
# => "D396C705495B09C4BAAED0187FCFE09F7BE9AF44C72A7FC2D00E4E28C04B8EB2"
wallet2.representative
# => "xrb_1stofnrxuz3cai7ze75o174bpm7scwj9jn3nxsn8ntzg784jf1gzn1jjdkou"
wallet2.work
# => ""
```

We'll move our first account into the second wallet.

```ruby
accounts.first.move(from: wallet, to: wallet2)
```

Now let's re-query our wallets to see their accounts.

```ruby
wallet.accounts.size
# => 2
wallet2.accounts.size
# => 1
account = wallet.accounts.first
# => #<Nano::Account:0x00000000019cb890 @address="xrb_3e3j5tkog48pnny9dmfzj1r16pg8t1e76dz5tmac6iq689wyjfpi00000001", @client=#<Nano::Client:0x000000000100ef28 @host="localhost", @port=7076>>
address = account.address
# => 'xrb_3e3j5tkog48pnny9dmfzj1r16pg8t1e76dz5tmac6iq689wyjfpi00000001'
wallet.contains?(address)
# => true
```

Now we'll remove the first account.

```ruby
wallet.remove_account(wallet.accounts.first)
# => true
wallet.accounts.size
# => 1
wallet.contains?(address)
# => false
```

Now let's destroy the second wallet including all accounts contained within.

```ruby
wallet.destroy
# => {}
wallet.accounts
# Nano::InvalidRequest (Invalid request: Wallet not found)
```
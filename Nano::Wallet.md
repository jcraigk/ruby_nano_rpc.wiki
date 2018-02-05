# Wallet

`Nano::Wallet` is used to interact with a Nano wallet and accounts contained within. To create a new instance, pass it a wallet seed:

```ruby
wallet = Nano::Wallet.new('A3B9CF...')
=> #<Nano::Wallet:0x007fa72419bc98, @client=#<Nano::Client:0x007fa72419bbf8, @url="localhost:7076">>

wallet.balance
# => 1000
```

All [documented RPC actions](https://github.com/clemahieu/raiblocks/wiki/RPC-protocol) are provided as methods. There are also helper methods that ease interaction with the API.

If a method requires only a single argument, the argument literal can be passed without the key. For example, change_password('password') is the same as change_password(new_password: 'password').

## Standard Methods
* account_create([work:])
* accounts_create(count:[, work:])
* account_list
* account_remove(account:)
* password_change(password:)
* password_enter(password:)
* password_valid
* payment_begin
* payment_init
* payment_end(account:)
* receive(account:, block:[, work:])
* send_currency(wallet:, source:, destination:, amount:)
* search_pending
* wallet_add(key:[, work:])
* wallet_balance_total
* wallet_balances([threshold:])
* wallet_change_seed(seed:)
* wallet_contains(account:)
* wallet_destroy
* wallet_export
* wallet_frontiers
* wallet_locked
* wallet_pending(count:[, threshold:, source:])
* wallet_representative
* wallet_representative_set(representative:)
* wallet_republish(count:)
* wallet_work_get
* work_get
* work_set

## Helper Methods
* account_work(account:)
* add(key:[, work:])
* balance
* balances([threshold:])
* begin_payment
* change_password(new_password:)
* change_seed(new_seed:)
* contains?(account:)
* create_account([work:])
* create_accounts([work:])
* destroy
* enter_password(password:)
* export
* frontiers
* init_payment
* locked?
* move_accounts(to:, accounts:)
* password_valid?(password:)'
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
# Wallet

`Nano::Wallet` is used to interact with a Nano wallet and accounts contained within.

## Standard Methods
* account_list
* account_remove(account:)
* password_change(password:)
* password_enter(password:)
* password_valid
* payment_begin
* payment_init
* payment_end(account:)
* receive(account:, block:)
* tx_send(wallet:, source:, destination:, amount:)
* search_pending
* wallet_add(key:[, work:])
* wallet_balance_total
* wallet_balances([threshold:])
* wallet_change_seed(seed:)
* wallet_contains(account:)
* wallet_create
* wallet_destroy
* wallet_export
* wallet_frontiers
* wallet_locked
* wallet_pending(count:[, threshold source:])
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
* create
* destroy
* enter_password(password)
* export
* frontiers
* init_payment
* locked?
* password_valid?(password:)'
* pending_balance
* pending_blocks(count:[, threshold:, source:])
* receive_block(account:, block:)
* remove_account(account:)
* representative
* republish(count:)
* account_work_set(account:, work:) AKA set_account_work
* representative_set(representative:) AKA set_representative
* send_tx(source:, destination:, amount:) AKA send_transaction
* work
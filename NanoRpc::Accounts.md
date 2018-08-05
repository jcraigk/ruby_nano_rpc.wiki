# Accounts

`NanoRpc::Accounts` is used to perform bulk actions on multiple accounts and to optionally instantiate individual `NanoRpc::Account` objects using Array-like syntax. To create a new instance, pass it an array of account addresses:

```ruby
accounts = NanoRpc.node.accounts(%w[xrb_someaddress1234 xrb_someaddress5678])
# => #<NanoRpc::Accounts:0x00007fa7243a60b0 @addresses=["xrb_someaddress1234", "xrb_someaddress5678"], @node=#<NanoRpc::Node:0x007fa72419bbf8, @url="localhost:7076">>

accounts.balances
# => {"xrb_someaddress1234"=>100, "xrb_someaddress5678"=>200}
```

All [documented RPC actions](https://github.com/clemahieu/raiblocks/wiki/RPC-protocol) are provided as methods. There are also helper methods that ease interaction with the API.

## Standard Methods

* account_move(wallet:, source:)
* accounts_balances
* accounts_create(wallet:, count:[, work:])
* accounts_frontiers
* accounts_pending(count:[, threshold:, source:])

## Helper Methods

* balances
* pending_balances (alias: balances_pending)
* frontiers
* move(from:, to:)
* pending(count:[, threshold:, source:]) (alias: pending_blocks)
* []
* <<
* each
* first
* second
* third
* last

## Examples

### Array-like syntax for instantiating NanoRpc::Account objects from NanoRpc::Accounts:

```ruby
  accounts = NanoRpc.node.accounts(%w[xrb_address1 xrb_address2 xrb_address3])
 
  # Retrieving by index
  accounts[0]
  # => <NanoRpc::Account @address='xrb_address1'>
  accounts.first
  # => <NanoRpc::Account @address='xrb_address1'>
  accounts[1]
  # => <NanoRpc::Account @address='xrb_address2'>
  accounts.first
  # => <NanoRpc::Account @address='xrb_address2'>
  accounts[2]
  # => <NanoRpc::Account @address='xrb_address3'>
  accounts.third
  # => <NanoRpc::Account @address='xrb_address3'>


  # Iterating
  accounts.each do |account|
    puts account.inspect
  end
  # => <NanoRpc::Account @address='xrb_address1'>
  # => <NanoRpc::Account @address='xrb_address2'>
  # => <NanoRpc::Account @address='xrb_address3'>

  # Appending
  accounts << 'xrb_address4'
  accounts[3]
  # => <NanoRpc::Account @address='xrb_address4'>
```
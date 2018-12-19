# Node

`NanoRpc::Node` is used to interact with a Nano node.  It provides node control methods, network query methods, and utilities.

```ruby
node = NanoRpc.node
# => #<NanoRpc::Node:0x007fc7fbfa8410, @url="localhost:7076">

node.version
# => {"rpc_version"=>1, "store_version"=>10, "node_vendor"=>"RaiBlocks 9.0"}
```

All [documented RPC actions](https://github.com/clemahieu/raiblocks/wiki/RPC-protocol) are provided as methods. There are also helper methods that ease interaction with the API.

## Standard Methods
* available_supply
* block(hash:)
* block_account(hash:)
* block_confirm(hash:)
* block_count
* block_count_type
* block_create(type:, key:, representative:, source:[, work:])
* blocks(hashes:)
* blocks_info(hashes:[, pending:, source:, balance:])
* bootstrap(address:, port:)
* bootstrap_any
* bootstrap_lazy(hash:[, force:])
* bootstrap_status
* chain(block:, count:)
* confirmation_active
* confirmation_history
* confirmation_info(root:,[ contents:, representatives:])
* confirmation_quorum([peer_details:])
* deterministic_key(seed:, index:)
* frontier_count
* history(hash:, count:)
* keepalive(address: port:)
* key_create
* key_expand(key:)
* krai_from_raw(amount:)
* krai_to_raw(amount:)
* mrai_from_raw(amount:)
* mrai_to_raw(amount:)
* node_id
* node_id_delete
* payment_wait(account:, amount:, timeout:)
* peers
* pending_exists(hash:)
* process(block:)
* rai_from_raw(amount:)
* rai_to_raw(amount:)
* receive_minimum
* receive_minimum_set(amount:)
* representatives
* representatives_online
* republish(hash:[, count:, sources:, destinations:])
* search_pending(wallet:)
* search_pending_all
* stats(type:)
* stop
* successors(block:, count:)
* unchecked(count:)
* unchecked_clear
* unchecked_get(hash:)
* unchecked_keys(key:, count:)
* version
* wallet_create
* work_cancel(hash:)
* work_generate(hash:)
* work_peer_add(address: port:)
* work_peers
* work_peers_clear
* work_validate(work:, hash:)

## Helper Methods
* account_containing_block(hash:)
* available_nano
* create_wallet
* knano_from(amount:)
* knano_to(amount:)
* mnano_from(amount:)
* mnano_to(amount:)
* nano_from(amount:)
* nano_to(amount:)
* num_frontiers
* pending_exists?(hash:)
* work_valid?(work:, hash:)
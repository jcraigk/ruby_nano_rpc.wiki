# Node

`Nano::Node` is used to interact with a Nano node.  It provides control mechanisms for the node, query methods for the network, and utility methods.  It does not need to be instantiated; all methods are provided at both the class and instance levels.

## Standard Methods
* available_supply
* block(hash:)
* block_account(hash:)
* block_count
* block_count_type
* block_create(type:, key:, representative:, source:[, work:])
* blocks(hashes:)
* blocks_info(hashes:[, pending:, source:])
* bootstrap(address:, port:)
* bootstrap_any
* chain(block:, count:)
* deterministic_key(seed:, index:)
* history(hash:, count:)
* keepalive(address: port:)
* key_create
* key_expand(key:)
* krai_from_raw(amount:)
* krai_to_raw(amount:)
* mrai_from_raw(amount:)
* mrai_to_raw(amount:)
* payment_wait(account:, amount:, timeout:)
* peers
* pending_exists(hash:)
* process(block:)
* rai_from_raw(amount:)
* rai_to_raw(amount:)
* receive_minimum
* receive_minimum_set(amount:)
* representatives
* republish(hash:[, count:, sources:, destinations:])
* search_pending(wallet:)
* search_pending_all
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
* krai_from(amount:)
* krai_to(amount:)
* mrai_from(amount:)
* mrai_to(amount:)
* pending_exists?(hash:)
* rai_from(amount:)
* rai_to(amount:)
* work_valid?(work:, hash:)
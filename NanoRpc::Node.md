# Node

`NanoRpc::Node` is used to interact with a Nano node.  It provides node control methods, network query methods, and utilities.

```ruby
node = NanoRpc.node
# => #<NanoRpc::Node:0x007fc7fbfa8410, @url="localhost:7076">

node.version
# => {"rpc_version"=>1, "store_version"=>10, "node_vendor"=>"RaiBlocks 9.0"}
```

All node-specific and miscellaneous [documented RPC actions](https://github.com/nanocurrency/nano-node/wiki/RPC-protocol) are provided as methods. There are also helper methods that ease interaction with the API.

## Helper Methods
* account_containing_block(hash:)
* available_nano
* clear_stats
* create_wallet(seed:)
* knano_from(amount:)
* knano_to(amount:)
* mnano_from(amount:)
* mnano_to(amount:)
* nano_from(amount:)
* nano_to(amount:)
* num_frontiers
* pending_exists?(hash:)
* work_valid?(work:, hash:)
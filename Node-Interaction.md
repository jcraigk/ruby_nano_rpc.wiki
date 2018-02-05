Information about a node can be obtained through the `Nano::Node` object.  To connect to the default host/port, just call `new`.

```ruby
node = Nano::Node.new
# => #<Nano::Node:0x0000000001a8e250 @client=#<Nano::Client:0x000000000100ef28 @host="localhost", @port=7076>>
```

If you're connecting to localhost:7076 you don't need to configure the client at all.  If you are going to connect to a single remote host, you can set host/port on `Nano::Client` at the class level to affect all proxy objects.

```ruby
Nano::Client.host = 'mynanonode'
Nano::Client.port = 9999
```

If you want to connect to multiple nodes, you can configure a client instance and pass it into a proxy object's initializer.

```ruby
client = Nano::Client.new(host: 'mynanonode', port: 9999)
# => #<Nano::Client:0x00007fb4c92c9040 @host="mynanonode", @port=9999>

node = Nano::Node.new(client: client)
# => #<Nano::Node:0x0000000001a8e250 @client=#<Nano::Client:0x000000000100ef28 @host="mynanonode", @port=9999>>
```

Now let's get information about the node/network.

```ruby
node.version
# => {"rpc_version"=>1, "store_version"=>10, "node_vendor"=>"RaiBlocks 9.0"}

node.peers
# => {"[::ffff:1.46.4.222]:18210"=>"5", "[::ffff:1.127.110.163]:8615"=>"5", "[::ffff:2.30.88.14]:7075"=>"5", ... }
```

Let's look at the state of the network.

```ruby
node.block_count
# => {"count"=>2411012, "unchecked"=>3156372}

node.available_nano
# => 133248291220723000000000000000000000001
```

Let's do some basic utility stuff.

```ruby
node.krai_from_raw(10000000000000000000000000000000)
# => {"amount"=>10000}

node.key_create
# => {"private"=>"DF206504106CE8B51D46F26AEA9FF41D764AB9E6E9059651AE97C22D15A92218", "public"=>"04371A7D53CED8AFF75CEF4D7360BD283AE10CFF94E3E4E072C4AD632DC0F12C", "account"=>"xrb_133q5byo9mprozuosutfgfidtc3tw68hz795wmi97j7feepw3wbe9xp1pzwg"}
```
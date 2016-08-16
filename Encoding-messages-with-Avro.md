[Avro](https://avro.apache.org/) is an efficient binary encoding format that allows for schema evolution, making it well suited for data processing systems. Avro uses the notion of writer schemas and reader schemas to limit the metadata needed to be encoded into payloads. The _writer schema_ is the schema used when encoding the data; the _reader schema_ is the schema used when decoding it. These need not be identical, but they _do_ need to be _compatible_. In fact, when decoding, the reader needs access to both the reader schema **and** the writer schema, in order to be able to create a compatibility mapping between the two.

When using Avro in conjunction with Kafka, it is common to use a [Schema Registry](https://github.com/confluentinc/schema-registry) to store writer schemas. When writing a message, the schema used must be copied to the registry and the data must be tagged with a unique schema id. When reading a message, the writer schema is fetched from the registry based on the schema id.

While this sounds complicated, it's mostly automated when using [AvroTurf](https://github.com/dasch/avro_turf), which handles both encoding/decoding and schema registration.

#### Writing messages with AvroTurf

```ruby
require "avro_turf"
require "kafka"

# You need to pass the URL of your Schema Registry.
avro = AvroTurf::Messaging.new(registry_url: "http://my-registry:8081/")

# Encoding data has the side effect of registering the schema. This only
# happens the first time a schema is used with the instance of `AvroTurf`.
data = avro.encode({ "title" => "hello, world" }, schema_name: "greeting")

# Assuming you've set up `producer`:
producer.produce(data, topic: "greetings")
```

#### Reading messages with AvroTurf

```ruby
require "avro_turf"
require "kafka"

# You need to pass the URL of your Schema Registry.
avro = AvroTurf::Messaging.new(registry_url: "http://my-registry:8081/")

kafka.each_message(topic: "greetings") do |message|
  # By passing in `schema_name:`, you guard against the producer changing
  # the schema in an incompatible way. You can leave out the argument, in
  # which case you'll just get whatever data the producer encoded out, with
  # no schema compatibility guarantees.
  greeting = avro.decode(message.value, schema_name: "greeting")
  greeting #=> { "title" => "hello, world" }
end
```

Note that if you're only interested in a _subset_ of the fields in the Avro data, you can modify your reader schema to only include those fields. This is an efficient way of selectively decoding only parts of the data.
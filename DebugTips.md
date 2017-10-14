## RedisのHTLを覗く

`puts Redis.current.zrevrangebyscore('feed:home:1', '+inf', '-inf',limit: [0, 40], with_scores: true).map(&:to_s)`

account_id=1 の HTL を、 +inf から -inf まで降順に 40 件、`[値, スコア]` の形で表示。

## Serializer

`puts Oj.dump(ActiveModelSerializers::SerializableResource.new(object, serializer: ActivityPub::FooSerializer, adapter: ActivityPub::Adapter).as_json)`
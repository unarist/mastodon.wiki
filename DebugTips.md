## RedisのHTLを覗く

`puts Redis.current.zrevrangebyscore('feed:home:1', '+inf', '-inf',limit: [0, 40], with_scores: true).map(&:to_s)`

account_id=1 の HTL を、 +inf から -inf まで降順に 40 件、`[値, スコア]` の形で表示。

## Serializer

`puts Oj.dump(ActiveModelSerializers::SerializableResource.new(object, serializer: ActivityPub::FooSerializer, adapter: ActivityPub::Adapter).as_json)`

## ブラウザのコンソールからAPIを叩く

```
token = JSON.parse(document.querySelector('#initial-state').textContent).meta.access_token
fetch('/api/v1/accounts/verify_credentials', {headers: {authorization: 'Bearer ' + token}}).then(e=>e.json()).then(console.log)
fetch('/api/v1/statuses', {method: 'post', headers: {authorization: 'Bearer ' + token}, body: JSON.stringify({status: 'hoge'})}).then(e=>e.json()).then(console.log)
```
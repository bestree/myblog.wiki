```
    public static void main(String[] args) {
        List<JedisShardInfo> shards = new ArrayList<JedisShardInfo>(2);
        JedisShardInfo shard1 = new JedisShardInfo("host1", 6379);
        shards.add(shard1);
        JedisShardInfo shard2 = new JedisShardInfo("host2", 6379);
        shards.add(shard2);
        JedisShardInfo shard3 = new JedisShardInfo("host3", 6379);
        shards.add(shard3);
        ShardedJedis shardedJedis = new ShardedJedis(shards);
        try {
            ShardedJedisPipeline shardedJedisPipeline = shardedJedis.pipelined();
            Response<String> response1 = shardedJedisPipeline.get("key1");
            Response<String> response2 = shardedJedisPipeline.get("key2");
            shardedJedisPipeline.sync();
            String reponseStr1 = response1.get();
            String reponseStr2 = response2.get();
            System.out.println(reponseStr1);
            System.out.println(reponseStr2);
        } catch (Exception exception) {
            exception.printStackTrace();
        } finally {
            IOUtils.closeQuietly(shardedJedis);
        }

```
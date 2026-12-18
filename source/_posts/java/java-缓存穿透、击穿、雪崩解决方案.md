---
title: Java 缓存穿透、击穿、雪崩解决方案
date: 2026-12-18 16:48:04
tags: Java 缓存穿透、击穿、雪崩解决方案
comment: 'valine'
categories: 
- 缓存穿透、击穿、雪崩解决方案
---

# 缓存穿透、击穿、雪崩解决方案

针对缓存穿透、击穿和雪崩，业界已经有非常成熟的防御体系。结合你作为全栈开发工程师的技术栈（Java、Redis、MySQL），我为你整理了这三种异常的核心解决方案及对应的 Java 代码示例：

### **一、 缓存穿透：拦截“不存在”的请求**

**核心思路**：在请求到达数据库之前，把那些根本不存在的数据拦截掉。

**1. 缓存空对象 (Cache Null Object)**  
当数据库查不到数据时，在 Redis 中写入一个特殊的空值标记，并设置较短的过期时间（如 2-5 分钟）。

```java
public User getUserById(Long id) {
    String cacheKey = "user:" + id;
    String userJson = redisTemplate.opsForValue().get(cacheKey);
    
    if (userJson != null) {
        // 命中空对象标记，直接返回 null，不查库
        if ("::NULL::".equals(userJson)) return null; 
        return JSON.parseObject(userJson, User.class);
    }
    
    // 缓存未命中，查数据库
    User user = userMapper.selectById(id);
    if (user == null) {
        // 数据库也没有，缓存空对象，设置短过期时间防止内存浪费
        redisTemplate.opsForValue().set(cacheKey, "::NULL::", 5, TimeUnit.MINUTES);
        return null;
    }
    
    redisTemplate.opsForValue().set(cacheKey, JSON.toJSONString(user), 30, TimeUnit.MINUTES);
    return user;
}
```

**2. 布隆过滤器 (Bloom Filter)**  
在系统启动时，将所有合法的 Key 加载到布隆过滤器中。请求先过过滤器，如果过滤器说“不存在”，则直接拦截111。

```java
// 初始化布隆过滤器（预计100万数据，误判率1%）
private BloomFilter<Long> userBloomFilter = BloomFilter.create(Funnels.longFunnel(), 1000000, 0.01);

@PostConstruct
public void init() {
    // 系统启动时，将DB中所有有效ID加载进过滤器
    List<Long> allUserIds = userMapper.getAllUserIds();
    allUserIds.forEach(id -> userBloomFilter.put(id));
}

public User getUserWithBloomFilter(Long id) {
    // 1. 过滤器拦截：如果一定不存在，直接返回
    if (!userBloomFilter.mightContain(id)) {
        return null; 
    }
    // 2. 可能存在，走正常的缓存/DB查询逻辑
    return getUserById(id); 
}
```

---

### **二、 缓存击穿：保护“热点 Key”**

**核心思路**：当热点 Key 过期时，只允许一个线程去查数据库重建缓存，其他线程等待812。

**1. 分布式互斥锁 (Mutex Lock)**  
利用 Redis 的 `SETNX` 命令实现分布式锁，保证同一时间只有一个线程执行数据库查询。

```java
public String getHotDataWithLock(String key) {
    String value = redisTemplate.opsForValue().get(key);
    if (value != null) return value;

    String lockKey = "lock:" + key;
    // 尝试获取锁，设置 3 秒过期防止死锁
    Boolean locked = redisTemplate.opsForValue().setIfAbsent(lockKey, "1", 3, TimeUnit.SECONDS);
    
    if (Boolean.TRUE.equals(locked)) {
        try {
            // 双重检查，防止其他线程已经更新了缓存
            value = redisTemplate.opsForValue().get(key);
            if (value == null) {
                value = db.query(key); // 查数据库
                redisTemplate.opsForValue().set(key, value, 30, TimeUnit.MINUTES);
            }
        } finally {
            redisTemplate.delete(lockKey); // 释放锁
        }
    } else {
        // 没拿到锁，休眠 100ms 后递归重试
        Thread.sleep(100);
        return getHotDataWithLock(key);
    }
    return value;
}
```

**2. 逻辑过期 (Logical Expiration)**  
Redis Key 不设置物理 TTL，而是在 Value 中存一个逻辑过期时间。发现逻辑过期时，返回旧数据，并开启异步线程去重建缓存23。

```java
public String getHotDataAsync(String key) {
    String json = redisTemplate.opsForValue().get(key);
    if (json == null) return null;
    
    CacheData data = JSON.parseObject(json, CacheData.class);
    
    // 逻辑未过期，直接返回
    if (data.getExpireTime() > System.currentTimeMillis()) {
        return data.getValue();
    }
    
    // 逻辑已过期，开启异步线程重建缓存（需配合分布式锁防止多线程重复重建）
    asyncExecutor.execute(() -> {
        if (redisTemplate.opsForValue().setIfAbsent("lock:" + key, "1", 3, TimeUnit.SECONDS)) {
            try {
                String newValue = db.query(key);
                CacheData newData = new CacheData(newValue, System.currentTimeMillis() + 30 * 60 * 1000);
                redisTemplate.opsForValue().set(key, JSON.toJSONString(newData)); // 不设物理TTL
            } finally {
                redisTemplate.delete("lock:" + key);
            }
        }
    });
    
    return data.getValue(); // 先返回旧数据，保证高可用
}
```

---

### **三、 缓存雪崩：打散过期时间与兜底**

**核心思路**：避免大量 Key 在同一时间失效，以及提升系统整体的容错能力35。

**1. 过期时间加随机值 (Random Expiration)**  
在基础过期时间上增加一个随机偏移量，将失效时间均匀打散。

```java
public void setCacheWithRandomExpire(String key, String value) {
    int baseExpire = 1800; // 基础过期时间 30 分钟
    // 增加 0-300 秒（5分钟）的随机偏移量
    int randomExpire = baseExpire + new Random().nextInt(300); 
    redisTemplate.opsForValue().set(key, value, randomExpire, TimeUnit.SECONDS);
}
```

**2. 架构层面的高可用保障**  
除了代码层面的处理，应对雪崩必须依靠架构设计：

- **Redis 集群高可用**：部署 Redis Cluster 或哨兵模式（Sentinel），避免单点故障导致整个缓存层宕机。
- **多级缓存架构**：引入本地缓存（如 Caffeine），形成 `客户端 -> Nginx -> 本地缓存 -> Redis -> 数据库` 的纵深防御。即使 Redis 宕机，本地缓存也能挡住一波流量。
- **服务熔断降级**：集成 Sentinel 或 Hystrix，当检测到数据库 CPU 飙升或响应过慢时，直接触发熔断，返回兜底数据（如“系统繁忙，请稍后再试”），保护数据库不被彻底压死35。

**💡 最佳实践总结：**  
在实际的全栈项目中，通常不会只用一种方案。最经典的组合拳是：**布隆过滤器防穿透 + 逻辑过期/互斥锁防击穿 + 随机过期时间防雪崩 + Redis集群保高可用**。

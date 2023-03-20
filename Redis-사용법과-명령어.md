

# 참고자료
https://wookgu.tistory.com/26<br>
https://velog.io/@nuri00/EC2%EC%97%90-redis-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0

# Gradle 설정
implementation 'org.springframework.boot:spring-boot-starter-data-redis'

# 설정
application.properties 에 아래 항목 추가한 후, <br>
spring.redis.host= <br>
spring.redis.port=6379 <br>
spring.redis.password= <br>


# 명령어 : 
### 추가:
#### Set key-value pair :
stringRedisTemplate.opsForValue().set("key", "value"); <br>

#### Set key-value pair with duration :
stringRedisTemplate.opsForValue().set("key", "value", Duration.ofMinutes(duration)); <br>

#### Set key-value pair if key is absent :
stringRedisTemplate.opsForValue().setIfAbsent("key", "value"); <br>

### 조회:
#### Get value of a key :
String value = stringRedisTemplate.opsForValue().get("key"); <br>

#### Check if key exists :
Boolean exists = stringRedisTemplate.hasKey(key);

#### Get all keys :
Set<String> keys = stringRedisTemplate.keys("*");

#### Get value of all keys :
Set<String> keys = stringRedisTemplate.keys("*");
List<String> values = stringRedisTemplate.opsForValue().multiGet(keys);

### 삭제:
stringRedisTemplate.delete(key);




# 예시:
```
@RestController
@RequestMapping("/redis")
public class RedisController {

    @Autowired
    private StringRedisTemplate stringRedisTemplate;

    @PostMapping("/set")
    public ResponseEntity<Void> setValue(@RequestParam String key, @RequestParam String value) {
        stringRedisTemplate.opsForValue().set(key, value);
        return ResponseEntity.ok().build();
    }

    @GetMapping("/get")
    public ResponseEntity<String> getValue(@RequestParam String key) {
        String value = stringRedisTemplate.opsForValue().get(key);
        return ResponseEntity.ok(value);
    }

    @PutMapping("/update")
    public ResponseEntity<Void> updateValue(@RequestParam String key, @RequestParam String value) {
        Boolean exists = stringRedisTemplate.hasKey(key);
        if (exists) {
            stringRedisTemplate.opsForValue().set(key, value);
            return ResponseEntity.ok().build();
        } else {
            return ResponseEntity.notFound().build();
        }
    }

    @DeleteMapping("/delete")
    public ResponseEntity<Void> deleteKey(@RequestParam String key) {
        stringRedisTemplate.delete(key);
        return ResponseEntity.ok().build();
    }

    @GetMapping("/keys")
    public ResponseEntity<Set<String>> getAllKeys() {
        Set<String> keys = stringRedisTemplate.keys("*");
        return ResponseEntity.ok(keys);
    }

    @GetMapping("/values")
    public ResponseEntity<List<String>> getAllValues() {
        Set<String> keys = stringRedisTemplate.keys("*");
        List<String> values = stringRedisTemplate.opsForValue().multiGet(keys);
        return ResponseEntity.ok(values);
    }

    @GetMapping("/exists")
    public ResponseEntity<Boolean> keyExists(@RequestParam String key) {
        Boolean exists = stringRedisTemplate.hasKey(key);
        return ResponseEntity.ok(exists);
    }
}
```

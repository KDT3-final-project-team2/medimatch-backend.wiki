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
public class ExampleController {

    private final StringRedisTemplate stringRedisTemplate;

    public ExampleController(StringRedisTemplate stringRedisTemplate) {
        this.stringRedisTemplate = stringRedisTemplate;
    }

    @GetMapping("/set")
    public void set() {
        stringRedisTemplate.opsForValue().set("key", "value");
    }

    @GetMapping("/set")
    public void set(int duration) {
        stringRedisTemplate.opsForValue().set("key", "value", Duration.ofMinutes(duration));
    }

    @GetMapping("/setifabsent")
    public void setIfAbsent() {
        stringRedisTemplate.opsForValue().setIfAbsent("key", "value");
    }

    @GetMapping("/get")
    public String get() {
        return stringRedisTemplate.opsForValue().get("key");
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
}
```

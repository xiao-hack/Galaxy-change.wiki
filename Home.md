# Galaxy 脚本调用函数与开发指南

本文件详细列出了在 Galaxy 插件钩子脚本（JavaScript / Python / Java）中可以调用的所有核心工具类、数据模型及其详细使用示例与返回值说明。


## 1. 编码转换工具 (`CodeUtil`)

用于处理字节数组 (`byte[]`) 与字符串之间的各类常见编码转换。

| 函数名 | 参数 | 返回值 | 说明 |
| :--- | :--- | :--- | :--- |
| `b64encodeToString` | `byte[] data` | `String` | Base64 编码为字符串 |
| `b64encode` | `byte[] data` | `byte[]` | Base64 编码为字节数组 |
| `b64decode` | `String data` | `byte[]` | Base64 字符串解码为字节数组 |
| `hexEncodeToString` | `byte[] data` | `String` | 字节数组转为十六进制 (Hex) 字符串 |
| `hexEncode` | `byte[] data` | `byte[]` | 字节数组转为 Hex 字节数组 |
| `hexDecode` | `String data` | `byte[]` | 十六进制字符串解码为字节数组 |
| `urlEncode` | `String data` | `String` | URL 编码 (UTF-8) |
| `urlDecode` | `String data` | `String` | URL 解码 (UTF-8) |
| `stringToBytes` | `String data` | `byte[]` | 字符串转字节数组 (UTF-8) |
| `bytesToString` | `byte[] data` | `String` | 字节数组转字符串 (UTF-8) |

**详细示例 (JS):**

- **`b64encodeToString`**: 将字节数组编码为 Base64 字符串
  ```javascript
  var b64Str = CodeUtil.b64encodeToString(CodeUtil.stringToBytes("Galaxy")); // 返回 "R2FsYXh5"
  ```
- **`b64encode`**: 将字节数组编码为 Base64 字节数组
  ```javascript
  var b64Bytes = CodeUtil.b64encode(CodeUtil.stringToBytes("Galaxy")); // 返回 [82, 50, 70, 115, 89, 88, 104, 53]
  ```
- **`b64decode`**: 将 Base64 字符串解码为字节数组
  ```javascript
  var data = CodeUtil.b64decode("R2FsYXh5"); // 返回 [71, 97, 108, 97, 120, 121] (对应 "Galaxy")
  ```
- **`hexEncodeToString`**: 将字节数组转换为十六进制字符串
  ```javascript
  var hexStr = CodeUtil.hexEncodeToString(CodeUtil.stringToBytes("ABC")); // 返回 "414243"
  ```
- **`hexEncode`**: 将字节数组转换为十六进制字节数组
  ```javascript
  var hexBytes = CodeUtil.hexEncode(CodeUtil.stringToBytes("ABC")); // 返回 [52, 49, 52, 50, 52, 51]
  ```
- **`hexDecode`**: 将十六进制字符串解码为字节数组
  ```javascript
  var data = CodeUtil.hexDecode("414243"); // 返回 [65, 66, 67] (对应 "ABC")
  ```
- **`urlEncode`**: URL 编码字符串
  ```javascript
  var encoded = CodeUtil.urlEncode("admin#123"); // 返回 "admin%23123"
  ```
- **`urlDecode`**: URL 解码字符串
  ```javascript
  var decoded = CodeUtil.urlDecode("admin%23123"); // 返回 "admin#123"
  ```
- **`stringToBytes`**: 字符串转换为 UTF-8 字节数组
  ```javascript
  var bytes = CodeUtil.stringToBytes("test"); // 返回 [116, 101, 115, 116]
  ```
- **`bytesToString`**: 字节数组转换为 UTF-8 字符串
  ```javascript
  var str = CodeUtil.bytesToString(request.getContent()); // 返回 "username=admin&password=123"
  ```

## 2. 加密解密核心 (`CryptoUtil`)

`CryptoUtil` 是 Galaxy 中加解密操作的核心类。

> **💡 智能类型适配特性：**
> 所有的 `data`、`secret`、`key` 参数支持直接传入 `String`、`byte[]` 或集合类型，工具内部会自动将其转换为 Java 原生 `byte[]`。

### 2.1 对称加密 (AES / DES / 3DES / SM4 / TEA / XXTEA / RC4)

| 函数名 | 常用 trans (算法/模式/填充) | 参数 | 说明 |
| :--- | :--- | :--- | :--- |
| **`aesEncrypt`** / **`aesDecrypt`** | `AES/ECB/PKCS5Padding`<br>`AES/CBC/PKCS5Padding`<br>`AES/GCM/NoPadding`<br>`AES/*/ZeroBytePadding` | `trans, data, secret, params` | AES 加解密 (支持 128/192/256 位) |
| **`sm4Encrypt`** / **`sm4Decrypt`** | `SM4/ECB/PKCS5Padding`<br>`SM4/CBC/PKCS5Padding`<br>`SM4/GCM/NoPadding`<br>`SM4/*/ZeroBytePadding` | `trans, data, secret, params` | SM4 国密加解密 |
| **`desEncrypt`** / **`desDecrypt`** | `DES/ECB/PKCS5Padding`<br>`DES/CBC/PKCS5Padding` | `trans, data, secret, params` | DES 加解密 |
| **`des3Encrypt`** / **`des3Decrypt`** | `DESede/ECB/PKCS5Padding`<br>`DESede/CBC/PKCS5Padding` | `trans, data, secret, params` | 3DES (TripleDES) 加解密 |
| **`teaEncrypt`** / **`teaDecrypt`** | `"XXTEA"` / `"TEA"` / `"XTEA"` | `trans, data, secret` | TEA / XXTEA 加解密 |
| **`rc4Encrypt`** / **`rc4Decrypt`** | N/A (流密码) | `data, key` | RC4 加解密 |

**详细示例 (JS - 对称加密):**

- **`aesEncrypt (CBC 模式)`**: AES-CBC 模式加密（需提供 IV）
  ```javascript
  var encrypted = CryptoUtil.aesEncrypt("AES/CBC/PKCS5Padding", "hello", "1234567812345678", {"iv": "1234567812345678"}); // 返回 byte[] (加密后的密文字节数组)
  ```
  
- **`aesDecrypt (CBC 模式)`**: AES-CBC 模式解密
  ```javascript
  var decrypted = CryptoUtil.aesDecrypt("AES/CBC/PKCS5Padding", encrypted, "1234567812345678", {"iv": "1234567812345678"}); // 返回 byte[] (解密后的明文字节数组))
  ```
  
- **`sm4Encrypt`**: SM4 国密 CBC 模式加密
  ```javascript
  var sm4Enc = CryptoUtil.sm4Encrypt("SM4/CBC/PKCS5Padding", "hello sm4", "1234567812345678", {"iv": "1234567812345678"}); // 返回 byte[] (SM4 密文字节数组)
  ```
  
- **`sm4Decrypt`**: SM4 国密 CBC 模式解密
  ```javascript
  var sm4Dec = CryptoUtil.sm4Decrypt("SM4/CBC/PKCS5Padding", sm4Enc, "1234567812345678", {"iv": "1234567812345678"}); // 返回 byte[] (SM4 明文字节数组)
  ```

### 2.2 非对称加密 (RSA / SM2)

| 函数名 | 常用 Transformation / 模式 | 参数 | 说明 |
| :--- | :--- | :--- | :--- |
| **`rsaEncrypt`** / **`rsaDecrypt`** | `RSA/ECB/PKCS1Padding`<br>`RSA/ECB/OAEPWithSHA-1AndMGF1Padding`<br>`RSA/ECB/OAEPWithSHA-256AndMGF1Padding`<br>`RSA/ECB/NoPadding` | `trans, data, key` | RSA 加解密。公钥为 X509 字节数组，私钥为 PKCS8 字节数组。支持分块。 |
| **`rsaEncrypt`** / **`rsaDecrypt`** | 默认 `RSA/ECB/PKCS1Padding` | `data, key` | **重载简写**：省略 trans 时默认使用 PKCS1 填充 |
| **`sm2Encrypt`** / **`sm2Decrypt`** | `c1c2c3`<br>`c1c3c2` | `mode, data, key` | SM2 国密加解密。自动兼容 ASN.1(DER)、未压缩 65 字节、压缩 64 字节等格式。 |
| **`sm2Encrypt`** / **`sm2Decrypt`** | 默认 `c1c2c3` | `data, key` | **重载简写**：省略 mode 时默认使用 c1c2c3 模式 |

**详细示例 (JS - 非对称加密):**

- **`rsaEncrypt`**: 使用 RSA 公钥加密（显式指定填充模式）
  ```javascript
  var pubKey = CodeUtil.b64decode("MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA...");
  var rsaEnc = CryptoUtil.rsaEncrypt("RSA/ECB/PKCS1Padding", "sensitive data", pubKey); // 返回 byte[] (RSA 密文字节数组)
  ```
  
- **`rsaDecrypt`**: 使用 RSA 私钥解密（显式指定填充模式）
  ```javascript
  var priKey = CodeUtil.b64decode("MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEA...");
  var rsaDec = CryptoUtil.rsaDecrypt("RSA/ECB/PKCS1Padding", rsaEnc, priKey); // 返回 byte[] (RSA 明文字节数组)
  ```
  
- **`sm2Encrypt`**: 使用 SM2 公钥加密（显式指定 c1c3c2 模式）
  ```javascript
  var sm2PubKey = CodeUtil.hexDecode("04...");
  var sm2Enc = CryptoUtil.sm2Encrypt("c1c3c2", "sm2 plain text", sm2PubKey); // 返回 byte[] (SM2 密文字节数组)
  ```
  
- **`sm2Decrypt`**: 使用 SM2 私钥解密（显式指定 c1c3c2 模式）
  ```javascript
  var sm2PriKey = CodeUtil.hexDecode("...");
  var sm2Dec = CryptoUtil.sm2Decrypt("c1c3c2", sm2Enc, sm2PriKey); // 返回 byte[] (SM2 明文字节数组)
  ```

## 3. 摘要与签名 (`HashUtil`, `MacUtil`, `SignUtil`)

用于计算哈希散列、消息认证码 (HMAC) 与数字签名。

### 3.1 哈希计算 (`HashUtil`)

| 函数名 | 参数 | 返回值 | 说明 |
| :--- | :--- | :--- | :--- |
| `calc` | `String algorithm, byte[] data` | `byte[]` | 计算哈希原始字节数组 |
| `calcToHex` | `String algorithm, byte[] data` | `String` | 计算哈希并返回十六进制小写字符串 |
| `calcToBase64` | `String algorithm, byte[] data` | `String` | 计算哈希并返回 Base64 字符串 |

**详细示例 (JS):**

- **`HashUtil.calcToHex`**: 计算 MD5 十六进制散列
  ```javascript
  var md5Hex = HashUtil.calcToHex("MD5", CodeUtil.stringToBytes("admin")); // 返回 "21232f297a57a5a743894a0e4a801fc3"
  ```
- **`HashUtil.calcToBase64`**: 计算 SHA-256 并返回 Base64
  ```javascript
  var sha256B64 = HashUtil.calcToBase64("SHA-256", CodeUtil.stringToBytes("admin")); // 返回 "jGl25bVBBBW96Qi9Te4V37Fnqch+bYgkcwRj4kdFeO0="
  ```
- **`HashUtil.calc`**: 计算 SM3 国密摘要并返回字节数组
  ```javascript
  var sm3Bytes = HashUtil.calc("SM3", CodeUtil.stringToBytes("admin")); // 返回 byte[] (32 字节哈希值)
  ```

### 3.2 消息认证码 (`MacUtil`)

| 函数名 | 参数 | 返回值 | 说明 |
| :--- | :--- | :--- | :--- |
| `calc` | `String algorithm, byte[] data, byte[] secret` | `byte[]` | 计算 HMAC 原始字节数组 |
| `calcToHex` | `String algorithm, byte[] data, byte[] secret` | `String` | 计算 HMAC 并返回十六进制小写字符串 |
| `calcToBase64` | `String algorithm, byte[] data, byte[] secret` | `String` | 计算 HMAC 并返回 Base64 字符串 |

**详细示例 (JS):**

- **`MacUtil.calcToHex`**: 计算 HmacSHA256 十六进制认证码
  ```javascript
  var hmacHex = MacUtil.calcToHex("HmacSHA256", CodeUtil.stringToBytes("data"), CodeUtil.stringToBytes("secret_key")); // 返回 "d8101a884f932e652fb67ec637f597943c2c1e626ecb001a182d36bf4c06a386"
  ```
- **`MacUtil.calcToBase64`**: 计算 HmacMD5 并返回 Base64
  ```javascript
  var hmacB64 = MacUtil.calcToBase64("HmacMD5", CodeUtil.stringToBytes("data"), CodeUtil.stringToBytes("secret_key")); // 返回 "8yDqQyN1M0rF9d8F8uS9Lg=="
  ```
- **`MacUtil.calc`**: 计算 HmacSM3 并返回字节数组
  ```javascript
  var hmacBytes = MacUtil.calc("HmacSM3", CodeUtil.stringToBytes("data"), CodeUtil.stringToBytes("secret_key")); // 返回 byte[]
  ```

### 3.3 数字签名 (`SignUtil`)

| 函数名 | 参数 | 返回值 | 说明 |
| :--- | :--- | :--- | :--- |
| `sign` | `String algorithm, byte[] data, byte[] privateKey` | `byte[]` | 私钥生成签名原始字节数组 |
| `signToHex` | `String algorithm, byte[] data, byte[] privateKey` | `String` | 私钥生成签名并返回十六进制字符串 |
| `signToBase64` | `String algorithm, byte[] data, byte[] privateKey` | `String` | 私钥生成签名并返回 Base64 字符串 |

**详细示例 (JS):**

- **`SignUtil.signToHex`**: 使用 SHA256withRSA 生成十六进制签名
  ```javascript
  var priKey = CodeUtil.b64decode("MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEA...");
  var signHex = SignUtil.signToHex("SHA256withRSA", CodeUtil.stringToBytes("order_id=1001"), priKey); // 返回 "3a7b5c..." (十六进制签名字符串)
  ```
- **`SignUtil.signToBase64`**: 使用 SHA256withRSA 生成 Base64 签名
  ```javascript
  var signB64 = SignUtil.signToBase64("SHA256withRSA", CodeUtil.stringToBytes("order_id=1001"), priKey); // 返回 "Ontc..." (Base64 签名字符串)
  ```
- **`SignUtil.sign`**: 使用 SM3withSM2 生成国密签名字节数组
  ```javascript
  var sm2PriKey = CodeUtil.hexDecode("...");
  var signBytes = SignUtil.sign("SM3withSM2", CodeUtil.stringToBytes("order_id=1001"), sm2PriKey); // 返回 byte[] (签名结果字节数组)
  ```

---

## 4. 序列化工具 (`JsonUtil`, `YamlUtil`)

### 4.1 JSON 处理 (`JsonUtil`)

| 函数名 | 参数 | 返回值 | 说明 |
| :--- | :--- | :--- | :--- |
| `toJsonStr` | `Object obj` | `String` | 对象序列化为 JSON 字符串 |
| `jsonStrToMap` | `String jsonStr` | `Map` | JSON 字符串反序列化为 Map |
| `jsonStrToList` | `String jsonStr` | `List` | JSON 字符串反序列化为 List |
| `toJson` | `String jsonStr` | `JsonElement` | 解析为 Gson JsonElement 树 |
| `fromJsonStr` | `String jsonStr, Class clazz` | `T` | JSON 字符串转指定 Class 对象 |
| `toMap` | `JsonElement jsonElement` | `Map<String, Object>` | JsonElement 转换为 Map |
| `toList` | `JsonElement jsonElement` | `List<Object>` | JsonElement 转换为 List |

**详细示例 (JS):**

- **`JsonUtil.jsonStrToMap`**: 将 JSON 字符串解析为 Map 对象
  ```javascript
  var map = JsonUtil.jsonStrToMap('{"code": 200, "msg": "success"}'); // 返回 Map {code: 200, msg: "success"}
  ```
- **`JsonUtil.jsonStrToList`**: 将 JSON 数组字符串解析为 List 列表
  ```javascript
  var list = JsonUtil.jsonStrToList('["apple", "banana", "orange"]'); // 返回 List ["apple", "banana", "orange"]
  ```
- **`JsonUtil.toJsonStr`**: 将对象或 Map 序列化为 JSON 字符串
  ```javascript
  var map = {"user": "admin", "role": "root"};
  var jsonStr = JsonUtil.toJsonStr(map); // 返回 "{\"user\":\"admin\",\"role\":\"root\"}"
  ```
- **`JsonUtil.toJson`**: 将 JSON 字符串解析为 Gson JsonElement 树节点
  ```javascript
  var element = JsonUtil.toJson('{"id": 123}'); // 返回 JsonObject 节点对象
  ```
- **`JsonUtil.toMap`**: 将 Gson JsonElement 转换为 Map
  ```javascript
  var mapFromElem = JsonUtil.toMap(element); // 返回 Map {id: 123}
  ```
- **`JsonUtil.toList`**: 将 Gson JsonArray 转换为 List
  ```javascript
  var listElem = JsonUtil.toJson('[1, 2, 3]');
  var listFromElem = JsonUtil.toList(listElem); // 返回 List [1, 2, 3]
  ```

### 4.2 YAML 处理 (`YamlUtil`)

| 函数名 | 参数 | 返回值 | 说明 |
| :--- | :--- | :--- | :--- |
| `toYamlStr` | `Object obj` | `String` | 对象序列化为 YAML 格式字符串 |
| `fromYamlStr` | `String yamlStr, Class clazz` | `T` | YAML 字符串反序列化为指定类型对象 |

**详细示例 (JS):**

- **`YamlUtil.toYamlStr`**: 将 Map 对象转换为 YAML 字符串
  ```javascript
  var config = {"server": {"port": 8080, "host": "127.0.0.1"}};
  var yamlStr = YamlUtil.toYamlStr(config); // 返回 "server:\n  host: 127.0.0.1\n  port: 8080\n"
  ```
- **`YamlUtil.fromYamlStr`**: 将 YAML 字符串解析为 Map 对象
  ```javascript
  var yamlData = "name: galaxy\nversion: 1.0";
  var parsedMap = YamlUtil.fromYamlStr(yamlData, Java.type("java.util.Map").class); // 返回 Map {name: "galaxy", version: 1.0}
  ```

## 5. 字节操作工具 (`ByteUtil`)

用于处理底层二进制数据、密文切片、特征查找与拼接。

| 函数名 | 参数 | 返回值 | 说明 |
| :--- | :--- | :--- | :--- |
| `toHexString` | `byte[] data` | `String` | 字节数组转十六进制字符串 |
| `toBase64String` | `byte[] data` | `String` | 字节数组转 Base64 字符串 |

**详细示例 (JS):**

- **`ByteUtil.toHexString`**: 字节数组转换为十六进制字符串
  ```javascript
  var hex = ByteUtil.toHexString(CodeUtil.stringToBytes("OK")); // 返回 "4f4b"
  ```
- **`ByteUtil.toBase64String`**: 字节数组转换为 Base64 字符串
  ```javascript
  var b64 = ByteUtil.toBase64String(CodeUtil.stringToBytes("OK")); // 返回 "T0s="
  ```

## 6. 随机因子与时间工具 (`FactorUtil`)

| 函数名 | 参数 | 返回值 | 说明 |
| :--- | :--- | :--- | :--- |
| `randomString` | `int len` | `String` | 生成指定长度的随机小写字母+数字字符串 |
| `randomInteger` | `int len` | `Integer` | 生成指定位数的随机整数 |
| `uuid` | N/A | `String` | 生成标准 UUID 字符串 |
| `currentDate` | N/A | `String` | 获取当前日期时间 (`yyyy-MM-dd HH:mm:ss`) |
| `currentTime` | N/A | `Long` | 获取当前毫秒级时间戳 |

**详细示例 (JS):**

- **`FactorUtil.randomString`**: 生成 16 位随机字符（用于 nonce 或 IV）
  ```javascript
  var nonce = FactorUtil.randomString(16); // 返回 "3fa8b1c90d2e4f5a" (示例)
  ```
- **`FactorUtil.randomInteger`**: 生成 6 位随机验证码数字
  ```javascript
  var code = FactorUtil.randomInteger(6); // 返回 583920 (示例)
  ```
- **`FactorUtil.uuid`**: 生成 UUID 字符串
  ```javascript
  var uuidStr = FactorUtil.uuid(); // 返回 "c3e8749a-569d-4c31-893f-846102f3bb4a" (示例)
  ```
- **`FactorUtil.currentDate`**: 获取当前格式化日期时间字符串
  ```javascript
  var nowStr = FactorUtil.currentDate(); // 返回 "2026-09-01 10:30:00"
  ```
- **`FactorUtil.currentTime`**: 获取当前 13 位毫秒级时间戳
  ```javascript
  var ts = FactorUtil.currentTime(); // 返回 1788229800000 (Long 类型)
  ```

## 7. HTTP 模型对象 (`Request`, `Response`)

### 7.1 `Request` 对象函数清单

| 函数名 | 返回类型 | 说明 |
| :--- | :--- | :--- |
| **`getMethod()`** / **`setMethod(str)`** | `String` | 获取 / 修改请求方法（如 `GET`, `POST`） |
| **`getPath()`** / **`setPath(str)`** | `String` | 获取 / 修改请求路径（**不含** Query 字符串） |
| **`getFullPath()`** | `String` | **获取完整路径**（**包含** Query 字符串） |
| **`getUrl()`** | `String` | 获取完整请求 URL（不含 Query） |
| **`getFullUrl()`** | `String` | 获取包含 Query 的完整 URL |
| **`getQuery()`** / **`setQuery(query)`** | `Query` | 获取 / 修改 Query 参数对象 |
| **`getForm()`** / **`setForm(form)`** | `Form` | 获取 / 修改 `application/x-www-form-urlencoded` 表单对象 |
| **`getFormData()`** / **`setFormData(formData)`** | `FormData` | 获取 / 修改 `multipart/form-data` 多部分表单对象 |
| **`getHeaders()`** / **`setHeaders(headers)`** | `Headers` | 获取 / 修改请求头对象 |
| **`getCookies()`** | `Cookies` | 获取解析后的 Cookie 对象集合 |
| **`getContent()`** / **`setContent(byte[])`** | `byte[]` | 获取 / 设置请求体原始字节数组 |
| **`getBody()`** / **`setBody(str)`** | `String` | 获取 / 设置请求体字符串 |
| **`getJson()`** | `Object` | 自动将 Body 解析为 JSON Map 或 List |
| **`toRaw()`** | `byte[]` | 导出请求的完整原始 HTTP 报文字节数组 |

**详细示例 (JS - Request):**

- **`request.getMethod`**: 获取请求方法
  ```javascript
  var method = request.getMethod(); // 返回 "POST"
  ```
- **`request.setMethod`**: 修改请求方法
  ```javascript
  request.setMethod("GET"); // 返回 void (请求方法被修改为 GET)
  ```
- **`request.getPath`**: 获取不带 Query 参数的 URL 路径
  ```javascript
  var path = request.getPath(); // 返回 "/api/v1/user/login"
  ```
- **`request.setPath`**: 修改请求路径
  ```javascript
  request.setPath("/api/v2/user/login"); // 返回 void (请求路径被修改)
  ```
- **`request.getFullPath`**: 获取包含 Query 参数的完整 URL 路径
  ```javascript
  var fullPath = request.getFullPath(); // 返回 "/api/v1/user/login?id=1001&lang=zh"
  ```
- **`request.getUrl`**: 获取不含 Query 参数的完整目标 URL
  ```javascript
  var url = request.getUrl(); // 返回 "https://api.example.com/api/v1/user/login"
  ```
- **`request.getFullUrl`**: 获取包含 Query 参数的完整目标 URL
  ```javascript
  var fullUrl = request.getFullUrl(); // 返回 "https://api.example.com/api/v1/user/login?id=1001&lang=zh"
  ```
- **`request.getBody`**: 获取请求体文本字符串
  ```javascript
  var body = request.getBody(); // 返回 "{\"username\":\"admin\",\"password\":\"123456\"}"
  ```
- **`request.setBody`**: 修改请求体文本字符串
  ```javascript
  request.setBody('{"username":"admin","role":"root"}'); // (请求体被替换)
  ```
- **`request.getContent`**: 获取请求体原始二进制字节数组
  ```javascript
  var contentBytes = request.getContent(); // 返回 byte[] (原始请求体字节数组)
  ```
- **`request.setContent`**: 设置请求体原始二进制字节数组
  ```javascript
  request.setContent(CodeUtil.stringToBytes("new raw content")); 
  ```
- **`request.getJson`**: 获取自动反序列化后的 JSON Map 或 List
  ```javascript
  var json = request.getJson(); // 返回 Map {username: "admin", password: "123"}
  ```
- **`request.toRaw`**: 导出当前 HTTP 请求的完整原始报文字节数组
  ```javascript
  var rawHttpBytes = request.toRaw(); // 返回 byte[] (含请求行、请求头、空行和请求体的完整报文)
  ```

### 7.2 `Response` 对象函数清单

| 函数名 | 返回类型 | 说明 |
| :--- | :--- | :--- |
| **`getStatusCode()`** / **`setStatusCode(int)`** | `int` | 获取 / 修改响应状态码（如 `200`, `403`） |
| **`getReason()`** / **`setReason(str)`** | `String` | 获取 / 修改响应状态短语（如 `OK`, `Forbidden`） |
| **`getHeaders()`** / **`setHeaders(headers)`** | `Headers` | 获取 / 修改响应头对象 |
| **`getContent()`** / **`setContent(byte[])`** | `byte[]` | 获取 / 设置响应体原始字节数组 |
| **`getBody()`** / **`setBody(str)`** | `String` | 获取 / 设置响应体字符串 |
| **`getJson()`** | `Object` | 自动将响应 Body 解析为 JSON Map 或 List |
| **`getContentType()`** | `ContentType` | 获取响应类型枚举 |
| **`toRaw()`** | `byte[]` | 导出响应的完整原始 HTTP 报文字节数组 |

**详细示例 (JS - Response):**

- **`response.getStatusCode`**: 获取 HTTP 响应状态码
  ```javascript
  var code = response.getStatusCode(); // 返回 200
  ```
- **`response.setStatusCode`**: 修改 HTTP 响应状态码
  ```javascript
  response.setStatusCode(403); // 返回 void (状态码被修改为 403)
  ```
- **`response.getReason`**: 获取响应状态短语
  ```javascript
  var reason = response.getReason(); // 返回 "OK"
  ```
- **`response.setReason`**: 修改响应状态短语
  ```javascript
  response.setReason("Forbidden"); // 返回 void (状态短语被修改为 "Forbidden")
  ```
- **`response.getBody`**: 获取响应体文本字符串
  ```javascript
  var body = response.getBody(); // 返回 "{\"code\":0,\"data\":{\"token\":\"abc\"}}"
  ```
- **`response.setBody`**: 修改响应体文本字符串
  ```javascript
  response.setBody('{"code":0,"data":"decrypted_content"}'); // 返回 void
  ```
- **`response.getContent`**: 获取响应体原始二进制字节数组
  ```javascript
  var contentBytes = response.getContent(); // 返回 byte[]
  ```
- **`response.setContent`**: 设置响应体原始二进制字节数组
  ```javascript
  response.setContent(CodeUtil.stringToBytes("new response data")); // 返回 void
  ```
- **`response.getJson`**: 获取自动反序列化后的响应 JSON 对象
  ```javascript
  var json = response.getJson(); // 返回 Map {code: 0, data: {token: "abc"}}
  ```
- **`response.getContentType`**: 获取响应的 ContentType 类型
  ```javascript
  var cType = response.getContentType(); // 返回 ContentType.JSON
  ```
- **`response.toRaw`**: 导出当前 HTTP 响应的完整原始报文字节数组
  ```javascript
  var rawResponseBytes = response.toRaw(); // 返回 byte[] (含状态行、响应头、空行和响应体的完整报文)
  ```

## 8. 参数与集合操作 (`Headers`, `Query`, `Form`, `Cookies`, `FormData`, `UploadFile`)

所有的参数集合均继承自 `Parameters` 泛型映射类，支持单键多值结构。

### 8.1 请求头专用高阶函数 (`Headers`)

**详细示例 (JS):**

- **`headers.getFirst`**: 获取指定 Header 的第一个值（单值提取）
  ```javascript
  var host = headers.getFirst("Host"); // 返回 "api.example.com"
  ```
- **`headers.getFirstIgnoreCase`**: **忽略大小写**获取指定 Header 的第一个值
  ```javascript
  var cType = headers.getFirstIgnoreCase("content-type"); // 返回 "application/json; charset=utf-8"
  ```
- **`headers.getIgnoreCase`**: **忽略大小写**获取指定 Header 的所有值列表
  ```javascript
  var values = headers.getIgnoreCase("set-cookie"); // 返回 List ["a=1; Path=/", "b=2; Path=/"]
  ```
- **`headers.has`**: 精确检查是否存在指定 Header
  ```javascript
  var hasAuth = headers.has("Authorization"); // 返回 true
  ```
- **`headers.hasIgnoreCase`**: **忽略大小写**检查是否存在指定 Header
  ```javascript
  var hasAuth = headers.hasIgnoreCase("authorization"); // 返回 true
  ```
- **`headers.put`**: 覆盖写入 Header（如果存在则覆盖原有全部值）
  ```javascript
  headers.put("X-Custom-Header", "Galaxy-Hook");
  ```
- **`headers.add`**: 追加 Header 值（单键多值）
  ```javascript
  headers.add("Accept", "text/html"); 
  ```
- **`headers.remove`**: 精确移除指定 Header
  ```javascript
  headers.remove("X-Powered-By");
  ```
- **`headers.removeIgnoreCase`**: **忽略大小写**移除指定 Header
  ```javascript
  headers.removeIgnoreCase("content-security-policy");
  ```
- **`headers.replaceIgnoreCase`**: **忽略大小写**替换指定 Header 的值
  ```javascript
  headers.replaceIgnoreCase("content-length", "1024");
  ```
- **`headers.toRawString`**: 将所有请求头格式化输出为标准 HTTP Header 文本
  ```javascript
  var rawHeaderStr = headers.toRawString(); // 返回 "Host: api.example.com\r\nUser-Agent: Mozilla/5.0...\r\n"
  ```
- **`headers.toSimple`**: 将多值 Headers 转换为单值 Map
  ```javascript
  var simpleMap = headers.toSimple(); // 返回 Map<String, String> {"Host": "api.example.com", "Content-Type": "application/json"}
  ```
- **`headers.merge`**: 合并另一个 Headers 集合
  ```javascript
  headers.merge(otherHeaders); // 返回 headers 自身
  ```

### 8.2 Query 参数操作 (`Query`)

**详细示例 (JS):**

- **`query.getFirst`**: 获取指定 Query 参数的单值
  ```javascript
  var query = request.getQuery();
  var id = query.getFirst("id"); // 返回 "1001"
  ```
- **`query.put`**: 覆盖设置 Query 参数
  ```javascript
  query.put("sign", "new_signature_value");
  ```
- **`query.add`**: 追加 Query 参数
  ```javascript
  query.add("tag", "sec"); //
  ```
- **`query.remove`**: 移除 Query 参数
  ```javascript
  query.remove("timestamp"); //
  ```
- **`query.toSimple`**: 将 Query 参数转换为单值 Map
  ```javascript
  var queryMap = query.toSimple(); // 返回 Map {id: "1001", sign: "abc"}
  ```
- **`query.toRawString`**: 格式化输出为 URL Query 字符串
  ```javascript
  var queryStr = query.toRawString(); // 返回 "id=1001&sign=abc"
  ```

### 8.3 URL 表单操作 (`Form`)

**详细示例 (JS):**

- **`form.getFirst`**: 获取 URL 编码表单中的指定字段值
  ```javascript
  var form = request.getForm();
  var username = form.getFirst("username"); // 返回 "admin"
  ```
- **`form.put`**: 覆盖设置表单字段
  ```javascript
  form.put("password", "new_password"); //
  ```
- **`form.remove`**: 移除表单字段
  ```javascript
  form.remove("csrf_token"); //
  ```
- **`form.toRawString`**: 导出为表单请求体格式
  ```javascript
  var formStr = form.toRawString(); // 返回 "username=admin&password=new_password"
  ```

### 8.4 Cookie 操作 (`Cookies`)

**详细示例 (JS):**

- **`request.getCookies`**: 解析请求头中的 Cookie 为 `Cookies` 对象
  ```javascript
  var cookies = request.getCookies(); // 返回 Cookies 对象
  ```
- **`cookies.getFirst`**: 获取指定 Cookie 的值
  ```javascript
  var jsessionId = cookies.getFirst("JSESSIONID"); // 返回 "A1B2C3D4E5F6"
  ```
- **`cookies.put`**: 覆盖设置 Cookie 键值对
  ```javascript
  cookies.put("SESSION", "custom_session_token"); // 返回 cookies 自身
  ```
- **`cookies.remove`**: 移除指定 Cookie 键值对
  ```javascript
  cookies.remove("rememberMe"); //
  ```
- **`cookies.toRawString`**: 导出为标准 Cookie 请求头字符串
  ```javascript
  var cookieHeader = cookies.toRawString(); // 返回 "JSESSIONID=A1B2C3D4E5F6; SESSION=custom_session_token"
  request.getHeaders().put("Cookie", cookieHeader); // 写回请求头
  ```

### 8.5 Multipart 表单与文件上传 (`FormData`, `UploadFile`)

**详细示例 (JS):**

- **`request.getFormData`**: 解析 Multipart 表单项与上传文件
  ```javascript
  var formData = request.getFormData(); // 返回 FormData<Object> 集合
  ```
- **`uploadFile.getFilename`**: 获取上传文件的原始文件名
  ```javascript
  var fileList = formData.get("file");
  var uploadFile = fileList.get(0); // UploadFile 对象
  var fileName = uploadFile.getFilename(); // 返回 "avatar.png"
  ```
- **`uploadFile.getContent`**: 获取上传文件的二进制内容
  ```javascript
  var fileBytes = uploadFile.getContent(); // 返回 byte[] (文件二进制字节数组)
  ```
- **`uploadFile.setContent`**: 替换上传文件的二进制内容（如加密文件后写回）
  ```javascript
  uploadFile.setContent(encryptedFileBytes);
  ```
- **`request.setFormData`**: 将修改后的 Multipart 表单写回请求体（自动生成 Boundary）
  ```javascript
  request.setFormData(formData); 
  ```

## 9. 线程上下文 (`HttpHookThreadData`)

用于跨阶段共享数据或检测流量来源。

| 函数名 | 返回值 | 说明 |
| :--- | :--- | :--- |
| `HttpHookThreadData.getRequest()` | `Request` | 获取当前线程正在处理的原始 Request 对象 |
| `HttpHookThreadData.requestIsFromScanner()` | `boolean` | 判断当前流量是否来自 Burp 被动扫描器或联动扫描器 |

**详细示例 (JS):**

- **`HttpHookThreadData.getRequest`**: 在响应解密阶段获取对应的原始请求信息
  
  ```javascript
  // 处于 hook_response_to_burp 阶段时：
  var originalReq = HttpHookThreadData.getRequest(); // 返回当前响应对应的 Request 对象
  var reqPath = originalReq.getPath(); // 返回 "/api/v1/user/info"
  ```
- **`HttpHookThreadData.requestIsFromScanner`**: 过滤扫描器流量或进行差异化处理
  
  ```javascript
  var fromScanner = HttpHookThreadData.requestIsFromScanner(); // 返回 true 或 false
  if (fromScanner) {
      log.info("Detected scanner traffic, skipping complex crypto");
  }
  ```

## 10. 日志系统 (`log`)

在所有脚本环境中可以直接使用 `log` 对象输出调试信息至 Burp 插件控制台。

**详细示例 (JS):**

- **`log.info`**: 输出常规信息日志（支持 `{}` 占位符）
  ```javascript
  log.info("Hooking request: {} {}", request.getMethod(), request.getFullUrl()); // 控制台输出 "[INFO] Hooking request: POST https://example.com/api"
  ```
- **`log.warn`**: 输出警告日志
  ```javascript
  log.warn("Payload size exceeds limit: {} bytes", request.getContent().length); // 控制台输出 "[WARN] Payload size exceeds limit: ..."
  ```
- **`log.error`**: 输出错误日志
  ```javascript
  log.error("Failed to decrypt response data: {}", err.message); // 控制台输出 "[ERROR] Failed to decrypt..."
  ```
- **`log.debug`**: 输出调试日志
  ```javascript
  log.debug("Raw bytes length: {}", request.getContent().length); // 控制台输出 "[DEBUG] Raw bytes length: ..."
  ```

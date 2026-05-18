# Galaxy 脚本调用函数

本文件详细列出了在 Galaxy 插件钩子脚本（JavaScript/Python/Java）中可以调用的所有核心工具类、模型函数及其详细说明。

## 1. 编码转换工具 (`CodeUtil`)

用于处理字节数组 (`byte[]`) 和字符串之间的各种编码转换。

| 函数名 | 参数 | 返回值 | 说明 |
| :--- | :--- | :--- | :--- |
| `b64encodeToString` | `byte[] data` | `String` | Base64 编码为字符串 |
| `b64decode` | `String data` | `byte[]` | Base64 字符串解码为字节数组 |
| `hexEncodeToString` | `byte[] data` | `String` | 字节数组转为 Hex 字符串 |
| `hexDecode` | `String data` | `byte[]` | Hex 字符串转为字节数组 |
| `urlEncode` | `String data` | `String` | URL 编码 (UTF-8) |
| `urlDecode` | `String data` | `String` | URL 解码 (UTF-8) |
| `stringToBytes` | `String data` | `byte[]` | 字符串转字节数组 (UTF-8) |
| `bytesToString` | `byte[] data` | `String` | 字节数组转字符串 (UTF-8) |

**详细示例 (JS):**

- **`b64encodeToString`**: 将字节数组编码为 Base64 字符串
  ```javascript
  var b64Str = CodeUtil.b64encodeToString(CodeUtil.stringToBytes("Galaxy")); // 返回 "R2FsYXh5"
  ```
- **`b64decode`**: 将 Base64 字符串解码为字节数组
  ```javascript
  var data = CodeUtil.b64decode("R2FsYXh5"); // 返回 [71, 97, 108, 97, 120, 121]
  ```
- **`hexEncodeToString`**: 将字节数组转换为十六进制字符串
  ```javascript
  var hexStr = CodeUtil.hexEncodeToString(CodeUtil.stringToBytes("ABC")); // 返回 "414243"
  ```
- **`hexDecode`**: 将十六进制字符串转换为字节数组
  ```javascript
  var data = CodeUtil.hexDecode("414243"); // 返回 [65, 66, 67]
  ```
- **`urlEncode`**: URL 编码
  ```javascript
  var encoded = CodeUtil.urlEncode("admin#123"); // 返回 "admin%23123"
  ```
- **`urlDecode`**: URL 解码
  ```javascript
  var decoded = CodeUtil.urlDecode("admin%23123"); // 返回 "admin#123"
  ```
- **`stringToBytes`**: 字符串转字节数组
  ```javascript
  var bytes = CodeUtil.stringToBytes("test"); // 返回字节数组形式的 "test"
  ```
- **`bytesToString`**: 字节数组转字符串
  ```javascript
  var str = CodeUtil.bytesToString(request.getContent()); // 将请求体字节转换为字符串
  ```



## 2. 加密解密核心 (`CryptoUtil`)

`CryptoUtil` 是脚本中处理加解密最核心的类。

### 对称加密 (AES/DES/SM4/RC4/XXTEA)

对于对称加密，`params` 是一个 Map（在 JS 中为 `{}`）。
- **CBC/CFB/OFB 模式**: 必须在 params 中提供 `iv`，例如 `{"iv": "1234567812345678"}`。
- **GCM 模式**: 必须提供 `iv`，可选提供 `tLen` (默认 128)。

| 函数名 | 常用 trans (算法/模式/填充) | 参数 | 说明 |
| :--- | :--- | :--- | :--- |
| **`aesEncrypt`** / **`aesDecrypt`** | `AES/*/PKCS5Padding`<br>`AES/*/ZeroBytePadding` | `trans, data, secret, params` | AES 加解密 (支持 128/192/256 位) |
| **`sm4Encrypt`** / **`sm4Decrypt`** | `SM4/*/PKCS5Padding`<br>`SM4/*/ZeroBytePadding` | `trans, data, secret, params` | SM4 国密加解密 |
| **`desEncrypt`** / **`desDecrypt`** | `DES/*/PKCS5Padding` | `trans, data, secret, params` | DES 加解密 |
| **`des3Encrypt`** / **`des3Decrypt`** | `DESede/*/PKCS5Padding` | `trans, data, secret, params` | 3DES (TripleDES) 加解密 |
| **`rc4Encrypt`** / **`rc4Decrypt`** | N/A (流加密) | `data, key` | RC4 加解密 (无需 params) |

> **💡 关于填充模式的提示:**
>
> - `*` 代表ecb/cbc 都可以使用
>
> - **PKCS7Padding / PKCS5Padding**: 在 Galaxy 中两者是通用的（均由 Bouncy Castle 提供支持）。
> - **ZeroBytePadding**: **原生支持**。如果服务端要求数据补 0 齐平块大小且不返回填充长度，请直接使用此模式。

### 非对称加密 (RSA/SM2)

| 函数名 | 常用 Transformation / Mode | 参数 | 说明 |
| :--- | :--- | :--- | :--- |
| **`rsaEncrypt`** / **`rsaDecrypt`** | `RSA/ECB/PKCS1Padding`<br>`RSA/ECB/OAEPWithSHA-1AndMGF1Padding`<br>`RSA/ECB/NoPadding` | `trans, data, key` | RSA 加解密。`key` 为字节数组。 |
| **`sm2Encrypt`** / **`sm2Decrypt`** | `c1c2c3`<br>`c1c3c2` | `mode, data, key` | SM2 国密。`key` 为字节数组。 |

**示例 (JS - AES):**

```javascript
var secret = "1234567812345678";
var iv = "123456781234";
var params = {"iv": iv};
var encrypted = CryptoUtil.aesEncrypt("AES/GCM/NoPadding", "hello", secret, params);
```

**示例 (JS - RSA PKCS1):**
```javascript
var pubKey = CodeUtil.b64decode("MIIBIjANBg...");
var encrypted = CryptoUtil.rsaEncrypt("RSA/ECB/PKCS1Padding", CodeUtil.stringToBytes("data"), pubKey);
```



## 3. 摘要与签名 (`HashUtil`, `MacUtil`, `SignUtil`)

这三组工具类分别用于计算数据摘要、消息认证码和数字签名。它们都提供三种输出格式：
- `calc(...)`: 返回原始字节数组 `byte[]`。
- `calcToHex(...)`: 返回十六进制字符串 `String`。
- `calcToBase64(...)`: 返回 Base64 字符串 `String`。

### 哈希计算 (`HashUtil`)

用于计算数据的不可逆摘要。

| 常用算法 (algorithm) | 说明 |
| :--- | :--- |
| `MD5` | 128 位摘要，常用 |
| `SHA-1` | 160 位摘要 |
| `SHA-256` | 256 位摘要，推荐使用 |
| `SM3` | 国密哈希算法 |

**示例 (JS):**
```javascript
var data = CodeUtil.stringToBytes("hello world");
var md5Hex = HashUtil.calcToHex("MD5", data); // "5eb63bbbe01eeed093cb22bb8f5acdc3"
var sha256Base64 = HashUtil.calcToBase64("SHA-256", data);
```

### 消息认证码 (`MacUtil`)

带密钥的哈希计算，用于验证数据的完整性和真实性。

| 常用算法 (algorithm) | 说明 |
| :--- | :--- |
| `HmacMD5` | 基于 MD5 的 HMAC |
| `HmacSHA256` | 基于 SHA-256 的 HMAC，推荐使用 |
| `HmacSM3` | 基于 SM3 的 HMAC |

**示例 (JS):**
```javascript
var data = CodeUtil.stringToBytes("hello world");
var key = CodeUtil.stringToBytes("secret_key");
var hmacHex = MacUtil.calcToHex("HmacSHA256", data, key);
```

### 数字签名 (`SignUtil`)

使用私钥对数据进行签名。

| 常用算法 (algorithm) | 说明 |
| :--- | :--- |
| `SHA256withRSA` | 使用 RSA 私钥进行 SHA256 签名 |
| `MD5withRSA` | 使用 RSA 私钥进行 MD5 签名 |
| `SM3withSM2` | 使用 SM2 私钥进行 SM3 签名 |

**示例 (JS):**
```javascript
var data = CodeUtil.stringToBytes("hello world");
var privateKey = CodeUtil.b64decode("MIIEvQIBADANB..."); // PKCS8 格式私钥
var signatureHex = SignUtil.signToHex("SHA256withRSA", data, privateKey);
```



## 4. JSON 处理工具 (`JsonUtil`)

| 函数名 | 参数 | 返回值 | 说明 |
| :--- | :--- | :--- | :--- |
| `toJsonStr` | `Object obj` | `String` | 对象序列化为 JSON 字符串 |
| `jsonStrToMap` | `String jsonStr` | `Map` | JSON 字符串转为 Map |
| `jsonStrToList` | `String jsonStr` | `List` | JSON 字符串转为 List |

**示例 (JS):**
```javascript
var map = JsonUtil.jsonStrToMap(request.getBody());
map.put("new_key", "value");
request.setBody(JsonUtil.toJsonStr(map));
```



## 5. 辅助工具 (`FactorUtil`)

用于生成各种随机因子和时间信息。

| 函数名 | 参数 | 说明 |
| :--- | :--- | :--- |
| `randomString` | `int len` | 生成小写字母和数字组成的随机字符串 |
| `randomInteger` | `int len` | 生成随机数字 |
| `uuid` | N/A | 生成 UUID |
| `currentDate` | N/A | 获取当前日期时间字符串 |
| `currentTime` | N/A | 获取当前毫秒时间戳 |

**示例 (JS):**
```javascript
var str = FactorUtil.randomString(8);    // "a1b2c3d4" (示例结果)
var num = FactorUtil.randomInteger(4);   // "1234" (示例结果)
var uuid = FactorUtil.uuid();           // "550e8400-e29b-41d4-a716-446655440000"
var date = FactorUtil.currentDate();    // "2024-05-20 10:30:01"
var ts = FactorUtil.currentTime();      // 1716172201000
```



## 6. HTTP 模型对象 (`Request`, `Response`)

这些是钩子函数的核心入参。以下示例均假设当前处理的是一个标准请求。

### `Request` 对象示例
```javascript
// 假设请求为 POST /api/login?debug=1 HTTP/1.1
var method = request.getMethod();       // "POST"
var path = request.getPath();           // "/api/login"
var body = request.getBody();           // "{\"user\":\"admin\"}" (假设)
var json = request.getJson();           // {user: "admin"} (解析后的对象)

request.setPath("/api/v2/login");        // 修改路径为 /api/v2/login
request.setBody("new_body");            // 修改 Body
```

### `Response` 对象示例
```javascript
// 假设响应为 HTTP/1.1 200 OK
var code = response.getStatusCode();    // 200
var body = response.getBody();           // "success" (假设)

response.setStatusCode(403);            // 修改状态码为 403
```



## 7. 集合操作 (`Headers`, `Query`, `Form`)

这些对象通过 `request.getHeaders()`, `request.getQuery()`, `request.getForm()` 获取。

### 示例 (JS):
```javascript
// 操作 Header
var headers = request.getHeaders();
var ua = headers.get("User-Agent");     // "Mozilla/5.0..."
var hasAuth = headers.has("Authorization"); // false (假设)
headers.put("X-Custom", "Galaxy");      // 添加/覆盖 Header

// 操作 Query 参数 (?id=123)
var query = request.getQuery();
var id = query.get("id");               // "123"
query.put("debug", "true");             // 变为 ?id=123&debug=true

// 操作 Form 表单 (application/x-www-form-urlencoded)
var form = request.getForm();
form.remove("password");                // 从表单中移除 password 字段
```



## 8. 日志系统 (`log`)

在脚本中可以使用 `log` 对象输出调试信息到 Burp 插件控制台。
- `log.info(String format, Object... args)`
- `log.error(String format, Object... args)`
- `log.debug(String format, Object... args)`

**示例:**
```javascript
log.info("Original Request Path: {}", request.getPath());
```

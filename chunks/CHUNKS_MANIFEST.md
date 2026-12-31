# CHUNKS_MANIFEST · givegpt.rar · base64 分块（5 块）

**目标文件**：`givegpt.rar`，25628 字节，SHA-256 `d955db9ad2733438a354f25b77ea453eda312045f01b861b5c3a104527c0b193`。
**拼法**：按 part01 → part05 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 34172 个字符的 base64 串；`base64.b64decode(...)` 后应为 25628 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `ec60b10ff384b8556f5a69e551567369046d947bb791726429bf3e3e9d7270c5` | 6000 | `c304ce9c4565a5357f5ba40c4e010826aea1303650dcdb10ce0625dc63991528` |
| `part02.txt` | 8000 | `45cbddd89da778bd648faf4a8808ab95f3580c85d8c466805a8d39c0cf374e0a` | 6000 | `4d48fe35a9286cf9f68a3f63f1f01b9c4dfdcf53f48323fe44bc4e310ad08df3` |
| `part03.txt` | 8000 | `7bb01afcb714955207e037ffc7c207cecf241230b8253508b0b295dec08e12ff` | 6000 | `ff345fae0accc37f51435571a360a5952a7484fc95cadaf68df3f0f8226a544a` |
| `part04.txt` | 8000 | `1228e47b14d393b8c0f07c642d4b1afd4244e4b2c76b309b623e6d024f324ce1` | 6000 | `aea4191ffed05e92dd20dbaba19c552b780c6aa6beb314d7e99d6ab525573f46` |
| `part05.txt` | 2172 | `a98f7fc293c622cc7f6a8a2ca9576d395f162080a43df55c747b01759f55ee6c` | 1628 | `78861e52f3aa74cc3a51f05cbbc463704c655b1527fb153c60588daa81d9b052` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "ec60b10ff384b8556f5a69e551567369046d947bb791726429bf3e3e9d7270c5", "decoded_bytes": 6000, "decoded_sha256": "c304ce9c4565a5357f5ba40c4e010826aea1303650dcdb10ce0625dc63991528"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "45cbddd89da778bd648faf4a8808ab95f3580c85d8c466805a8d39c0cf374e0a", "decoded_bytes": 6000, "decoded_sha256": "4d48fe35a9286cf9f68a3f63f1f01b9c4dfdcf53f48323fe44bc4e310ad08df3"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "7bb01afcb714955207e037ffc7c207cecf241230b8253508b0b295dec08e12ff", "decoded_bytes": 6000, "decoded_sha256": "ff345fae0accc37f51435571a360a5952a7484fc95cadaf68df3f0f8226a544a"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "1228e47b14d393b8c0f07c642d4b1afd4244e4b2c76b309b623e6d024f324ce1", "decoded_bytes": 6000, "decoded_sha256": "aea4191ffed05e92dd20dbaba19c552b780c6aa6beb314d7e99d6ab525573f46"}, {"part": "part05.txt", "chars": 2172, "text_sha256": "a98f7fc293c622cc7f6a8a2ca9576d395f162080a43df55c747b01759f55ee6c", "decoded_bytes": 1628, "decoded_sha256": "78861e52f3aa74cc3a51f05cbbc463704c655b1527fb153c60588daa81d9b052"}]
```


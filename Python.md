# Dictionary
### `get()` 跟 `[]` 的差別。
看以下的例子
```
myDict = {"a": 1, "b": 2}
```
用`[]`取值
```
myDict["a"]   # ✅ 回傳 1
myDict["c"]   # ❌ KeyError: 'c'
```
用`get()`取值
```
myDict.get("a")        # ✅ 回傳 1
myDict.get("c")        # ✅ 回傳 None，不會報錯
myDict.get("c", 0)     # ✅ 回傳 0（自己給預設值）
```
* 結論：`[]`的keys一定要存在，否則會報錯;`.get()`若keys不存在，則會回傳Default(None)
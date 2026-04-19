# 💠 AOS Skill: Windows-CLI-Output-Standard
tags: #python #windows #encoding

## 1. 问题模式
在 Windows PowerShell/CMD 环境下，Python 的 `print()` 默认遵循 GBK 编码，输出 Emoji 或非 ASCII 字符时会触发 `UnicodeEncodeError`。

## 2. 解决方案 (Pattern)
在执行逻辑前注入以下编码对齐代码：

```python
import sys
import io

if sys.platform == "win32":
    sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8')
```

## 3. 验证方式
运行 `python -c "print('🟢 OK')"`，若不报错且显示正常，则对齐成功。

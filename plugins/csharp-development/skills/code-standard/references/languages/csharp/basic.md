# C# / .NET 檢查點
## C# 語言特性

### 數字
1. 數字類 Primitive Types 在運算時應考慮溢位風險。

### 字串
1. 當字串串接（`str1 + str2 + str.....`）可能影響效能時，應使用 `StringBuilder` 或是 `Span<T>`、`Memory<T>` 家族的物件。

## 排版風格
### 縮排與簡化
1. 禁止為了省行數而移除大括號，以下是允許的風格：
    ``` csharp
    if (true)
    {
        return true;
    }
    ```

    ``` csharp
    bool Finction()
    {
        return true;
    }
    ```
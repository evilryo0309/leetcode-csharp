# leetcode-csharp

用 C# 練 LeetCode 題目的紀錄。

*English: My LeetCode practice in C#, with problems 1 to 4 solved in one top-level program and checked by `Debug.Assert`.*

## 這是什麼

一個 .NET 5 主控台專案。所有題目都寫在 `Program.cs`，每題是一個區域函式，上方註解附題號與題目連結，下方用 `Debug.Assert` 放幾組輸入與預期答案當檢查。

| 題號 | 題目 | 狀態 |
| --- | --- | --- |
| 1 | [Two Sum](https://leetcode.com/problems/two-sum/) | 已解 |
| 2 | [Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) | 已解 |
| 3 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | 已解 |
| 4 | [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) | 已解 |
| 5 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) | 只有函式骨架與檢查，還沒解 |

`ListNode.cs` 是第 2 題用的單向鏈結串列節點。

## 我練了什麼

2021 年 10 月寫的。解法偏直覺，多用 LINQ，第 3 題還用了 C# 的範圍語法（`s[index..]`）。中途改過一次練習方式（commit `77528d0`），把原本放在 `Solution` 類別裡的題目改成 `Program.cs` 裡的區域函式，再補上 `Debug.Assert` 當成簡單的測試。

## 技術

- C#（top-level statements、LINQ）
- .NET 5 主控台應用程式
- 授權 Licence：我的解法用 [MIT 授權](LICENSE)。題目、函式簽名、範例和 `ListNode` 的定義來自 LeetCode，不包含在內。*My solutions are under the MIT licence. The problems, signatures, examples and `ListNode` definition are LeetCode's and are not covered.*

## 怎麼執行

```
dotnet run
```

`Debug.Assert` 只在 Debug 組態生效，`dotnet run` 預設就是 Debug。第 5 題還沒解，所以它的檢查會失敗。

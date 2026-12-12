---
title: "LeetCode 字符串八题：双指针、KMP 与滑动窗口"
slug: "leetcode-string-eight-problems"
description: "把字符串章节的八道题刷完之后整理的一篇笔记：反转与回文用双指针，异位词用 26 长度计数数组，子串匹配从暴力过渡到 KMP，最长回文用中心扩展，找所有异位词用定长滑动窗口。每题给出思路、代码和容易写错的边界。"
publishedAt: 2026-12-12
category: "算法"
tags: ["LeetCode", "字符串", "双指针", "KMP", "滑动窗口"]
draft: false
---

# LeetCode 字符串八题：双指针、KMP 与滑动窗口

> 副标题：把字符串章节的八道题按方法归成五组，附代码、复杂度和每道题最容易写错的边界。

2026.12.12

字符串这一章一共八道题，五道简单三道中等，题号分别是 344、125、242、14、28、151、5、438。题目本身不难，但几乎每道题都踩在同一个分歧点上：是开新空间图省事，还是原地操作省内存。这篇按方法归类记录，重点写清楚每种套路的适用边界和容易写错的地方。

运行环境：Python 3.12（LeetCode 在线判题）

八道题按方法可以分成五组：双指针处理反转和回文、计数数组处理字符频次、KMP 处理子串查找、中心扩展处理最长回文、滑动窗口处理定长子串统计。分组之后会发现，真正需要记的模板只有三个：双指针、26 长度计数数组、滑动窗口。

## 一、双指针：反转与判回文（344、125）

344 反转字符串要求原地修改，最直接的做法是首尾两个指针向中间靠，逐对交换。循环条件是 `i < j`，不是 `i <= j`，否则中间那个元素会和自己换一次，虽然结果没错，但多一次无意义的操作。

```python
class Solution:
    def reverseString(self, s: list[str]) -> None:
        i, j = 0, len(s) - 1
        while i < j:
            s[i], s[j] = s[j], s[i]
            i += 1
            j -= 1
```

125 验证回文串多了两个条件：只考虑字母和数字，且忽略大小写。常见写法是先过滤出一个新字符串再判断，代码短，但多开了 O(n) 空间。既然 344 已经练过双指针，这里就直接在**原字符串上跳着走**：

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        i, j = 0, len(s) - 1
        while i < j:
            while i < j and not s[i].isalnum():
                i += 1
            while i < j and not s[j].isalnum():
                j -= 1
            if s[i].lower() != s[j].lower():
                return False
            i += 1
            j -= 1
        return True
```

两个内层 `while` 都必须带 `i < j` 这个前置条件，否则遇到全是不合法字符的输入（比如 `",.,"`）时指针会越界或者两指针交叉后继续比较。

## 二、计数：异位词与公共前缀（242、14）

242 有效的字母异位词，判断两个字符串的字符组成是否完全相同。第一反应是用哈希表统计，但这题限定了小写字母，所以**长度 26 的数组**比字典更快也更省内存：下标就是 `ord(ch) - ord('a')`，值就是出现次数。

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s) != len(t):
            return False
        cnt = [0] * 26
        for ch in s:
            cnt[ord(ch) - ord("a")] += 1
        for ch in t:
            cnt[ord(ch) - ord("a")] -= 1
            if cnt[ord(ch) - ord("a")] < 0:
                return False
        return True
```

这里有两个细节。一是**先比长度**，长度不等直接返回，省掉后面所有计算。二是第二遍遍历时一旦计数减到负数就提前返回，说明 `t` 里某个字符比 `s` 多，不必等整个数组遍历完。

14 最长公共前缀用的是纵向扫描：以第一个字符串为基准，逐列比较所有字符串的同一位置字符，一旦某个串在这一列缺失或者字符不同，前面那段就是答案。

```python
class Solution:
    def longestCommonPrefix(self, strs: list[str]) -> str:
        if not strs:
            return ""
        for i in range(len(strs[0])):
            c = strs[0][i]
            for s in strs[1:]:
                if i == len(s) or s[i] != c:
                    return strs[0][:i]
        return strs[0]
```

判空不能省。另外 `i == len(s)` 这个判断必须写在 `s[i] != c` 前面，利用短路求值避免索引越界——最短的那个串决定了前缀的上限。

## 三、子串匹配：从暴力到 KMP（28）

28 找出字符串中第一个匹配项的下标。暴力解法是枚举每个起点，逐字符比较，最坏 O(n·m)：

```python
class Solution:
    def strStr(self, haystack: str, needle: str) -> int:
        n, m = len(haystack), len(needle)
        for i in range(n - m + 1):
            if haystack[i : i + m] == needle:
                return i
        return -1
```

注意起点范围是 `n - m + 1`，写成 `n - m` 会漏掉最后一个可能的匹配位置。

暴力解在 LeetCode 上能过，但题目本身期待的是 KMP。KMP 解决的是暴力法里最浪费的一步：失配之后，已经匹配上的那一段前缀信息被完全丢掉，从下一个位置重新比。KMP 通过一个 `next` 数组把这段信息存下来，失配时模式串回退到「最长相等前后缀」的下一个位置，主串指针永不回退。

```python
class Solution:
    def strStr(self, haystack: str, needle: str) -> int:
        m = len(needle)
        # nxt[i]：needle[:i+1] 的最长相等前后缀长度
        nxt = [0] * m
        j = 0
        for i in range(1, m):
            while j > 0 and needle[i] != needle[j]:
                j = nxt[j - 1]
            if needle[i] == needle[j]:
                j += 1
            nxt[i] = j

        j = 0
        for i, ch in enumerate(haystack):
            while j > 0 and ch != needle[j]:
                j = nxt[j - 1]
            if ch == needle[j]:
                j += 1
                if j == m:
                    return i - m + 1
        return -1
```

构建 `next` 和匹配这两段的骨架几乎一样，都是「失配就按 `nxt[j-1]` 回退，匹配就 `j += 1`」。区别在于构建时比较的是模式串自己，匹配时比较的是模式串和主串。KMP 的复杂度是 O(n + m)。

## 四、原地反转：单词级反转（151）

151 反转字符串中的单词，要求把 `"the sky is blue"` 变成 `"blue is sky the"`，并且要处理多余空格——首尾空格去掉，单词之间只保留一个。

思路分两步：**先把整个字符串反转，再逐个单词反转回来**。整体反转之后单词顺序对了但每个单词是倒的，局部再转一次就恢复。这和 344 是同一个操作，只是作用域从整个串缩小到了单词。

```python
class Solution:
    def reverseWords(self, s: str) -> str:
        s = s[::-1]
        res = []
        i = 0
        while i < len(s):
            while i < len(s) and s[i] == " ":
                i += 1
            if i >= len(s):
                break
            j = i
            while j < len(s) and s[j] != " ":
                j += 1
            res.append(s[i:j][::-1])
            i = j
        return " ".join(res)
```

跳空格的那段循环是整个题的关键：它同时解决了「多个连续空格」和「首尾空格」两种情况，最后用 `join` 拼回去时天然只保留单个空格。用 Python 的 `" ".join(reversed(s.split()))` 一行就能过，但那就绕过了这道题想练的原地操作。

## 五、最长回文子串：中心扩展（5）

5 最长回文子串要求返回子串本身而不是长度，所以除了记录最大长度，还要记录起点。

中心扩展的思路是：回文串一定有一个中心，从这个中心向两边扩，两边字符相同就继续，不同就停。难点在于**中心有两种**：奇数长度的回文中心是一个字符（比如 `"aba"` 的中心是 `b`），偶数长度的中心是两个字符之间的间隙（比如 `"abba"` 的中心在两个 `b` 之间）。所以每个位置要扩两次。

```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        start, end = 0, 0

        def expand(l: int, r: int) -> tuple[int, int]:
            while l >= 0 and r < len(s) and s[l] == s[r]:
                l -= 1
                r += 1
            return l + 1, r - 1

        for i in range(len(s)):
            l1, r1 = expand(i, i)      # 奇数长度
            l2, r2 = expand(i, i + 1)  # 偶数长度
            if r1 - l1 > end - start:
                start, end = l1, r1
            if r2 - l2 > end - start:
                start, end = l2, r2
        return s[start : end + 1]

```

`expand` 返回的是 `l + 1` 和 `r - 1`，因为循环退出时 `l` 和 `r` 已经多走了一步，越过了回文边界。这是中心扩展最容易写错的地方，返回成 `l` 和 `r` 会让答案多带一个字符。

时间复杂度 O(n²)，空间 O(1)。马拉车算法能优化到 O(n)，但实现复杂度高，面试里中心扩展通常就够。

## 六、定长滑动窗口：找所有异位词（438）

438 找到字符串中所有字母异位词，要在 `s` 里找出所有是 `p` 的异位词的子串，返回起始下标。子串长度固定等于 `p` 的长度，这就是典型的**定长滑动窗口**。

做法是维护两个 26 长度数组：`need` 记录 `p` 的字符频次，`window` 记录当前窗口内的频次。窗口每次右移一格，右边界进一个字符，左边界出一个字符，然后比较两个数组是否相等。

```python
class Solution:
    def findAnagrams(self, s: str, p: str) -> list[int]:
        n, m = len(s), len(p)
        if n < m:
            return []
        need = [0] * 26
        window = [0] * 26
        for ch in p:
            need[ord(ch) - ord("a")] += 1
        res = []
        for i in range(n):
            window[ord(s[i]) - ord("a")] += 1
            if i >= m:
                window[ord(s[i - m]) - ord("a")] -= 1
            if i >= m - 1 and window == need:
                res.append(i - m + 1)
        return res
```

三个边界要留意：`n < m` 时直接返回空；窗口只在长度达到 `m` 之后才开始判等（`i >= m - 1`）；左边界的下标是 `i - m` 而不是 `i - m + 1`。

比较两个数组是 O(26)，可以当作常数。如果想把这步也省掉，可以额外维护一个「差异计数器」，记录当前有多少个字符的频次不一致，窗口移动时增量更新，判等就变成 O(1)。这题数据量小，两种写法都能过，但差异计数是滑动窗口更通用的写法。

## 七、八题速查

| 题号 | 题目                 | 难度 | 方法                | 时间          | 空间      |
| ---- | -------------------- | ---- | ------------------- | ------------- | --------- |
| 344  | 反转字符串           | 简单 | 双指针交换          | O(n)          | O(1)      |
| 125  | 验证回文串           | 简单 | 跳过非字母数字      | O(n)          | O(1)      |
| 242  | 有效的字母异位词     | 简单 | 26 长度计数数组     | O(n)          | O(1)      |
| 14   | 最长公共前缀         | 简单 | 纵向逐列扫描        | O(n·m)        | O(1)      |
| 28   | 找出第一个匹配项下标 | 简单 | 暴力 / KMP          | O(n·m)/O(n+m) | O(1)/O(m) |
| 151  | 反转字符串中的单词   | 中等 | 整体反转 + 逐词反转 | O(n)          | O(n)      |
| 5    | 最长回文子串         | 中等 | 中心扩展（奇偶）    | O(n²)         | O(1)      |
| 438  | 找所有字母异位词     | 中等 | 定长滑动窗口 + 计数 | O(n)          | O(1)      |

## 小结

这八道题刷下来，真正需要背的模板只有三个：

1. **双指针**：首尾向中间靠，适用于反转、判回文这类对称性操作。写的时候盯住循环条件 `i < j` 和内层指针的越界判断。
2. **26 长度计数数组**：只要题目限定小写字母，就用数组代替哈希表，下标换算固定是 `ord(ch) - ord('a')`。
3. **滑动窗口**：定长窗口靠「右进左出」维护，判等可以用数组比较或者差异计数器；不定长窗口则要靠 `while` 收缩左边界。

另外两个是特定题型的解法：KMP 的 `next` 数组构建和中心扩展的奇偶双中心。前者模板化程度高，背下来就能套；后者要注意 `expand` 返回值要减一。

还有一点体会是，这几道题里「能不能原地做」几乎是唯一的区分点。344、125、151 都明确要求原地或者暗示 O(1) 空间，而 242、438 用固定大小的计数数组，空间也是 O(1)。字符串题的空间复杂度通常不是瓶颈，但面试时能不能主动说出「这里可以不开新串」往往就是加分项。

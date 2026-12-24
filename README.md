# algorithm-Java

个人 Java 算法入门练习归档，写于 2022 年 7 月至 8 月，共 54 份力扣（LeetCode）题解，另有一个位运算小例子。

![Java](https://img.shields.io/badge/Java-8-ED8B00?logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 使用方式

每个 `.java` 文件对应一道题。大部分文件里的 `Solution` 类就是题解，可以直接复制到力扣提交；仓库没有测试用例。

用 IDEA 打开即可浏览，也可以用 Maven 检查编译：

```bash
mvn compile
```

## 题解索引

### 算法入门（14 天）

按力扣「算法入门」学习计划的顺序完成。

| 天数 | 题号 | 题目 | 难度 | 题解 |
| --- | --- | --- | --- | --- |
| 1 | 704 | [二分查找](https://leetcode.cn/problems/binary-search/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E4%B8%80%E5%A4%A9/%E4%BA%8C%E5%88%86%E6%9F%A5%E6%89%BE.java) |
| 1 | 278 | [第一个错误的版本](https://leetcode.cn/problems/first-bad-version/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E4%B8%80%E5%A4%A9/%E7%AC%AC%E4%B8%80%E4%B8%AA%E9%94%99%E8%AF%AF%E7%9A%84%E7%89%88%E6%9C%AC.java) |
| 1 | 35 | [搜索插入位置](https://leetcode.cn/problems/search-insert-position/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E4%B8%80%E5%A4%A9/%E6%90%9C%E7%B4%A2%E6%8F%92%E5%85%A5%E4%BD%8D%E7%BD%AE.java) |
| 2 | 977 | [有序数组的平方](https://leetcode.cn/problems/squares-of-a-sorted-array/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E4%BA%8C%E5%A4%A9/%E6%9C%89%E5%BA%8F%E6%95%B0%E7%BB%84%E7%9A%84%E5%B9%B3%E6%96%B9.java) |
| 2 | 189 | [轮转数组](https://leetcode.cn/problems/rotate-array/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E4%BA%8C%E5%A4%A9/%E8%BD%AE%E8%BD%AC%E6%95%B0%E7%BB%84.java) |
| 3 | 283 | [移动零](https://leetcode.cn/problems/move-zeroes/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E4%B8%89%E5%A4%A9/%E7%A7%BB%E5%8A%A8%E9%9B%B6.java) |
| 3 | 167 | [两数之和 II - 输入有序数组](https://leetcode.cn/problems/two-sum-ii-input-array-is-sorted/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E4%B8%89%E5%A4%A9/%E4%B8%A4%E6%95%B0%E4%B9%8B%E5%92%8C_II_%E8%BE%93%E5%85%A5%E6%9C%89%E5%BA%8F%E6%95%B0%E7%BB%84.java) |
| 4 | 344 | [反转字符串](https://leetcode.cn/problems/reverse-string/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%9B%9B%E5%A4%A9/%E5%8F%8D%E8%BD%AC%E5%AD%97%E7%AC%A6%E4%B8%B2.java) |
| 4 | 557 | [反转字符串中的单词 III](https://leetcode.cn/problems/reverse-words-in-a-string-iii/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%9B%9B%E5%A4%A9/%E5%8F%8D%E8%BD%AC%E5%AD%97%E7%AC%A6%E4%B8%B2%E4%B8%AD%E7%9A%84%E5%8D%95%E8%AF%8D_III.java) |
| 5 | 876 | [链表的中间结点](https://leetcode.cn/problems/middle-of-the-linked-list/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E4%BA%94%E5%A4%A9/%E9%93%BE%E8%A1%A8%E7%9A%84%E4%B8%AD%E9%97%B4%E7%BB%93%E7%82%B9.java) |
| 5 | 19 | [删除链表的倒数第 N 个结点](https://leetcode.cn/problems/remove-nth-node-from-end-of-list/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E4%BA%94%E5%A4%A9/%E5%88%A0%E9%99%A4%E9%93%BE%E8%A1%A8%E7%9A%84%E5%80%92%E6%95%B0%E7%AC%AC_N_%E4%B8%AA%E7%BB%93%E7%82%B9.java) |
| 6 | 3 | [无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%85%AD%E5%A4%A9/%E6%97%A0%E9%87%8D%E5%A4%8D%E5%AD%97%E7%AC%A6%E7%9A%84%E6%9C%80%E9%95%BF%E5%AD%90%E4%B8%B2.java) |
| 6 | 567 | [字符串的排列](https://leetcode.cn/problems/permutation-in-string/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%85%AD%E5%A4%A9/%E5%AD%97%E7%AC%A6%E4%B8%B2%E7%9A%84%E6%8E%92%E5%88%97.java) |
| 7 | 733 | [图像渲染](https://leetcode.cn/problems/flood-fill/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E4%B8%83%E5%A4%A9/%E5%9B%BE%E5%83%8F%E6%B8%B2%E6%9F%93.java) |
| 7 | 695 | [岛屿的最大面积](https://leetcode.cn/problems/max-area-of-island/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E4%B8%83%E5%A4%A9/%E5%B2%9B%E5%B1%BF%E7%9A%84%E6%9C%80%E5%A4%A7%E9%9D%A2%E7%A7%AF.java) |
| 8 | 617 | [合并二叉树](https://leetcode.cn/problems/merge-two-binary-trees/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%85%AB%E5%A4%A9/%E5%90%88%E5%B9%B6%E4%BA%8C%E5%8F%89%E6%A0%91.java) |
| 8 | 116 | [填充每个节点的下一个右侧节点指针](https://leetcode.cn/problems/populating-next-right-pointers-in-each-node/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%85%AB%E5%A4%A9/%E5%A1%AB%E5%85%85%E6%AF%8F%E4%B8%AA%E8%8A%82%E7%82%B9%E7%9A%84%E4%B8%8B%E4%B8%80%E4%B8%AA%E5%8F%B3%E4%BE%A7%E8%8A%82%E7%82%B9%E6%8C%87%E9%92%88.java) |
| 9 | 542 | [01 矩阵](https://leetcode.cn/problems/01-matrix/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E4%B9%9D%E5%A4%A9/_01%E7%9F%A9%E9%98%B5.java) |
| 9 | 994 | [腐烂的橘子](https://leetcode.cn/problems/rotting-oranges/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E4%B9%9D%E5%A4%A9/%E8%85%90%E7%83%82%E7%9A%84%E6%A9%98%E5%AD%90.java) |
| 10 | 21 | [合并两个有序链表](https://leetcode.cn/problems/merge-two-sorted-lists/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%8D%81%E5%A4%A9/%E5%90%88%E5%B9%B6%E4%B8%A4%E4%B8%AA%E6%9C%89%E5%BA%8F%E9%93%BE%E8%A1%A8.java) |
| 10 | 206 | [反转链表](https://leetcode.cn/problems/reverse-linked-list/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%8D%81%E5%A4%A9/%E5%8F%8D%E8%BD%AC%E9%93%BE%E8%A1%A8.java) |
| 11 | 77 | [组合](https://leetcode.cn/problems/combinations/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%8D%81%E4%B8%80%E5%A4%A9/%E7%BB%84%E5%90%88.java) |
| 11 | 46 | [全排列](https://leetcode.cn/problems/permutations/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%8D%81%E4%B8%80%E5%A4%A9/%E5%85%A8%E6%8E%92%E5%88%97.java) |
| 11 | 784 | [字母大小写全排列](https://leetcode.cn/problems/letter-case-permutation/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%8D%81%E4%B8%80%E5%A4%A9/%E5%AD%97%E6%AF%8D%E5%A4%A7%E5%B0%8F%E5%86%99%E5%85%A8%E6%8E%92%E5%88%97.java) |
| 12 | 70 | [爬楼梯](https://leetcode.cn/problems/climbing-stairs/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%8D%81%E4%BA%8C%E5%A4%A9/%E7%88%AC%E6%A5%BC%E6%A2%AF.java) |
| 12 | 198 | [打家劫舍](https://leetcode.cn/problems/house-robber/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%8D%81%E4%BA%8C%E5%A4%A9/%E6%89%93%E5%AE%B6%E5%8A%AB%E8%88%8D.java) |
| 12 | 120 | [三角形最小路径和](https://leetcode.cn/problems/triangle/) | 中等 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%8D%81%E4%BA%8C%E5%A4%A9/%E4%B8%89%E8%A7%92%E5%BD%A2%E6%9C%80%E5%B0%8F%E8%B7%AF%E5%BE%84%E5%92%8C.java) |
| 13 | 231 | [2 的幂](https://leetcode.cn/problems/power-of-two/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%8D%81%E4%B8%89%E5%A4%A9/_2%E7%9A%84%E5%B9%82.java) |
| 13 | 191 | [位1的个数](https://leetcode.cn/problems/number-of-1-bits/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%8D%81%E4%B8%89%E5%A4%A9/%E4%BD%8D1%E7%9A%84%E4%B8%AA%E6%95%B0.java) |
| 14 | 190 | [颠倒二进制位](https://leetcode.cn/problems/reverse-bits/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%8D%81%E5%9B%9B%E5%A4%A9/%E9%A2%A0%E5%80%92%E4%BA%8C%E8%BF%9B%E5%88%B6%E4%BD%8D.java) |
| 14 | 136 | [只出现一次的数字](https://leetcode.cn/problems/single-number/) | 简单 | [代码](src/main/java/%E7%AE%97%E6%B3%95%E5%85%A5%E9%97%A8/%E7%AC%AC%E5%8D%81%E5%9B%9B%E5%A4%A9/%E5%8F%AA%E5%87%BA%E7%8E%B0%E4%B8%80%E6%AC%A1%E7%9A%84%E6%95%B0%E5%AD%97.java) |

### LeetBook：数组和字符串

| 题号 | 题目 | 难度 | 题解 |
| --- | --- | --- | --- |
| 35 | [搜索插入位置](https://leetcode.cn/problems/search-insert-position/) | 简单 | [代码](src/main/java/LeetBook/%E6%95%B0%E7%BB%84%E5%92%8C%E5%AD%97%E7%AC%A6%E4%B8%B2/%E6%95%B0%E7%BB%84%E7%AE%80%E4%BB%8B/%E6%90%9C%E7%B4%A2%E6%8F%92%E5%85%A5%E4%BD%8D%E7%BD%AE.java) |
| 56 | [合并区间](https://leetcode.cn/problems/merge-intervals/) | 中等 | [代码](src/main/java/LeetBook/%E6%95%B0%E7%BB%84%E5%92%8C%E5%AD%97%E7%AC%A6%E4%B8%B2/%E6%95%B0%E7%BB%84%E7%AE%80%E4%BB%8B/%E5%90%88%E5%B9%B6%E5%8C%BA%E9%97%B4.java) |
| 724 | [寻找数组的中心下标](https://leetcode.cn/problems/find-pivot-index/) | 简单 | [代码](src/main/java/LeetBook/%E6%95%B0%E7%BB%84%E5%92%8C%E5%AD%97%E7%AC%A6%E4%B8%B2/%E6%95%B0%E7%BB%84%E7%AE%80%E4%BB%8B/%E5%AF%BB%E6%89%BE%E6%95%B0%E7%BB%84%E7%9A%84%E4%B8%AD%E5%BF%83%E7%B4%A2%E5%BC%95.java) |
| 498 | [对角线遍历](https://leetcode.cn/problems/diagonal-traverse/) | 中等 | [代码](src/main/java/LeetBook/%E6%95%B0%E7%BB%84%E5%92%8C%E5%AD%97%E7%AC%A6%E4%B8%B2/%E4%BA%8C%E7%BB%B4%E6%95%B0%E7%BB%84%E7%AE%80%E4%BB%8B/%E5%AF%B9%E8%A7%92%E7%BA%BF%E9%81%8D%E5%8E%86.java) |
| 面试题 01.07 | [旋转矩阵](https://leetcode.cn/problems/rotate-matrix-lcci/) | 中等 | [代码](src/main/java/LeetBook/%E6%95%B0%E7%BB%84%E5%92%8C%E5%AD%97%E7%AC%A6%E4%B8%B2/%E4%BA%8C%E7%BB%B4%E6%95%B0%E7%BB%84%E7%AE%80%E4%BB%8B/%E6%97%8B%E8%BD%AC%E7%9F%A9%E9%98%B5.java) |
| 面试题 01.08 | [零矩阵](https://leetcode.cn/problems/zero-matrix-lcci/) | 中等 | [代码](src/main/java/LeetBook/%E6%95%B0%E7%BB%84%E5%92%8C%E5%AD%97%E7%AC%A6%E4%B8%B2/%E4%BA%8C%E7%BB%B4%E6%95%B0%E7%BB%84%E7%AE%80%E4%BB%8B/%E9%9B%B6%E7%9F%A9%E9%98%B5.java) |

### 每日一题

| 题号 | 题目 | 难度 | 题解 |
| --- | --- | --- | --- |
| 2 | [两数相加](https://leetcode.cn/problems/add-two-numbers/) | 中等 | [代码](src/main/java/%E6%AF%8F%E6%97%A5%E4%B8%80%E9%A2%98/%E4%B8%A4%E6%95%B0%E7%9B%B8%E5%8A%A0.java) |
| 7 | [整数反转](https://leetcode.cn/problems/reverse-integer/) | 中等 | [代码](src/main/java/%E6%AF%8F%E6%97%A5%E4%B8%80%E9%A2%98/%E6%95%B4%E6%95%B0%E5%8F%8D%E8%BD%AC.java) |
| 50 | [Pow(x, n)](https://leetcode.cn/problems/powx-n/) | 中等 | [代码](src/main/java/%E6%AF%8F%E6%97%A5%E4%B8%80%E9%A2%98/Pow.java) |
| 102 | [二叉树的层序遍历](https://leetcode.cn/problems/binary-tree-level-order-traversal/) | 中等 | [代码](src/main/java/%E6%AF%8F%E6%97%A5%E4%B8%80%E9%A2%98/%E4%BA%8C%E5%8F%89%E6%A0%91%E7%9A%84%E5%B1%82%E5%BA%8F%E9%81%8D%E5%8E%86.java) |
| 203 | [移除链表元素](https://leetcode.cn/problems/remove-linked-list-elements/) | 简单 | [代码](src/main/java/%E6%AF%8F%E6%97%A5%E4%B8%80%E9%A2%98/%E7%A7%BB%E9%99%A4%E9%93%BE%E8%A1%A8%E5%85%83%E7%B4%A0.java) |
| 592 | [分数加减运算](https://leetcode.cn/problems/fraction-addition-and-subtraction/) | 中等 | [代码](src/main/java/%E6%AF%8F%E6%97%A5%E4%B8%80%E9%A2%98/%E5%88%86%E6%95%B0%E5%8A%A0%E5%87%8F%E8%BF%90%E7%AE%97.java) |
| 622 | [设计循环队列](https://leetcode.cn/problems/design-circular-queue/) | 中等 | [代码](src/main/java/%E6%AF%8F%E6%97%A5%E4%B8%80%E9%A2%98/%E8%AE%BE%E8%AE%A1%E5%BE%AA%E7%8E%AF%E9%98%9F%E5%88%97.java) |
| 1331 | [数组序号转换](https://leetcode.cn/problems/rank-transform-of-an-array/) | 简单 | [代码](src/main/java/%E6%AF%8F%E6%97%A5%E4%B8%80%E9%A2%98/%E6%95%B0%E7%BB%84%E5%BA%8F%E5%8F%B7%E8%BD%AC%E6%8D%A2.java) |

### 排序类型题目

| 题号 | 题目 | 难度 | 题解 |
| --- | --- | --- | --- |
| 88 | [合并两个有序数组](https://leetcode.cn/problems/merge-sorted-array/) | 简单 | [代码](src/main/java/%E6%8E%92%E5%BA%8F%E7%B1%BB%E5%9E%8B%E9%A2%98%E7%9B%AE/%E5%90%88%E5%B9%B6%E4%B8%A4%E4%B8%AA%E6%9C%89%E5%BA%8F%E6%95%B0%E7%BB%84.java) |
| 169 | [多数元素](https://leetcode.cn/problems/majority-element/) | 简单 | [代码](src/main/java/%E6%8E%92%E5%BA%8F%E7%B1%BB%E5%9E%8B%E9%A2%98%E7%9B%AE/%E5%A4%9A%E6%95%B0%E5%85%83%E7%B4%A0.java) |
| 217 | [存在重复元素](https://leetcode.cn/problems/contains-duplicate/) | 简单 | [代码](src/main/java/%E6%8E%92%E5%BA%8F%E7%B1%BB%E5%9E%8B%E9%A2%98%E7%9B%AE/%E5%AD%98%E5%9C%A8%E9%87%8D%E5%A4%8D%E5%85%83%E7%B4%A0.java) |
| 242 | [有效的字母异位词](https://leetcode.cn/problems/valid-anagram/) | 简单 | [代码](src/main/java/%E6%8E%92%E5%BA%8F%E7%B1%BB%E5%9E%8B%E9%A2%98%E7%9B%AE/%E6%9C%89%E6%95%88%E7%9A%84%E5%AD%97%E6%AF%8D%E5%BC%82%E4%BD%8D%E8%AF%8D.java) |

### 合集（LeetCode Editor 插件生成）

| 题号 | 题目 | 难度 | 题解 |
| --- | --- | --- | --- |
| 13 | [罗马数字转整数](https://leetcode.cn/problems/roman-to-integer/) | 简单 | [代码](src/main/java/%E5%90%88%E9%9B%86/leetcode/editor/cn/%5B13%5D%E7%BD%97%E9%A9%AC%E6%95%B0%E5%AD%97%E8%BD%AC%E6%95%B4%E6%95%B0.java) |
| 26 | [删除有序数组中的重复项](https://leetcode.cn/problems/remove-duplicates-from-sorted-array/) | 简单 | [代码](src/main/java/%E5%90%88%E9%9B%86/leetcode/editor/cn/%5B26%5D%E5%88%A0%E9%99%A4%E6%9C%89%E5%BA%8F%E6%95%B0%E7%BB%84%E4%B8%AD%E7%9A%84%E9%87%8D%E5%A4%8D%E9%A1%B9.java) |
| 27 | [移除元素](https://leetcode.cn/problems/remove-element/) | 简单 | [代码](src/main/java/%E5%90%88%E9%9B%86/leetcode/editor/cn/%5B27%5D%E7%A7%BB%E9%99%A4%E5%85%83%E7%B4%A0.java) |
| 69 | [x 的平方根](https://leetcode.cn/problems/sqrtx/) | 简单 | [代码](src/main/java/%E5%90%88%E9%9B%86/leetcode/editor/cn/%5B69%5Dx%20%E7%9A%84%E5%B9%B3%E6%96%B9%E6%A0%B9%20.java) |
| 78 | [子集](https://leetcode.cn/problems/subsets/) | 中等 | [代码](src/main/java/%E5%90%88%E9%9B%86/leetcode/editor/cn/%5B78%5D%E5%AD%90%E9%9B%86.java) |

### 其他

- [位运算交换](src/main/java/%E4%BD%8D%E8%BF%90%E7%AE%97%E4%BA%A4%E6%8D%A2.java)：用异或交换两个变量

## 许可证

代码使用 [MIT](LICENSE) 许可证。题目及「合集」中的题目描述来自[力扣](https://leetcode.cn)，权利归原权利人所有。

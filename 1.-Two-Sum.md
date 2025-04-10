# 题目描述

见[leetcode官网](https://leetcode.com/problems/two-sum/)。

# 无脑暴力解
```go
func twoSum(nums []int, target int) []int {
    for i := range nums {
        for j := i + 1; j < len(nums); j++ {
            if nums[i] + nums[j] == target {
                return []int{i, j}
            }
        }
    }
    return nil
}
```

# 优化分析

上述解法，时间复杂度为 $O(nˆ2)$，空间复杂度为 $O(1)$，相差2个level ==> 通过 **"以空间换时间"** 的思想，将时空复杂度都改造为 $O(n)$:
> **内嵌的for循环用于在数组内找到另一个 "满足条件" 的元素**，这种查找场景，可以通过`hash table`来快速实现。

```go
func twoSum(nums []int, target int) []int {
    // 1. 构建hash table
    numToIdxMap := make(map[int]int)
    for i, num := range nums {
        numToIdxMap[num] = i // 当有重复数字时，此处会覆盖之前的index值 (保存last index)
    }
    // 2. 遍历数组元素，查找对应的complement
    for i, num := range nums {
        complement := target - num
	if j, exist := numToIdxMap[complement]; exist && j != i { // 条件j != i：不能复用同一个元素
            return []int{i, j}
        }
    }
    return nil
}
```

上述解法，将2个嵌套的for循环，改为2个并列的for循环，时空复杂度均为 $O(n)$。

# 最优解

```go
func twoSum(nums []int, target int) []int {
    numToIdxMap := make(map[int]int)
    for i, num := range nums {
        complement := target - num
        if j, exist := numToIdxMap[complement]; exist {
            return []int{j, i}
        }
	numToIdxMap[num] = i
    }
    return nil
}
```

上述解法被普遍认为是最优解（AI、人类大神等），时空复杂度均为 $O(n)$。

这种解法，将hash table的构建，和元素遍历找complement，合到了同一个for loop里，逻辑上可以解释为 [[参考]](https://github.com/halfrost/LeetCode-Go/blob/master/leetcode/0001.Two-Sum/README.md)：

1. **顺序扫描数组。对每一个元素，在 map 中查找能组合给定值的另一半数字。**
2. **如果找到了，直接返回 2 个数字的下标即可。**
3. **如果没找到，就把这个数字及其下标存入 map 中，待后续扫到 "另一半" 数字的时候，再取出来返回结果。**
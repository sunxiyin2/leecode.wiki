Leecode Notes

1.单调栈，接雨水
新增元素和栈顶元素比较，用于求数组找你改右边第一个比其大或小的元素
``
class Solution:
    def trap(self, height: List[int]) -> int:
        n = len(height)
        water = 0
        stack = list()
        if n <3:
            return water
        for i, h in enumerate(height):
            while stack and h > height[stack[-1]]:
                top = stack.pop()
                if not stack:
                    break
                left = stack[-1]
                currWidth = i - left -1
                currHeight = min(height[left], height[i]) - height[top]
                water += currHeight *currWidth
            stack.append(i)
        return water
``
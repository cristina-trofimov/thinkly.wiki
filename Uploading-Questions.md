# Uploading Questions as an Admin

Questions can be created using the following JSON format:
```json
{
  "question_name": "Two Sum",
  "question_description": "Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to `target`. You may assume that each input would have exactly one solution, and you may not use the same element twice.",
  "media": "https://assets.thinkly.com/images/two-sum-diagram.png",
  "difficulty": "easy",
  "preset_code": "class Solution:\n    def twoSum(self, nums: List[int], target: int) -> List[int]:\n        ",
  "from_string_function": "lambda s: [int(x) for x in s.split(',')]",
  "to_string_function": "lambda x: str(x)",
  "template_solution": "class Solution:\n    def twoSum(self, nums: List[int], target: int) -> List[int]:\n        prevMap = {}\n        for i, n in enumerate(nums):\n            diff = target - n\n            if diff in prevMap:\n                return [prevMap[diff], i]\n            prevMap[n] = i",
   "tags": [
     "Array",
     "Hash Table",
     "Top 100"
   ],
   "testcases": [
     [
       "[2,7,11,15], 9",
       "[0,1]"
     ],
     [
        "[3,2,4], 6",
        "[1,2]"
     ],
     [
        "[3,3], 6",
        "[0,1]"
     ]
  ]
}
```
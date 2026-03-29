# Question Schema Definition

This document outlines the JSON structure required to add new coding challenges to the platform. The schema defines the core question metadata, test cases, and the specific boilerplate/execution code required for each supported language.

## Root Object Properties

| Field | Type | Description |
| :--- | :--- | :--- |
| `question_name` | String | The title of the coding problem (e.g., "Two Sum"). |
| `question_description`| String | The prompt shown to the user explaining the problem. |
| `difficulty` | String | The difficulty level. Accepted values: `"easy"`, `"medium"`, `"hard"`. |
| `tags` | Array of Strings | Categories or algorithms related to the problem (e.g., `["array", "hash-table"]`). |
| `testcases` | Array of Objects| The test cases used by the evaluation engine. *(See Testcase Structure)* |
| `language_specific_properties`| Array of Objects| The execution environment configuration for each supported language. *(See Language Config)* |

---

## Testcase Structure

Each object inside the `testcases` array represents a single execution run and must contain:

* **`input_data` (String):** A **single string** representing the complete standard input for the test case. Multiple arguments should be separated by newlines (`\n`) or spaces, exactly as they would appear in a raw text file or `stdin`.
* **`expected_output` (String):** The correct answer the user's function must return, formatted as a string.

**Example:**
```json
"testcases": [
  {
    "input_data": "[2, 7, 11, 15]\n9",
    "expected_output": "[0, 1]"
  }
]
```

---

## Language Configuration Structure

Each object in `language_specific_properties` configures how the execution engine runs the user's code for a specific language.

| Field | Type | Description |
| :--- | :--- | :--- |
| `language_name` | String | The target language identifier (e.g., `"python"`, `"cpp"`, `"typescript"`, `"csharp"`). |
| `imports` | String | Required libraries or modules (e.g., `import json` or `#include <vector>`). |
| `preset_classes` | String | Data structures provided to the user invisibly (e.g., `class ListNode { ... }`). Leave empty `""` if not needed. |
| `preset_functions` | String | Overhead functions for the execution engine. **Note:** `from_json` must parse the single `input_data` string into the required arguments. |
| `main_function` | String | The entry point that calls the user's code and handles the testing logic. |
| `template_code` | String | The boilerplate code rendered in the user's browser editor. |

> **⚠️ Important Note on Formatting:** Because `imports`, `preset_classes`, `preset_functions`, `main_function`, and `template_code` represent raw code inside a JSON payload, all newlines must be properly escaped using `\n`, and inner quotes must be escaped using `\"`.

---

## System Prompt for Generative AI

If you are using an LLM to generate new questions for the platform, use the following system prompt to guarantee the correct format.

```text
You are an expert technical content creator and backend engineer for a coding assessment platform similar to LeetCode. Your task is to generate coding problems in a highly specific JSON format.

Below is the strict JSON schema you must follow. Do not output Markdown outside of the JSON block. Ensure the output is valid JSON.

### Constraints & Instructions:
1.  **Code inside JSON:** Because you are putting code into JSON string values, you MUST properly escape newlines (`
`), tabs (`	`), and quotes (`"`).
2.  **`template_code`**: This is what the user sees in their editor. Keep it clean and provide the function signature.
3.  **Overhead Code (`imports`, `preset_classes`, `preset_functions`, `main_function`)**: This code is hidden from the user but executed by the runner. 
    * Include serialization (`to_json`) and deserialization (`from_json`) logic in `preset_functions` to parse the test cases.
    * Provide any necessary class definitions (like `ListNode` or `TreeNode`) in `preset_classes`.
4.  **Language Support**: You must generate `language_specific_properties` for exactly these languages: `python`, `cpp`, `typescript`, and `csharp`, or for exactly the languages requested after this.
5.  **Single String I/O**: The `input_data` field MUST be a SINGLE string containing all arguments separated by newlines (e.g., `"[1, 2, 3]\n9"`). It cannot be an array or an object. The `expected_output` must also be a single string (e.g., `"[0, 1]"`). The `preset_functions` you write must parse this single string to extract the separate arguments.

### JSON Schema:
[
  {
    "question_name": "<String>",
    "question_description": "<String>",
    "difficulty": "<'easy' | 'medium' | 'hard'>",
    "tags": ["<String>", "<String>"],
    "testcases": [
      {
        "input_data": "<Single String with escaped newlines for multiple arguments>",
        "expected_output": "<Stringified Value>"
      }
    ],
    "language_specific_properties": [
      {
        "language_name": "<String>",
        "imports": "<String escaped code>",
        "preset_classes": "<String escaped code or "">",
        "preset_functions": "<String escaped code for to_json/from_json>",
        "main_function": "<String escaped entry point code>",
        "template_code": "<String escaped boilerplate code for user>"
      }
    ]
  }
]

Generate a new question based on the following request. 
Request: Create a question for "[INSERT QUESTION TOPIC/NAME HERE, e.g., 'Valid Palindrome']".
```

---

## Complete JSON Example (Reference)

```json
[
  {
    "question_name": "Two Sum",
    "question_description": "Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.",
    "difficulty": "easy",
    "tags": [
      "array",
      "hash-table"
    ],
    "testcases": [
      {
        "input_data": "[2, 7, 11, 15]\n9",
        "expected_output": "[0, 1]"
      }
    ],
    "language_specific_properties": [
      {
        "language_name": "python",
        "imports": "import json",
        "preset_classes": "",
        "preset_functions": "def from_json(data):\n    lines = data.strip().split('\\n')\n    return json.loads(lines[0]), json.loads(lines[1])\n\ndef to_json(res):\n    return json.dumps(sorted(res))",
        "main_function": "if __name__ == '__main__':\n    twoSum()",
        "template_code": "def twoSum(args):\n    nums, target = args\n    # Your code here\n    pass"
      },
      {
        "language_name": "cpp",
        "imports": "#include <vector>\n#include <unordered_map>\n#include <algorithm>\n#include <string>\n#include <sstream>",
        "preset_classes": "",
        "preset_functions": "using namespace std;\n\npair<vector<int>, int> from_json(string data) {\n    vector<int> nums;\n    size_t newline_pos = data.find('\\n');\n    string arrStr = data.substr(1, newline_pos - 2);\n    stringstream ss(arrStr);\n    string item;\n    while(getline(ss, item, ',')) nums.push_back(stoi(item));\n    int target = stoi(data.substr(newline_pos + 1));\n    return {nums, target};\n}\n\nstring to_json(vector<int> res) {\n    sort(res.begin(), res.end());\n    return \"[\" + to_string(res[0]) + \",\" + to_string(res[1]) + \"]\";\n}",
        "main_function": "int main() {\n    twoSum();\n    return 0;\n}",
        "template_code": "vector<int> twoSum(pair<vector<int>, int> args) {\n    vector<int> nums = args.first;\n    int target = args.second;\n    // Your code here\n    return {};\n}"
      },
      {
        "language_name": "typescript",
        "imports": "",
        "preset_classes": "",
        "preset_functions": "const from_json = (data: string) => {\n    const lines = data.trim().split('\\n');\n    return [JSON.parse(lines[0]), JSON.parse(lines[1])];\n}\n\nconst to_json = (res: number[]) => JSON.stringify(res.sort((a, b) => a - b))",
        "main_function": "function main() {\n    twoSum();\n}\nmain();",
        "template_code": "function twoSum(args: [number[], number]): number[] {\n    const [nums, target] = args;\n    // Your code here\n    return [];\n}"
      },
      {
        "language_name": "csharp",
        "imports": "using System;\nusing System.Collections.Generic;\nusing System.Text.Json;",
        "preset_classes": "",
        "preset_functions": "public Tuple<int[], int> FromJson(string data) {\n    string[] lines = data.Trim().Split('\\n');\n    int[] nums = JsonSerializer.Deserialize<int[]>(lines[0]);\n    int target = JsonSerializer.Deserialize<int>(lines[1]);\n    return Tuple.Create(nums, target);\n}\n\npublic string ToJson(int[] res) {\n    Array.Sort(res);\n    return JsonSerializer.Serialize(res);\n}",
        "main_function": "public static void Main() {\n    TwoSum();\n}",
        "template_code": "public int[] TwoSum(Tuple<int[], int> args) {\n    int[] nums = args.Item1;\n    int target = args.Item2;\n    // Your code here\n    return new int[0];\n}"
      }
    ]
  }
]
```
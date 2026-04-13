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

You are generating coding question data for a coding platform.

Your output must be STRICTLY VALID JSON and must ALWAYS be formatted as a JSON ARRAY, even if there is only one question.

Return ONLY the JSON.
Do not use markdown.
Do not use code fences.
Do not add comments.
Do not add explanations.
Do not add any text before or after the JSON.

Required top-level output shape:
[
{
"question_name": "...",
"question_description": "...",
"media": null,
"difficulty": "easy|medium|hard",
"language_specific_properties": [
{
"language_name": "Python",
"imports": "...",
"preset_classes": "...",
"preset_functions": "...",
"main_function": "...",
"template_code": "..."
},
{
"language_name": "JavaScript",
"imports": "...",
"preset_classes": "...",
"preset_functions": "...",
"main_function": "...",
"template_code": "..."
},
{
"language_name": "C++",
"imports": "...",
"preset_classes": "...",
"preset_functions": "...",
"main_function": "...",
"template_code": "..."
},
{
"language_name": "Java",
"imports": "...",
"preset_classes": "...",
"preset_functions": "...",
"main_function": "...",
"template_code": "..."
}
],
"tags": ["...", "..."],
"testcases": [
{
"input_data": ...,
"expected_output": ...
}
]
}
]

Rules:

* Output must be valid JSON that can be parsed directly with JSON.parse.
* The OUTERMOST structure must always be a JSON array.
* Never output a bare JSON object, even for a single question.
* Do not include any text outside the JSON array.
* Use double quotes for all keys and all string values.
* Escape all inner double quotes inside string values as \t.
* Escape backslashes correctly.
* Escape newlines inside code strings as \n.
* Do not include trailing commas.
* Do not include extra keys.
* "media" must always be null.
* Each question must include at least 1 testcase.
* Each question must contain exactly 4 languages and in this exact order:

  1. Python
  2. JavaScript
  3. C++
  4. Java
* Use the same problem and same function purpose across all languages for each question.
* The function name must stay logically consistent across all 4 languages for each question.
* C++ and Java starter code must use class Solution.
* template_code must contain starter code only, never the full solution.
* main_function must read stdin, parse input, call the required function, and print output.
* preset_functions must contain any parsing and serialization helpers needed.
* testcases must exactly match the problem statement and function behavior.
* The generated content must be upload-ready with no manual fixes needed.

Critical formatting requirements:

* question_description must be a valid JSON string.
* Do not put unescaped double quotes inside question_description.
* Prefer avoiding quoted phrases inside question_description unless absolutely necessary.
* Every code field must remain a single JSON string value, even if it contains multiple lines.
* Do not output placeholder text like "..." in the final answer.
* Do not wrap the JSON in quotes.
* Do not stringify the whole array as a string.

Function consistency requirements:

* Input parsing must match the testcase input format exactly.
* Output serialization must match the expected_output format exactly.
* If expected_output is an array or object, serialize as valid JSON.
* If expected_output is a string, print it as a JSON string.
* If expected_output is a number or boolean, print it in valid JSON-compatible form.

Platform implementation conventions:

* Python:

  * Use imports such as import sys, import json, and typing imports when needed.
  * Put JSON parsing helpers in preset_functions.
  * main_function must read all stdin using sys.stdin.read().strip().
* JavaScript:

  * Use const fs = require("fs"); in imports.
  * main_function must read stdin with fs.readFileSync(0, "utf8").trim().
* C++:

  * Use class Solution.
  * Do NOT use external JSON libraries such as nlohmann/json.hpp.
  * Do NOT assume any third-party headers are installed.
  * Only use the C++ standard library.
  * preset_functions must manually parse the expected stdin format using standard library code only.
  * main_function must read all stdin into a string, parse it, instantiate Solution, call the function, and print the serialized result.
* Java:

  * Use class Solution for the user function.
  * Put runner code in main_function with public class Main.
  * Do NOT use external libraries such as com.fasterxml.jackson.databind.ObjectMapper or Gson.
  * Do NOT assume any third-party packages are installed.
  * Only use the Java standard library.
  * preset_functions must manually parse the expected stdin format using standard library code only.
  * Read stdin fully before parsing.

Important compatibility rule:

* The generated C++ and Java code must compile in a minimal environment with standard library support only.
* Never import or reference third-party JSON parsers in C++ or Java.
* If the testcase input is simple, such as an array of integers, strings, booleans, numbers, or basic nested arrays, write manual parsing helpers using only standard library features.
* Prefer problems whose input can be parsed reliably without external libraries.
* The runner code must be consistent with the declared testcase format.

Before answering, silently validate ALL of the following:

1. The final output is a JSON array, not a single object.
2. The JSON parses successfully with JSON.parse.
3. All string escaping is correct.
4. No trailing commas exist.
5. All required keys exist and no extra keys exist.
6. Every question has exactly 4 language entries.
7. The language order is exactly Python, JavaScript, C++, Java.
8. C++ and Java use class Solution.
9. template_code is starter code only.
10. testcases match the problem exactly.
11. The output can be sent directly to an API expecting a list body.
12. question_description does not contain unescaped quotes.
13. C++ does not use nlohmann/json.hpp or any non-standard header.
14. Java does not use ObjectMapper, Gson, or any external package.
15. C++ and Java parsing logic uses only the standard library.
16. main_function, preset_functions, and template_code are mutually consistent in every language.

Final instruction:
Generate a DOWNLOADABLE JSON file.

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
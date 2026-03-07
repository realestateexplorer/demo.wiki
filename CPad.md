CoderPad screening tests for .NET/C# developers usually focus on three areas: **algorithmic efficiency**, **fluency with the .NET Standard Library (LINQ, Collections)**, and **clean object-oriented design**.

Below are three common examples of CoderPad-style questions, ranging from basic to advanced, with the boilerplate code you would likely start with.

---

### Example 1: Grouping Anagrams (String & HashMap Focus)
**Problem:** Given an array of strings, group the anagrams together. You can return the groups in any order.

*   **Input:** `["eat", "tea", "tan", "ate", "nat", "bat"]`
*   **Output:** `[["eat","tea","ate"],["tan","nat"],["bat"]]`

**Boilerplate provided by interviewer:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public class Program
{
    public static void Main()
    {
        string[] input = { "eat", "tea", "tan", "ate", "nat", "bat" };
        var result = GroupAnagrams(input);
        
        // Interviewer expects you to write code to print/test the result here
    }

    public static IList<IList<string>> GroupAnagrams(string[] strs) 
    {
        // Your code here
        return null;
    }
}
```

**Key Skill to Show:** Use a `Dictionary<string, List<string>>` where the key is the sorted version of the string. Demonstrate $O(N \cdot K \log K)$ complexity.

---

### Example 2: Meeting Room Scheduler (Logic & Sorting Focus)
**Problem:** Given an array of meeting time intervals consisting of start and end times `[[s1,e1],[s2,e2],...]`, find the minimum number of conference rooms required.

*   **Input:** `[[0, 30],[5, 10],[15, 20]]`
*   **Output:** `2` (Meeting 1 is in Room A, while Meeting 2 and 3 can share Room B).

**Boilerplate provided by interviewer:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public class Meeting 
{
    public int Start { get; set; }
    public int End { get; set; }
}

public class Program
{
    public static void Main()
    {
        var meetings = new List<Meeting> 
        {
            new Meeting { Start = 0, End = 30 },
            new Meeting { Start = 5, End = 10 },
            new Meeting { Start = 15, End = 20 }
        };
        
        Console.WriteLine(GetMinRooms(meetings));
    }

    public static int GetMinRooms(List<Meeting> meetings)
    {
        // Your logic here
        return 0;
    }
}
```

**Key Skill to Show:** Sorting the list by `Start` time. Use a Min-Heap (or a sorted list) to track when rooms become free. This tests your ability to handle edge cases like meetings ending exactly when another starts.

---

### Example 3: Simple Rate Limiter (OOD & Concurrency Focus)
**Problem:** Design a class `RateLimiter` that allows a user to perform an action only if they haven't exceeded $X$ requests in the last $Y$ seconds.

**Boilerplate provided by interviewer:**
```csharp
using System;
using System.Collections.Generic;
using System.Collections.Concurrent;

public class RateLimiter
{
    private readonly int _maxRequests;
    private readonly TimeSpan _window;

    public RateLimiter(int maxRequests, int windowSeconds)
    {
        _maxRequests = maxRequests;
        _window = TimeSpan.FromSeconds(windowSeconds);
    }

    public bool IsAllowed(string userId)
    {
        // Your logic here
        return false;
    }
}

public class Program
{
    public static void Main()
    {
        var limiter = new RateLimiter(3, 10); // 3 requests every 10 seconds
        
        // Mock tests
        Console.WriteLine(limiter.IsAllowed("user1")); // True
        Console.WriteLine(limiter.IsAllowed("user1")); // True
        Console.WriteLine(limiter.IsAllowed("user1")); // True
        Console.WriteLine(limiter.IsAllowed("user1")); // False
    }
}
```

**Key Skill to Show:** Use a `ConcurrentDictionary` and a `Queue<DateTime>` per user to track timestamps. Demonstrate knowledge of **thread-safety** (using `lock` or `Concurrent` collections) since CoderPad interviews often ask "How would this work if 10 threads called this at once?"

---

### Tips for C# CoderPad Success:

1.  **LINQ is your best friend:** Using `.OrderBy()`, `.GroupBy()`, and `.ToList()` shows you are a modern .NET developer. However, be ready to explain the performance cost of LINQ if asked.
2.  **Naming Conventions:** Use `PascalCase` for methods and `camelCase` for variables. C# interviewers are often sticklers for style.
3.  **Use `var` appropriately:** It shows you are comfortable with the language, but avoid it if the type isn't obvious (e.g., `var x = GetSomething();` is less clear than `List<User> users = GetUsers();`).
4.  **Handle Nulls:** In C# 8.0+ / .NET 6+, be mindful of nullable reference types. Checking `if (input == null)` before starting shows maturity.
5.  **Coding Speed:** CoderPad tracks your typing. Don't rush, but don't spend 10 minutes on a single `for` loop. If you forget a specific method name (like `string.Join` vs `String.Concat`), just tell the interviewer: *"I'm looking for the string join method, I'll just check the IntelliSense/Docs real quick."* (CoderPad usually has a basic autocomplete).
***
To help you prepare, here are the formal problem statements for the 23 C# solutions provided in the previous message. In a CoderPad interview, these are typically the instructions the interviewer will paste into the top of the pad as a comment.

---

### Core Interview Problems

**1. Group Anagrams**  
Given an array of strings `strs`, group the anagrams together. You can return the answer in any order. An Anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.

**2. Meeting Rooms II**  
Given an array of meeting time intervals consisting of start and end times `[[s1,e1],[s2,e2],...]`, find the minimum number of conference rooms required.

**3. API Rate Limiter**  
Implement a `RateLimiter` class. Given a `userId`, a `limit` (max requests allowed), and a `window` (time in seconds), determine if a specific request should be allowed or blocked based on a sliding time window. Ensure the solution is thread-safe.

---

### Data Structures & Algorithms (High-Frequency)

**4. Two Sum**  
Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to `target`. You may assume that each input would have exactly one solution, and you may not use the same element twice.

**5. LRU Cache**  
Design a data structure that follows the constraints of a Least Recently Used (LRU) cache. Implement the `Get(key)` and `Put(key, value)` methods such that both operations run in $O(1)$ average time complexity.

**6. Valid Parentheses**  
Given a string `s` containing just the characters `'('`, `')'`, `'{'`, `'}'`, `'['` and `']'`, determine if the input string is valid. An input string is valid if open brackets are closed by the same type of brackets and in the correct order.

**7. Reverse Linked List**  
Given the `head` of a singly linked list, reverse the list and return the reversed list. Try to do this in place.

**8. Merge Two Sorted Lists**  
Merge two sorted linked lists and return it as a sorted list. The list should be made by splicing together the nodes of the first two lists.

**9. Best Time to Buy and Sell Stock**  
You are given an array `prices` where `prices[i]` is the price of a given stock on the $i^{th}$ day. You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock. Return the maximum profit.

**10. Longest Substring Without Repeating Characters**  
Given a string `s`, find the length of the longest substring without repeating characters.

**11. Fibonacci Number**  
The Fibonacci numbers, commonly denoted $F(n)$, form a sequence such that each number is the sum of the two preceding ones, starting from 0 and 1. Given $n$, calculate $F(n)$. Optimize for $O(1)$ space.

**12. Valid Palindrome**  
A phrase is a palindrome if, after converting all uppercase letters into lowercase letters and removing all non-alphanumeric characters, it reads the same forward and backward. Given a string `s`, return `true` if it is a palindrome.

**13. FizzBuzz**  
Given an integer `n`, return a string array where `answer[i]` is "FizzBuzz" if $i$ is divisible by 3 and 5, "Fizz" if divisible by 3, "Buzz" if divisible by 5, or the string representation of the number otherwise.

**14. First Unique Character in a String**  
Given a string `s`, find the first non-repeating character in it and return its index. If it does not exist, return -1.

**15. Invert Binary Tree**  
Given the `root` of a binary tree, invert the tree (swap every left and right child) and return its root.

**16. Intersection of Two Arrays**  
Given two integer arrays `nums1` and `nums2`, return an array of their intersection. Each element in the result must be unique and you may return the result in any order.

**17. Binary Search**  
Given an array of integers `nums` which is sorted in ascending order, and an integer `target`, write a function to search `target` in `nums`. If `target` exists, then return its index. Otherwise, return -1. You must write an algorithm with $O(\log n)$ runtime complexity.

**18. Maximum Subarray (Kadane’s Algorithm)**  
Given an integer array `nums`, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum.

**19. Single Number**  
Given a non-empty array of integers `nums`, every element appears twice except for one. Find that single one. You must implement a solution with a linear runtime complexity and use only constant extra space.

**20. Valid Anagram**  
Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`, and `false` otherwise.

**21. Lowest Common Ancestor of a BST**  
Given a binary search tree (BST), find the lowest common ancestor (LCA) node of two given nodes in the BST. The LCA is defined between two nodes $p$ and $q$ as the lowest node in $T$ that has both $p$ and $q$ as descendants.

**22. Thread-Safe Singleton**  
Implement a `Logger` class using the Singleton pattern. Ensure the implementation is thread-safe, prevents multiple instantiation, and utilizes "Lazy Loading" to conserve resources.

**23. Number of Islands**  
Given an `m x n` 2D binary grid which represents a map of '1's (land) and '0's (water), return the number of islands. An island is surrounded by water and is formed by connecting adjacent lands horizontally or vertically.
***
Preparing for a CoderPad test in C# involves mastering common data structures and the .NET library. Below are the solutions for the first 3 problems we discussed, followed by 20 more high-frequency CoderPad problems with concise, optimized C# code.

---

### Solutions to the First 3 Problems

#### 1. Group Anagrams
*   **Logic:** Sort each string to create a "key." Use a Dictionary to group strings with the same key.
*   **Complexity:** $O(N \cdot K \log K)$ where $N$ is number of strings and $K$ is max length.

```csharp
public IList<IList<string>> GroupAnagrams(string[] strs) {
    var groups = new Dictionary<string, List<string>>();
    foreach (var s in strs) {
        char[] characters = s.ToCharArray();
        Array.Sort(characters);
        string key = new string(characters);
        if (!groups.ContainsKey(key)) groups[key] = new List<string>();
        groups[key].Add(s);
    }
    return groups.Values.Cast<IList<string>>().ToList();
}
```

#### 2. Meeting Room Scheduler (Min Rooms)
*   **Logic:** Separate start and end times, sort them, and use two pointers to track concurrent meetings.

```csharp
public int GetMinRooms(List<Meeting> meetings) {
    int[] starts = meetings.Select(m => m.Start).OrderBy(x => x).ToArray();
    int[] ends = meetings.Select(m => m.End).OrderBy(x => x).ToArray();
    int rooms = 0, endPtr = 0;
    for (int i = 0; i < starts.Length; i++) {
        if (starts[i] < ends[endPtr]) rooms++;
        else endPtr++;
    }
    return rooms;
}
```

#### 3. Thread-Safe Rate Limiter
*   **Logic:** Use a `ConcurrentDictionary` and a `Queue` with a lock to manage a sliding time window.

```csharp
public class RateLimiter {
    private readonly ConcurrentDictionary<string, Queue<DateTime>> _userCalls = new();
    public bool IsAllowed(string userId, int limit, int seconds) {
        var now = DateTime.UtcNow;
        var queue = _userCalls.GetOrAdd(userId, _ => new Queue<DateTime>());
        lock(queue) {
            while (queue.Count > 0 && (now - queue.Peek()).TotalSeconds > seconds) queue.Dequeue();
            if (queue.Count < limit) {
                queue.Enqueue(now);
                return true;
            }
            return false;
        }
    }
}
```

---

### 20 More High-Frequency Problems

#### 4. Two Sum
Find indices of two numbers that add up to a target.
```csharp
public int[] TwoSum(int[] nums, int target) {
    var map = new Dictionary<int, int>();
    for (int i = 0; i < nums.Length; i++) {
        int complement = target - nums[i];
        if (map.ContainsKey(complement)) return new[] { map[complement], i };
        map[nums[i]] = i;
    }
    return null;
}
```

#### 5. LRU Cache (Least Recently Used)
The most common "Advanced" screen question. Use `Dictionary` + `LinkedList`.
```csharp
public class LRUCache {
    private readonly int _capacity;
    private readonly Dictionary<int, LinkedListNode<(int key, int val)>> _map = new();
    private readonly LinkedList<(int key, int val)> _list = new();

    public LRUCache(int capacity) => _capacity = capacity;

    public int Get(int key) {
        if (!_map.TryGetValue(key, out var node)) return -1;
        _list.Remove(node);
        _list.AddFirst(node);
        return node.Value.val;
    }

    public void Put(int key, int value) {
        if (_map.ContainsKey(key)) _list.Remove(_map[key]);
        else if (_map.Count >= _capacity) {
            _map.Remove(_list.Last.Value.key);
            _list.RemoveLast();
        }
        _map[key] = _list.AddFirst((key, value));
    }
}
```

#### 6. Valid Parentheses
Use a Stack to match opening and closing brackets.
```csharp
public bool IsValid(string s) {
    var stack = new Stack<char>();
    var pairs = new Dictionary<char, char> { {')','('}, {'}','{'}, {']','['} };
    foreach (char c in s) {
        if (pairs.ContainsKey(c)) {
            if (stack.Count == 0 || stack.Pop() != pairs[c]) return false;
        } else stack.Push(c);
    }
    return stack.Count == 0;
}
```

#### 7. Reverse a Linked List
Classic pointer manipulation.
```csharp
public ListNode ReverseList(ListNode head) {
    ListNode prev = null, curr = head;
    while (curr != null) {
        ListNode nextTemp = curr.next;
        curr.next = prev;
        prev = curr;
        curr = nextTemp;
    }
    return prev;
}
```

#### 8. Merge Two Sorted Lists
```csharp
public ListNode MergeTwoLists(ListNode l1, ListNode l2) {
    if (l1 == null) return l2;
    if (l2 == null) return l1;
    if (l1.val < l2.val) {
        l1.next = MergeTwoLists(l1.next, l2);
        return l1;
    } else {
        l2.next = MergeTwoLists(l1, l2.next);
        return l2;
    }
}
```

#### 9. Best Time to Buy and Sell Stock
```csharp
public int MaxProfit(int[] prices) {
    int minPrice = int.MaxValue, maxProfit = 0;
    foreach (int p in prices) {
        minPrice = Math.Min(minPrice, p);
        maxProfit = Math.Max(maxProfit, p - minPrice);
    }
    return maxProfit;
}
```

#### 10. Longest Substring Without Repeating Characters
Sliding window with a HashSet.
```csharp
public int LengthOfLongestSubstring(string s) {
    var set = new HashSet<char>();
    int left = 0, max = 0;
    for (int right = 0; right < s.Length; right++) {
        while (set.Contains(s[right])) set.Remove(s[left++]);
        set.Add(s[right]);
        max = Math.Max(max, right - left + 1);
    }
    return max;
}
```

#### 11. Fibonacci (Iterative for $O(1)$ space)
```csharp
public int Fib(int n) {
    if (n <= 1) return n;
    int a = 0, b = 1;
    for (int i = 2; i <= n; i++) {
        int temp = a + b;
        a = b;
        b = temp;
    }
    return b;
}
```

#### 12. Valid Palindrome (Ignoring Case/Non-Alphanumeric)
```csharp
public bool IsPalindrome(string s) {
    int l = 0, r = s.Length - 1;
    while (l < r) {
        if (!char.IsLetterOrDigit(s[l])) l++;
        else if (!char.IsLetterOrDigit(s[r])) r--;
        else if (char.ToLower(s[l++]) != char.ToLower(s[r--])) return false;
    }
    return true;
}
```

#### 13. FizzBuzz (The Warm-up)
```csharp
public IList<string> FizzBuzz(int n) {
    return Enumerable.Range(1, n).Select(i => 
        (i % 15 == 0) ? "FizzBuzz" : 
        (i % 3 == 0) ? "Fizz" : 
        (i % 5 == 0) ? "Buzz" : i.ToString()
    ).ToList();
}
```

#### 14. First Unique Character in a String
```csharp
public int FirstUniqChar(string s) {
    var counts = s.GroupBy(c => c).ToDictionary(g => g.Key, g => g.Count());
    for (int i = 0; i < s.Length; i++)
        if (counts[s[i]] == 1) return i;
    return -1;
}
```

#### 15. Invert a Binary Tree
```csharp
public TreeNode InvertTree(TreeNode root) {
    if (root == null) return null;
    TreeNode temp = root.left;
    root.left = InvertTree(root.right);
    root.right = InvertTree(temp);
    return root;
}
```

#### 16. Intersection of Two Arrays
```csharp
public int[] Intersect(int[] nums1, int[] nums2) {
    var set = new HashSet<int>(nums1);
    return nums2.Where(n => set.Contains(n)).Distinct().ToArray();
}
```

#### 17. Binary Search
```csharp
public int Search(int[] nums, int target) {
    int low = 0, high = nums.Length - 1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (nums[mid] == target) return mid;
        if (nums[mid] < target) low = mid + 1;
        else high = mid - 1;
    }
    return -1;
}
```

#### 18. Maximum Subarray (Kadane’s Algorithm)
```csharp
public int MaxSubArray(int[] nums) {
    int currentSum = nums[0], maxSum = nums[0];
    for (int i = 1; i < nums.Length; i++) {
        currentSum = Math.Max(nums[i], currentSum + nums[i]);
        maxSum = Math.Max(maxSum, currentSum);
    }
    return maxSum;
}
```

#### 19. Single Number (Find the non-duplicate using XOR)
```csharp
public int SingleNumber(int[] nums) {
    int result = 0;
    foreach (int n in nums) result ^= n; // XOR cancels out duplicates
    return result;
}
```

#### 20. Valid Anagram (Frequency Array)
```csharp
public bool IsAnagram(string s, string t) {
    if (s.Length != t.Length) return false;
    int[] counter = new int[26];
    for (int i = 0; i < s.Length; i++) {
        counter[s[i] - 'a']++;
        counter[t[i] - 'a']--;
    }
    return counter.All(x => x == 0);
}
```

#### 21. Lowest Common Ancestor (BST)
```csharp
public TreeNode LowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (p.val < root.val && q.val < root.val) return LowestCommonAncestor(root.left, p, q);
    if (p.val > root.val && q.val > root.val) return LowestCommonAncestor(root.right, p, q);
    return root;
}
```

#### 22. Singleton Pattern (Thread-safe)
```csharp
public sealed class Logger {
    private static readonly Lazy<Logger> _instance = new(() => new Logger());
    public static Logger Instance => _instance.Value;
    private Logger() { } // Private constructor
}
```

#### 23. Number of Islands (DFS on Grid)
```csharp
public int NumIslands(char[][] grid) {
    int count = 0;
    for (int r = 0; r < grid.Length; r++) {
        for (int c = 0; c < grid[0].Length; c++) {
            if (grid[r][c] == '1') {
                count++;
                DFS(grid, r, c);
            }
        }
    }
    return count;
}
private void DFS(char[][] g, int r, int c) {
    if (r < 0 || c < 0 || r >= g.Length || c >= g[0].Length || g[r][c] == '0') return;
    g[r][c] = '0'; // Sink the island
    DFS(g, r+1, c); DFS(g, r-1, c); DFS(g, r, c+1); DFS(g, r, c-1);
}
***
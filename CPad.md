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
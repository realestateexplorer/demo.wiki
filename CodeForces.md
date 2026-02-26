3. Top 5 "Must-Solve" CodeForces Problems for Infosys Prep
If you can solve these five, you are likely ready for the Infosys Specialist Programmer exam:
[1352C - K-th Not Divisible by n](https://www.google.com/url?sa=E&q=https%3A%2F%2Fcodeforces.com%2Fproblemset%2Fproblem%2F1352%2FC) (Logic/Math)
[455A - Boredom](https://www.google.com/url?sa=E&q=https%3A%2F%2Fcodeforces.com%2Fproblemset%2Fproblem%2F455%2FA) (Classic DP - very similar to Infosys "Specialist" questions)
[115A - Party](https://www.google.com/url?sa=E&q=https%3A%2F%2Fcodeforces.com%2Fproblemset%2Fproblem%2F115%2FA) (Trees/Graphs)
[1360E - Polygon](https://www.google.com/url?sa=E&q=https%3A%2F%2Fcodeforces.com%2Fproblemset%2Fproblem%2F1360%2FE) (Grid/Matrix logic)
[1324C - Frog Jumps](https://www.google.com/url?sa=E&q=https%3A%2F%2Fcodeforces.com%2Fproblemset%2Fproblem%2F1324%2FC) (Greedy/Strings)
***
[1352C - K-th Not Divisible by n](https://www.google.com/url?sa=E&q=https%3A%2F%2Fcodeforces.com%2Fproblemset%2Fproblem%2F1352%2FC) (Logic/Math)
***
You are given two positive integers n
 and k
. Print the k
-th positive integer that is not divisible by n
.

For example, if n=3
, and k=7
, then all numbers that are not divisible by 3
 are: 1,2,4,5,7,8,10,11,13…
. The 7
-th number among them is 10
.

Input
The first line contains an integer t
 (1≤t≤1000
) — the number of test cases in the input. Next, t
 test cases are given, one per line.

Each test case is two positive integers n
 (2≤n≤109
) and k
 (1≤k≤109
).

Output
For each test case print the k
-th positive integer that is not divisible by n
***
This is a classic mathematical problem often found on **CodeForces (Problem 1352C)**. To solve it efficiently for large constraints ($n, k$ up to $10^9$), we must avoid loops and use a mathematical formula.

### The Logic
1.  Numbers divisible by $n$ occur in intervals of $n$.
2.  In every block of $n$ numbers, there are $(n-1)$ numbers that are **not** divisible by $n$.
3.  To find the $k$-th non-divisible number, we need to calculate how many "divisible gaps" we have jumped over.
4.  The formula is: **`Result = k + (k - 1) / (n - 1)`**
    *   `(k - 1) / (n - 1)` calculates how many multiples of $n$ exist before our target number.
    *   Adding this count to $k$ "shifts" our position to the correct integer.

### C# Implementation

```csharp
using System;

public class Program
{
    public static void Main()
    {
        // Read the number of test cases
        string tInput = Console.ReadLine();
        if (string.IsNullOrEmpty(tInput)) return;
        
        int t = int.Parse(tInput);
        
        while (t-- > 0)
        {
            // Read n and k from the input line
            string[] parts = Console.ReadLine().Split(' ');
            if (parts.Length < 2) continue;

            // Use long to prevent overflow as n and k can be up to 10^9
            long n = long.Parse(parts[0]);
            long k = long.Parse(parts[1]);
            
            /* 
               Mathematical Formula:
               Every (n-1) non-divisible numbers, we encounter 1 divisible number.
               We need to find how many 'n-th' positions we have skipped.
               We use (k-1) to handle the boundary case where k is exactly 
               at the end of a block.
            */
            long result = k + (k - 1) / (n - 1);
            
            // Output the result for the current test case
            Console.WriteLine(result);
        }
    }
}
```

### Why this code passes the Infosys/CodeForces standard:
1.  **Time Complexity: $O(1)$ per test case.** It uses a direct calculation instead of a loop. A loop from 1 to $k$ would take $O(k)$ time, which is $10^9$ operations—this would cause a "Time Limit Exceeded" (TLE) error.
2.  **Space Complexity: $O(1)$.** No extra arrays or data structures are used.
3.  **Data Types:** It uses `long` (64-bit integer). Since $n$ and $k$ are $10^9$, the result can reach $2 \times 10^9$. While this technically fits in a signed 32-bit `int`, using `long` is the safer practice in competitive programming to avoid overflow during intermediate calculations.
4.  **Handling Multiple Test Cases:** It correctly reads the first integer $t$ and loops through each scenario as required by the problem format.
***
[455A - Boredom](https://www.google.com/url?sa=E&q=https%3A%2F%2Fcodeforces.com%2Fproblemset%2Fproblem%2F455%2FA) (Classic DP - very similar to Infosys "Specialist" questions)
***
A. Boredom
time limit per test1 second
memory limit per test256 megabytes
Alex doesn't like boredom. That's why whenever he gets bored, he comes up with games. One long winter evening he came up with a game and decided to play it.

Given a sequence a consisting of n integers. The player can make several steps. In a single step he can choose an element of the sequence (let's denote it ak) and delete it, at that all elements equal to ak + 1 and ak - 1 also must be deleted from the sequence. That step brings ak points to the player.

Alex is a perfectionist, so he decided to get as many points as possible. Help him.

Input
The first line contains integer n (1 ≤ n ≤ 105) that shows how many numbers are in Alex's sequence.

The second line contains n integers a1, a2, ..., an (1 ≤ ai ≤ 105).

Output
Print a single integer — the maximum number of points that Alex can earn.
***
This is a classic **Dynamic Programming (DP)** problem from CodeForces (455A). It is highly representative of the "Specialist Programmer" level coding questions at Infosys.

### The Logic
1.  **Frequency Count:** Since picking a number $x$ deletes all $x-1$ and $x+1$, it makes sense to pick **all** occurrences of $x$ at once. If we pick $x$, we gain `x * count[x]` points.
2.  **DP State:** Let `dp[i]` be the maximum points we can earn considering only numbers from $0$ to $i$.
3.  **Transitions:** For any number $i$, we have two choices:
    *   **Skip $i$:** If we don't pick $i$, our total points are the same as `dp[i-1]`.
    *   **Pick $i$:** If we pick $i$, we cannot have picked $i-1$. Therefore, our total points are `dp[i-2] + (i * count[i])`.
4.  **Formula:** `dp[i] = Math.Max(dp[i-1], dp[i-2] + (long)i * count[i])`

### C# Implementation

```csharp
using System;
using System.Linq;

public class Program
{
    public static void Main()
    {
        // Step 1: Read n (number of elements)
        string line1 = Console.ReadLine();
        if (string.IsNullOrEmpty(line1)) return;
        int n = int.Parse(line1);

        // Step 2: Read the sequence
        // Using a frequency array to store how many times each number appears
        // Constraints say ai <= 10^5
        long[] count = new long[100001];
        int maxVal = 0;

        string[] input = Console.ReadLine().Split(new[] { ' ' }, StringSplitOptions.RemoveEmptyEntries);
        for (int i = 0; i < n; i++)
        {
            int val = int.Parse(input[i]);
            count[val]++;
            if (val > maxVal) maxVal = val;
        }

        // Step 3: Dynamic Programming
        // dp[i] stores the max points using numbers from 0 to i
        // We use long to prevent overflow (points can reach 10^10)
        long[] dp = new long[100001];

        // Base cases
        dp[0] = 0;
        dp[1] = count[1] * 1;

        // Fill the DP table up to the maximum value found in the input
        for (int i = 2; i <= 100000; i++)
        {
            // Option 1: Don't pick number i -> points = dp[i-1]
            // Option 2: Pick number i -> points = dp[i-2] + (value * frequency)
            dp[i] = Math.Max(dp[i - 1], dp[i - 2] + (long)i * count[i]);
        }

        // Step 4: Output the result for the max value
        Console.WriteLine(dp[100000]);
    }
}
```

### Why this code is optimal for Infosys/CodeForces:
1.  **Time Complexity: $O(N + M)$**, where $N$ is the number of elements and $M$ is the maximum possible value ($10^5$). This easily passes within the 1.0s time limit.
2.  **Space Complexity: $O(M)$** to store the frequency and DP arrays. $2 \times 10^5$ long integers fit easily within 256MB.
3.  **Handles Large Output:** The problem uses `long` for the `dp` and `count` multiplication because the total points can be $10^5 \times 10^5 = 10^{10}$, which exceeds the $2 \times 10^9$ limit of a standard 32-bit `int`.
4.  **Frequency Array Strategy:** This is a common trick in competitive programming—when the *values* in an array are bounded ($10^5$), it is often faster to iterate through the range of values rather than the array itself.

### Practice Tip:
To optimize memory, you can solve this using only three variables instead of a full `dp[100001]` array (since `dp[i]` only depends on `dp[i-1]` and `dp[i-2]`), but in a contest, the array approach is clearer and less prone to errors.
***
[115A - Party](https://www.google.com/url?sa=E&q=https%3A%2F%2Fcodeforces.com%2Fproblemset%2Fproblem%2F115%2FA) (Trees/Graphs)
***
A. Party
time limit per test3 seconds
memory limit per test256 megabytes
A company has n employees numbered from 1 to n. Each employee either has no immediate manager or exactly one immediate manager, who is another employee with a different number. An employee A is said to be the superior of another employee B if at least one of the following is true:

Employee A is the immediate manager of employee B
Employee B has an immediate manager employee C such that employee A is the superior of employee C.
The company will not have a managerial cycle. That is, there will not exist an employee who is the superior of his/her own immediate manager.

Today the company is going to arrange a party. This involves dividing all n employees into several groups: every employee must belong to exactly one group. Furthermore, within any single group, there must not be two employees A and B such that A is the superior of B.

What is the minimum number of groups that must be formed?

Input
The first line contains integer n (1 ≤ n ≤ 2000) — the number of employees.

The next n lines contain the integers pi (1 ≤ pi ≤ n or pi = -1). Every pi denotes the immediate manager for the i-th employee. If pi is -1, that means that the i-th employee does not have an immediate manager.

It is guaranteed, that no employee will be the immediate manager of him/herself (pi ≠ i). Also, there will be no managerial cycles.

Output
Print a single integer denoting the minimum number of groups that will be formed in the party.
***
This problem (CodeForces 115A) is a classic **Tree/Graph traversal** problem. It is frequently used in technical interviews to test whether a candidate can identify that a organizational hierarchy is actually a **Forest** (a collection of trees).

### The Logic
1.  **Graph Representation:** Each employee is a node. If employee $A$ is the manager of employee $B$, there is an edge from $A$ to $B$.
2.  **The Rule:** If $A$ is a superior of $B$, they cannot be in the same group. This means that in any "chain" of command (Path), every person must be in a different group.
3.  **The Insight:** The minimum number of groups required is equal to the **length of the longest path** (the maximum depth) in the entire forest. 
    *   If a chain is `CEO -> Manager -> Junior`, you need 3 groups.
    *   Multiple chains can share the same groups as long as they don't have a superior-subordinate relationship.
4.  **Constraints:** Since $N \le 2000$, we can simply traverse upwards from each employee to the root and count the steps. This will result in an $O(N^2)$ solution, which is very efficient for this input size.

### C# Implementation

```csharp
using System;

public class Program
{
    public static void Main()
    {
        // Step 1: Read the number of employees
        string inputN = Console.ReadLine();
        if (string.IsNullOrEmpty(inputN)) return;
        int n = int.Parse(inputN);

        // Array to store the immediate manager of each employee
        // We use an array of size n + 1 because employees are 1-indexed
        int[] managers = new int[n + 1];

        for (int i = 1; i <= n; i++)
        {
            managers[i] = int.Parse(Console.ReadLine());
        }

        int maxGroups = 0;

        // Step 2: For each employee, find the depth of their hierarchy
        for (int i = 1; i <= n; i++)
        {
            int currentDepth = 0;
            int currentEmployee = i;

            // Traverse upwards until we reach a root (-1)
            while (currentEmployee != -1)
            {
                currentEmployee = managers[currentEmployee];
                currentDepth++;
            }

            // The minimum groups needed is the maximum depth found
            if (currentDepth > maxGroups)
            {
                maxGroups = currentDepth;
            }
        }

        // Step 3: Output the result
        Console.WriteLine(maxGroups);
    }
}
```

### Why this code is optimal for the test:
1.  **Correctness:** It correctly handles "Forests" (multiple disconnected trees). Some employees might have -1 as a manager, forming separate organizational structures.
2.  **Time Complexity: $O(N^2)$**. In the worst-case scenario (a single long line of $N$ managers), the loop runs $N$ times, and for each, it traverses $N$ nodes. $2000^2 = 4,000,000$, which is well within the 3-second limit (modern computers handle ~10^8 operations per second).
3.  **Memory Complexity: $O(N)$**. We only store the manager IDs in a single array.
4.  **No Recursion:** While this could be solved with Depth First Search (DFS) or recursion, the iterative "traverse-up" approach is simpler to write and avoids potential **StackOverflow** issues if the management chain is very deep.

### How this relates to Infosys IAP/Coding Tests:
*   **Problem Identification:** The hardest part of this question is realizing it's a "Max Depth of Tree" problem.
*   **Edge Cases:** The code handles the case where everyone is their own boss (Result = 1) or everyone is in one long line (Result = N).
*   **Hierarchy Problems:** Infosys often asks questions involving "Parent-Child" relationships in data, and this pattern is the standard way to solve them.
***
[1360E - Polygon](https://www.google.com/url?sa=E&q=https%3A%2F%2Fcodeforces.com%2Fproblemset%2Fproblem%2F1360%2FE) (Grid/Matrix logic)
***
E. Polygon
time limit per test2 seconds
memory limit per test256 megabytes
Polygon is not only the best platform for developing problems but also a square matrix with side n
, initially filled with the character 0.

On the polygon, military training was held. The soldiers placed a cannon above each cell in the first row and a cannon to the left of each cell in the first column. Thus, exactly 2n
 cannons were placed.

Initial polygon for n=4
.
Cannons shoot character 1. At any moment of time, no more than one cannon is shooting. When a 1 flies out of a cannon, it flies forward (in the direction of the shot) until it collides with a polygon border or another 1. After that, it takes the cell in which it was before the collision and remains there. Take a look at the examples for better understanding.

More formally:

if a cannon stands in the row i
, to the left of the first column, and shoots with a 1, then the 1 starts its flight from the cell (i,1
) and ends in some cell (i,j
);
if a cannon stands in the column j
, above the first row, and shoots with a 1, then the 1 starts its flight from the cell (1,j
) and ends in some cell (i,j
).
For example, consider the following sequence of shots:


1. Shoot the cannon in the row 2
.                         2. Shoot the cannon in the row 2
.                         3. Shoot the cannon in column 3
.

You have a report from the military training on your desk. This report is a square matrix with side length n
 consisting of 0 and 1. You wonder if the training actually happened. In other words, is there a sequence of shots such that, after the training, you get the given matrix?

Each cannon can make an arbitrary number of shots. Before the training, each cell of the polygon contains 0.

Input
The first line contains an integer t
 (1≤t≤1000
) — the number of test cases. Then t
 test cases follow.

Each test case starts with a line containing an integer n
 (1≤n≤50
) — the size of the polygon.

This is followed by n
 lines of length n
, consisting of 0 and 1 — the polygon matrix after the training.

The total area of the matrices in all test cases in one test does not exceed 105
.

Output
For each test case print:

YES if there is a sequence of shots leading to a given matrix;
NO if such a sequence does not exist.
The letters in the words YES and NO can be printed in any case.
***
This problem (CodeForces 1360E) tests your ability to reverse-engineer a process. It is a common style for **Infosys Digital Specialist Engineer (DSE)** and **Specialist Programmer** roles, where you are given a set of rules and must find a "violation" of those rules.

### The Logic
To determine if a matrix is valid, we don't need to simulate the shots. Instead, we look at the **final position of every '1'**.

1.  **The Rule of Stopping:** A '1' only stops if it hits the right border, the bottom border, or another '1'.
2.  **The Violation:** If there is a '1' at position $(i, j)$ and it is **not** on the right edge ($j < n-1$) and **not** on the bottom edge ($i < n-1$), it **must** have a '1' either immediately to its right or immediately below it to have stopped there.
3.  **The Algorithm:** 
    *   Iterate through every cell $(i, j)$ where the value is '1'.
    *   Check if it is "supported" (either by the boundary or another '1').
    *   If any '1' is found "floating" (with '0's to its right and below it), the answer is **NO**.

### C# Implementation

```csharp
using System;

public class Program
{
    public static void Main()
    {
        // Read number of test cases
        int t = int.Parse(Console.ReadLine());

        while (t-- > 0)
        {
            // Read size of the matrix
            int n = int.Parse(Console.ReadLine());
            string[] matrix = new string[n];

            for (int i = 0; i < n; i++)
            {
                matrix[i] = Console.ReadLine();
            }

            bool possible = true;

            // We iterate through every cell except those on the 
            // extreme right and extreme bottom (as they are always valid)
            for (int i = 0; i < n - 1; i++)
            {
                for (int j = 0; j < n - 1; j++)
                {
                    // If we find a '1'
                    if (matrix[i][j] == '1')
                    {
                        // It MUST have a '1' to its right OR a '1' below it
                        // to have stopped at this position.
                        if (matrix[i + 1][j] == '0' && matrix[i][j + 1] == '0')
                        {
                            possible = false;
                            break;
                        }
                    }
                }
                if (!possible) break;
            }

            if (possible)
                Console.WriteLine("YES");
            else
                Console.WriteLine("NO");
        }
    }
}
```

### Why this code is optimal for the test:
1.  **Complexity:** The time complexity is **$O(N^2)$** per test case. Since $N$ is only 50, $N^2$ is 2500. With 1000 test cases, the total operations are $2.5 \times 10^6$, which easily runs under 0.1 seconds (well within the 2-second limit).
2.  **Logic over Simulation:** A novice might try to simulate the cannons firing, which is extremely difficult and slow. The "check for violations" approach is the hallmark of a competitive programmer.
3.  **Memory:** It uses a simple array of strings to store the grid, using minimal memory ($O(N^2)$).

### Key Takeaway for Infosys Exams:
When you see a problem describing a movement (like "bullets flying" or "robots moving"), ask yourself: **"What must be true about the final state?"** Often, checking the final state is much easier than simulating the movement itself.
***
C. Frog Jumps
time limit per test2 seconds
memory limit per test256 megabytes
There is a frog staying to the left of the string s=s1s2…sn
 consisting of n
 characters (to be more precise, the frog initially stays at the cell 0
). Each character of s
 is either 'L' or 'R'. It means that if the frog is staying at the i
-th cell and the i
-th character is 'L', the frog can jump only to the left. If the frog is staying at the i
-th cell and the i
-th character is 'R', the frog can jump only to the right. The frog can jump only to the right from the cell 0
.

Note that the frog can jump into the same cell twice and can perform as many jumps as it needs.

The frog wants to reach the n+1
-th cell. The frog chooses some positive integer value d
 before the first jump (and cannot change it later) and jumps by no more than d
 cells at once. I.e. if the i
-th character is 'L' then the frog can jump to any cell in a range [max(0,i−d);i−1]
, and if the i
-th character is 'R' then the frog can jump to any cell in a range [i+1;min(n+1;i+d)]
.

The frog doesn't want to jump far, so your task is to find the minimum possible value of d
 such that the frog can reach the cell n+1
 from the cell 0
 if it can jump by no more than d
 cells at once. It is guaranteed that it is always possible to reach n+1
 from 0
.

You have to answer t
 independent test cases.

Input
The first line of the input contains one integer t
 (1≤t≤104
) — the number of test cases.

The next t
 lines describe test cases. The i
-th test case is described as a string s
 consisting of at least 1
 and at most 2⋅105
 characters 'L' and 'R'.

It is guaranteed that the sum of lengths of strings over all test cases does not exceed 2⋅105
 (∑|s|≤2⋅105
).

Output
For each test case, print the answer — the minimum possible value of d
 such that the frog can reach the cell n+1
 from the cell 0
 if it jumps by no more than d
 at once.
***
[1324C - Frog Jumps](https://www.google.com/url?sa=E&q=https%3A%2F%2Fcodeforces.com%2Fproblemset%2Fproblem%2F1324%2FC) (Greedy/Strings)
***
This problem (CodeForces 1324C) is a "Greedy" logic problem. It is a common pattern in Infosys coding tests for **Digital Specialist Engineer (DSE)** and **System Engineer (SE)** roles, as it requires realizing that a complex-sounding movement rule is actually a simple distance calculation.

### The Logic
1.  **The Rule:** If the frog lands on an 'L', it is forced to jump left. If it lands on an 'R', it can jump right. To reach the end ($n+1$) in the most efficient way, the frog should **never** land on an 'L'. 
2.  **The Goal:** The frog wants to jump from the start (position 0) to an 'R', then from that 'R' to another 'R', and finally to the destination ($n+1$).
3.  **The Constraint:** The jump distance $d$ must be large enough to "leap over" any sequence of 'L's.
4.  **The Solution:** The minimum $d$ required is simply the **maximum distance between two consecutive 'R's** (treating the start position 0 and the end position $n+1$ as 'R's as well).

### C# Implementation

```csharp
using System;
using System.Collections.Generic;

public class Program
{
    public static void Main()
    {
        // Read the number of test cases
        string tInput = Console.ReadLine();
        if (string.IsNullOrEmpty(tInput)) return;
        int t = int.Parse(tInput);

        while (t-- > 0)
        {
            // Read the string s
            string s = Console.ReadLine();
            if (string.IsNullOrEmpty(s)) continue;

            int n = s.Length;
            
            // We store the positions of all 'R' characters.
            // We treat position 0 and position n+1 as 'R's.
            List<int> rPositions = new List<int>();
            rPositions.Add(0); // Start position

            for (int i = 0; i < n; i++)
            {
                if (s[i] == 'R')
                {
                    // Adding i + 1 because the string is 0-indexed in C#, 
                    // but the problem treats positions as 1 to n.
                    rPositions.Add(i + 1);
                }
            }

            rPositions.Add(n + 1); // End position

            int maxDistance = 0;

            // Find the maximum gap between any two adjacent 'R' positions
            for (int i = 0; i < rPositions.Count - 1; i++)
            {
                int currentGap = rPositions[i + 1] - rPositions[i];
                if (currentGap > maxDistance)
                {
                    maxDistance = currentGap;
                }
            }

            // Output the minimum d for this test case
            Console.WriteLine(maxDistance);
        }
    }
}
```

### Why this code is optimal for the test:
1.  **Complexity:** The time complexity is **$O(N)$** per test case, where $N$ is the length of the string. Since the sum of $N$ over all test cases is $2 \cdot 10^5$, the code will finish in roughly $0.02$ seconds, well within the 2-second limit.
2.  **Memory:** It uses a simple `List<int>` to store the indices, making the space complexity $O(N)$.
3.  **Simplified Logic:** Instead of trying to simulate the frog's path using a search algorithm (like BFS), we reduced the problem to a simple "max gap" calculation. This is the "Greedy" approach that interviewers look for.

### Key Takeaway for Infosys Exams:
Many frog-jump or platform-jumping problems can be solved by looking at the **maximum gap between "safe" points**. In this problem, 'R's are the safe points because they allow you to continue moving right. If the gap between two 'R's is 5, you need a jump power of at least 5 to cross that "island of L's."

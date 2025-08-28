Rotate an Array by d - Counterclockwise or Left
Last Updated : 23 Jul, 2025
Given an array of integers arr[] of size n, the task is to rotate the array elements to the left by d positions.

Examples:

Input: arr[] = {1, 2, 3, 4, 5, 6}, d = 2
Output: {3, 4, 5, 6, 1, 2}
Explanation: After first left rotation, arr[] becomes {2, 3, 4, 5, 6, 1} and after the second rotation, arr[] becomes {3, 4, 5, 6, 1, 2}

Input: arr[] = {1, 2, 3}, d = 4
Output: {2, 3, 1}
Explanation: The array is rotated as follows:

After first left rotation, arr[] = {2, 3, 1}
After second left rotation, arr[] = {3, 1, 2}
After third left rotation, arr[] = {1, 2, 3}
After fourth left rotation, arr[] = {2, 3, 1}
***
// C# Program to left rotate the array by d positions
// by rotating one element at a time

using System;

class GfG {
  
    // Function to left rotate array by d positions
    static void rotateArr(int[] arr, int d) {
        int n = arr.Length;
  
        // Repeat the rotation d times
        for (int i = 0; i < d; i++) {
          
            // Left rotate the array by one position
            int first = arr[0];
            for (int j = 0; j < n - 1; j++) {
                arr[j] = arr[j + 1];
            }
            arr[n - 1] = first;
        }
    }

    static void Main() {
        int[] arr = { 1, 2, 3, 4, 5, 6 };
        int d = 2;

        rotateArr(arr, d);

        for (int i = 0; i < arr.Length; i++)
            Console.Write(arr[i] + " ");
    }
}
***
write c# code for the following challenge - Given two numbers 

a

and 

b

and we have to find out 

Nth

number divisible by either a or b. Input will be given in the form of a, b, n.

Input 

: 2 3 10

Output

: 15 3
***
Of course! This is a classic problem that can be solved efficiently using a mathematical approach combined with a binary search algorithm. A brute-force solution would be too slow for large inputs.

Here is the C# code, followed by a detailed explanation of the logic.

### C# Code

```csharp
using System;

public class NthNumberFinder
{
    /// <summary>
    /// Calculates the Greatest Common Divisor (GCD) of two numbers using the Euclidean algorithm.
    /// </summary>
    /// <param name="a">The first number.</param>
    /// <param name="b">The second number.</param>
    /// <returns>The GCD of a and b.</returns>
    public static long Gcd(long a, long b)
    {
        while (b != 0)
        {
            long temp = b;
            b = a % b;
            a = temp;
        }
        return a;
    }

    /// <summary>
    /// Calculates the Least Common Multiple (LCM) of two numbers.
    /// Uses the formula: lcm(a, b) = (|a * b|) / gcd(a, b).
    /// The calculation is done carefully to avoid overflow.
    /// </summary>
    /// <param name="a">The first number.</param>
    /// <param name="b">The second number.</param>
    /// <returns>The LCM of a and b.</returns>
    public static long Lcm(long a, long b)
    {
        if (a == 0 || b == 0)
            return 0;
        
        // (a / gcd) * b prevents potential overflow that might happen with (a * b) / gcd
        return (a / Gcd(a, b)) * b;
    }

    /// <summary>
    /// Finds the Nth number that is divisible by either a or b.
    /// </summary>
    /// <param name="a">The first divisor.</param>
    /// <param name="b">The second divisor.</param>
    /// <param name="n">The position (N) of the number to find.</param>
    /// <returns>The Nth number divisible by a or b.</returns>
    public static long FindNthNumber(long a, long b, long n)
    {
        // The search space for our answer.
        // The lowest possible answer is the smaller of a and b.
        // A safe upper bound is n * max(a, b), as the Nth number can't be larger than this.
        long low = 1;
        long high = n * Math.Max(a, b); 
        long ans = high; // Initialize answer to the highest possible value

        long lcm = Lcm(a, b);

        while (low <= high)
        {
            long mid = low + (high - low) / 2; // Avoid potential overflow

            // This is the core logic: The Principle of Inclusion-Exclusion.
            // Count of numbers <= mid divisible by a = mid / a
            // Count of numbers <= mid divisible by b = mid / b
            // Count of numbers <= mid divisible by both a and b (i.e., by lcm) = mid / lcm
            // Total count = (Count for a) + (Count for b) - (Count for both)
            long count = (mid / a) + (mid / b) - (mid / lcm);

            if (count >= n)
            {
                // mid is a potential answer. We store it and try to find a smaller one.
                ans = mid;
                high = mid - 1;
            }
            else
            {
                // mid is too small, we need to look in the upper half.
                low = mid + 1;
            }
        }

        return ans;
    }

    public static void Main(string[] args)
    {
        Console.WriteLine("Enter three numbers (a, b, n) separated by spaces:");
        string input = Console.ReadLine();
        
        try
        {
            string[] parts = input.Split(' ');
            if (parts.Length != 3)
            {
                throw new FormatException("Please enter exactly three numbers.");
            }

            long a = long.Parse(parts[0]);
            long b = long.Parse(parts[1]);
            long n = long.Parse(parts[2]);

            if (a <= 0 || b <= 0 || n <= 0)
            {
                 Console.WriteLine("Error: All inputs must be positive numbers.");
                 return;
            }

            long result = FindNthNumber(a, b, n);
            Console.WriteLine($"\nInput: {a} {b} {n}");
            Console.WriteLine($"Output: {result}");

            // Example test case from the prompt
            Console.WriteLine("\n--- Running Example Test Case ---");
            long exampleA = 2, exampleB = 3, exampleN = 10;
            long exampleResult = FindNthNumber(exampleA, exampleB, exampleN);
            Console.WriteLine($"Input: {exampleA} {exampleB} {exampleN}");
            Console.WriteLine($"Output: {exampleResult}"); // Should be 15
        }
        catch (FormatException)
        {
            Console.WriteLine("Invalid input. Please enter valid integers separated by spaces.");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"An error occurred: {ex.Message}");
        }
    }
}
```

### Explanation

#### The Problem with a Simple (Brute-Force) Approach
A naive way to solve this would be to start checking numbers one by one (1, 2, 3, 4...) and keep a counter. When you find a number divisible by `a` or `b`, you increment the counter. When the counter reaches `n`, you've found your answer.

This works for small `n`, but if `n` is large (e.g., 1,000,000,000), this approach will be far too slow and will time out.

#### The Efficient Mathematical & Binary Search Approach

We can solve this efficiently by turning the problem around. Instead of finding the Nth number, let's ask a different question:

> "How many numbers less than or equal to some number `x` are divisible by `a` or `b`?"

If we can answer this question quickly, we can use **binary search** to find the smallest `x` for which the answer is `n`.

**1. The Counting Formula (Principle of Inclusion-Exclusion)**

To count how many numbers up to `x` are divisible by `a` or `b`, we use a mathematical formula:

*   Number of multiples of `a` up to `x` = `x / a` (using integer division)
*   Number of multiples of `b` up to `x` = `x / b`

If we just add them (`x/a + x/b`), we double-count the numbers that are divisible by **both** `a` and `b`. These are the numbers divisible by their **Least Common Multiple (LCM)**.

*   Number of multiples of `lcm(a, b)` up to `x` = `x / lcm(a, b)`

So, the correct formula is:
`count(x) = (x / a) + (x / b) - (x / lcm(a, b))`

**2. Finding LCM and GCD**

To use the formula, we need the LCM. The standard way to calculate LCM is with the Greatest Common Divisor (GCD):
*   `lcm(a, b) = (a * b) / gcd(a, b)`

We can find the GCD efficiently using the **Euclidean algorithm**. The code uses a standard iterative implementation for `Gcd`.

**3. Applying Binary Search**

Now we have a `count(x)` function that tells us how many valid numbers exist up to `x`. Notice that this function is **monotonic**: if `x` increases, the `count(x)` will either stay the same or increase. This property is exactly what we need to use binary search.

*   **Search Space**: We need a range (`low` to `high`) where our answer could lie.
    *   `low = 1`: The answer can't be less than 1.
    *   `high`: A safe upper bound is `n * max(a, b)`. The Nth number will never be larger than this.
*   **The Search**:
    1.  Pick the middle of the range, `mid = low + (high - low) / 2`.
    2.  Calculate `count(mid)` using our formula.
    3.  If `count(mid) >= n`: This means `mid` is a potential answer. It's possible there's an even smaller number that also satisfies the condition, so we store `mid` as a candidate answer and search in the lower half (`high = mid - 1`).
    4.  If `count(mid) < n`: `mid` is too small. We haven't found enough numbers yet. The answer must be in the upper half (`low = mid + 1`).
*   **Result**: The loop continues until `low` crosses `high`. The last candidate answer we saved is the smallest number `x` for which there are at least `n` multiples, which is precisely the Nth number.

This approach is extremely fast, with a time complexity of `O(log(N * max(a, b)))`, making it suitable for very large inputs.
***
writhe c# code for brute-force solution
***
Of course. Here is the C# code for the brute-force solution.

This approach is much simpler to understand but is significantly less efficient than the binary search method, especially for large inputs.

### C# Code (Brute-Force Solution)

```csharp
using System;

public class NthNumberBruteForce
{
    /// <summary>
    /// Finds the Nth number divisible by either a or b using a simple iterative approach.
    /// This method is straightforward but can be very slow for large 'n'.
    /// </summary>
    /// <param name="a">The first divisor.</param>
    /// <param name="b">The second divisor.</param>
    /// <param name="n">The position (N) of the number to find.</param>
    /// <returns>The Nth number divisible by a or b.</returns>
    public static long FindNthNumber(long a, long b, long n)
    {
        long count = 0;         // Counter for numbers found so far
        long currentNumber = 0; // The number we are currently checking

        // Loop indefinitely until we find the Nth number
        while (count < n)
        {
            // Move to the next number to check
            currentNumber++;

            // Check if the current number is divisible by 'a' or 'b'
            if (currentNumber % a == 0 || currentNumber % b == 0)
            {
                // If it is, we've found one more number in our sequence
                count++;
            }
        }
        
        // When the loop terminates, 'currentNumber' holds the Nth number
        return currentNumber;
    }

    public static void Main(string[] args)
    {
        Console.WriteLine("--- Brute-Force Solution ---");
        Console.WriteLine("This method is simple but can be very slow for large inputs.");
        Console.WriteLine("Enter three numbers (a, b, n) separated by spaces:");
        string input = Console.ReadLine();
        
        try
        {
            string[] parts = input.Split(' ');
            if (parts.Length != 3)
            {
                throw new FormatException("Please enter exactly three numbers.");
            }

            long a = long.Parse(parts[0]);
            long b = long.Parse(parts[1]);
            long n = long.Parse(parts[2]);

            if (a <= 0 || b <= 0 || n <= 0)
            {
                 Console.WriteLine("Error: All inputs must be positive numbers.");
                 return;
            }

            long result = FindNthNumber(a, b, n);
            Console.WriteLine($"\nInput: {a} {b} {n}");
            Console.WriteLine($"Output: {result}");

            // Example test case from the prompt
            Console.WriteLine("\n--- Running Example Test Case ---");
            long exampleA = 2, exampleB = 3, exampleN = 10;
            long exampleResult = FindNthNumber(exampleA, exampleB, exampleN);
            Console.WriteLine($"Input: {exampleA} {exampleB} {exampleN}");
            Console.WriteLine($"Output: {exampleResult}"); // Should be 15
        }
        catch (FormatException)
        {
            Console.WriteLine("Invalid input. Please enter valid integers separated by spaces.");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"An error occurred: {ex.Message}");
        }
    }
}
```

### Explanation of the Logic

The brute-force approach directly simulates the process of finding the numbers.

1.  **Initialize Counters**:
    *   `count`: This variable keeps track of how many numbers divisible by `a` or `b` we have found. It starts at `0`.
    *   `currentNumber`: This is the number we are currently testing. It starts at `0` and will be incremented in a loop.

2.  **Iterate and Check**:
    *   We start a `while` loop that continues as long as we haven't found `n` numbers yet (`count < n`).
    *   Inside the loop, we first increment `currentNumber` to check the next integer (1, 2, 3, 4, ...).
    *   We use the modulo operator (`%`) to check for divisibility. The condition `currentNumber % a == 0 || currentNumber % b == 0` is true if `currentNumber` is a multiple of `a` or `b` (or both).

3.  **Count and Terminate**:
    *   If the condition is true, it means we have found another number that belongs in our sequence, so we increment `count`.
    *   The loop continues this process—incrementing `currentNumber` and checking it—until `count` finally reaches `n`.
    *   Once `count` is equal to `n`, the `while` loop's condition becomes false, and the loop terminates. The value that `currentNumber` holds at that moment is our answer.

### Example Walkthrough (`a=2, b=3, n=10`)

| `currentNumber` | Divisible by 2 or 3? | `count` |
| :-------------- | :------------------- | :------ |
| 1               | No                   | 0       |
| 2               | Yes (by 2)           | 1       |
| 3               | Yes (by 3)           | 2       |
| 4               | Yes (by 2)           | 3       |
| 5               | No                   | 3       |
| 6               | Yes (by 2 and 3)     | 4       |
| 7               | No                   | 4       |
| 8               | Yes (by 2)           | 5       |
| 9               | Yes (by 3)           | 6       |
| 10              | Yes (by 2)           | 7       |
| 11              | No                   | 7       |
| 12              | Yes (by 2 and 3)     | 8       |
| 13              | No                   | 8       |
| 14              | Yes (by 2)           | 9       |
| 15              | Yes (by 3)           | **10**  |

The loop stops because `count` has reached `10`. The value of `currentNumber` is **15**, which is the correct output.

### Limitations

*   **Performance**: The time complexity of this solution is roughly proportional to the final answer. If the Nth number is very large, this loop will have to run many times. For `n = 1,000,000,000`, this method is not feasible and would take far too long to complete.
*   **Use Case**: This solution is perfect for learning and for situations where `n` is guaranteed to be small. For competitive programming or performance-critical applications, the mathematical/binary search approach is strongly preferred.
***
writhe c# code for the following challenge - Given n, which is the number of strings taken as input. For each input use have to print "YES" or "NO" whether the current string is already present or not.

Input:
5
Geeks
Hello
Great
Geeks
Hello
Output:

No
No
No
Yes
Yes
***
Of course! This is a great problem to demonstrate the utility of a `HashSet` in C#. A `HashSet` is a data structure designed to store a collection of unique items and provide extremely fast lookups (checking for presence).

Here is the C# code for the challenge, followed by an explanation of how it works.

### C# Code Solution

This code efficiently solves the problem using a `HashSet`.

```csharp
using System;
using System.Collections.Generic;

public class StringPresenceChecker
{
    public static void Main(string[] args)
    {
        // 1. Read the total number of strings (n) from the first line of input.
        // We assume the input will be a valid integer for this challenge.
        int n = int.Parse(Console.ReadLine());

        // 2. Initialize a HashSet to store the strings we have already seen.
        // A HashSet is perfect here because it only stores unique elements and provides
        // very fast (average O(1) time) lookups and additions.
        var seenStrings = new HashSet<string>();

        // 3. Loop 'n' times to process each incoming string.
        for (int i = 0; i < n; i++)
        {
            // Read the current string from the console.
            string currentString = Console.ReadLine();

            // 4. The core logic: Attempt to add the string to the HashSet.
            // The Add() method returns a boolean:
            // - 'true' if the item was successfully added (because it was not already present).
            // - 'false' if the item was *not* added (because it was already in the set).
            if (seenStrings.Add(currentString))
            {
                // If Add() returns true, this is the first time we've seen this string.
                Console.WriteLine("NO");
            }
            else
            {
                // If Add() returns false, the string was already in the set.
                Console.WriteLine("YES");
            }
        }
    }
}
```

### How to Run the Code

1.  Copy the code into a C# file (e.g., `Program.cs`).
2.  Compile and run it from your terminal or an IDE.
3.  The program will wait for input. Paste or type the entire input block, including the first number.

**Example Interaction:**

You would paste the following into the console:
```
5
Geeks
Hello
Great
Geeks
Hello
```

The program will immediately process this and produce the required output:
```
NO
NO
NO
YES
YES
```

### Explanation

1.  **Reading Input**: The code first reads the integer `n` which tells it how many strings to expect.

2.  **Choosing the Right Data Structure**: The key to solving this problem efficiently is to have a fast way to remember which strings have appeared before.
    *   A simple `List<string>` would be too slow. For each new string, you would have to scan the entire list (`List.Contains()`) to see if it's a duplicate. This would lead to a time complexity close to O(n²), which is inefficient for a large number of strings.
    *   A **`HashSet<string>`** is the ideal choice. It is a collection that stores only unique values. Internally, it uses a hash table, which allows it to perform `Add` and `Contains` operations in an average of **O(1)** or constant time. This means that no matter how many strings you've already seen, checking for the next one takes roughly the same, very short, amount of time.

3.  **The Core Logic**: The elegance of this solution lies in the behavior of the `HashSet.Add()` method.
    *   `seenStrings.Add(currentString)` tries to put the `currentString` into our set.
    *   If the string is new, it gets added, and the method returns `true`. Our `if` condition catches this, and we print "NO".
    *   If the string is a duplicate, the set does not change (as it only stores unique items), and the method returns `false`. Our `else` block catches this, and we print "YES".

This approach is both simple to write and highly performant, making it the standard solution for this type of "check for previous occurrence" problem.
***
writhe c# code for the following challenge - Given a string, write full code of reversing that string word by word
***
Of course! This is a very common programming interview question. The most straightforward way to solve it in C# is by using built-in methods to split the string into words, reverse the resulting collection, and then join them back together.

Here is the full, runnable C# code, including a robust function and a `Main` method to demonstrate its use.

### C# Code Solution

This solution is clean, efficient, and handles common edge cases like multiple spaces between words and leading/trailing spaces.

```csharp
using System;
using System.Linq; // Often useful, though not strictly required for the Array.Reverse method

public class WordReverser
{
    /// <summary>
    /// Reverses the order of words in a given string.
    /// Handles multiple spaces between words and leading/trailing spaces.
    /// </summary>
    /// <param name="inputString">The string to be reversed word by word.</param>
    /// <returns>A new string with the words in reverse order.</returns>
    public static string ReverseWords(string inputString)
    {
        // 1. Handle null or empty input string as an edge case.
        if (string.IsNullOrWhiteSpace(inputString))
        {
            return ""; // Or return inputString, depending on desired behavior.
        }

        // 2. Split the string into an array of words.
        //    - The separator is the space character ' '.
        //    - StringSplitOptions.RemoveEmptyEntries is crucial. It handles cases
        //      with multiple spaces between words (e.g., "Hello   World") and
        //      prevents empty strings from appearing in our array.
        string[] words = inputString.Split(new[] { ' ' }, StringSplitOptions.RemoveEmptyEntries);

        // 3. Reverse the array of words in-place.
        //    The Array.Reverse() method modifies the 'words' array directly.
        Array.Reverse(words);

        // 4. Join the reversed array of words back into a single string.
        //    Use a single space " " as the separator between the words.
        return string.Join(" ", words);
    }

    /// <summary>
    /// The main entry point for the application to demonstrate the ReverseWords function.
    /// </summary>
    public static void Main(string[] args)
    {
        Console.WriteLine("Enter a string to reverse word by word:");
        string originalString = Console.ReadLine();

        // Call our function to get the reversed string
        string reversedString = ReverseWords(originalString);

        // Display the results
        Console.WriteLine("\nOriginal string: \"" + originalString + "\"");
        Console.WriteLine("Reversed string: \"" + reversedString + "\"");
        
        // --- Demonstrate with more test cases ---
        Console.WriteLine("\n--- Additional Test Cases ---");

        // Test Case 1: Standard sentence
        string test1 = "C# is a powerful language";
        Console.WriteLine($"\nOriginal:  \"{test1}\"");
        Console.WriteLine($"Reversed:  \"{ReverseWords(test1)}\""); // Expected: "language powerful a is C#"

        // Test Case 2: Extra spaces between words and at the ends
        string test2 = "  leading and   trailing spaces  ";
        Console.WriteLine($"\nOriginal:  \"{test2}\"");
        Console.WriteLine($"Reversed:  \"{ReverseWords(test2)}\""); // Expected: "spaces trailing and leading"

        // Test Case 3: A single word
        string test3 = "Hello";
        Console.WriteLine($"\nOriginal:  \"{test3}\"");
        Console.WriteLine($"Reversed:  \"{ReverseWords(test3)}\""); // Expected: "Hello"
        
        // Test Case 4: An empty string
        string test4 = "";
        Console.WriteLine($"\nOriginal:  \"{test4}\"");
        Console.WriteLine($"Reversed:  \"{ReverseWords(test4)}\""); // Expected: ""
    }
}
```

### Explanation of the Key Steps

1.  **Handle Edge Cases (`string.IsNullOrWhiteSpace`)**: It's good practice to first check if the input string is `null`, empty, or just contains whitespace. If so, we can return an empty string immediately to avoid errors.

2.  **Split (`string.Split`)**: This is the most important step. We break the input string into an array of smaller strings (the words).
    *   `new[] { ' ' }`: We specify that the space character is our delimiter.
    *   `StringSplitOptions.RemoveEmptyEntries`: This option is a lifesaver. If the input is `"Hello   World"`, a simple split would produce `["Hello", "", "", "World"]`. This option cleans that up, giving us just `["Hello", "World"]`. It also helps with leading and trailing spaces.

3.  **Reverse (`Array.Reverse`)**: This is a static method from the `Array` class that efficiently reverses the elements of the array. It modifies the array directly (this is called an "in-place" operation). After this call, our `words` array, which was `["C#", "is", "powerful"]`, becomes `["powerful", "is", "C#"]`.

4.  **Join (`string.Join`)**: This is the reverse of `Split`. It takes a separator (in our case, a single space `" "`) and a collection of strings and concatenates them into one new string with the separator placed between each element.

This combination of `Split`, `Reverse`, and `Join` provides a concise, readable, and efficient solution to the problem in C#.
***
Given a string s, find a way to reverse the order of the words in the given string.

Note: string may contain leading or trailing dots(.) or multiple trailing dots(.) between two words. The returned string should only have a single dot(.) separating the words.

Examples:

Input: s = "i.like.this.program.very.much" 
Output: much.very.program.this.like.i
Explanation: The words in the input string are reversed while maintaining the dots as separators, resulting in "much.very.program.this.like.i".

Input: s = ”..geeks..for.geeks.” 
Output: geeks.for.geeks

Input: s = "...home......"
Output: home
***
using System;
using System.Collections.Generic;

class GfG {

    static string reverseWords(string s) {
        Stack<string> stack = new Stack<string>();
        string word = "";

        // Iterate through the string
        for (int i = 0; i < s.Length; i++) {

            // If not a dot, build 
            // the current word
            if (s[i] != '.') {
                word += s[i];
            }

            // If we see a dot, push 
            // the word into the stack
            else if (word.Length > 0) {
                stack.Push(word);
                word = "";
            }
        }

        // Last word remaining, 
        // push it to stack
        if (word.Length > 0) {
            stack.Push(word);
        }

        // Rebuild the string from the stack
        string result = "";
        while (stack.Count > 0) {
            result += stack.Pop();
            if (stack.Count > 0) {
                result += ".";
            }
        }

        return result;
    }

    static void Main() {
        string s = "..geeks..for.geeks.";
        Console.WriteLine(reverseWords(s));
    }
}
***
https://www.geeksforgeeks.org/dsa/sort-an-array-of-0s-1s-and-2s/
***
Sort an array of 0s, 1s and 2s - Dutch National Flag Problem
Last Updated : 01 Aug, 2025
Given an array arr[] consisting of only 0s, 1s, and 2s. The objective is to sort the array, i.e., put all 0s first, then all 1s and all 2s in last.

This problem is the same as the famous "Dutch National Flag problem". The problem was proposed by Edsger Dijkstra. The problem is as follows:

Given n balls of colour red, white or blue arranged in a line in random order. You have to arrange all the balls such that the balls with the same colours are adjacent with the order of the balls, with the order of the colours being red, white and blue (i.e., all red coloured balls come first then the white coloured balls and then the blue coloured balls). 

Examples:

Input: arr[] = [0, 1, 2, 0, 1, 2]
Output: [0, 0, 1, 1, 2, 2]
Explanation: [0, 0, 1, 1, 2, 2] has all 0s first, then all 1s and all 2s in last.

Input: arr[] = [0, 1, 1, 0, 1, 2, 1, 2, 0, 0, 0, 1]
Output: [0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 2, 2]
Explanation: {0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 2, 2} has all 0s first, then all 1s and all 2s in last.
***
using System;
using System.Collections.Generic;

class GfG {
    static void sort012(List<int> arr) {
        // standard sorting function
        arr.Sort();
    }

    static void Main() {
        List<int> arr = new List<int> { 0, 1, 2, 0, 1, 2 };
        sort012(arr);

        foreach (int num in arr)
            Console.Write(num + " ");
    }
}
***
using System;
using System.Collections.Generic;

class GfG {
    static void sort012(List<int> arr) {
        // standard sorting function
        arr.Sort();
    }

    static void Main() {
        List<int> arr = new List<int> { 0, 1, 2, 0, 1, 2 };
        sort012(arr);

        foreach (int num in arr)
            Console.Write(num + " ");
    }
}
***
using System;

class GfG {
  
    static void sort012(int[] arr) {
        int c0 = 0, c1 = 0, c2 = 0;
		
        // count 0s, 1s and 2s
        for (int i = 0; i < arr.Length; i++) {
            if (arr[i] == 0) 
                c0 += 1;
            else if (arr[i] == 1) 
                c1 += 1;
            else 
                c2 += 1;
        }

        int idx = 0;
      
        // place all the 0s
        for (int i = 0; i < c0; i++)
            arr[idx++] = 0;

        // place all the 1s
        for (int i = 0; i < c1; i++)
            arr[idx++] = 1;

        // place all the 2s
        for (int i = 0; i < c2; i++)
            arr[idx++] = 2;
    }

    static void Main() {
        int[] arr = { 0, 1, 2, 0, 1, 2 };
        sort012(arr);

        foreach(int num in arr)
            Console.Write(num + " ");
    }
}
***
explain binary search in C#
***
Of course! Here is a comprehensive explanation of Binary Search in C#, covering the concept, different implementations, its performance, and when to use it.

### 1. The Core Concept: What is Binary Search?

Binary Search is a highly efficient algorithm for finding an item in a **sorted** collection (like an array).

Think of it like looking up a word in a physical dictionary:

1.  You don't start at the first page and read every word (that would be a **Linear Search**).
2.  Instead, you open the dictionary to the middle.
3.  You look at a word. If your word comes *before* it, you know you only need to search the first half. If it comes *after*, you only need to search the second half.
4.  You take the half you need and repeat the process: open it to the middle, compare, and discard half again.
5.  You continue this "divide and conquer" strategy until you find the word or run out of pages to search.

This process of repeatedly halving the search space is what makes Binary Search incredibly fast.

**The Golden Rule:** Binary Search **only** works on a sorted collection. If the data is not sorted, the algorithm will not produce the correct results.

---

### 2. How it Works: The Algorithm Steps

Let's formalize the dictionary analogy with an array. We use three "pointers" (which are just integer indices): `left`, `right`, and `middle`.

1.  **Initialize:**
    *   `left` pointer starts at the beginning of the array (index `0`).
    *   `right` pointer starts at the end of the array (index `array.Length - 1`).
2.  **Loop:** Continue as long as `left` is less than or equal to `right`.
3.  **Find the Middle:** Calculate the middle index: `middle = left + (right - left) / 2;`
    *   *(Note: This is a safer way to calculate the middle than `(left + right) / 2` to prevent potential integer overflow if `left` and `right` are very large numbers.)*
4.  **Compare:**
    *   **If `array[middle]` is the target value:** You've found it! Return the `middle` index.
    *   **If the target value is *less than* `array[middle]`:** The target must be in the left half. Discard the right half by moving the `right` pointer: `right = middle - 1;`
    *   **If the target value is *greater than* `array[middle]`:** The target must be in the right half. Discard the left half by moving the `left` pointer: `left = middle + 1;`
5.  **Not Found:** If the loop finishes (meaning `left` has crossed `right`), the target value is not in the array. A common convention is to return `-1`.

---

### 3. Implementation in C#

There are three main ways to perform a binary search in C#:
1.  **Iterative Method (Most Common & Efficient)**
2.  **Recursive Method (Good for understanding recursion)**
3.  **Using the Built-in `Array.BinarySearch()` Method (Best Practice)**

#### Example Setup
Let's use this sorted array for all our examples:
```csharp
int[] sortedNumbers = { 2, 5, 8, 12, 16, 23, 38, 56, 72, 91 };
int target = 23;
```

#### A. Iterative Binary Search

This is the most common implementation, using a `while` loop. It's generally preferred because it doesn't have the overhead of recursive function calls.

```csharp
public static class BinarySearch
{
    public static int IterativeSearch(int[] array, int target)
    {
        int left = 0;
        int right = array.Length - 1;

        while (left <= right)
        {
            // Calculate the middle index to avoid overflow
            int middle = left + (right - left) / 2;

            // Check if the target is present at the middle
            if (array[middle] == target)
            {
                return middle; // Found it!
            }

            // If target is smaller than the middle element, it can only be in the left subarray
            if (target < array[middle])
            {
                right = middle - 1;
            }
            // Else the target can only be in the right subarray
            else
            {
                left = middle + 1;
            }
        }

        // If we reach here, the element was not present
        return -1;
    }
}

// How to use it:
int index = BinarySearch.IterativeSearch(sortedNumbers, target); // target is 23
if (index != -1)
{
    Console.WriteLine($"Iterative: Element found at index: {index}"); // Output: Element found at index: 5
}
else
{
    Console.WriteLine("Iterative: Element not found.");
}
```

#### B. Recursive Binary Search

This approach solves the problem by having a function call itself with a smaller search space (`left` and `right` indices are passed as arguments).

```csharp
public static class BinarySearch
{
    public static int RecursiveSearch(int[] array, int target)
    {
        // Initial call to the helper function
        return RecursiveSearchHelper(array, target, 0, array.Length - 1);
    }

    private static int RecursiveSearchHelper(int[] array, int target, int left, int right)
    {
        // Base case: If the search space is invalid, the element is not found
        if (left > right)
        {
            return -1;
        }

        int middle = left + (right - left) / 2;

        if (array[middle] == target)
        {
            return middle; // Found it!
        }

        if (target < array[middle])
        {
            // Recurse on the left half
            return RecursiveSearchHelper(array, target, left, middle - 1);
        }
        else
        {
            // Recurse on the right half
            return RecursiveSearchHelper(array, target, middle + 1, right);
        }
    }
}

// How to use it:
int recIndex = BinarySearch.RecursiveSearch(sortedNumbers, target); // target is 23
if (recIndex != -1)
{
    Console.WriteLine($"Recursive: Element found at index: {recIndex}"); // Output: Element found at index: 5
}
else
{
    Console.WriteLine("Recursive: Element not found.");
}
```

#### C. The Built-in `Array.BinarySearch()` Method

For practical, real-world C# code, you should almost always use the built-in method. It's highly optimized, tested, and handles edge cases for you.

```csharp
// How to use it:
int[] sortedNumbers = { 2, 5, 8, 12, 16, 23, 38, 56, 72, 91 };
int targetFound = 23;
int targetNotFound = 25;

// Case 1: The element is found
int builtInIndex = Array.BinarySearch(sortedNumbers, targetFound);
Console.WriteLine($"Built-in: Element {targetFound} found at index: {builtInIndex}");
// Output: Built-in: Element 23 found at index: 5

// Case 2: The element is NOT found
int notFoundIndex = Array.BinarySearch(sortedNumbers, targetNotFound);
Console.WriteLine($"Built-in: Element {targetNotFound} result: {notFoundIndex}");
// Output: Built-in: Element 25 result: -7
```

**Understanding the "Not Found" Return Value:**
When `Array.BinarySearch()` doesn't find the item, it doesn't just return `-1`. It returns a **negative number** that is the **bitwise complement (`~`)** of the index of the first element that is larger than your target.

This is extremely useful! It tells you exactly where the item *would be inserted* to maintain the sorted order.
*   In our example, `25` is not found.
*   The next larger element is `38`, which is at index `6`.
*   The bitwise complement of `6` (`~6`) is `-7`.
*   So, a return value of `-7` means "not found, but if it existed, it would be inserted at index 6".

---

### 4. Performance Analysis (Big O Notation)

*   **Time Complexity: O(log n)**
    This is the main advantage. `log n` means that if you double the size of your array, you only add one extra step to the search. For an array with a million items, it takes at most ~20 comparisons. For a billion items, ~30 comparisons. This is exceptionally fast.
    *   **Best Case:** O(1) - The element is found in the very first check (it's the middle element).
    *   **Worst/Average Case:** O(log n) - You have to keep dividing until the search space has only one element.

*   **Space Complexity:**
    *   **Iterative:** O(1) - It uses a constant amount of extra memory regardless of the array size (just a few integer variables).
    *   **Recursive:** O(log n) - Each recursive call adds a new frame to the call stack. The maximum depth of the recursion is `log n`.

---

### 5. When to Use Binary Search

*   **You MUST use it on sorted data.**
*   It's ideal for **large datasets** where performance is critical.
*   Use it when you need to perform many **lookups** on data that doesn't change often (since sorting it initially has a cost, typically O(n log n)).
*   Use it on data structures that allow **random access** (like an array or `List<T>`), where you can jump to any index in O(1) time. You can't use it on a `LinkedList`.
***
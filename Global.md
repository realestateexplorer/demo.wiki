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
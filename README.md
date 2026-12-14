# AOA Java Module 12

**Student:** Mohamed Riyaz Ahamed  
**Register Number:** 212224240092  
**Repository:** https://github.com/riyaz-ahamed-07/AOA-Java-M12

---

# EX 2A - ASSIGN COOKIES

Date :- 30/07/26
---

## AIM:
To write a Java program to find the maximum number of children who can be content with the available cookies using a greedy approach.

## ALGORITHM:
1. Start the program.  
2. Read the number of children `n` and their greed factors `g[]`.  
3. Read the number of cookies `m` and their sizes `s[]`.  
4. Sort both arrays in ascending order.  
5. Initialize two pointers `i` (for children) and `j` (for cookies).  
6. While both arrays are not exhausted:  
   - If `s[j] >= g[i]`, assign the cookie and move to the next child (`i++`).  
   - Move to the next cookie (`j++`).  
7. Print the number of satisfied children (`i`).  
8. Stop the program.

---

## PROGRAM:
```java
## Developed By :- Mohamed Riyaz Ahamed
## Register No :- 212224240092
/*
Program to implement Assign Cookies
*/
import java.util.*;

public class AssignCookies {
    
    public static int findContentChildren(int[] g, int[] s) {
        Arrays.sort(g);
        Arrays.sort(s);
        int i = 0, j = 0;
        while (i < g.length && j < s.length) {
            if (s[j] >= g[i]) i++;
            j++;
        }
        return i;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] g = new int[n];
        for (int i = 0; i < n; i++) g[i] = sc.nextInt();
        int m = sc.nextInt();
        int[] s = new int[m];
        for (int i = 0; i < m; i++) s[i] = sc.nextInt();
        System.out.println(findContentChildren(g, s));
    }
}
```

## Output:
<img width="324" height="305" alt="image" src="https://github.com/user-attachments/assets/70337a34-313d-434b-b4e1-b6e81561bd50" />



## Result:
The program successfully print all the numbers from 1 to N.

---

# EX 2B Jump Game using Greedy Algorithm.
## DATE: 16/11/26
## AIM:
To write a Java program to for given constraints.
You are given an array of integers. Each number represents the maximum number of steps you can jump forward from that position.

You start from the first element (index 0). 
Write a program to find the minimum number of jumps required to reach the last index of the array.

If it is not possible to reach the end, return -1.
## Algorithm
1. Start the program.  
2. Read the number of elements `n`.  
3. Read the elements of array `nums[]`.  
4. If array length is `1`, return `0`.  
5. If the first element is `0`, return `-1` (cannot move anywhere).  
6. Initialize `jump = 0`, `currEnd = 0`, `farthest = 0`.  
7. Traverse the array:  
   - Update `farthest = max(farthest, i + nums[i])`.  
   - If `i == currEnd`, increment jump and set `currEnd = farthest`.  
   - If `currEnd >= n - 1`, break (destination reachable).  
   - If no progress can be made, return `-1`.  
8. Print the number of jumps.  
9. End the program.
   
## Program:
```java
/*
Program to implement Jump Game
Developed by: Mohamed Riyaz Ahamed
Register Number: 212224240092
*/
import java.util.Scanner;

public class MinJumpToEnd {

    // Function to return minimum jumps to reach end
    public static int minimumJumps(int[] nums) {
        if(nums.length <= 1) return 0;
        if(nums[0] == 0) return -1;

        int jump = 0;
        int currEnd = 0;
        int farthest = 0;

        for(int i = 0; i < nums.length; i++) {
            farthest = Math.max(farthest, i + nums[i]);

            if(i == currEnd) {
                jump++;
                currEnd = farthest;
            }

            if(currEnd >= nums.length - 1) {
                break;
            }

            if(currEnd == i) return -1;
        }
        return currEnd >= nums.length - 1 ? jump : -1;
    }

    // Main method to handle input and output
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt(); // Number of elements
        int[] nums = new int[n];

        for (int i = 0; i < n; i++) {
            nums[i] = sc.nextInt();
        }

        System.out.println("Minimum jumps to reach last index: " + minimumJumps(nums));
    }
}
```

## Output:
<img width="864" height="274" alt="image" src="https://github.com/user-attachments/assets/907dd4ea-f7a6-4a4c-9830-8c6f7e887aa2" />

## Result:
The program successfully computes and prints the minimum number of jumps required to reach the last index using a greedy approach.

## Result:
The program successfully implemented and the expected output is verified.

---

# EX 2C Job Sequencing using Greedy Approach
## DATE: 17/11/26
## AIM:
To write a Java program to for given constraints.
Given an integer array nums and an integer k, return the number of pairs (i, j) where i < j such that |nums[i] - nums[j]| == k.

The value of |x| is defined as:

x if x >= 0.
-x if x < 0.You're given N jobs, each with:

A unique jobId

A deadline (by which it must be completed)

A profit (earned only if completed on or before the deadline)

Each job:

Takes exactly 1 unit of time

Only one job can be done at a time

Your goal is to maximize total profit while completing the maximum number of jobs possible within their deadlines.

## Algorithm
1. Start the program.  
2. Read the number of jobs `n`.  
3. For each job, read:  
   - Job ID  
   - Deadline  
   - Profit  
4. Sort all jobs in decreasing order of profit.  
5. Find the **maximum deadline** among all jobs.  
6. Create a slot array initialized with `-1` (indicating empty slots).  
7. For each job:  
   - Try to place it in the latest available slot before its deadline.  
   - If a slot is found:  
     - Schedule the job.  
     - Increase job count and total profit.  
8. Print the number of scheduled jobs and total profit.  
9. Stop the program.  

## Program:
```java
/*
Program to implement Job Scheduling
Developed by: Mohamed Riyaz Ahamed
Register Number: 212224240092
*/

import java.util.*;

public class JobScheduling {

    static class Job {
        int id, deadline, profit;

        Job(int id, int deadline, int profit) {
            this.id = id;
            this.deadline = deadline;
            this.profit = profit;
        }
    }

    public static int[] jobScheduling(Job[] jobs, int n) {
        // Step 1: Sort jobs by profit in descending order
        Arrays.sort(jobs, (a, b) -> b.profit - a.profit);

        // Step 2: Find the maximum deadline to size the schedule array
        int maxDeadline = 0;
        for (Job job : jobs) {
            maxDeadline = Math.max(maxDeadline, job.deadline);
        }

        // Step 3: Initialize time slots (-1 means empty slot)
        int[] slot = new int[maxDeadline + 1];
        Arrays.fill(slot, -1);

        int countJobs = 0;
        int totalProfit = 0;

        // Step 4: Schedule jobs greedily
        for (Job job : jobs) {
            for (int j = job.deadline; j > 0; j--) {
                if (slot[j] == -1) {
                    slot[j] = job.id;
                    countJobs++;
                    totalProfit += job.profit;
                    break;
                }
            }
        }

        return new int[] {countJobs, totalProfit};
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        Job[] jobs = new Job[n];

        for (int i = 0; i < n; i++) {
            int id = sc.nextInt();
            int deadline = sc.nextInt();
            int profit = sc.nextInt();
            jobs[i] = new Job(id, deadline, profit);
        }

        int[] result = jobScheduling(jobs, n);
        System.out.println(result[0] + " " + result[1]);
    }
}
```

## Output:
<img width="400" height="373" alt="image" src="https://github.com/user-attachments/assets/e5a5f138-04bd-4241-badb-c4f9fef97293" />

## Result:
The program successfully implemented and the expected output is verified.

---

# EX 2D Pattern Matching using Naive Approach.
## DATE: 18/11/26
## AIM:
To write a Java program to for given constraints.
Given text string with length n and a pattern with length m, the task is to prints all occurrences of pattern in text.
Note: You may assume that n > m.

Examples: 

Input:  text = "THIS IS A TEST TEXT", pattern = "TEST"
Output: Pattern found at index 10

Input:  text =  "AABAACAADAABAABA", pattern = "AABA"
Output: Pattern found at index 0, Pattern found at index 9, Pattern found at index 12
## Algorithm
1. Start the program.  
2. Read the input text.  
3. Read the pattern to search.  
4. Loop through the text from index `0` to `n - m`.  
5. For each index, check if the next `m` characters match the pattern.  
6. If all characters match, print the index.  
7. Stop.  

## Program:
```java
/*
Program to implement Naive Pattern Search
Developed by: Mohamed Riyaz Ahamed
Register Number: 212224240092
*/
import java.util.Scanner;

public class NaivePatternSearch {
    static void search(String text, String pattern){
        int n = text.length();
        int m = pattern.length();
        for(int i = 0; i <= n - m; i++){
            int j;
            for(j = 0; j < m; j++){
                if(text.charAt(i + j) != pattern.charAt(j)){
                    break;
                }
            }
            if(j == m){
                System.out.println("Pattern found at index " + i);
            }
        }
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        String text = scanner.nextLine();
        String pattern = scanner.nextLine();

        search(text, pattern);

        scanner.close();
    }
}
```

## Output:
<img width="728" height="239" alt="image" src="https://github.com/user-attachments/assets/c38213c2-57b2-44ae-8cae-b37987f567db" />


## Result:
The program successfully implemented and the expected output is verified.

---

# EX 2E Pattern Matching using KMP Algorithm.
## DATE:  19/11/26
## AIM:
To write a Java program for the following constraints.
Longest Palindromic Substring
Given a string s, return the longest palindromic substring in s.
using Manacher's Algorithm

## Algorithm
1. Start the program.  
2. Read the input string.  
3. Transform the string by inserting `#` between characters.  
4. Initialize the `center`, `radius`, and radii array.  
5. For each position:
   - Find its mirror index.
   - Use the mirror's radius to minimize expansion.
   - Expand outward while characters match.
   - Update the center and radius if the palindrome extends further.  
6. After filling the radii array, find the index with maximum radius.  
7. Convert the index in `sPrime` back to the original string position.  
8. Print the longest palindromic substring.  
9. End the program. 

## Program:
```
/*
Program to find the Longest Palindromic Substring using Manacher's Algorithm
Developed by: Mohamed Riyaz Ahamed
Register Number: 212224240092
*/
import java.util.Scanner;

public class Solution {
    public String longestPalindrome(String s) {
        // Step 1: Transform the string (insert '#')
        StringBuilder sPrime = new StringBuilder("#");
        for (char c : s.toCharArray()) {
            sPrime.append(c).append("#");
        }

        int n = sPrime.length();
        int[] palindromeRadii = new int[n];
        int center = 0;
        int radius = 0;

        // Step 2: Manacher's Algorithm to calculate radii
        for (int i = 0; i < n; i++) {
            int mirror = 2 * center - i;

            if (i < radius) {
                palindromeRadii[i] = Math.min(radius - i, palindromeRadii[mirror]);
            }

            while (
                i + 1 + palindromeRadii[i] < n &&
                i - 1 - palindromeRadii[i] >= 0 &&
                sPrime.charAt(i + 1 + palindromeRadii[i]) == sPrime.charAt(i - 1 - palindromeRadii[i])
            ) {
                palindromeRadii[i]++;
            }

            if (i + palindromeRadii[i] > radius) {
                center = i;
                radius = i + palindromeRadii[i];
            }
        }

        // Step 3: Find the longest palindrome
        int maxLength = 0;
        int centerIndex = 0;
        for (int i = 0; i < n; i++) {
            if (palindromeRadii[i] > maxLength) {
                maxLength = palindromeRadii[i];
                centerIndex = i;
            }
        }

        int startIndex = (centerIndex - maxLength) / 2;
        return s.substring(startIndex, startIndex + maxLength);
    }

    // Main method for user input
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        String input = scanner.nextLine();

        Solution sol = new Solution();
        String result = sol.longestPalindrome(input);

        System.out.println("Longest Palindromic Substring: " + result);
        scanner.close();
    }
}
```

## Output:
<img width="770" height="191" alt="image" src="https://github.com/user-attachments/assets/1bb49832-6998-4cd8-8c72-082153c5ceee" />



## Result:
The program successfully implemented and the expected output is verified.

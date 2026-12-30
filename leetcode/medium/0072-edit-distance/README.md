# Edit Distance

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

Given two strings `word1` and `word2`, return *the minimum number of operations required to convert `word1` to `word2`*.

You have the following three operations permitted on a word:

- Insert a character
- Delete a character
- Replace a character

 

Original
Java
 **Example 1:** 

```
Input: word1 = "horse", word2 = "ros"
Output: 3
Explanation: 
horse -> rorse (replace 'h' with 'r')
rorse -> rose (remove 'r')
rose -> ros (remove 'e')

```

 **Example 2:** 

```
Input: word1 = "intention", word2 = "execution"
Output: 5
Explanation: 
intention -> inention (remove 't')
inention -> enention (replace 'i' with 'e')
enention -> exention (replace 'n' with 'x')
exention -> exection (replace 'n' with 'c')
exection -> execution (insert 'u')

```

 

 **Constraints:** 

- `0 <= word1.length, word2.length <= 500`
- `word1` and `word2` consist of lowercase English letters.

## Solution

**Language:** Java  
**Runtime:** 5 ms (beats 84.07%)  
**Memory:** 46.6 MB (beats 67.05%)  
**Submitted:** 2026-12-30T16:31:33.370Z  

```java
class Solution {
    public int minSteps(int i, int j, StringBuilder a,StringBuilder b,int[][] dp){
        if(i==-1) return j+1;
        if(j==-1) return i+1;
        if(dp[i][j] != -1) return dp[i][j];
        if(a.charAt(i)== b.charAt(j)){
            return dp[i][j]= minSteps(i-1,j-1,a,b,dp);

        }
        else{
            int del = minSteps(i-1,j,a,b,dp);
            int ins = minSteps(i,j-1,a,b,dp);
            int rep = minSteps(i-1, j-1, a,b,dp);
            return dp[i][j]= 1+ Math.min(del,Math.min(ins,rep));
        }
    }
    public int minDistance(String word1, String word2) {
       StringBuilder a = new StringBuilder(word1); 
       StringBuilder b = new StringBuilder(word2); 
       int m = a.length(),n = b.length();
       int dp[][] = new int[m][n];
       for(int i=0;i<m;i++){
        for(int j=0;j<n;j++){
            dp[i][j] = -1;
        }
       }
       return minSteps(m-1,n-1,a,b,dp);
    }
}
```

---

[View on LeetCode](https://leetcode.com/problems/edit-distance/)
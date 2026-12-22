# edit-distance3702

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

_Description not available._

## Solution

**Language:** Java  
**Runtime:** 0.12 s  
**Memory:** N/A  
**Submitted:** 2026-12-22T12:40:48.533Z  

```java
class Solution {

    public int recursion(String word1, String word2, int n, int m, int[][] dp){
        // Base case: if word2 is empty, delete all characters of word1
        if(n==0){
            return m;
        }
        // Base case: if word1 is empty, insert all characters of word2
        if(m==0){
            return n;
        }

        if(dp[n][m]!=-1){ // if already evaluated
            return dp[n][m]; // directly return it
        }

        if(word1.charAt(n-1)==word2.charAt(m-1)){
            // Characters match: no operation needed
            dp[n][m] = recursion(word1, word2, n-1, m-1, dp);
            return dp[n][m];
        }else{
            // Characters don't match: consider all 3 operations
            int insert = 1 + recursion(word1, word2, n, m-1, dp);  // Insert a character
            int delete = 1 + recursion(word1, word2, n-1, m, dp);  // Delete a character
            int replace = 1 + recursion(word1, word2, n-1, m-1, dp);  // Replace a character
            dp[n][m] = Math.min(insert, Math.min(delete, replace)); // tale minimum
            return dp[n][m];
        }
    }

    public int editDistance(String s1, String s2) {
        // Variation of LCS (Longest Common Subsequence) Problem
        int n = s1.length();
        int m = s2.length();

        int[][] dp = new int[n+1][m+1];


        for(int i=0; i<n+1; i++){
            Arrays.fill(dp[i], -1);
        }

        return recursion(s1, s2, n, m, dp);
    }
}
```

---

[View on GeeksforGeeks](https://practice.geeksforgeeks.org/problems/edit-distance3702/1)
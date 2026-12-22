# knapsack-with-duplicate-items4201

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

_Description not available._

## Solution

**Language:** Java  
**Runtime:** 0.1 s  
**Memory:** N/A  
**Submitted:** 2026-12-22T12:49:33.658Z  

```java
class Solution {

      private int recFunc(int index, int W, int val[], int wt[]) {
        // TC : 2^n
        // SC : O(n); Recursion stack space
        // base case
        if (index == 0) {
            if (wt[0]<=W) return (W/wt[0])*val[0];
            else return 0;
        }

        int notPick = recFunc(index-1, W, val, wt);
        int pick = -(int)1e9;
        if (wt[index]<=W) {
            pick = val[index] + recFunc(index, W-wt[index], val, wt);
        }

        return Math.max(notPick, pick);

    }

    private int memoFunc(int index, int W, int val[], int wt[], int[][] dp) {
        // TC : O(n*W) 
        // SC : O(n*W) + O(n); Recursion stack space
        // base case
        if (index == 0) {
            if (wt[0]<=W) return (W/wt[0])*val[0];
            else return 0;
        }
        if (dp[index][W]!=-1) return dp[index][W];
        int notPick = memoFunc(index-1, W, val, wt, dp);
        int pick = -(int)1e9;
        if (wt[index]<=W) {
            pick = val[index] + memoFunc(index, W-wt[index], val, wt, dp);
        }

        return dp[index][W] = Math.max(notPick, pick);

    }

    private int tabuFunc(int W, int val[], int wt[], int[][] dp) {
         // TC : O(n*W) 
        // SC : O(n*W) 
        int n = val.length;
        // base case 
        for (int j=0;j<=W;j++) {
            if (wt[0]<=j) dp[0][j] = (j/wt[0])*val[0];
            else dp[0][j] = 0;
        }

        for (int i=1;i<n;i++) {
            for (int j=0;j<=W;j++) {
                int notPick = dp[i-1][j];
                int pick = -(int)1e9;
                if (wt[i]<=j) {
                    pick = val[i] + dp[i][j-wt[i]];
                }

                dp[i][j] = Math.max(notPick, pick);
            }
        }

        return dp[n-1][W];

    }

    private int spaceOpt(int W, int val[], int wt[], int[] prev) {
         // TC : O(n*W) 
        // SC : O(W) 
        int n = val.length;
        // base case 
        for (int j=0;j<=W;j++) {
            if (wt[0]<=j) prev[j] = val[0]*(j/wt[0]);
            else prev[j] = 0;
        }

        for (int i=1;i<n;i++) {
            for (int j=0;j<=W;j++) {
                int notPick = prev[j];
                int pick = -(int)1e9;
                if (wt[i]<=j) {
                    pick = val[i] + prev[j-wt[i]];
                }

                prev[j] = Math.max(notPick, pick);
            }

        }

        return prev[W];

    }

    public int knapSack(int val[], int wt[], int capacity) {
        int n = val.length;

         int[][] dp = new int[n][capacity+1];
        for (int i=0;i<n;i++){
            for(int j=0;j<=capacity;j++){
                dp[i][j] = -1;
            }
        }

        int[] prev = new int[capacity+1];
        for (int i=0;i<=capacity;i++) {
            prev[i] = -1;
        }

        return spaceOpt(capacity, val, wt, prev);
        //return tabuFunc(capacity, val, wt, dp);

        //return memoFunc(n-1, capacity, val, wt, dp);
        //return recFunc(n-1, capacity, val, wt);
        // code here

    }
}
```

---

[View on GeeksforGeeks](https://practice.geeksforgeeks.org/problems/knapsack-with-duplicate-items4201/1)
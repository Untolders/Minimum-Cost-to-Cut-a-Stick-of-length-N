You are given a wooden stick of length n, labeled from 0 to n. You are also given an integer array cuts[], where each element cuts[i] represents a position along the stick at which you can make a cut.
Each cut costs an amount equal to the length of the stick being cut at that moment. After performing a cut, the stick is divided into two smaller sticks.
You can perform the cuts in any order. Your task is to determine the minimum total cost required to perform all the cuts.

Example:
```
Input: n = 10, cuts[] = [2, 4, 7]
Output: 20
Explanation: 
    
If we cut the stick in the order [4, 2, 7], the cost will be 10 + 4 + 6 = 20, which is the minimum total cost.
```
```
Input: n = 8, cuts[] = [1, 6, 3, 5]
Output: 19
Explanation: If we cut the stick in the order [3, 6, 1, 5], the cost will be 8 + 5 + 3 + 3 = 19, which is the minimum total cost.
```
Constraints:
2 ≤ n ≤ 106
1 ≤ cuts[i] ≤ n - 1
1 ≤ cuts.size() ≤ 100

```cpp
class Solution {
  private:
    // ---------------- MEMOIZATION ----------------
    int solve(int i, int j, vector<int>& cuts, vector<vector<int>>& dp) {
        if (i > j) return 0;

        if (dp[i][j] != -1) return dp[i][j];

        int mini = 1e9;

        for (int ind = i; ind <= j; ind++) {
            int cost = (cuts[j + 1] - cuts[i - 1]) 
                        + solve(i, ind - 1, cuts, dp)
                        + solve(ind + 1, j, cuts, dp);

            mini = min(mini, cost);
        }

        return dp[i][j] = mini;
    }

public:
    int minCutCost(int n, vector<int>& cuts) {

        int c = cuts.size();
        cuts.insert(cuts.begin(), 0);
        cuts.push_back(n);
        sort(cuts.begin(), cuts.end());

        // ---------------- MEMOIZATION ----------------
        // vector<vector<int>> dp(c + 1, vector<int>(c + 1, -1));
        // return solve(1, c, cuts, dp);

        // ---------------- TABULATION ----------------
        vector<vector<int>> dp(c + 2, vector<int>(c + 2, 0));

        for (int i = c; i >= 1; i--) {
            for (int j = 1; j <= c; j++) {

                if (i > j) continue;

                int mini = 1e9;

                for (int ind = i; ind <= j; ind++) {
                    int cost = (cuts[j + 1] - cuts[i - 1]) 
                                + dp[i][ind - 1] 
                                + dp[ind + 1][j];

                    mini = min(mini, cost);
                }

                dp[i][j] = mini;
            }
        }

        return dp[1][c];
    }
};
```

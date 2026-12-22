# 12/16

## 잔디 심기

[Maximum Sum of Distinct Subarrays With Length K - NeetCode](https://neetcode.io/problems/maximum-sum-of-distinct-subarrays-with-length-k/question)

```cpp
class Solution {
public:
    long long maximumSubarraySum(vector<int>& nums, int k) {
        long long answer=0;
        int sSize=nums.size();
        int left=0;
        int right=k;
        long long curSum=0;
        unordered_map<int,int> cnt;
        //나온 숫자의 빈도수를 저장할 언오더드맵
        // 언오더드 맵을 이용해 빠르게 조회

        for(int i=left;i<right;i++)
        {
            curSum+=nums[i];
            cnt[nums[i]]++;
        }     
        if(cnt.size()==k)
        {
            answer=max(curSum,answer);
        }
        //근데 이제 이 언오더드 맵과 k의 숫자가 같으면
        //중복 된 숫자가 없다는 뜻이므로 그때 answer을 갱신

        while(right<sSize)
        {
            curSum-=nums[left];
            cnt[nums[left]]--;
            if(cnt[nums[left]]==0)
            {
                cnt.erase(nums[left]);
            }
            left++;
            curSum+=nums[right];
            cnt[nums[right]]++;
            right++;
            if(cnt.size()==k)
            {
                answer=max(answer,curSum);
            }
        }
        return answer;
    }
};
```

## 면접 스터디 질문 준비 + CS 공부

## 포트폴리오 수정

## 이력서 제출

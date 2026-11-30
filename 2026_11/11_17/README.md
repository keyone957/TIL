# 11/17

## 잔디 심기

[Jump Game - NeetCode](https://neetcode.io/problems/jump-game/question)

#### 그리디

```cpp
class Solution {
public:
    bool canJump(vector<int>& nums) {
        int sSize=nums.size();
        bool answer=false;
        int cur=0;
        //지금까지 도달 가능한 인덱스들에서 
        //갈 수 있는 가장 먼 위치
        for(int i=0;i<sSize;i++)
        {
            if(i>cur) return false;
            //현재 인덱스 i가 cur보다 크다? 즉 그 위치까지는 
            //도달할 수 없다는 것임 애초에 i에 도달하지 못한다는 뜻
            // 바로 false 반환
            cur=max(nums[i]+i,cur);
            if(cur>=sSize-1)
            //현재 인덱스에서 갈 수 있는 최대 위치가 
            //배열 크기보다 크거나 같으면 도달 가능
            {
                answer=true;
            }
        }
        return answer;
    }
};
```

#### dp

```cpp
class Solution {
public:
    bool canJump(vector<int>& nums) {
        int sSize = nums.size();
        vector<bool> dp(sSize, false);
        //=> dp[i] : 시작 인덱스 0에서 i번째 즉 현재 인덱스까지
        //도달이 가능한가?

        dp[0] = true;

        for (int i = 1; i < sSize; i++)
        {
                //i보다 앞에 있는 인덱스들을 하나씩 확인
                //이전 위치에서 현재 i까지 이동 가능?
            for (int j = 0; j < i; j++)
            {
                      //시작 위치 0에서 j번째까지 dp[j] == true이고 &&
                      //j번째 인덱스에서 현재 i까지 점프할 수 있다면 도달 가능?
                if (dp[j] && j + nums[j] >= i)
                {
                        // 이전 위치 j에서 현재 위치 i까지
                    // 도달할 수 있으므로 true로 갱신
                    dp[i] = true;
                    break;
                }
            }
        }
                //마지막 인덱스까지 도달할 수 있으면 true
        return dp[sSize - 1];
    }
};
```

## 이력서 제출

## 넷마블 자소서 작성

## VR 프로젝트

- parktrailsystem.cs 작성
- 으밤공 페이즈 구체화 및 todo 노션 정리 + 기능 구현
- 이전 사람 코드 수정 + 최적화

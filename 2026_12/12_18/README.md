# 12/18

## 잔디 심기

[Word Break - NeetCode](https://neetcode.io/problems/word-break/question?list=allNC)

```cpp
class Solution {
int sSize;
int dSize;
bool visited[301]={};
//true : 탐색 했지만 실패한 위치
//false : 아직 탐색 안한 위치
string inputS;
vector<string> inputDict;
bool dfs(int cnt)
{
    if(cnt==sSize)
    {
        return true;
    }
    if(visited[cnt]) return false;
    //이전에 cnt위치에서 탐색했을때 실패 했다면
    //다시 탐색할 필요가 없다 따라서 false반환

    for(int i=0;i<dSize;i++)
    {
        //현재 확인할 단어의 길이
        int len=inputDict[i].size();

        // 현재 위치에서 단어 길이만큼 확인했을 때
        // 원본 문자열의 범위를 벗어나면 건너뜀
        if(cnt+len>sSize)
        {
            continue;
        }

        //현재 위치 cnt부터 단어 길이만큼 잘라서
        //사전에 있는 단어와 일치하는지 확인
        if(inputS.substr(cnt,len)==inputDict[i])
        {
            //단어 일치하면 해당 단어 길이 만큼 인덱스 이동해서
            //다음 문자열도 단어 조합으로 만들 수 있는지 확인
            if(dfs(cnt+len))
            {
                //다음 탐색에서 성공했다면 현재 위치도 성공 이므로 true
                return true;
            }
        }

    }
    //여기 까지 도달한거는
    //위 조건들에 따라서 dict에 단어가 없다는 뜻이므로
    //true로 처리해서 실패 했다는 뜻으로 변경
    visited[cnt]=true;
    return false;
}
public:
    bool wordBreak(string s, vector<string>& wordDict) {
    sSize=s.size();
    dSize=wordDict.size();
    inputDict=wordDict;
    inputS=s;
    return dfs(0);

    }
};
```

## 청취사 과제

## 자소서 작성 + 이력서 제출

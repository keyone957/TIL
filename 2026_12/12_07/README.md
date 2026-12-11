# 12/07

## 잔디 심기

[1759번: 암호 만들기](https://acmicpc.net/problem/1759)

```cpp
using namespace std;
bool visit[27];
int maxCnt;
int L, C;
vector<char> inputArr;
vector<char> curArr;
int moCnt = 0;
bool checkMo(char check)
{
    bool isMo = false;
    if (check == 'a' || check == 'e' || check == 'i' || check == 'o' || check == 'u')
    {
        isMo = true;
    }
    return isMo;
}
void dfs(int cur)
{
    if (cur == L)
    {
        if (moCnt >= 1 && L - moCnt >= 2)
        {
            int check = 0;
            for (int i = 0; i < L; i++)
            {
                cout << curArr[i];
            }
            cout << '\n';
        }
        return;
    }
    for (int i = 0; i < C; i++)
    {
        if (!visit[inputArr[i]-'a']&&(cur==0||curArr[cur-1]<inputArr[i]))
        {
            curArr.push_back(inputArr[i]);
            visit[inputArr[i] - 'a'] = true;
            if (checkMo(inputArr[i] )) moCnt++;
            dfs(cur + 1);
            if (checkMo(inputArr[i] )) moCnt--;
            curArr.pop_back();
            visit[inputArr[i] - 'a'] = false;
        }
    }

}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
    cin >> L >> C;
    maxCnt = L;
    for (int i = 0; i < C; i++)
    {
        char al;
        cin >> al;
        inputArr.push_back(al);
    }

    sort(inputArr.begin(), inputArr.end());
    dfs(0);

}
```

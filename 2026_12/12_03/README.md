# 12/03

## 잔디 심기

[14921번: 용액 합성하기](https://acmicpc.net/problem/14921)



```cpp
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
    int n;
    cin >> n;
    vector<int> input;
    for (int i = 0; i < n; i++)
    {
        int a;
        cin >> a;
        input.push_back(a);
    }
    int left=0;
    int right = n - 1;
    int answer=input[left]+input[right];
    while (left < right)
    {
        int cur = input[left] + input[right];
        if (cur > 0)
         //양수이면 오른쪽 포인터를 줄여서 더 작은 수 즉 0에 가까운 수로 만들자 
        {
            right--;
        }
        else
        //음수이면 왼쪽 포인터를 더 늘려서 더 0에 가까운수로 만들기
        {
            left++;
        }

        if (abs(cur) < abs(answer))
        {
            answer = cur;
        }
    }
    cout << answer;
}
```

[10025번: 게으른 백곰](https://acmicpc.net/problem/10025)



```cpp
using namespace std;

int arr[1000001] = { 0 };
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
    int n, k;
    cin >> n >> k;
    int lastPoint=-1;
    while (n--)
    {
        int g, x;
        cin >> g >> x;
        arr[x] = g;
        lastPoint = max(lastPoint, x);
    }
    //cout << lastPoint;
    int answer =0;
    //중신이 k인 첫 구간은 0~ 2k임
    // 2*k(첫구간의 오른쪽 끝)와 lastpoint(마지막 양동이의 좌표)두 값중 
    //더 작은 좌표까지 포함해서 얼음의 양을 더함
    //첫 구간 밖의 얼음은 담을 수 없고 마지막 양동이 뒤에는 더할 얼음이 없음.
    /*첫구간 0~6이고 마지막 양동이 10에 있으면 10번 양동이는 구간 밖
      마지막 양동이가 4에 있으면 5~6은 차피 0이니까 그냥 lastpoint까지만 더하는 것으로 
    */
    for (int i = 0; i <= min(2 * k, lastPoint); i++)
    {
        answer += arr[i];
    }
    int left = 0;
    int right = 2 * k;
    int cur = answer;
    while (right < lastPoint)
    {
        cur -= arr[left];
        left++;
        right++;
        cur += arr[right];
        answer = max(answer, cur);
    }
    cout << answer;
}
```

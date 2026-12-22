# 12/21

## 잔디 심기

[3151번: 합이 0](https://acmicpc.net/problem/3151)

```cpp
using namespace std;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
    //3개의 코딩 실력의 합이 0이 되도록 하는 경우의 수 출력

    int n;
    cin >> n;
    vector<int> inputArr;
    unordered_map<int, int> freq;
    //중복된 점수를 세는 언오더드 맵사용
    for (int i = 0; i < n; i++)
    {
        int a;
        cin >> a;
        inputArr.push_back(a);
        freq[a]++;
    }
    sort(inputArr.begin(), inputArr.end());
    int left=0;
    int mid=left+1;
    int right=n-1;
    //left를 고정하고 그다음에 mid 와 right를 투포인터로 이동시키며 정답을 추가
    long long answer = 0;
    while (left < n-2)
    {
        while (mid < right)
        {
            int cur = inputArr[left] + inputArr[mid] + inputArr[right];

            if (cur == 0)
            {
                if (inputArr[mid] == inputArr[right])
                //두 값이 같으면 배열은 지금 정렬이 되어있으므로
                //그 사이에 있는 값들이 다 중복된 값이므로
                //양끝의 인덱스를 사용해서 answer에 더해줌

                {
                    answer += right - mid;
                }
                else
                //근데 만약에 다르면
                //-3 1 2 2 2 면
                // left = -1 mid =1 right =2이면
                //2인 세명중 아무나 선택하면 되므로
                //이전에 언오더드 맵에 저장된 빈도수 배열을 사용해 ++해줌
                {
                    answer += freq[inputArr[right]];
                }
                mid++;
            }
            else if (cur < 0)
            {
                //합이 0보다 작으면 더 큰값
                mid++;
            }
            else
            {
                //합이 0보다 크면 더 작은 값
                right--;
            }
        }
        left++;
        mid = left + 1;
        right = n - 1;
    }

    cout << answer;
}
```

## 이력서 포폴 다듬기

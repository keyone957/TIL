# 11/26

## 잔디 심기

[7795번: 먹을 것인가 먹힐 것인가](https://acmicpc.net/problem/7795)

```cpp
using namespace std;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);
    int t, n, m;
    cin >> t;
    while (t--)
    {
        vector<int> a;
        vector<int> b;
        int aP = 0; // A 배열을 가리키는 포인터
        int bP = 0; // B 배열을 가리키는 포인터

        cin >> n >> m;
        for (int i = 0; i < n; i++)
        {
            int input;
            cin >> input;
            a.push_back(input);
        }
        for (int i = 0; i < m; i++)
        {
            int input;
            cin >> input;
            b.push_back(input);
        }

        // 두 배열을 모두 오름차순으로 정렬
        sort(a.begin(), a.end());
        sort(b.begin(), b.end());

        int answer = 0;

        // 두 포인터가 각각의 배열 범위를 벗어나기 전까지 반복
        while (aP < n && bP < m)
        {
            if (a[aP] > b[bP])
            {
                // 오름차순으로 정렬해 놓았으니 조건에 맞으면
                // 현재 aP 이후에 있는 모든 A의 원소들도
                // 현재 b[bP]보다 크다는 것이 보장됨
                // 따라서 aP부터 마지막 인덱스까지의 원소 개수인
                // n - aP를 answer에 한 번에 더해줌
                answer = answer + (n - aP);

                // 현재 B의 원소를 먹을 수 있는 모든 쌍을 계산했으므로
                // 다음 B의 원소를 확인하기 위해 bP 증가
                bP++;
            }
            else
            {
                // 현재 A의 원소가 B의 원소보다 작거나 같으면
                // 해당 B의 원소를 먹을 수 없음
                // B도 오름차순으로 정렬되어 있으므로
                // 현재 A의 원소는 bP 이후의 원소들도 먹을 수 없음
                // 따라서 더 큰 A의 원소를 확인하기 위해 aP 증가
                aP++;
            }
        }
        cout << answer << '\n';
    }

}
```

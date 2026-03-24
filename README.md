лабораторная работа номер 1:
#include <iostream>
#include <algorithm>

using namespace std;


long long solve() {
    long long a, b;
    if (!(cin >> a >> b)) return -1;

   
    if (b % a == 0) return 1;

    long long max_n = 0;
    long long temp_a = a;


    for (long long i = 2; i * i <= temp_a; ++i) {
        if (temp_a % i == 0) {
            int count_a = 0;
  
            while (temp_a % i == 0) {
                count_a++;
                temp_a /= i;
            }

            int count_b = 0;
            long long temp_b = b;

            while (temp_b % i == 0) {
                count_b++;
                temp_b /= i;
            }

            if (count_b == 0) return -1;

            long long current_n = (count_a + count_b - 1) / count_b;
            max_n = max(max_n, current_n);
        }
    }

    if (temp_a > 1) {
        int count_b = 0;
        long long temp_b = b;
        while (temp_b % temp_a == 0) {
            count_b++;
            temp_b /= temp_a;
        }

        if (count_b == 0) return -1;
        
        long long current_n = (1 + count_b - 1) / count_b; // В остатке temp_a всегда в степени 1
        max_n = max(max_n, current_n);
    }

    return (max_n == 0) ? -1 : max_n;
}

int main() {

   

    long long result = solve();
    cout << result << endl;

    return 0;
}

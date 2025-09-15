using System;

class Program
{
    static void Main()
    {
        // 🔹 1. 산술 연산자 (Arithmetic Operators)
        int a = 5, b = 2;
        Console.WriteLine(a + b);   // 덧셈 → 7
        Console.WriteLine(a - b);   // 뺄셈 → 3
        Console.WriteLine(a * b);   // 곱셈 → 10
        Console.WriteLine(a / b);   // 나눗셈(몫) → 2
        Console.WriteLine(a % b);   // 나머지 → 1

        int x = 3;
        Console.WriteLine(x++);     // 후위 증가 → 3 (출력 후 4로 증가)
        Console.WriteLine(++x);     // 전위 증가 → 5
        Console.WriteLine(x--);     // 후위 감소 → 5 (출력 후 4로 감소)
        Console.WriteLine(--x);     // 전위 감소 → 3


        // 🔹 2. 비교 연산자 (Comparison Operators)
        Console.WriteLine(a == b);  // 같다 → false
        Console.WriteLine(a != b);  // 같지 않다 → true
        Console.WriteLine(a > b);   // 크다 → true
        Console.WriteLine(a < b);   // 작다 → false
        Console.WriteLine(a >= 5);  // 크거나 같다 → true
        Console.WriteLine(b <= 2);  // 작거나 같다 → true


        // 🔹 3. 논리 연산자 (Logical Operators)
        bool cond1 = (a > 0);
        bool cond2 = (b < 0);
        Console.WriteLine(cond1 && cond2); // AND → false
        Console.WriteLine(cond1 || cond2); // OR  → true
        Console.WriteLine(!cond1);         // NOT → false


        // 🔹 4. 대입 연산자 (Assignment Operators)
        int num = 10;
        num += 5;   // num = num + 5 → 15
        num -= 3;   // num = num - 3 → 12
        num *= 2;   // num = num * 2 → 24
        num /= 4;   // num = num / 4 → 6
        num %= 5;   // num = num % 5 → 1
        Console.WriteLine(num);


        // 🔹 5. 비트 연산자 (Bitwise Operators)
        int c = 6;  // 110 (2진수)
        int d = 3;  // 011 (2진수)
        Console.WriteLine(c & d);   // AND → 2 (010)
        Console.WriteLine(c | d);   // OR  → 7 (111)
        Console.WriteLine(c ^ d);   // XOR → 5 (101)
        Console.WriteLine(~c);      // NOT → -7
        Console.WriteLine(d << 1);  // 왼쪽 시프트 → 6 (110)
        Console.WriteLine(c >> 1);  // 오른쪽 시프트 → 3 (011)
    }
}

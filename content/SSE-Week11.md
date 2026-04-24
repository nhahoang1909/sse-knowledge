---

tags:

- secure-software-engineering
- formal-verification
- theorem-proving
- hoare-logic
- weakest-precondition
- loop-invariant
- total-correctness

---

# Formal Verification — Theorem Proving và Hoare Logic

## Tổng quan

Bài giảng tuần 11 là phần cuối cùng của Formal Verification, tiếp nối Model Checking (tuần 10). Trong khi Model Checking tự động duyệt qua không gian trạng thái hữu hạn, **Theorem Proving** chứng minh tính đúng đắn của program bằng cách suy luận **logic toán học** về code — không cần chạy chương trình, không cần enumerate states. Cốt lõi là **Hoare Logic** (Floyd–Hoare Logic, 1969): một hệ thống suy luận hình thức với các rules cho mỗi loại statement (assignment, sequence, if-else, while). Từ đó dẫn đến hai phép tính cốt lõi: **Weakest Precondition (wp)** — backward analysis, và **Strongest Postcondition (sp)** — forward analysis. Điểm khó nhất là **Loop Invariant** — người duy nhất cần "human intelligence" trong toàn bộ quy trình.

---

## Phần I: Nền tảng — Functional Correctness

### Specification: Pre và Postcondition

Để chứng minh một chương trình đúng, ta cần **specification** dưới dạng:

- **Precondition (pre):** Điều kiện phải đúng **trước khi** chương trình chạy — mô tả tập inputs hợp lệ.
- **Postcondition (post):** Điều kiện phải đúng **sau khi** chương trình kết thúc (nếu nó kết thúc) — mô tả kết quả kỳ vọng.

> [!example] Ví dụ specification cho `sumUp()`
> 
> ```java
> // Precondition:
> {array != null && length > 0 && array.length == length}
> 
> float sumUp(float[] array, int length) {
>     float result = 0.0;
>     int i = 0;
>     while (i < length) {
>         result += array[i];
>         i++;
>     }
>     return result;
> }
> 
> // Postcondition:
> {result == sum(array[j] for all j in 0..length-1)}
> ```
> 
> Nếu `length != array.length`, postcondition vô nghĩa — đó là lý do precondition phải bắt điều kiện này.

### Hai loại Correctness

||Partial Correctness|Total Correctness|
|---|---|---|
|**Định nghĩa**|Nếu precondition thỏa và chương trình **kết thúc**, thì postcondition thỏa|Nếu precondition thỏa, chương trình **chắc chắn kết thúc** VÀ postcondition thỏa|
|**Ký hiệu**|`{pre} P {post}` (partial)|`[pre] P [post]` (total)|
|**Loop**|Không cần chứng minh termination|Phải chứng minh termination|
|**Thứ tự chứng minh**|Dễ hơn — chỉ cần inv|Khó hơn — cần thêm ranking function|

> **Ghi nhớ:** Partial correctness = "if terminates, then correct." Total correctness = "terminates AND correct."

---

## Phần II: Hoare Triple

### Định nghĩa

**Hoare Triple** `{pre} P {post}` là cách viết ngắn gọn cho đặc tả:

> _"Nếu precondition `pre` đúng trước khi thực thi program `P`, và `P` kết thúc, thì `post` sẽ đúng sau khi `P` kết thúc."_

**Hoare Logic** (Tony Hoare, 1969) cung cấp **tập rules hình thức** để suy luận về tính đúng đắn của Hoare Triples. Còn gọi là Floyd–Hoare Logic.

### Ví dụ các Hoare Triples hợp lệ

```
{true}   x = 5;   {x == 5}      ← Luôn đúng, post rất chặt
{true}   x = 5;   {x > 0}       ← Hợp lệ, post lỏng hơn
{x == y} x = x+3; {x == y+3}    ← Bảo toàn quan hệ giữa x và y
{x == a} if(x<0) then x=-x; {x == |a|}  ← Absolute value
```

### Hai trường hợp đặc biệt cần nhớ

> [!tip] Vacuous validity — Hai trường hợp đặc biệt
> 
> **Trường hợp 1 — Precondition là `false`:** `{false} P {post}` **luôn valid** với mọi P và post.
> 
> Lý do: Precondition `false` không bao giờ được thỏa mãn → program không bao giờ bắt đầu → không bao giờ có "vi phạm" → triple trivially true.
> 
> Ví dụ: `{false} x = 3 {x == 8}` — **hợp lệ**, mặc dù `x = 3` không thể cho `x == 8`!
> 
> **Trường hợp 2 — Postcondition là `true`:** `{pre} P {true}` **luôn valid** với mọi P và pre.
> 
> Lý do: `true` luôn được thỏa mãn sau bất kỳ execution nào.
> 
> Ví dụ: `{x < 0} while(x!=0){x=x-1;} {true}` — **hợp lệ** (partial correctness — nếu loop kết thúc, `true` hiển nhiên đúng).

---

## Phần III: Weakest Precondition (wp) — Backward Analysis

### Motivation — Tại sao cần wp?

Với một postcondition đã cho, có thể có **nhiều preconditions** đều làm triple hợp lệ:

```
{x == 5 && y == 10} z = x/y {z < 1}     ← Hợp lệ (nhưng rất chặt)
{x < y && y > 0}    z = x/y {z < 1}     ← Hợp lệ
{y != 0 && x/y < 1} z = x/y {z < 1}    ← Hợp lệ (và là WP!)
```

**Weakest precondition** = precondition **lỏng nhất** vẫn đảm bảo postcondition. "Lỏng nhất" = cho phép nhiều inputs nhất = most general conditions.

### Định nghĩa chính xác

> **wp(P, post)** là precondition yếu nhất (weakest) sao cho `{wp(P, post)} P {post}` hợp lệ. Tức là:
> 
> - `{wp(P,post)} P {post}` hợp lệ (wp là valid precondition)
> - Với mọi pre' sao cho `{pre'} P {post}` hợp lệ: `pre' ⇒ wp(P, post)` (wp yếu hơn hoặc bằng mọi precondition khác)

**Định lý cốt lõi (từ hoare.pdf):**

> `{P} S {Q}` hợp lệ **khi và chỉ khi** `P ⇒ wp(S, Q)`

Điều này **rút gọn bài toán verification** về bài toán **chứng minh một implication trong Predicate Logic** — mạnh mẽ hơn rất nhiều!

**Hệ quả thực tế:**

- Nếu `pre ⇒ wp(P, post)` → triple hợp lệ ✓
- Nếu `pre ⇏ wp(P, post)` → triple không hợp lệ, và **counterexample** (input trong `pre` nhưng ngoài `wp`) mô tả input làm chương trình fail — rất hữu ích cho debugging!

### Công thức tính wp — Constructive Definitions

#### wp cho Assignment: `wp(x = E, post) ≡ post[E/x]`

> **Rule:** Thay thế mọi occurrence của `x` trong `post` bằng biểu thức `E`.

```
wp(x = 3, x + y > 0)
≡ (x + y > 0)[3/x]
≡ 3 + y > 0
≡ y > -3

wp(x = x*2 + 3, x > 1)
≡ (x > 1)[x*2+3/x]
≡ x*2 + 3 > 1
≡ x > -1

wp(z = x/y, z < 1)
≡ (z < 1)[x/y / z]
≡ x/y < 1
Nhưng còn phải đảm bảo y ≠ 0! → wp đầy đủ: y != 0 && x/y < 1
```

> [!note] Giải thích trực quan `wp(x = E, post)` hỏi: _"Trước khi gán `x = E`, state phải như thế nào để sau khi gán, `post` đúng?"_ Câu trả lời: hãy tưởng tượng `post` sẽ đánh giá `x` — thay `x` bằng `E` ngay trong `post`, ta được điều kiện cần của state trước khi gán.

#### wp cho Skip: `wp(skip, post) ≡ post`

`skip` không thay đổi gì → precondition bằng postcondition.

#### wp cho Sequential Composition: `wp(P1; P2, post) ≡ wp(P1, wp(P2, post))`

> **Rule:** Tính wp của P2 trước (dùng post), kết quả làm "post trung gian" cho P1.

```
wp(x = x+1; y = x+y, y > 5)
≡ wp(x = x+1, wp(y = x+y, y > 5))
≡ wp(x = x+1, x + y > 5)       ← wp của y=x+y với post y>5
≡ (x + y > 5)[x+1/x]
≡ (x+1) + y > 5
≡ x + y > 4

wp(x = 3*y + z; x = 5, x*y - z > 0)
Step 1: wp(x = 5, x*y - z > 0) ≡ (x*y - z > 0)[5/x] ≡ 5y - z > 0
Step 2: wp(x = 3*y+z, 5y - z > 0) ← x không xuất hiện trong 5y-z>0
≡ 5y - z > 0 (substitution has no effect!)
Final: wp = 5y - z > 0
```

**Minh họa từ hoare.pdf:**

```
    P ⊆ V             W = wp S2 Q          Q
    ───────           ──────────────       ────
       │    S1   │              │   S2   │
       └────────►│ W            └────────►│ Q
                 │= wp(S1, W)
                 │= wp(S1, wp(S2, Q))
```

#### wp cho Conditional: `wp(if b then P1 else P2, post)`

**Slide (equivalent formulations):**

```
≡ b ⇒ wp(P1, post) && !b ⇒ wp(P2, post)

hoặc tương đương (từ hoare.pdf):
≡ (b ∧ wp(P1, post)) ∨ (¬b ∧ wp(P2, post))
```

> Hai phiên bản này tương đương về mặt logic. Phiên bản `⇒` tiện cho việc split thành 2 sub-goals độc lập.

```
wp(if x > 0 then y = z else y = -z, y > 5)
≡ x > 0 ⇒ wp(y=z, y>5) && x <= 0 ⇒ wp(y=-z, y>5)
≡ x > 0 ⇒ z > 5 && x <= 0 ⇒ -z > 5
```

---

## Phần IV: Strongest Postcondition (sp) — Forward Analysis

### Motivation

Giống wp nhưng theo chiều ngược lại — cho trước **precondition**, tính postcondition **chặt nhất** có thể:

```
{x == 5} x = x * 2 {true}      ← Hợp lệ (post quá lỏng)
{x == 5} x = x * 2 {x > 0}     ← Hợp lệ
{x == 5} x = x * 2 {x == 10}   ← Hợp lệ và là SP!
```

**Định nghĩa:** `sp(P, pre)` là postcondition chặt nhất sao cho `{pre} P {sp(P,pre)}` hợp lệ.

**Định lý:** `{pre} P {post}` hợp lệ **khi và chỉ khi** `sp(P, pre) ⇒ post`.

### Công thức tính sp

#### sp cho Assignment: `sp(x = E, pre) ≡ pre[oldx/x] && x == E[oldx/x]`

> **Rule:** Đổi tên `x` cũ thành `oldx` trong pre, thêm điều kiện `x == E[oldx/x]`.

```
sp(x = 3, x + y > 0)
≡ oldx + y > 0 && x == 3

sp(x = 3x, x + y > 0)
≡ oldx + y > 0 && x == 3·oldx
≡ x/3 + y > 0 && x == 3·oldx    (viết lại)
≡ x + 3y > 0                      (rút gọn)

sp(x = x * 2, x == 5)
≡ oldx == 5 && x == 2·oldx
≡ x == 10
```

#### sp cho Sequential Composition: `sp(P1; P2, pre) ≡ sp(P2, sp(P1, pre))`

> **Rule:** Tính sp của P1 trước, kết quả làm "pre trung gian" cho P2.

```
sp(x = x+1; y = x+y, y > 5)
≡ sp(y = x+y, sp(x = x+1, y > 5))
≡ sp(y = x+y, x == oldx+1 && y > 5)
≡ y == x + oldy && x == oldx+1 && oldy > 5
≡ y - x > 5
```

#### sp cho Conditional

```
sp(if b then P1 else P2, pre) ≡ sp(P1, b && pre) || sp(P2, !b && pre)
```

```
sp(if x > 0 then y=z else y=-z, y > 5)
≡ sp(y=z, x>0 && y>5) || sp(y=-z, x<=0 && y>5)
≡ (y==z && x>0 && oldy>5) || (y==-z && x<=0 && oldy>5)
≡ (y==z && x>0) || (y==-z && x<=0)
```

### So sánh wp vs sp

||**Weakest Precondition (wp)**|**Strongest Postcondition (sp)**|
|---|---|---|
|**Hướng**|Backward (từ post → pre)|Forward (từ pre → post)|
|**Input**|Postcondition|Precondition|
|**Output**|Precondition yếu nhất|Postcondition chặt nhất|
|**Verify**|`pre ⇒ wp(P, post)`|`sp(P, pre) ⇒ post`|
|**Khi dùng**|Biết mong muốn output, hỏi input cần gì|Biết input, muốn tính output chính xác|
|**Với loop**|Cần inv: `inv && !b ⇒ post`|Cần inv: `inv && !b ⇒ post`|

---

## Phần V: Hoare Rules — Hệ thống suy diễn đầy đủ

### Rule cho Assignment

```
─────────────────────────────────  (ASG)
{post[E/x]}  x = E  {post}
```

Đọc: Hoare triple `{post[E/x]} x = E {post}` là **axiom** — luôn valid.

### Rule cho Sequence (SEQ)

```
{P} S1 {Q},   {Q} S2 {R}
─────────────────────────  (SEQ)
    {P} S1; S2 {R}
```

Đọc: Nếu S1 đưa P đến Q, và S2 đưa Q đến R, thì S1; S2 đưa P đến R.

**Minh họa (hoare.pdf):**

```
P  →[S1]→  Q  →[S2]→  R
```

### Rule cho Consequence (CON)

```
P' ⇒ P,   {P} S {Q},   Q ⇒ Q'
──────────────────────────────   (CON)
         {P'} S {Q'}
```

Đọc: Có thể **tăng cường precondition** (P' ⇒ P) và/hoặc **nới lỏng postcondition** (Q ⇒ Q'). Điều này giải thích tại sao có nhiều Hoare triples valid với cùng một program!

### Rule cho Conditional (IF)

```
{P && b} S1 {Q},   {P && !b} S2 {Q}
────────────────────────────────────  (IF)
     {P} if b then S1 else S2 {Q}
```

### Rule cho While Loop (WHILE) — Quan trọng nhất

```
{inv && b} S {inv}    inv && !b ⇒ post    pre ⇒ inv
───────────────────────────────────────────────────  (WHILE)
        {pre} while b do S {post}
```

Ba điều kiện (gọi là **inv là loop invariant**):

1. **Initialization:** `pre ⇒ inv` — precondition implies invariant
2. **Preservation:** `{inv && b} S {inv}` — invariant được bảo toàn qua mỗi iteration
3. **Exit condition:** `inv && !b ⇒ post` — khi loop kết thúc, invariant + điều kiện kết thúc implies postcondition

> [!warning] Loop Invariant cần Human Intelligence! Tìm loop invariant là phần **duy nhất không thể tự động hóa hoàn toàn** trong quy trình Hoare Logic. Đây là nơi cần "human intelligence" — không có thuật toán nào tự động tìm được invariant đúng cho mọi chương trình.
> 
> Loop invariant synthesis là **central open problem** trong program verification.

---

## Phần VI: Loop Invariant — Chi tiết và Ví dụ

### Loop Invariant là gì?

**Loop invariant** (inv) là một predicate thỏa mãn đồng thời:

- Đúng **trước khi vào loop** (initialization)
- Nếu đúng khi **vào loop body**, vẫn đúng **sau khi body chạy xong** (preservation)
- Cùng với điều kiện loop kết thúc, **implies postcondition** (exit)

**Hình ảnh trực quan (Loop Invariant: the Big View):**

```
           b (loop condition TRUE)
    ┌──────────────────────────┐
    │                          │
pre → [inv]  →→→→→→→→→→→→→→→ [inv]
               (loop body)     │
                               └─ !b → [inv ∧ !b ⊆ post]
```

`inv` là vùng lớn bao quanh toàn bộ execution của loop. Pre nằm trong inv; Post được bao bởi `inv ∧ !b`.

### Ví dụ đầy đủ: sumUp()

```java
// Chứng minh:
{array!=null && length > 0 && array.length == length && i==0 && result==0.0}
while (i < length) {
    result += array[i];
    i++;
}
{result == sum(array[j] for all j in 0..length-1)}
```

**Chọn invariant:**

```
inv ≡ 0 <= i <= length && (i > 0 ⇒ result == sum(array[j] for j in 0..i-1))
```

**Chứng minh ba điều kiện:**

**1. pre ⇒ inv:**

```
pre = array!=null && length>0 && array.length==length && i==0 && result==0.0
Khi i=0: 0 <= 0 <= length ✓
Khi i=0: điều kiện (i>0 ⇒ ...) là vacuously true vì i=0 ✓
→ pre ⇒ inv ✓
```

**2. {inv && b} body {inv}** (với b = `i < length`):

```
Giả sử inv đúng và i < length:
  - result += array[i] → result mới = result + array[i]
  - i++               → i mới = i + 1
Cần chứng minh inv với i_new = i+1, result_new = result + array[i]:
  - 0 <= i+1 <= length: vì i < length nên i+1 <= length ✓
  - i+1 > 0 ⇒ result_new == sum(array[0..i]):
      result_new = result + array[i]
               = sum(array[0..i-1]) + array[i]  (từ inv với i > 0)
               = sum(array[0..i]) ✓
→ {inv && b} body {inv} ✓
```

**3. inv && !b ⇒ post:**

```
inv && !b = 0 <= i <= length && (...) && i >= length
          → i == length (vì 0<=i<=length && i>=length → i==length)
          → result == sum(array[0..i-1]) == sum(array[0..length-1]) ✓
→ inv && !b ⇒ post ✓
```

**Kết luận:** inv là loop invariant → partial correctness được chứng minh!

### Ví dụ GCD (từ Homework 11)

```java
{K > 0 && M > 0}
int k = K; int m = M;
while (k != m) {
    if (k > m) { k = k - m; }
    else       { m = m - k; }
}
return k;
{k == gcd(K, M)}
```

**Invariant:** `inv ≡ k > 0 && m > 0 && gcd(k, m) == gcd(K, M)`

**Chứng minh:**

1. **pre ⇒ inv:** k=K, m=M, K>0, M>0, gcd(K,M)==gcd(K,M) ✓
2. **{inv && b} body {inv}:** (b = `k != m`)
    - Case k>m: k_new = k-m > 0 (vì k>m>0). `gcd(k-m, m) == gcd(k,m)` (math property) ✓
    - Case k<m: m_new = m-k > 0 (vì m>k>0). `gcd(k, m-k) == gcd(k,m)` ✓
3. **inv && !b ⇒ post:** `!b` là `k==m`. Với k==m: gcd(k,k)=k. Vì gcd(k,m)==gcd(K,M) → k==gcd(K,M) ✓

---

## Phần VII: Total Correctness — Turing's Method

### Vấn đề: Partial → Total

Partial correctness chứng minh "nếu loop kết thúc thì đúng." Để đạt **total correctness**, cần thêm: **loop phải luôn kết thúc**.

### Turing's Method — Ranking Function

> **Turing's Method:** Tìm một **ranking function** `f` (còn gọi là variant function hay loop variant) maps một program state → non-negative integer, sao cho:
> 
> 1. `f ≥ 0` khi `inv && b` đúng (f không âm khi loop đang chạy)
> 2. `f` **strictly decreases** với mỗi iteration của loop

Nếu f là số nguyên không âm và giảm nghiêm ngặt → không thể giảm mãi → loop phải kết thúc!

> [!note] Trong môn này Restrict `f` là **linear in program variables** — dạng `a₁x₁ + a₂x₂ + ... + c`.

### Cách chứng minh Turing termination

**Dùng Hoare triple:** Chứng minh rằng:

```
{f == V && inv && b}
  loop_body
{f == V' && 0 <= V' < V}
```

Tức là sau mỗi iteration, `f` giảm về một giá trị nhỏ hơn không âm.

> [!example] Ví dụ: Turing's Method
> 
> ```java
> void func(int x, int y) {
>     while (x > 0 && y > 0) {
>         if (input() == 1) { x = x-1; y = y+1; }
>         else              { y = y-1; }
>     }
> }
> ```
> 
> **Ranking function:** `f = 2x + y`
> 
> **Chứng minh `f` giảm:**
> 
> ```
> {2x + y == V, x > 0, y > 0}
> if (input() == 1) { x = x-1; y = y+1; } else { y = y-1; }
> {2x + y == V' && 0 <= V' < V}
> 
> Case 1 (input==1): x_new=x-1, y_new=y+1
>   f_new = 2(x-1) + (y+1) = 2x - 2 + y + 1 = 2x + y - 1 = V - 1 < V ✓
>   f_new >= 0 vì x>0,y>0 → x>=1,y>=1 → x-1>=0,y+1>=2 → f_new >= 2 > 0 ✓
> 
> Case 2 (input!=1): y_new=y-1
>   f_new = 2x + (y-1) = 2x + y - 1 = V - 1 < V ✓
>   f_new >= 0 vì y > 0 → y >= 1 → y-1 >= 0, và 2x >= 2 > 0 ✓
> ```
> 
> → `f = 2x + y` là ranking function → loop terminates!

### Ví dụ tổng hợp: Factorial (từ hoare.pdf và Revision)

```
k := 1;
f := 1;
WHILE k < N DO
    k := k + 1;
    f := f * k;
ENDWHILE
```

**Specification:**

- Pre: `{N >= 1}`
- Post: `{f == N!}`

**Loop Invariant:** `inv ≡ 1 <= k <= N && f == k!`

**Chứng minh partial correctness:**

1. **pre ⇒ inv:** k=1, f=1: `1 <= 1 <= N` (vì N≥1) và `f = 1 = 1!` ✓
2. **{inv && b} body {inv}** (b = `k < N`):
    - Sau `k = k+1`: k_new = k+1, k+1 <= N (vì k < N) ✓
    - Sau `f = f*k_new`: f_new = k! × (k+1) = (k+1)! = k_new! ✓
3. **inv && !b ⇒ post:** `!b` là `k >= N`. Với `k <= N && k >= N` → `k == N`. Vậy `f == k! == N!` ✓

**Ranking function cho total correctness:** `f(k) = N - k`

- `N - k >= 0` khi `k <= N` ✓
- Sau mỗi iteration, `k` tăng 1 → `N - k` giảm 1 ✓

---

## Phần VIII: Quy trình chứng minh đầy đủ

### Checklist chứng minh Partial Correctness

```
1. Đặt pre và post rõ ràng
2. Với mỗi while loop:
   a. Đề xuất invariant inv
   b. Kiểm tra: pre ⇒ inv
   c. Kiểm tra: {inv ∧ b} body {inv}   ← Dùng Hoare rules cho assignments bên trong
   d. Kiểm tra: inv ∧ ¬b ⇒ post
3. Với assignments (không có loop): Dùng wp hoặc sp trực tiếp
4. Kết luận partial correctness
```

### Checklist chứng minh Total Correctness

```
(Sau khi đã có partial correctness)
5. Với mỗi while loop:
   a. Đề xuất ranking function f (linear in variables)
   b. Kiểm tra: inv ∧ b ⇒ f >= 0
   c. Chứng minh: {f==V ∧ inv ∧ b} body {0 <= f < V}
6. Kết luận termination → Total correctness
```

---

## Bài tập trong slide

### Exercise 1: Validity của Hoare Triples

**Đề:** Các triples sau có valid không?

1. `{x < 0} while(x != 0){x = x-1;} {true}` → **Có** (post = true, vacuously valid)
2. `{false} x = 3 {x == 8}` → **Có** (pre = false, vacuously valid)
3. `{x > -1} x = x*2+3 {x > 1}` → **Có** (wp(x=x_2+3, x>1) ≡ x_2+3>1 ≡ x>-1)

### Exercise 2: Tính wp

**Đề:** `wp(x = 3*y+z; x = 5, x*y - z > 0)`

```
Step 1: wp(x=5, x*y-z>0) ≡ (x*y-z>0)[5/x] ≡ 5y-z>0
Step 2: wp(x=3y+z, 5y-z>0) ← x không có trong 5y-z>0
       ≡ 5y-z>0 (no change)
Answer: 5y - z > 0
```

### Exercise 3: GCD — Partial Correctness

Xem ví dụ GCD đầy đủ ở Phần VI.

### Exercise 4: Factorial — Full Proof

Xem ví dụ Factorial ở Phần VII.

---

## Tóm tắt & Takeaways

- **Hoare Triple** `{pre} P {post}` là ngôn ngữ chính thức để viết specification. Partial correctness = "nếu kết thúc thì đúng." Total correctness = "kết thúc VÀ đúng."
- **wp(P, post) = post[E/x]** cho assignment — thay x bằng E trong post. **wp(P1;P2, post) = wp(P1, wp(P2, post))** — right-to-left.
- **sp(P, pre)** tính forward — thay x bằng oldx, thêm điều kiện x==E[oldx/x].
- **Định lý cốt lõi:** `{pre} P {post}` iff `pre ⇒ wp(P, post)` — rút gọn verification về implication trong predicate logic.
- **Loop Rule:** Cần tìm invariant `inv` thỏa: (1) pre→inv, (2) {inv∧b} body {inv}, (3) inv∧¬b→post.
- ==**Loop invariant là phần duy nhất cần human intelligence** — không có thuật toán tự động tổng quát. Đây là central challenge của theorem proving cho programs với loops.==
- **Total correctness:** Thêm **ranking function** `f` (non-negative, strictly decreasing) để chứng minh termination. Restrict `f` là linear trong môn này.
- **Vacuous cases:** `{false} P {post}` luôn valid; `{pre} P {true}` luôn valid — cần nhớ cho bài thi.

## Liên kết kiến thức

- [[Software Model Checking — Tuần 10]]
- [[Symbolic Execution — Tuần 9]]
- [[Loop Invariant và Abstract Interpretation — Tuần 6]]
- [[Termination Analysis và Well-founded Relations]]
- [[Predicate Logic]]
- [[CEGAR và Interpolation]]
- [[hoare.pdf — wp Constructive Definitions]]
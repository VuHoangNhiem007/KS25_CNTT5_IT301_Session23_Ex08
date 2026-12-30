
# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

Doanh thu 10 ngày:

```python
revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]
```

Mảng cộng dồn:

```python
prefix = [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]
```

Với ngày 3 đến ngày 5, mã hiện tại thực hiện:

```python
prefix[5] - prefix[3]
```

Tương ứng:

```python
266 - 131 = 135
```

Phép tính này thực chất chỉ cộng doanh thu ngày 4 và ngày 5:

```python
60 + 75 = 135
```

Nguyên nhân là công thức hiện tại bỏ mất doanh thu của ngày đầu tiên trong khoảng.

## 2. Đổi ngày sang vị trí

Ngày đếm từ 1, còn chỉ số list đếm từ 0.

| Trên lịch | Đoạn revenue[lo:hi] | Phép trừ |
|---|---|---|
| Ngày 3 đến 5 | revenue[2:5] | prefix[5] - prefix[2] |
| Ngày first_day đến last_day | revenue[first_day - 1:last_day] | prefix[last_day] - prefix[first_day - 1] |

Với ngày 3 đến ngày 5:

- lo = 3 - 1 = 2.
- hi = 5.
- Đoạn cần cộng: revenue[2:5].
- Công thức: prefix[5] - prefix[2].
- Kết quả: 266 - 80 = 186 triệu đồng.

Công thức tổng quát:

```python
prefix[last_day] - prefix[first_day - 1]
```

## 3. Khoảng một ngày

Mọi khoảng một ngày ra 0 vì công thức cũ trừ cùng hai phần tử của mảng cộng dồn.

Ví dụ ngày 7 đến ngày 7:

```python
prefix[7] - prefix[7] = 393 - 393 = 0
```

Sau khi sửa:

```python
prefix[7] - prefix[6] = 393 - 346 = 47
```

Tương tự, ngày 1 đến ngày 1:

```python
prefix[1] - prefix[0] = 42 - 0 = 42
```

Như vậy, công thức mới tính đúng cả khoảng chỉ có một ngày.

## 4. Không truy cập ngoài mảng

Với n ngày, mảng cộng dồn có n + 1 phần tử, các chỉ số từ 0 đến n.

Theo điều kiện:

```python
1 <= first_day <= last_day <= n
```

Ta có:

- last_day nằm trong khoảng từ 1 đến n.
- first_day - 1 nằm trong khoảng từ 0 đến n - 1.

Vì vậy, cả hai chỉ số đều nằm trong phạm vi hợp lệ của mảng cộng dồn.

Khi first_day = 1, công thức sử dụng prefix[0] để trừ đi 0, giúp tính cả doanh thu ngày đầu tiên.

## 5. Vì sao chậm

Dòng gây chậm là:

```python
prefix = build_prefix(revenue)
```

Dòng này nằm bên trong vòng lặp của answer_all.

Với 20.000 ngày và 20.000 câu hỏi, chương trình xây dựng lại mảng cộng dồn 20.000 lần.

Số phép cộng để xây dựng mảng:

```text
20.000 × 20.000 = 400.000.000 phép cộng
```

Sau khi sửa, mảng cộng dồn chỉ được xây dựng một lần:

```text
20.000 phép cộng
```

Mỗi câu hỏi chỉ cần một phép trừ nên 20.000 câu hỏi cần thêm 20.000 phép trừ.

## 6. Khi dữ liệu thay đổi

Nếu doanh thu của một ngày thay đổi sau khi đã dựng mảng cộng dồn, các giá trị trong prefix vẫn giữ dữ liệu cũ.

Do đó, kết quả trả về sẽ không còn chính xác.

Cần xây dựng lại mảng cộng dồn sau khi dữ liệu doanh thu thay đổi.

## 7. Độ phức tạp trước và sau khi sửa

Gọi:
- n là số ngày.
- q là số câu hỏi.

Trước khi sửa:

- Xây dựng prefix cho mỗi câu hỏi: O(n).
- Có q câu hỏi: O(q × n).
- Tổng độ phức tạp: O(n + q × n), tương đương O(q × n).

Sau khi sửa:

- Xây dựng prefix một lần: O(n).
- Mỗi câu hỏi thực hiện một phép trừ: O(1).
- q câu hỏi: O(q).
- Tổng độ phức tạp: O(n + q).

Với 20.000 ngày và 20.000 câu hỏi, cách mới giảm đáng kể số phép tính.

## 8. Bộ dữ liệu thử

Sử dụng dữ liệu:

```python
revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]
```

Mảng cộng dồn:

```python
prefix = [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]
```

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Ngày 1 đến 1 | 42 triệu đồng | 42 triệu đồng |
| Ngày 10 đến 10 | 63 triệu đồng | 63 triệu đồng |
| Ngày 1 đến 10 | 550 triệu đồng | 550 triệu đồng |
| Ngày 3 đến 4 | 51 + 60 = 111 triệu đồng | 111 triệu đồng |
| Danh sách câu hỏi rỗng | [] | [] |

Các kết quả sau khi sửa đều khớp với kết quả tính toán bằng tay.

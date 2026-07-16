# BÀI 1: Thực hành Tích hợp & Sinh Code – Import giao dịch JSON

# 1. Phân tích các trường hợp biên

Khi đọc dữ liệu JSON từ hệ thống Core Banking cũ, có thể xuất hiện nhiều trường hợp dữ liệu lỗi.

## 1.1 ID giao dịch rỗng

```json
{
  "id": "",
  "amount": 500
}
```

Hoặc:

```json
{
  "amount": 500
}
```

Dữ liệu này phải bị loại bỏ.

---

## 1.2 Số tiền âm

```json
{
  "amount": -1000
}
```

Không hợp lệ.

---

## 1.3 amount là chuỗi ký tự

```json
{
  "amount": "abc"
}
```

Jackson sẽ phát sinh ngoại lệ khi parse.

---

## 1.4 Status không hợp lệ

```json
{
  "status": "DONE"
}
```

Chỉ chấp nhận:

* SUCCESS
* FAILED

---

## 1.5 Sai định dạng ngày

```json
{
  "transactionDate": "31-99-2025"
}
```

Phát sinh lỗi LocalDateTime.

---

## 1.6 JSON lỗi cú pháp

```json
[
  {
     "id":"TX01"
```

Có thể phát sinh:

* JsonParseException
* JsonMappingException

---

## 1.7 Trường bị thiếu

```json
{
   "id":"TX01"
}
```

Dữ liệu không đầy đủ.

---

# 2. Prompt tối ưu

```text
Hãy đóng vai trò là một Senior Java Developer.

[Ngữ cảnh]

Tôi cần xây dựng lớp TransactionParser cho hệ thống SecureBank.

[Input]

Đầu vào là một chuỗi JSON thô chứa danh sách giao dịch.

Mỗi giao dịch gồm:

- id
- amount
- status
- transactionDate

Dữ liệu có thể chứa lỗi:
- id rỗng hoặc null
- amount âm
- amount chứa ký tự
- status không hợp lệ
- ngày sai định dạng
- thiếu trường

[Output]

Trả về:

List<TransactionDTO>

TransactionDTO là Java record gồm:

- String id
- double amount
- String status
- LocalDateTime transactionDate

[Ràng buộc kỹ thuật]

1. Sử dụng Jackson ObjectMapper.
2. Java 17.
3. Sử dụng Spring Boot.
4. amount phải lớn hơn 0.
5. status chỉ nhận SUCCESS hoặc FAILED.
6. Dữ liệu lỗi phải bị bỏ qua.
7. Ghi log lỗi.
8. Không làm dừng toàn bộ quá trình parse.

[Dry-run CoT]

Đừng viết code ngay.

Thực hiện:

1. Phân tích dữ liệu đầu vào.
2. Phác thảo thuật toán.
3. Dry-run với dữ liệu lỗi.
4. Giải thích cách xử lý.
5. Sinh mã Java hoàn chỉnh.
```

---

# 3. Phác thảo thuật toán (Dry-run)

## Bước 1

Đọc chuỗi JSON bằng ObjectMapper.

---

## Bước 2

Chuyển JSON thành danh sách JsonNode.

---

## Bước 3

Duyệt từng phần tử.

---

## Bước 4

Kiểm tra:

* id
* amount
* status
* transactionDate

---

## Bước 5

Nếu lỗi:

* ghi log.
* bỏ qua dòng.

---

## Bước 6

Nếu hợp lệ:

* tạo TransactionDTO.
* thêm vào danh sách.

---

# 4. Dry-run dữ liệu lỗi

Dữ liệu:

```json
[
  {
    "id":"TX01",
    "amount":500,
    "status":"SUCCESS",
    "transactionDate":"2026-07-30T10:00:00"
  },
  {
    "id":"",
    "amount":100
  },
  {
    "id":"TX03",
    "amount":"abc"
  }
]
```

Kết quả:

* TX01 được thêm.
* TX02 bị bỏ qua.
* TX03 ghi log lỗi.

---

# 5. TransactionDTO

```java
public record TransactionDTO(
        String id,
        double amount,
        String status,
        LocalDateTime transactionDate
) {}
```

---

# 6. TransactionParser

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

public class TransactionParser {

    private final ObjectMapper objectMapper =
            new ObjectMapper();

    public List<TransactionDTO> parse(
            String json) {

        List<TransactionDTO> transactions =
                new ArrayList<>();

        try {

            JsonNode root =
                    objectMapper.readTree(json);

            for (JsonNode node : root) {

                try {

                    String id =
                            node.path("id")
                                    .asText();

                    String status =
                            node.path("status")
                                    .asText();

                    double amount =
                            node.path("amount")
                                    .asDouble();

                    String dateText =
                            node.path("transactionDate")
                                    .asText();

                    if (id == null ||
                        id.isBlank()) {

                        System.out.println(
                            "Invalid id");
                        continue;
                    }

                    if (amount <= 0) {

                        System.out.println(
                            "Invalid amount");
                        continue;
                    }

                    if (!status.equals("SUCCESS")
                            &&
                        !status.equals("FAILED")) {

                        System.out.println(
                            "Invalid status");
                        continue;
                    }

                    LocalDateTime date =
                            LocalDateTime.parse(
                                    dateText);

                    transactions.add(
                            new TransactionDTO(
                                    id,
                                    amount,
                                    status,
                                    date));

                } catch (Exception ex) {

                    System.out.println(
                            "Skip invalid transaction");
                }
            }

        } catch (Exception ex) {

            System.out.println(
                    "JSON parsing error");
        }

        return transactions;
    }
}
```

---

# 7. Minh chứng phản hồi AI

```text
1. Đọc JSON bằng ObjectMapper.

2. Duyệt từng JsonNode.

3. Kiểm tra id.

4. Kiểm tra amount.

5. Kiểm tra status.

6. Parse LocalDateTime.

7. Ghi log nếu lỗi.

8. Bỏ qua giao dịch lỗi.

9. Trả về List<TransactionDTO>.
```

---


# Bài 3: Đọc hiểu & Dò lỗi qua Prompt

## 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu

Đoạn mã:

```java
public class ReportGenerator {

    public void gen(String f, String out) throws Exception {

        BufferedReader r = new BufferedReader(new FileReader(f));

        String l;

        double t = 0;

        List<String> list = new ArrayList<>();

        while ((l = r.readLine()) != null) {

            String[] p = l.split(",");

            if (p[2].equals("COMPLETED")) {

                double amt = Double.parseDouble(p[1]);

                if (amt > 100) {

                    t += amt;

                    list.add(p[0]);

                }

            }

        }

        r.close();

        PrintWriter w = new PrintWriter(new FileWriter(out));

        w.println("Total: " + t);

        for (String id : list) {

            w.println("Order ID: " + id);

        }

        w.close();

        System.out.println("Done processing " + f);

    }

}
```

### 1.1 Tên biến không có ý nghĩa

Người đọc khó hiểu

Điều này vi phạm:

```text
Meaningful Names
```

trong Clean Code.

### 1.2 Vi phạm SRP (Single Responsibility Principle)

Một phương thức:

```java
gen()
```

đang làm quá nhiều việc:

```text
Đọc file

↓

Parse dữ liệu

↓

Kiểm tra trạng thái

↓

Tính tổng tiền

↓

Lưu Order ID

↓

Ghi file

↓

In log
```

Đây là vi phạm:

```text
SRP
```

vì:

```text
Một class

chỉ nên có

Một lý do để thay đổi.
```

### 1.3 Không xử lý ngoại lệ đúng cách

```java
throws Exception
```

là quá chung chung.

Ngoài ra:

```java
Double.parseDouble(...)
```

có thể gây:

```text
NumberFormatException
```

làm chương trình dừng hoàn toàn

### 1.4 Đóng tài nguyên thủ công

```java
r.close();

w.close();
```

Nếu:

```text
readLine()

hoặc

parseDouble()

ném Exception
```

thì:

```text
close()

sẽ không được gọi.
```

Có thể gây:

```text
Resource Leak.
```

### 1.5 Dùng System.out.println

```java
System.out.println(...)
```

Không phù hợp môi trường doanh nghiệp.

Nên dùng:

```java
@Slf4j
```

để:

```text
INFO

WARN

ERROR
```

# 2. Prompt vòng 1 - Robustness

## Prompt

> Hãy đóng vai trò Senior Java Developer.
>
> Hãy refactor class ReportGenerator.
>
> Yêu cầu:
>
> 1. Kiểm tra:
>
> ```text
> inputFile != null
>
> outputFile != null
>
> Không rỗng
> ```
>
> 2. Sử dụng:
>
> ```java
> try-with-resources
> ```
>
> để đóng file tự động.
>
> 3. Bắt:
>
> ```text
> IOException
>
> NumberFormatException
> ```
>
> Nếu dòng dữ liệu lỗi:
>
> ```text
> Bỏ qua dòng đó
>
> Không làm sập chương trình.
> ```
>
> 4. Giữ Clean Code.
>
> Trả về code Java hoàn chỉnh

# 3. Prompt vòng 2 - Clean Code & SRP

## Prompt

> Tiếp tục cải tiến mã nguồn trên.
>
> Hãy áp dụng:
>
> ```text
> Single Responsibility Principle
> ```
>
> Tách thành:
>
> ```text
> FileReaderService
>
> ReportService
>
> ReportWriterService
> ```
>
> Đổi tên biến:
>
> ```text
> f -> inputFile
>
> out -> outputFile
>
> l -> line
>
> t -> totalAmount
>
> p -> columns
>
> amt -> amount
> ```
>
> Sử dụng:
>
> ```text
> CamelCase
> ```
>
> Trả về code hoàn chỉnh.

# 4. Prompt vòng 3 - Logging & Context Tuning

## Prompt

> Tiếp tục tối ưu code trên.
>
> Yêu cầu:
>
> 1. Tích hợp:
>
> ```java
> Lombok
>
> @Slf4j
> ```
>
> 2. Thay:
>
> ```java
> System.out.println()
> ```
>
> bằng:
>
> ```java
> log.info()
>
> log.warn()
>
> log.error()
> ```
>
> 3. Không hardcode:
>
> ```text
> COMPLETED
>
> 100
> ```
>
> Hãy đưa thành:
>
> ```java
> completedStatus
>
> minimumAmount
> ```
>
> truyền qua constructor hoặc method parameter.
>
> Trả về mã nguồn chuẩn Production Ready.

# 5. Mã nguồn Java hoàn chỉnh sau tối ưu

## OrderReport

```java
import lombok.AllArgsConstructor;
import lombok.Getter;

import java.util.List;

@Getter
@AllArgsConstructor
public class OrderReport {

    private double totalAmount;
    private List<String> orderIds;

}
```

## FileReaderService

```java
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;

import java.nio.file.Files;

import java.nio.file.Path;

import java.util.Collections;

import java.util.List;

@Slf4j
public class FileReaderService {

    public List<String> readLines(String inputFile) {

        if (inputFile == null || inputFile.isBlank()) {

            throw new IllegalArgumentException("Input file cannot be empty");

        }

        try {

            return Files.readAllLines(Path.of(inputFile));

        }

        catch (IOException e) {

            log.error("Cannot read file {}", inputFile, e);

            return Collections.emptyList();

        }

    }

}
```

## ReportService

```java
import lombok.extern.slf4j.Slf4j;

import java.util.ArrayList;

import java.util.List;

@Slf4j
public class ReportService {

    public OrderReport generateReport(

            List<String> lines,

            String completedStatus,

            double minimumAmount) {

        double totalAmount = 0;

        List<String> orderIds =

                new ArrayList<>();

        for (String line : lines) {

            try {

                String[] columns =

                        line.split(",");

                String orderId = columns[0];

                double amount =

                        Double.parseDouble(

                                columns[1]

                        );

                String status =

                        columns[2];

                if (completedStatus.equals(status)

                        && amount > minimumAmount) {

                    totalAmount += amount;

                    orderIds.add(orderId);

                }

            }

            catch (

                    NumberFormatException

                    | ArrayIndexOutOfBoundsException e

            ) {

                log.warn("Invalid line skipped: {}", line);
            }
        }
        return new OrderReport(totalAmount, orderIds);
    }

}
```

## ReportWriterService

```java
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;

import java.io.PrintWriter;

@Slf4j
public class ReportWriterService {

    public void write(

            String outputFile,

            OrderReport report)

            throws IOException {

        try (

                PrintWriter writer =

                        new PrintWriter(outputFile)

        ) {

            writer.println(

                    "Total: "

                            + report.getTotalAmount()

            );

            for (

                    String id

                    : report.getOrderIds()

            ) {

                writer.println(

                        "Order ID: "

                                + id

                );

            }

            log.info(

                    "Report exported successfully"

            );

        }

    }

}
```

## ReportGenerator

```java
import lombok.RequiredArgsConstructor;

import lombok.extern.slf4j.Slf4j;

@Slf4j

@RequiredArgsConstructor

public class ReportGenerator {

    private final FileReaderService

            fileReaderService;

    private final ReportService

            reportService;

    private final ReportWriterService

            reportWriterService;

    public void generate(

            String inputFile,

            String outputFile,

            String completedStatus,

            double minimumAmount)

            throws Exception {

        log.info(

                "Start processing {}",

                inputFile

        );

        var lines =

                fileReaderService

                        .readLines(inputFile);

        var report =

                reportService.generateReport(

                        lines,

                        completedStatus,

                        minimumAmount

                );

        reportWriterService.write(

                outputFile,

                report

        );
        log.info("Finished processing {}", inputFile);
    }

}
```

# 6. Kết luận

Sau 3 vòng Refinement:

### Vòng 1

Tập trung:

```text
Robustness

Validation

Exception Handling
```

### Vòng 2

Tập trung:

```text
SRP

Meaningful Names

Clean Code
```

### Vòng 3

Tập trung:

```text
Logging

External Configuration

Production Ready
```

Kết quả cuối cùng:

* Không còn biến tên khó hiểu.
* Tuân thủ SRP.
* Tự động đóng tài nguyên.
* Bắt lỗi NumberFormatException an toàn.
* Logging chuyên nghiệp bằng Lombok `@Slf4j`.
* Dễ mở rộng và bảo trì trong các dự án doanh nghiệp.

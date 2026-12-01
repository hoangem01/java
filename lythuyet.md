# Các package có sẵn của thư viện chuẩn Java

1. `import java.util.*;` Xử lý dữ liệu bao gồm:

    + Nhập xuất cơ bản: `Scanner`

    + Cấu trúc dữ liệu (Collections): `ArrayList`, `List`, `LinkedList`, `Map`, `HashMap`, `Set`.

    + Các lớp tiện ích: `Arrays`, `Collections`, `Comparator`, `Objects`, `UUID`, `Random`.

2. `import java.io.*;` Xử lý File bao gồm:

    + Đọc/Ghi cơ bản: `File`, `FileReader`, `FileWriter`.

    + Đọc/Ghi hiệu suất cao: `BufferedReader`, `BufferedWriter`.

    + Bắt lỗi: `IOException`, `FileNotFoundException`.

3. `import java.time.*;` và `import java.time.format.*;` Xử lý Thời gian bao gồm:

    + `java.time.*` lấy các class cốt lõi: `LocalDate`, `LocalTime`, `LocalDateTime`, `Period`.
    
    + `java.time.format.*` lấy công cụ định dạng: `DateTimeFormatter` (để in ngày tháng 
    theo kiểu "dd/MM/yyyy").
-------------------------------------------------------------------------------------------
# Các lệnh in dữ liệu ra màn hình:

- `System.out.print("text");`: In chuỗi ra màn hình và giữ con trỏ chuột ở lại 
trên cùng dòng đó.

- `System.out.println("text");`: In chuỗi ra màn hình và tự động xuống dòng 
(tương đương với việc thêm ký tự \n ở cuối).

- `System.out.printf("format", args);`: In chuỗi theo định dạng

+ Các ký tự "giữ chỗ" (Format Specifiers) cơ bản:

| Ký tự    |     Kiểu dữ liệu tương ứng              |        Ví dụ| 
| :--- | :---: | ---: |
| %d      |  Số nguyên (byte, short, int, long)    |       10, -25|
| %f      |  Số thực (float, double)               |    3.14159, -0.5|
| %s      |    Chuỗi văn bản (String)              |       "Java"|
| %c      |    Một ký tự (char)                    |        'A'|
| %b      |    Đúng/Sai (boolean)                  |    true, false|
| %n (\n) |     Ký tự xuống dòng                    |               |

Ví dụ:
```java
String name = "Hoang";
int age = 25;
// Nối chuỗi bằng println 
System.out.println("Tên tôi là " + name + ", năm nay tôi " + age + " tuổi."); 

// Dùng printf 
System.out.printf("Tên tôi là %s, năm nay tôi %d tuổi.", name, age);
```

- Định dạng độ chính xác cho số thực (float/double):
Sử dụng lệnh `System.out.printf` kết hợp với cú pháp `%.nf` (trong đó n là số lượng 
chữ số thập phân bạn muốn giữ lại). Java sẽ tự động làm tròn số.

*Ví dụ:*
```java
double pi = 3.14159265;
System.out.printf("Pi với 2 số thập phân: %.2f\n", pi); // In ra: 3.14
System.out.printf("Pi với 4 số thập phân: %.4f\n", pi); // In ra: 3.1416
```
-------------------------------------------------------------------------------------------
# Nhập dữ liệu (Input)
Cách đơn giản và phổ biến nhất trong Java là sử dụng class Scanner thuộc thư viện 
java.util.
Ví dụ:
```java
    Scanner sc = new Scanner(System.in);

    int a = sc.nextInt();                   // Đọc số nguyên (int)

    double b = sc.nextDouble();             // Đọc số thực (double)

    String c = sc.next();                   // đọc một từ (dừng lại khi gặp 
                                            khoảng trắng, tab, hoặc xuống dòng)

    // Xóa bộ nhớ đệm
    sc.nextLine(); 

    String fullname = sc.nextLine();            // Đọc toàn bộ một dòng chữ 
                                                (bao gồm cả dấu cách)           

    sc.close();                             // Đóng Scanner khi không dùng nữa để
                                            giải phóng bộ nhớ
```

- Phân biệt `sc.next()` và `sc.nextLine()`:

    + `sc.next()`: Chỉ đọc một từ đơn (dừng lại khi gặp khoảng trắng, tab, hoặc xuống dòng).
    Không bị nuốt dòng trống thừa từ lệnh trước.
    
    + `sc.nextLine()`: Đọc nguyên cả dòng (chỉ dừng lại khi gặp phím Enter / \n). Dễ bị 
    "trôi lệnh" nếu đứng ngay sau nextInt(), nextDouble()

---
# Các hàm trong thư viện Math
- Thư viện java.lang.Math được tích hợp sẵn (không cần import) và chứa các phương thức 
tĩnh (static) dùng để tính toán toán học. Bạn gọi hàm trực tiếp thông qua tên lớp Math.
             
+ `Math.abs(x):` Trị tuyệt đối             
+ `Math.pow(a, b):` Lũy thừa ($a^b$)          
+ `Math.sqrt(x):` Căn bậc 2                 
+ `Math.max(a, b):` Trả về số lớn nhất        
+ `Math.min(a, b):` Trả về số nhỏ nhất        
+ `Math.round(x ):` Làm tròn đến số nguyên gần nhất           //Math.round(3.6)  ->  4
+ `Math.ceil(x):` Làm tròn lên                                //Math.ceil(3.1)   ->  4.0
+ `Math.floor(x):` Làm tròn xuống                            //Math.floor(3.9)  ->  3.0

-> Hằng số hữu ích: Math.PI trả về giá trị số Pi ~ 3.14159265. Tất cả các hàm như pow
hay sqrt đều trả về kiểu double
---
# Kiểu dữ liệu (Data type):

💡 Ngôn ngữ lập trình Java cung cấp các kiểu dữ liệu để biểu diễn dữ liệu kiểu số nguyên,   
số thực, ký tự, đúng sai, xâu ký tự...

Kiểu dữ liệu	    Kích thước (byte)	        Giá trị
byte	            1 byte	                -128 đến 127
short	            2 byte	                -32768 đến 32767
int	             4 byte = 32bit	            -2^31 đến 2^31 - 1
long	         8 byte = 64bit	            -2^63 đến 2^63 - 1
float	            4 byte	                Số thực độ chính xác từ 6 - 7 chữ số sau dấu phẩy
double	            8 byte	                Số thực độ chính xác tới 15 chữ số sau dấu phẩy
char	            2 byte	                Lưu các ký tự
boolean	            1 byte	                Lưu giá trị true (đúng) hoặc false (sai)


Ví dụ về khai báo biến:
```java
public class Main {
    public static void main(String[] args) {
        int banKinh = 100;
        long dienTich = 10182383812838123L;
        float PI = 3.14F;
        double temp = 30.89129391293D;
        boolean kiemTra = true;
        char kiTu = '@';
    }
}
```


Hiển thị giá trị của biến số thực với độ chính xác cho trước:
```java
public class Main {
    public static void main(String[] args) {
        float chuVi = 3.18238f;
        double dienTich = 39.91293912391293d;
        System.out.printf("%.2f\n", chuVi);
        System.out.printf("%.10f\n", dienTich);
    }
}
```
-------------------------------------------------------------------------------------------
# Kiểu int (Primitive) và Integer (Wrapper)Trong Java, mọi thứ đều là Đối tượng 
(Object), ngoại trừ 8 kiểu dữ liệu nguyên thủy (primitive) để tối ưu hiệu suất. 
Integer chính là lớp "đóng gói" (wrapper) của int biến nó thành một đối tượng.

-------------------------------------------------------------------------------------------
# Mảng 1 chiều (Array)

- Kích thước cố định: Một khi đã khởi tạo, không thể thay đổi số lượng phần tử của mảng.
- Kiểu dữ liệu đồng nhất: Tất cả phần tử trong mảng phải có cùng một kiểu dữ liệu.
- Lưu trữ liên tiếp: Cấp phát bộ nhớ thành một dải liên tục, truy xuất cực nhanh qua chỉ số 
(index) bắt đầu từ 0 đến length - 1

- Cách khai báo và khởi tạo:
Cách 1: Khai báo mảng rỗng với số lượng phần tử cố định (ví dụ 5)
int[] arr1 = new int[5]; // Các phần tử mặc định là 0
Cách 2: Khai báo và gán sẵn giá trị
int[] arr2 = {10, 20, 30, 40, 50}; 

```java
// Duyệt mảng (Nhập/Xuất):
    Scanner sc = new Scanner(System.in);
    System.out.print("Nhập số phần tử: ");
    int n = sc.nextInt();
    int[] a = new int[n];

// Nhập dữ liệu bằng vòng lặp for truyền thống
    for (int i = 0; i < n; i++) {
        a[i] = sc.nextInt();
    }

// Xuất dữ liệu bằng for-each (ngắn gọn, dùng khi chỉ cần đọc giá trị)
    for (int item : a) {
        System.out.print(item + " ");
    }
```
---------------------------------------------
# Arrays.sort và Comparator

- Arrays.sort là một hàm tĩnh (static) trong thư viện java.util.
Arrays dùng để sắp xếp các phần tử trong mảng. Mặc định, hàm này sẽ sắp xếp theo chiều 
tăng dần.

- Sử dụng Comparator (Tùy chỉnh luật sắp xếp):
Comparator là một interface cho phép bạn tự định nghĩa lại cách so sánh hai phần tử 
(ví dụ: muốn sắp xếp giảm dần, hoặc sắp xếp theo độ dài chuỗi).

+ Lưu ý cực kỳ quan trọng: Bạn không thể dùng Comparator cho mảng kiểu nguyên thủy 
(như int[], double[]). Bạn bắt buộc phải dùng mảng kiểu đối tượng 
(như Integer[], Double[], String[]).
```java
public class Main {
    public static void main(String[] args) {
        int[] arrAsc = {5, 2, 8, 1};
        Arrays.sort(arrAsc);            // Kết quả: 1, 2, 5, 8

        Integer[] arrDesc = {5, 2, 8, 1};
        
        // Tự viết luật bằng biểu thức Lambda (Cú pháp mũi tên)
        Arrays.sort(arrDesc, (a, b) -> b - a); 
    }
}
```
+ int: Không thể dùng trong ArrayList<int>, không có hàm nào.
+ Integer: Bắt buộc dùng cho ArrayList<Integer>, Có nhiều hàm hỗ trợ.

- Phân biệt Arrays.sort() và Collections.sort()
+ Arrays.sort():
    int[] a = new int[];
    Arrays.sort(a)
• Kiểu dữ liệu nhận vào	Mảng tĩnh (T[], int[], double[]...)	
• kiểu nguyên thủy (primitive)	Có (int[], char[], float[]...)	

+ Collections.sort():
    List<String> list = new ArrayList<>();
    Collections.sort(list);
• Các danh sách kế thừa List<T> (ArrayList, LinkedList...)
• chỉ làm việc với Object như Integer, String...

---------------------------------------------
* Mảng 2 chiều:
```java
// Tạo một mảng 2 chiều:
int[][] a = new int[n][m];

// Vòng lặp ngoài duyệt qua các hàng
for (int i = 0; i < n; i++) {
    for (int j = 0; j < m; j++) {
        System.out.print(a[i][j] + " ");
    }
    System.out.println(); 
}
// Duyệt bằng for-each (Enhanced for loop)
for (int[] row : numbers) {
    for (int value : row) {
        System.out.print(value + " ");
    }
    System.out.println();
}
```
-------------------------------------------------------------------------------------------
# ArrayList: hoạt động như một mảng động có kích thước tự động tăng hoặc giảm khi bạn thêm 
hoặc xóa phần tử. Cho phép chứa giá trị null

- Duyệt ArrayList:
```java
public class Main {
    public static void main(String[] args) {
        // 1. KHAI BÁO
        
        ArrayList<Integer> numbers = new ArrayList<>();

        // 2. NHẬP DỮ LIỆU (INPUT)

        Scanner scanner = new Scanner(System.in);
        int n = scanner.nextInt();
        for (int i = 0; i < n; i++) {
            System.out.print("Nhập phần tử thứ " + (i + 1) + ": ");
            int value = scanner.nextInt();
            numbers.add(value); 
        }

        // 3. XUẤT DỮ LIỆU (OUTPUT)
        
        // Cách 1: In trực tiếp 
        System.out.println(numbers);

        // Cách 2: Dùng vòng lặp for truyền thống 
        for (int i = 0; i < numbers.size(); i++) { 
            System.out.print(numbers.get(i) + " "); // Dùng hàm get(i) để lấy giá trị tại vị trí i
        }

        // Cách 3: Dùng vòng lặp for-each 
        for (Integer num : numbers) {
            System.out.print(num + " ");
        }
    }
}
```
+ hàm Thêm phần tử
add(giá_trị): Thêm một phần tử vào cuối danh sách.

list.add(10); 
list.add(20);                   // list hiện tại: [10, 20]
list.add(1, 15);                // Chèn số 15 vào index 1. 
                                Kết quả: [10, 15, 20]

-> add(vị_trí, giá_trị): Chèn một phần tử vào một vị trí (index) cụ thể. 
Các phần tử phía sau sẽ tự động lùi lại một bước.

+ hàm Truy xuất và Tìm kiếm

• get(index): Lấy giá trị của phần tử tại vị trí index (tương đương 
arr[index] của mảng thường).
int x = list.get(0);                    // Trả về 10

• size(): Lấy tổng số lượng phần tử đang có trong danh sách 
(tương đương arr.length).
int count = list.size();                // Trả về 3

• contains(giá_trị): Kiểm tra xem một giá trị có tồn tại trong danh sách hay không. 
Trả về true hoặc false.
boolean check = list.contains(15);      // Trả về true

• indexOf(giá_trị): Tìm và trả về index đầu tiên của giá trị đó. Nếu không tìm thấy, 
trả về -1.
int pos = list.indexOf(20);             // Trả về 2

• isEmpty(): Kiểm tra xem danh sách có rỗng hay không. Trả về true nếu danh sách 
không có phần tử nào (size = 0).

+ hàm Cập nhật và Xóa
• set(index, giá_trị_mới): Ghi đè/thay đổi giá trị của phần tử tại vị trí index 
(tương đương arr[index] = giá_trị_mới).
list.set(0, 99);                        // list trở thành: [99, 15, 20]

• remove(index): Xóa phần tử tại vị trí index. Các phần tử phía sau sẽ tự động dồn lên trước.
list.remove(1);                         // Xóa phần tử ở index 1 (số 15). Kết quả: [99, 20]

• remove(Object): Xóa phần tử theo giá trị (chỉ xóa phần tử đầu tiên tìm thấy). 
Lưu ý: Với ArrayList kiểu số nguyên, bạn phải ép kiểu để tránh nhầm với hàm remove(index).
list.remove(Integer.valueOf(99));       // Xóa số 99. Kết quả: [20]

• clear(): Xóa sạch toàn bộ dữ liệu, biến ArrayList về trạng thái rỗng.

+ hàm Sắp xếp (Sort)
• Khác với mảng tĩnh dùng Arrays.sort(), với ArrayList bạn có 2 cách để sắp xếp:

- Dùng list.sort() (Tăng dần):
list.sort(list); 

- Dùng Lambda Expression: 
Cú pháp:
list.sort((danh_sách_tham_số) -> thân_biểu_thức);

+ Được phép dùng Lambda: Integer[], String[], Double[], hoặc mảng chứa các 
object do bạn tự định nghĩa.

+ Báo lỗi biên dịch: int[], double[], char[], long[]

+ so sánh String:
```java
// 1. Tên tăng dần (A -> Z):
list.sort((s1, s2) -> s1.name.compareTo(s2.name));

// 2. Tên giảm dần (Z -> A):
list.sort((s1, s2) -> s2.name.compareTo(s1.name));

// 3. Tên không phân biệt HOA - thường:
list.sort((s1, s2) -> s1.name.compareToIgnoreCase(s2.name));
```
+ so sánh int:
```java
// 1. id tăng dần:
list.sort((s1, s2) -> Integer.compare(s1.id, s2.id));

// 2. id giảm dần (đảo s2 lên trước):
list.sort((s1, s2) -> Integer.compare(s2.id, s1.id));
```
+ So sánh Char:
```java
// 1. Grade tăng dần (A -> B -> C):
list.sort((s1, s2) -> Character.compare(s1.grade, s2.grade));

// 2. Grade giảm dần (C -> B -> A):
list.sort((s1, s2) -> Character.compare(s2.grade, s1.grade));
```
+ Sắp xếp kết hợp NHIỀU TIÊU CHÍ: Lambda dùng khối lệnh { ... }

list.sort((a, b) -> {
    int sumA = TongChuSo(a);
    int sumB = TongChuSo(b);

    // Tiêu chí 1: Tổng chữ số khác nhau -> Tổng nhỏ hơn đứng trước
    if (sumA != sumB) {
        return Integer.compare(sumA, sumB);
    }

    // Tiêu chí 2: Tổng chữ số bằng nhau -> Số nhỏ hơn đứng trước
    return Integer.compare(a, b);
});

+ Hàm toArray(): Trả về mảng chứa các object tương tự như trong array list.
```java
public static void main(String[] args) {
    List<Integer> arr = new ArrayList<>();
    int a[] = {1, 2, 2, 2, 3, 3, 5};
    for(int x: a)
        arr.add(x);
    Object[] b = arr.toArray();
    for(Object x: b)
        System.out.print(x + " ");
}
```
+ Hàm forEach(): Cung cấp một áp dụng hàm nào đó với lần lượt các phần tử 
trong array list.   
```java
public static void main(String[] args) {
    int a[] = {1, 2, 2, 2, 3, 3, 5};
    List<Integer> arr = new ArrayList<>();
    for(int x : a){
        arr.add(x);
    }
    arr.forEach((n) -> System.out.print(n + " "));
}
```
-------------------------------------------------------------------------------------------
# Set: là một interface đại diện cho khái niệm tập hợp toán học

Áp dụng set:
1. Các bài toán liên quan tới việc xóa, thêm, tìm kiếm một phần tử nào đó được thực hiện đi 
thực hiện lại nhiều lần.
2. Các bài toán liên quan tới các giá trị khác nhau của mảng.

Tính chất:
+ Không chứa phần tử trùng lặp: Nếu bạn sử dụng hàm add() để thêm một giá trị đã tồn tại 
trong Set, hệ thống sẽ tự động bỏ qua và trả về false.
+ Không truy cập dc chỉ số (Index)

- Cú pháp: Vì là một interface, bạn không thể khởi tạo trực tiếp Set bằng từ khóa new Set(). 
Bạn phải gọi thông qua các lớp triển khai của nó:

    Set<KiểuDữLiệu> tenSet = new TênLớpTriểnKhai<>();

---------------------------------------------
 # HashSet:
- Tính chất:
• HashSet chỉ lưu được các phần tử khác nhau.
• HashSet được cài đặt bằng bảng băm, vì thế tốc độ tìm kiếm 
phần tử đạt được là O(1).
• HashSet không có thứ tự, tức là các phần tử trong HashSet 
có thể xuất hiện nhiều thứ tự ngẫu nhiên.
• HashSet chỉ lưu được các phần tử kiểu đối tượng.
• Cho phép chứa duy nhất một phần tử null.

- Khai báo HashSet:
    Set<dataType> set1 = new HashSet<>();
    HashSet<dataType> set2 = new HashSet<>();

- Một số hàm thông dụng trong HashSet:
+ add(giá_trị) Thêm phần tử vào set
+ remove(giá_trị) Xóa phần tử khỏi set
+ size() Trả về số lượng phần tử trong set
+ contains(giá_trị) Kiểm tra sự tồn tại của 1 phần tử trong set
+ clear() Xóa mọi phần tử trong set
+ isEmpty() Trả về true nếu set rỗng, ngược lại trả về false

- Tìm số lượng giá trị khác nhau trong mảng số nguyên:
```java
public static void main(String[] args) {
    Set<Integer> set1 = new HashSet<>();
    int[] a = {1, 1, 2, 1, 3, 1, 4, 4, 2};
    for(int x : a){
        set1.add(x);
    }
    System.out.println(set1.size());
}
```
- Duyệt set:
```java
public static void main(String[] args) {
    Set<Integer> set1 = new HashSet<>();
    int[] a = {1, 1, 2, 1, 3, 1, 4, 4, 2};
    for(int x : a){
        set1.add(x);
    }
    for(int x : set1){
        System.out.print(x + " ");
    }
}
```
- Kiểm tra sự tồn tại của 1 giá trị trong set:
```java
public static void main(String[] args) {
    Set<Integer> set1 = new HashSet<>();
    int[] a = {1, 1, 2, 1, 3, 1, 4, 4, 2};
    for(int x : a){
        set1.add(x);
    }
    if(set1.contains(1)){
        System.out.println("FOUND");
    }
    else{
        System.out.println("NOT FOUND");
    }
}
```
---------------------------------------------
* LinkedHashSet

- Tính chất:
• LinkedHashSet chỉ lưu được các phần tử khác nhau.
• LinkedHashSet được cài đặt bằng bảng băm và danh sách liên 
kết, vì thế tốc độ tìm kiếm phần tử đạt được là O(1).
• LinkedHashSet có thứ tự là thứ tự bạn thêm các phần tử vào set.
• LinkedHashSet chỉ lưu được các phần tử kiểu đối tượng.

- Khai báo LinkedHashSet:
    Set<dataType> set1 = new LinkedHashSet<>();
    HashSet<dataType> set2 = new LinkedHashSet<>();


- Các hàm và ví dụ của LinkedHashSet tương tự như HashSet, trừ việc
duyệt các phần tử trong LinkedHashSet có thứ tự
```java
public static void main(String[] args) {
    HashSet<Integer> set = new LinkedHashSet<>();
    int[] a = {1, 4, 4, 4, 2, 1, 3, 3};
    for(int x : a){
        set.add(x);
    }
    for(int x : set){
        System.out.print(x + " ");
    }
}
```
---------------------------------------------
* TreeSet

- Tính chất:
• TreeSet chỉ lưu được các phần tử khác nhau.
• TreeSet được cài đặt bằng cây đỏ đen - (Red-black tree), các hàm 
tìm kiếm, xóa của TreeSet là LogN.
• TreeSet có thứ tự là thứ tự tăng dần.
• TreeSet chỉ lưu được các phần tử kiểu đối tượng

- Khai báo TreeSet:
    TreeSet<dataType> set2 = new TreeSet<>();

- TreeSet có thự tự:
```java
public static void main(String[] args) {
    TreeSet<Integer> set = new TreeSet<>();
    int[] a = {1, 4, 4, 4, 2, 1, 3, 3};
    for(int x : a){
        set.add(x);
    }
    for(int x : set){
        System.out.print(x + " ");
    }
}
```
- Một số hàm thông dụng trong TreeSet:

+ floor(x) Trả về phần tử lớn nhất <= x hoặc trả về null nếu không tồn tại
+ ceiling(x) Trả về phần tử nhỏ nhất >=x hoặc trả về null nếu không tồn tại
+ first() Trả về phần tử đầu tiên trong set
+ last() Trả về phần tử cuối cùng trong set
+ lower(x) Trả về phần tử lớn nhất nhỏ hơn x hoặc trả về null nếu không tồn tại
+ higher(x) Trả về phần tử nhỏ nhất lớn hơn x hoặc trả về null nếu không tồn tại

------------------------------------------------------------------------------------------
* Map, HashMap, LinkedHashMap, TreeMap

- Map là container giúp lưu các phần tử theo cặp key, value (khóa - giá trị).
Mỗi giá trị của key sẽ ánh xạ sang một value tương ứng. So với Set thì Map
thậm chí còn mạnh mẽ và giải quyết được nhiều vấn đề hơn.

- Tính chất:
• Các key trong map là những giá trị riêng biệt, không có 2 key nào 
có giá trị giống nhau, value thì có thể trùng nhau.
• Map có thể tìm kiếm nhanh.
• Map có thể dùng key làm index để truy cập vào value tương ứng.
• Map trong java chỉ lưu các phần tử là object

- Áp dụng map:
+ Các bài toán liên quan tới tần suất của các phần tử.
+ Các bài toán cần tìm kiếm, thêm, xóa phần tử một 
cách nhanh chóng.
+ Dùng map thay cho các bài toán sử dụng mảng
đánh dấu khi dữ liệu không đẹp

Cú pháp:
Map<KiểuKhóa, KiểuGiáTrị> tenMap = new TênLớpTriểnKhai<>();

---------------------------------------------
* HashMap: được cài đặt bằng hash table, Hashmap không có thứ tự nào cả,
các bạn cần chú ý điều đó.

- Tốc độ thêm (put), xóa (remove), và tìm kiếm (get) cực nhanh với độ phức tạp 
thời gian O(1).

Khai báo HashMap:
    Map<keyDataType, valueDataType> map = new HashMap<>();
    HashMap<keyDataType, valueDataType> map = new HashMap<>();

- Các hàm phổ biến của Hashmap:
+ put(key, val) Thêm cặp key, value vào map
+ size() Trả về kích thước của map
+ isEmpty() Kiểm tra map rỗng
+ clear() Xóa toàn bộ các phần tử trong map
+ containsKey(x) Kiểm tra sự tồn tại của phần tử x trong tập key
+ containsValue(x) Kiểm tra sự tồn tại của phần tử x trong tập value
+ get(x) Trả về value tương ứng với key x
+ remove(x) Xóa cặp phần tử có key là x khỏi map
+ replace(x, y) Thay thế cặp phần tử (x, y)

- Duyệt Map:
```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    HashMap<Integer, Integer> map = new HashMap<>();
    map.put(1, 2);
    map.put(1, 4);
    map.put(3, 4);
    map.put(2, 5);
    map.put(2, 3);
    Set<Map.Entry<Integer, Integer>> entrySet = map.entrySet();         //tạo ra 1 set mà phần tử là các entry
    for(Map.Entry<Integer, Integer> entry : entrySet){
        System.out.println(entry.getKey() + " " + entry.getValue());
    }
}
```
+ Map.Entry<K, V> giống pair<> trong c++. Nó đại diện cho một cặp key-value

+ entrySet(): Trả về kiểu Set<Map.Entry<K, V>>

Các phương thức chính của Map.Entry:

• getKey(): Trả về đối tượng khóa (key) của entry.
• getValue(): Trả về đối tượng giá trị (value) của entry.
• setValue(V value): Thay thế giá trị hiện tại của entry bằng một giá trị mới 
(phương thức này có thể ném ra ngoại lệ UnsupportedOperationException nếu Map đó 
không cho phép chỉnh sửa).

- Đếm giá trị khác nhau trong map:
```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    HashMap<Integer, Integer> map = new HashMap<>();
    int[] a = {1, 1, 2, 1, 2, 3, 1, 2};
    for(int x : a){
        map.put(x, 1);
    }
    System.out.println(map.size());
}
```
- Kiểm tra sự tồn tại của nhiều phần tử trong tập hợp:
```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    HashMap<Integer, Integer> map = new HashMap<>();
    int[] a = {1, 1, 2, 1, 2, 3, 1, 2};
    for(int x : a)
        map.put(x, 1);
    int q = sc.nextInt();
    while(q-- > 0){
        int x = sc.nextInt();
        if(map.containsKey(x))
        System.out.println("FOUND");
        else
        System.out.println("NOT FOUND");
    }
}
```
- Đếm tần suất của các giá trị trong mảng:
```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    HashMap<Integer, Integer> map = new HashMap<>();
    int[] a = {1, 1, 2, 1, 2, 3, 1, 2};
    for (int x : a) {
        if (map.containsKey(x)) {
            int tanSuat = map.get(x);
            map.put(x, tanSuat + 1);
        } 
        else {
            map.put(x, 1);
        }
    }
    Set<Map.Entry<Integer, Integer>> entrySet = map.entrySet();
    for (Map.Entry<Integer, Integer> entry : entrySet) {
        System.out.println(entry.getKey() + " " + entry.getValue());
    }
}
```
---------------------------------------------
* LinkedHashMap: được cài đặt bằng bảng băm kết hợp với danh sách liên kết,
tương tự như map có điều khác biệt là trong LinkedHashMap có thứ tự, key
sẽ được sắp xếp theo thứ tự bạn thêm nó vào trong map

- Tốc độ O(1) tương tự HashMap, nhưng chậm hơn một chút và tốn tài nguyên hơn do 
phải duy trì các luồng liên kết.
- Các hàm của LinkedHashMap không có gì khác so với HashMap

- Duyệt LinkedHashMap:
```java
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    LinkedHashMap<Integer, Integer> map = new LinkedHashMap<>();
    int[] a = {4, 1, 1, 2, 1, 2, 3, 1, 2};
    for (int x : a) {
        if (map.containsKey(x)) {
            int tanSuat = map.get(x);
            map.put(x, tanSuat + 1);
        } 
        else {
            map.put(x, 1);
        }
    }
    Set<Map.Entry<Integer, Integer>> entrySet = map.entrySet();
    for (Map.Entry<Integer, Integer> entry : entrySet) {
        System.out.println(entry.getKey() + " " + entry.getValue());
    }
}
```
---------------------------------------------
* TreeMap được cài đặt bằng cây đỏ đen, key trong TreeMap được sắp xếp
theo thứ tự tăng dần

public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    TreeMap<Integer, Integer> map = new TreeMap<>();
    int[] a = {4, 1, 1, 2, 1, 2, 3, 1, 2};
    for (int x : a) {
        if (map.containsKey(x)) {
            int tanSuat = map.get(x);
            map.put(x, tanSuat + 1);
        } else {
            map.put(x, 1);
        }
    }
    Set<Map.Entry<Integer, Integer>> entrySet = map.entrySet();
    for (Map.Entry<Integer, Integer> entry : entrySet)
        System.out.println(entry.getKey() + " " + entry.getValue());
}

- TreeMap có có thêm các hàm sau:
+ firstKey() Trả về key đầu tiên trong map
+ lastKey() Trả về key cuối cùng trong map
+ firstEntry() Trả về cặp phần tử đầu tiên trong map
+ lastEntry() Trả về cặp phần tử cuối cùng trong map
+ floorKey(x) Trả về key lớn nhất nhỏ hơn hoặc bằng x
+ floorEntry(x) Trả về cặp phần tử có key lớn nhất nhỏ hơn hoặc bằng x
+ ceilingKey(x) Trả về key nhỏ nhất lớn hơn hoặc bằng x
+ ceilingEntry(x) Trả về cặp phần tử có key nhỏ nhất lơn hơn hoặc bằng x

------------------------------------------------------------------------------------------
* String:

- Các hàm thông dụng:

+ hàm replace(): dùng để tìm kiếm và thay thế tất cả các lần xuất hiện của một ký tự hoặc 
chuỗi con bằng một ký tự hoặc chuỗi mới.

• Trong Java, String là kiểu dữ liệu bất biến (immutable). Nghĩa là hàm replace() không 
thay đổi chuỗi gốc, mà nó tạo ra và trả về một chuỗi hoàn toàn mới. Nếu bạn không gán lại 
kết quả vào biến, chuỗi ban đầu sẽ không có gì thay đổi.

String text = "Java 8, Java 11, Java 17";
String updated = text.replace("Java", "JDK");
// Kết quả: "JDK 8, JDK 11, JDK 17"

String s = "hello";
s = s.replace('l', 'p');
System.out.println(s);      // In ra "heppo"

-------------------------------------------
+ Hàm equals(): dùng để so sánh tính tương đương về mặt nội dung giữa hai đối tượng, 
thay vì so sánh địa chỉ ô nhớ.

String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1 == s2);      // false 
System.out.println(s1.equals(s2));  // true 

-------------------------------------------
+ Hàm length(): Trả về số kí tự trong xâu

public class Main {
    public static void main(String[] args) {
        String s = "28tech java";
        System.out.println(s.length());
    }
} 
-------------------------------------------
+ Hàm charAt(): String tương tự như mảng, chỉ số bắt đầu từ 0, hàm charAt(index) 
trả về kí tự ở chỉ số index

public class Main {
    public static void main(String[] args) {
        String s = "28tech java";
        for(int i = 0; i < s.length(); i++){
            System.out.print(s.charAt(i) + " ");
        }
    }
}
-------------------------------------------
+ Hàm toUpperCase(): Trả về xâu ở dạng in hoa, hàm này không thay đổi xâu ban đầu
public class Main {
    public static void main(String[] args) {
        String s = "28tech java";
        String t = s.toUpperCase();
        System.out.println(s);
        System.out.println(t);
    }
}
-------------------------------------------
Hàm toLowerCase(): Trả về xâu ở dạng in thường, hàm này không thay đổi xâu ban đầu
public class Main {
    public static void main(String[] args) {
        String s = "28TECH JAVA";
        String t = s.toLowerCase();
        System.out.println(s);
        System.out.println(t);
    }
}
-------------------------------------------
+ Hàm concat(): nối xâu kí tự khác vào cuối xâu hiện tại, bạn có thể sử dụng 
toán tử + để làm chức năng tương tự.

public class Main {
    public static void main(String[] args) {
        String s = "java ";
        String t = "28tech.com.vn";
        String st = s.concat(t);
        String ts = t + s;
        System.out.println(st);
        System.out.println(ts);
    }
}
-------------------------------------------
+ Hàm compareTo() so sánh 2 xâu theo thứ tự từ điển, nếu 2 xâu bằng nhau trả về 0, 
trả về số âm nếu xâu hiện tại nhỏ hơn xâu cần so sánh, ngược lại trả về số dương.
-------------------------------------------
+ Hàm compareToIgnoreCase() sẽ bỏ qua in hoa in thường khi so sánh.

public class Main {
    public static void main(String[] args) {
        String s = "java 28tech";
        String t = "java 28TECH";
        System.out.println(s.compareTo(t));
        System.out.println(s.compareToIgnoreCase(t));
    }
}
-------------------------------------------
+ Hàm substring(): trả về xâu con 
public class Main {
    public static void main(String[] args) {
        String s = "java 28tech";
        System.out.println(s.substring(5));
        System.out.println(s.subSequence(5, 7));
    }
}
-------------------------------------------
+ Hàm contains(): Kiểm tra sự tồn tại của xâu con
public class Main {
    public static void main(String[] args) {
        String s = "java 28tech";
        System.out.println(s.contains("28tech"));
    }
}
-------------------------------------------
- Tách các từ trong xâu:

Cách 1: Sử dụng hàm split và regex
- Để tách các từ trong xâu theo dấu cách ta sử dụng hàm 
split, hàm này trả về 1 mảng chứa các từ trong xâu

- Tách chuỗi loại bỏ khoảng trắng thừa: 

Ví dụ:
String s = "  Java    C++ \t Python  ";
String[] arr = s.trim().split("\\s+");      // Trả về: ["Java", "C++", "Python"]

- Tách chuỗi bằng ký tự đặc biệt: 
Ví dụ:
String ip = "192.168.1.1";
String[] dung = ip.split("\\.");            // Trả về ["192", "168", "1", "1"]

Cách 2: Sử dụng lớp StringTokenizer

- Nếu bạn chỉ truyền duy nhất chuỗi gốc vào, nó sẽ tự động dùng các khoảng trắng 
(dấu cách, dấu tab, dấu xuống dòng) làm điểm cắt

public class Main {
    public static void main(String[] args) {
        String s = "java 28tech C++ 28tech.com.vn";

        StringTokenizer st = new StringTokenizer(s);
        while(st.hasMoreTokens()){
            System.out.println(st.nextToken());
        }
    }
}
-------------------------------------------
- Để kiểm tra loại kí tự hay chuyển đổi in hoa in thường các bạn sử dụng 
lớp Character.

+ bool isDigit(char c) Kiểm tra chữ số
+ bool isLowerCase (char c) Kiểm tra chữ in thường
+ bool isUpperCase(char c) Kiểm tra in hoa
+ bool isAlphabetic(char c) Kiểm tra chữ cái

+ char c = Character.toLowerCase(char b) Chuyển thành chữ in thường
• Có thể dùng với String, ko cần truyền tham số 

+ char c = Character.toUpperCase(char b) Chuyển thành chữ in hoa
• Có thể dùng với String, ko cần truyền tham số 

public class Main {
    public static void main(String[] args) {
        String s = "java 28tech C++ 28tech.com.vn";
        int digit = 0, lower = 0, upper = 0, special = 0;
        for(char x : s.toCharArray()){
            if(Character.isDigit(x))
                ++digit;
            else if(Character.isLowerCase(x))
                ++lower;
            else if(Character.isUpperCase(x))
                ++upper;
            else ++special;
            }
        System.out.println(digit + " " + lower + " " + upper + " " + special);
    }
}

- Hàm valueOf(): giúp chuyển đổi dữ liệu từ kiểu này sang kiểu khác 
(hoặc tạo đối tượng từ dữ liệu thô)

+ Chuyển xâu thành số: String -> số
    String s = "1234";
    int n = Integer.valueOf(s);
    long l = Long.valueOf(s);

+ Chuyển số thành xâu: Số -> string
    int n = 2804;
    String s = String.valueOf(n);


- Bài toán số lớn:
Khi gặp bài toán mà số lượng chữ số của số đầu bài cho lên tới hàng
nghìn chữ số thì các bạn không thể dùng int hay long để lưu. Trong
trường hợp này các bạn lưu như một xâu kí tự

+ Tính tổng chữ số của 1 số có hàng trăm nghìn chữ số:
public class Main {
    public static void main(String[] args) {
        String s = "18238128381283812381123123123123123823812381283";
        int sum = 0;
        for(char x : s.toCharArray()){
            sum += x - '0';
        }
        System.out.println(sum);
    }
}
-------------------------------------------
- Lớp BigInteger: Trong Java bạn có thể xử lý số nguyên lớn bằng lớp BigInteger

public class Main {
    public static void main(String[] args) {
        String s1 = "18238128381283812381123123123123";
        String s2 = "192399239192393";
        BigInteger num1 = new BigInteger(s1);
        BigInteger num2 = new BigInteger(s2);
        System.out.println(num1.add(num2));
        System.out.println(num1.subtract(num2));
        System.out.println(num1.multiply(num2));
        System.out.println(num1.divide(num2));
    }
} 
-------------------------------------------
- Các bài toán liên quan tới tần suất xuất hiện của kí tự trong xâu:
+ Bài toán: Đếm số lần xuất hiện của các kí tự trong xâu sau đó liệt kê theo 
thứ tự từ điển tăng dần
+ Để đếm tần suất xuất hiện của các kí tự xuất hiện trong xâu các bạn có
thể sử dụng mảng để đếm, vì các kí tự thường gặp đều có mã ASCII từ 0
tới 255 nên sử dụng mảng đếm có 256 phần tử là có thể đếm được kí tự
xuất hiện trong xâu.

+ Sử dụng mảng:
```java
public class Main {
    public static void main(String[] args) {
        String s = "28tech28te";
        int[] cnt = new int[256];
        for(char x : s.toCharArray()){
            cnt[x]++;
        }
        for(int i = 0; i < 256; i++){
            if(cnt[i] != 0){
                System.out.println((char)i + " " + cnt[i]);
            }
        }
    }
} 
```
+ Sử dụng map:
```java
public class Main {
    public static void main(String[] args) {
        String s = "28tech28te";
        TreeMap<Character, Integer> map = new TreeMap<>();
        for(char x : s.toCharArray()){
        if(map.containsKey(x)){
        map.put(x, map.get(x) + 1);
        }
        else map.put(x, 1);
        }
        Set<Map.Entry<Character, Integer>> entrySet = map.entrySet();
        for(Map.Entry<Character, Integer> entry : entrySet){
            System.out.println(entry.getKey() + " " + entry.getValue());
        }
    }
}
```
---------------------------------------------
* Lớp StringBuilder:
String trong Java không thể thay đổi một khi nó đã được khai báo, để sử
dụng các hàm như chèn, xóa, thêm kí tự ta có thể sử dụng lớp StringBuilder.

- Chuẩn hóa tên:
public class Main {
    public static void main(String[] args) {
        String s = "NgUYEN ThUY liNh";
        StringBuilder sb = new StringBuilder();
        String[] arr = s.split("\\s+");
        for(String x : arr){
            sb.append(Character.toUpperCase(x.charAt(0)));
            for(int j = 1; j < x.length(); j++){
                sb.append(Character.toLowerCase(x.charAt(j)));
            }
            sb.append(" ");
        }
        sb.deleteCharAt(sb.length() - 1);       // xóa dấu cách thừa
        System.out.println(sb.toString());
    }
}

- Chuẩn hóa ngày tháng năm: 

public static String chuanHoaNgaySinh(String s) {
    String s = "2/2/2002";
    StringBuilder sb = new StringBuilder(s);

    if (sb.indexOf("/") == 1) {
        sb.insert(0, "0");
    }
    
    if (sb.lastIndexOf("/") == 4) {
        sb.insert(3, "0");
    }
    
    return sb.toString();
}

+ append(...): Nối thêm dữ liệu (chuỗi, số, boolean...) vào cuối.
sb.append(" Java");

+ insert(offset, ...): Chèn dữ liệu vào vị trí index chỉ định.
sb.insert(0, "Start: ");

+ setCharAt(int index, char c): Ghi đè (thay đổi) một ký tự tại vị trí 
index thành ký tự c mới.

+ delete(start, end): Xóa các ký tự từ vị trí start đến end - 1.
sb.delete(2, 5);

+ deleteCharAt(int index): Xóa đúng một ký tự tại vị trí index

+ reverse(): Đảo ngược toàn bộ chuỗi ký tự.
sb.reverse();

+ int indexOf(String s): Tìm và trả về vị trí xuất hiện đầu tiên của chuỗi s. 
Nếu không thấy trả về -1

+ lastIndexOf(String s): Tìm và trả về vị trí xuất hiện cuối cùng của chuỗi s

+ length(): Trả về độ dài (tổng số ký tự) hiện tại của chuỗi.

+ charAt(int index): Trả về ký tự đang nằm ở vị trí index

+ toString(): Chuyển đổi đối tượng StringBuilder thành String bất biến.
String result = sb.toString();

------------------------------------------------------------------------------------------
* Class và Object

- Hai khái niệm quan trọng trong lập trình hướng đối tượng là: Lớp (Class)
và Đối tượng (Object).
- Mục tiêu của OOP đó là cố gắng đưa các thực thể, đối tượng trong thực tế
vào phần mềm.
- Phần mềm cần quản lý những đối tượng như Người, Xe, Sách thì khi
đó, chúng được xây dựng trong phần mềm dưới dạng các lớp.
- Lớp chính là bản mô phỏng của một đối tượng trong thực tế.

- Lớp có nhiệm vụ phác họa, mô phỏng những thông tin chung còn khái niệm về đối tượng
của lớp lại là một thực thể cụ thể của lớp đó.

- Ví dụ: Bạn cần xây dựng một lớp là Person để mô phỏng con người thì khi đó một đối tượng
của lớp Person là “Nguyễn Văn Tèo” chính là một thực thể, một đối tượng của lớp Person.


1. Thuộc tính và phương thức:
- Để mô tả thông tin của một lớp, bạn cần bổ sung các thuộc tính
(Attribute) và các phương thức (Method).

2. Xây dựng lớp:
+ Trong class sẽ chứa các member có thể là thuộc tính hoặc phương thức. 
Khi khai bao các member này thì bạn phải chỉ ra access_specifier cho các thành phần này
+ Các access_specifier (tạm dịch là quyền truy cập): public, protected, private

CÚ PHÁP
class class_name{
    access_specifier1:
    member1, member2...
    access_specifier2:
    member1, member2...
};

- Đối với các member là thuộc tính bạn để quyền truy cập là private để đảm bảo
tính chất đóng gói của OOP (Encapsulation). Khi quyền truy cập là private thì
các thuộc tính này chỉ có thể truy cập bên trong phạm vi của lớp.
- Đối với các member là phương thức bạn để quyền truy cập là public. Quyền truy cập
protected sẽ được giải thích rõ hơn ở phần kế thừa.

public class SinhVien {
    private String maSinhVien;
        private String hoTen;
        private double gpa;
        public void greet(){
        System.out.println("Hello !");
    }
}

3. Khai báo đối tượng:
- Để khai báo một đối tượng của lớp các bạn sử dụng tên lớp như kiểu dữ liệu. 
Ngoài ra bạn cũng có thể khai báo mảng đối tượng, ArrayList đối tượng.

public static void main(String[] args) 
{
    SinhVien s = new SinhVien();
    s.greet();
}

- Để truy cập các phương thức và thuộc tính của đối tượng ta sử dụng toán tử ‘.’
- Bạn không thể truy cập vào các member private của lớp bên ngoài phạm vi của lớp

5. Hàm tạo (Constructor):
• Là hàm được gọi mặc định khi bạn khai báo một đối tượng của 1 lớp nào đó,
kể cả khi bạn không xây dựng hàm này thì hàm này vẫn tồn tại.

• Tuy nhiên bạn có thể tự xây dựng hàm tạo để nhanh chóng khởi tạo thông tin 
cho các thuộc tính của đối tượng bằng cách nạp chồng hàm tạo.

• Hàm tạo không có kiểu trả về, có tên trùng với tên lớp, tùy theo tham số bạn 
truyền vào cho đối tượng khi khai báo thì hàm tạo phù hợp sẽ được gọi

public class SinhVien {
    private String maSinhVien;
        private String hoTen;
        private double gpa;
        SinhVien(){
            System.out.println("Ham tao khong tham so");
        }
        SinhVien(String ma, String ten, double diem){
            maSinhVien = ma;
            hoTen = ten;
            gpa = diem;
        }
        public void display(){
            System.out.println(maSinhVien + " " + hoTen + " " + gpa);
    }
}

public class Main {
    public static void main(String[] args) {
        SinhVien s = new SinhVien();
        SinhVien t = new SinhVien("123", "Teo", 3.5);
        s.display();
        t.display();
    }
}

5. Con trỏ this, getter() và setter():

- Bạn có thể sử dụng con trỏ this trước tên các thuộc tính hoặc phương thức 
để đảm bảo sự rõ ràng khi có những tham số trùng tên với các thuộc tính.

- Getter(): Khi làm việc với các đối tượng, đôi khi bạn muốn lấy ra các 
thuộc tính của lớp nhưng không thể truy cập trực tiếp vào các thuộc tính này. 
Giải pháp: xây dựng phương thức getter() để lấy về thuộc tính mong muốn.

- Setter(): Tương tự như getter(), khi bạn muốn thay đổi thuộc tính của 
đối tượng bạn phải sử dụng hàm setter để thay đổi vì không thể trực tiếp 
truy cập vào các thuộc tính này

- Con trỏ this:
public class SinhVien {
    private String maSinhVien;
    private String hoTen;
    private double gpa;
    SinhVien(){
        System.out.println("Ham tao khong tham so");
    }
    SinhVien(String maSinhVien, String hoTen, double gpa){
        this.maSinhVien = maSinhVien;
        this.hoTen = hoTen;
        this.gpa = gpa;
    }
    public void display(){
        System.out.println(this.maSinhVien + " " + this.hoTen + " " + this.gpa);
    }
}

- Getter():
public class SinhVien {
    private String maSinhVien;
    private String hoTen;
    private double gpa;
    SinhVien(String maSinhVien, String hoTen, double gpa){
        this.maSinhVien = maSinhVien;
        this.hoTen = hoTen;
        this.gpa = gpa;
    }
    public String getMaSinhVien() {
        return maSinhVien;
    }
    public String getHoTen() {
        return hoTen;
    }
    public double getGpa() {
        return gpa;
    }
}

- Setter():
```java
public class SinhVien {
    private String maSinhVien;
    private String hoTen;
    private double gpa;
    SinhVien(String maSinhVien, String hoTen, double gpa){
        this.maSinhVien = maSinhVien;
        this.hoTen = hoTen;
        this.gpa = gpa;
    }
    public void setMaSinhVien(String maSinhVien) {
        this.maSinhVien = maSinhVien;
    }
    public void setHoTen(String hoTen) {
        this.hoTen = hoTen;
    }
    public void setGpa(double gpa) {
        this.gpa = gpa;
    }
}
```
6. Static keyword:
- Biến static: Biến static thuộc về class chứ không thuộc về bất cứ một đối
tượng nào của lớp, tức là các đối tượng của lớp sẽ chung biến static này.
```java
public class SinhVien {
    private String maSinhVien;
    private String hoTen;
    private double gpa;
    private static int count = 0;                           //
    SinhVien(String maSinhVien, String hoTen, double gpa){
        ++count;
        this.maSinhVien = maSinhVien;
        this.hoTen = hoTen;
        this.gpa = gpa;
    }
    public int getCount(){
        return count;
    }
}

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student("Alice");
        Student s2 = new Student("Bob");
        
        // Thay đổi giá trị biến static
        Student.school = "University";
        
        System.out.println("Trường của s1: " + s1.school);          // In ra: University
        System.out.println("Trường của s2: " + s2.school);          // In ra: University
    }           
}
```
+ Phương thức static: Có thể gọi trực tiếp thông qua tên lớp (TenLop.tenPhuongThuc()) 
mà không cần khởi tạo đối tượng bằng từ khóa new.

Ví dụ:
```java
class Student {
    static int total = 0; 
    String name; 

    Student(String name) {
        this.name = name;
        total++; 
    }

    static void setTotal(int total){
        Student.total = total;          //hàm setter với static 
    }

    static void printTotal() {
        System.out.println("Tổng số học sinh: " + total);
    }
}

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student("Alice");
        Student s2 = new Student("Bob");

        Student.printTotal();           // Kết quả: 2
    }
}
```
7. Final keyword
- Mục đích của final là khóa chặt một thành phần, không cho phép thay đổi, ghi đè, hoặc 
kế thừa sau khi đã được định nghĩa.

+ Biến final (Hằng số): Biến chỉ được gán giá trị một lần duy nhất. Khi đã gán, không thể 
thay đổi được nữa.

+ Phương thức final: Phương thức này không thể bị ghi đè (override) bởi các lớp con. 
Điều này giúp bảo vệ các logic cốt lõi của lớp cha không bị làm sai lệch.

+ Lớp final: Lớp này không thể bị kế thừa (extends) bởi bất kỳ lớp nào khác. 
(Ví dụ: class String trong Java là một lớp final).

Ví dụ:
```java
// Lớp final: Không cho phép class khác kế thừa
final class CoreSystem {
    // Biến final: Hằng số
    final double VERSION = 1.0; 

    // Phương thức final: Không cho phép lớp con định nghĩa lại 
    final void boot() {
        System.out.println("Đang khởi động hệ thống lõi bản " + VERSION);
    }
}
```
------------------------------------------------------------------------------------------
* KẾ THỪA INHERITANCE

• Giả sử phần mềm của bạn cần quản lý thông tin của những đối tượng Sinh Viên, Giáo
Viên, Nhân Viên của một trường đại học.
• Các đối tượng này có những thuộc tính chung ví dụ như tên, tuổi, ngày sinh, địa chỉ.

? Vậy để có thể tránh được việc dư thừa code và tái sử dụng phần mềm thì hướng giải quyết là gì ?

- GIẢI PHÁP:
+ Xây dựng một lớp cơ sở (base class) chứa các thuộc tính chung của 3 lớp này, sau đó cho các lớp
này kế thừa từ lớp cơ sở.

+ Khi đó ta cần bổ sung các thuộc tính, phương thức của từng lớp dẫn xuất (derived class)

- Lớp trong Java có thể mở rộng, tạo một lớp mới từ một lớp cũ mà vẫn bảo toàn được những 
đặc điểm của lớp cũ. Quá trình này gọi là kế thừa, kế thừa liên quan tới các khái niệm như lớp cha 
(base class hoặc super class), lớp con (derived class hoặc sub class).

1. Kế thừa:
CÚ PHÁP:
public class SubClass extends SuperClass{}

- Khi lớp con kế thừa lớp cha, nó có đầy đủ các thuộc tính và phương thức của lớp cha, 
ngoài ra bạn có thể bổ sung thêm thuộc tính và phương thức cần thiết cho lớp con

- Tuy nhiên nếu các thuộc tính của lớp cha là private bạn cũng ko thể truy cập vào các 
thuộc tính này từ lớp con. Nếu muốn thì bạn khai báo phạm vi truy cập là protected
```java
public class Person {
    private String name, birth;
    public Person(String name, String birth){
        this.name = name;
        this.birth = birth;
    }
    public String getName(){
        return this.name
    }
}
public class Student extends Person{
    private String lop;
    private double gpa;
    public Student(String lop, double gpa, String name, String birth){
        super(name, birth);
        this.lop = lop;
        this.gpa = gpa;
    }
}
public class Main {
    public static void main(String[] args) {
        Student s = new Student("CNTT1", 3.2, "Nguyen Van A", "22/12/2002");
        System.out.println(s.getName());
    }
}
```
2. Từ khóa super:
- Khi muốn gọi các phương thức của lớp cha tại lớp con ta có thể sử dụng
từ khóa super

- Gọi phương thức của lớp cha (đã bị ghi đè): Khi lớp con ghi đè (override) 
một phương thức của lớp cha, có thể dùng super.tenPhuongThuc() để gọi lại 
logic của phương thức nguyên bản ở lớp cha, thay vì viết lại toàn bộ.

- Gọi Constructor của lớp cha: Được sử dụng để khởi tạo các thuộc tính mà lớp 
con được kế thừa.
Lưu ý quan trọng: Lời gọi super() hoặc super(tham_số) bắt buộc phải là câu lệnh 
đầu tiên nằm bên trong constructor của lớp con. Nếu bạn không gọi rõ ràng, 
trình biên dịch Java sẽ tự động chèn ngầm định một lệnh super() (không có tham số).

- Truy cập thuộc tính của lớp cha: Dùng trong trường hợp lớp con khai báo 
một thuộc tính có tên trùng với thuộc tính của lớp cha (hiện tượng che khuất 
- shadowing). Lệnh super.tenThuocTinh giúp chương trình phân biệt rõ bạn 
đang muốn tương tác với biến của lớp cha.


- Gọi PTKT của lớp cha từ lớp con
public Student(String lop, double gpa, String name, String birth) 
{
    super(name, birth);
    this.lop = lop;
    this.gpa = gpa;
} 

- Gọi PT toString của lớp cha từ lớp con
```java
public class Person {
    private String name, birth;
    public Person(String name, String birth) {
        this.name = name;
        this.birth = birth;
    }
    @Override
    public String toString(){
        return this.name + " " + this.birth;
    }
}

public class Student extends Person{
    private String lop;
    private double gpa;
    public Student(String lop, double gpa, String name, String birth) {
        super(name, birth);
        this.lop = lop;
        this.gpa = gpa;
    }
    public String toString(){
        return super.toString() + " " + this.lop + " " + String.format("%.2f", this.gpa);
    }
}
```
3. Overriding:
- Ghi đè trong kế thừa là khi ở lớp cha và lớp con có một phương thức giống nhau. 
Nếu lớp con không ghi đè phương thức này thì phương thức của lớp cha sẽ được gọi 
khi bạn gọi phương thức này từ đối tượng của lớp con
```java
public class Person {
    public void greet(){
        System.out.println("Person !");
    }
}
public class Student extends Person{
    public void greet(){
        System.out.println("Student !");
    }
}
```
4. Các loại kế thừa:
- Kế thừa đơn (Single Inheritance)
- Kế thừa nhiều mức (Multi-level Inheritance)
- Kế thừa thứ bậc (Hierarchical Inheritance)
```java
public class Person {
    public String name, birth;
    public Person(String name, String birth) {
        this.name = name;
        this.birth = birth;
    }
}
public class Student extends Person{
    private String lop;
    private double gpa;
    public Student(String lop, double gpa, String name, String birth) {
        super(name, birth);
        this.lop = lop;
        this.gpa = gpa;
    }
}

public class Pupil extends Student{
    private String fatherName;
    public Pupil(String fatherName, String lop, double gpa, String name, String birth) {
        super(lop, gpa, name, birth);
        this.fatherName = fatherName;
    }
}
```
5. Protected: là một trong 4 mức độ truy cập (Access Modifier). Nó được thiết kế chuyên 
biệt để phục vụ tính kế thừa (Inheritance) trong lập trình hướng đối tượng.

- Quy tắc truy cập của protected gói gọn trong 2 trường hợp:
+ Cùng gói (Same package): Bất kỳ class nào nằm trong cùng package đều truy cập được.
+ Khác gói (Different package): Chỉ những class con kế thừa (subclass) từ class đó mới 
được phép truy cập.

-------------------------------------------------------------------------------------------
* ĐA HÌNH VÀ TRỪU TƯỢNG

1. Đa hình:
Đa hình - Polymorphism là một trong 3 tính chất quan trọng của lập trình hướng đối tượng 
(bên cạnh Đóng gói -Encapsulation và Kế thừa - Inheritance). Đa hình cho phép bạn tham chiếu 
một biến thuộc kiểu dữ liệu của lớp cơ sở tới đối tượng của một lớp con.

- Cho phép gom nhóm các đối tượng khác nhau vào cùng một mảng/danh sách:
    List<Person> people = new ArrayList<>();
    people.add(new Student());
    people.add(new Teacher());
    people.add(new Doctor());

Ví dụ: Lớp Student kế thừa từ lớp Person thì tất cả các thực thể (instance) của lớp Student 
đều là thực thể của lớp Person, nhưng ngược lại thì không

Ví dụ: Kế thừa lớp Person và nạp chồng phương thức display():
```java
public class Person {
    public void display(){
        System.out.println("Person !");
    }
}
public class Student extends Person{
    @Override
    public void display(){
        System.out.println("Student !");
    }
}
public class Staff extends Person {
    @Override
    public void display(){
        System.out.println("Staff !");
    }
}

public class Lecturer extends Person {
    @Override
    public void display(){
        System.out.println("Lecturer !");
    }
}
public class Main {
    public static void main(String[] args) {
        Person p1 = new Student();
        Person p2 = new Staff();
        Person p3 = new Lecturer();
        p1.display();
        p2.display();
        p3.display();
    }
}
```
2. Dynamic Binding:
- Trong kế thừa nhiều mức (Multilevel Inheritance) một phương thức có thể được ghi đè ở
nhiều lớp trong chuỗi kế thừa, máy ảo Java (JVM) sẽ quyết định phương thức nào được
gọi lúc Runtime.
```java
public class Person {
    public void display(){
        System.out.println("Person !");
    }
}
public class Student extends Person{
    public void display(){
        System.out.println("Student !");
    }
}
public class Pupil extends Student{
    public void display(){
        System.out.println("Pupil !");
    }
}
public class Main {
    public static void main(String[] args) {
        Person p1 = new Person();
        Person p2 = new Student();
        Person p3 = new Pupil();
        p1.display();
        p2.display();
        p3.display();
    }
}
```
3. Ép kiểu đối tượng và toán tử instanceof:
- Một biến tham chiếu của đối tượng có thể được ép sang tham chiếu của
một đối tượng thuộc lớp khác, đây được gọi là ép kiểu đối tượng

- Implicit casting và Explicit casting:
public class Main {
    public static void main(String[] args) {
        Object ob = new Student();                  //Implicit casting
        Student s = (Student)ob;                    // Explicit casting
    }
}

- Ta có thể ép một instance của lớp con sang một biến đối tượng của lớp cha (upcasting),
vì một đối tượng của lớp con bao giờ cũng là một đối tượng của lớp cha.
+ Instance ("đối tượng cụ thể") chính là một đối tượng thực tế được tạo ra từ một Class 
(lớp)

- Khi ép kiểu một instance của lớp cha sang biến đối tượng của lớp con (downcasting) bạn
phải tự đảm bảo rằng instance của lớp cha là một instance của lớp con, nếu không sẽ phát
sinh lỗi ClassCastException. Downcasting được thực hiện bằng Explicit casting

Ví dụ lỗi ClassCastException:
```java
public class Main {
    public static void main(String[] args) {
        Person p1 = new Student();                  // upcasting
        Student s1 = (Student)p1;                   // Downcasting
        Person p2 = new Student();
        Staff s2 = (Staff)p2;                       // ClassCastException               
    }
}
```
- Sử dụng toán tử instanceof để tránh phát sinh lỗi:
+ Toán tử instanceof trong Java được sử dụng để kiểm tra xem một đối tượng (object) 
cụ thể có thực sự là một thể hiện (instance) của một Class, Subclass (lớp con) hay 
Interface nào đó hay không. Kết quả trả về của toán tử này luôn là một giá trị 
boolean (true hoặc false).
```java
public class Main {
    public static void main(String[] args) {
        Person p1 = new Student();                  // upcasting
            if(p1 instanceof Student){
            System.out.println("OK1");
            Student s1 = (Student)p1;               // Downcasting
        }
        else{
            System.out.println("Error");
        }
        Person p2 = new Student();
        if(p2 instanceof Staff){
            System.out.println("OK2");
            Staff s2 = (Staff)p2;                  // ClassCastException
        }
        else{
            System.out.println("Error");
        }
    }
}
```
4. LỚP TRỪU TƯỢNG - ABSTRACT CLASS

Khái niệm và đặc điểm:

* Abstract class không thể sử dụng để tạo ra một đối tượng như các lớp thông thường, 
lớp trừu tượng có thể chứa các phương thức trừu tượng (abstract method) và sẽ được 
cài đặt chi tiết hơn ở các lớp con.

* Khi một lớp con kế thừa từ 1 lớp trừu tượng, tất cả các phương thức trừu tượng ở 
lớp cha phải được cài đặt cụ thể ở lớp con.

* Ví dụ: Lớp GeometricObject là lớp trừu tượng, có 2 lớp kế thừa từ nó là Circle và Rectangle. 
Trong trường hợp này 2 phương thức getArea() và getPerimeter() không thể cài đặt ở lớp cha 
vì nó còn phụ thuộc vào loại hình (tam giác, vuông, tròn...) vì thế 2 phương thức này 
được khai báo là trừu tượng.

* Trong thiết kế lớp với UML, lớp trừu tượng và phương thức trừu tượng được in nghiêng.

Lưu ý về lớp trừu tượng:

* Không thể tạo đối tượng từ lớp trừu tượng thông qua toán tử new, tuy nhiên bạn vẫn có thể 
tạo constructor cho lớp trừu tượng.

* Một lớp trừu tượng có thể không chứa phương thức trừu tượng.

* Lớp cha của một lớp trừu tượng có thể không phải là một lớp trừu tượng

* Một phương thức trừu tượng chỉ có thể được chứa trong một lớp trừu tượng 

* Nếu một lớp con không cài đặt mọi phương thức trừu tượng ở lớp cha(lớp trừu tượng) thì nó phải được khai báo 
là một lớp trừu tượng.

* Các phương thức trừu tượng không thể khai báo với từ khóa static.

* Bạn không thể tạo đối tượng từ lớp trừu tượng nhưng có thể sử dụng nó như một kiểu dữ liệu.
Ví dụ: GeometricObject ob1 = new Circle("Red", true, 10);

Code minh họa:

- Lớp GeometricObject:
```java
public abstract class GeometricObject {
    private String color;
    private boolean filled;
    private java.util.Date dateCreated;
    protected GeometricObject() {}
    protected GeometricObject(String color, boolean filled) {
        this.color = color;
        this.filled = filled;
        this.dateCreated = new Date(System.currentTimeMillis());
    }
    public abstract double getArea();
    public abstract double getPerimeter();
}
```
- Lớp Circle:
```java
public class Circle extends GeometricObject {
    private double radius;

    public Circle(String color, boolean filled, double radius) {
        super(color, filled);
        this.radius = radius;
    }
    @Override
    public double getArea() {
        return Math.PI * radius * radius;
    }
    @Override
    public double getPerimeter() {
        return 2 * Math.PI * radius;
    }

}
```
- Lớp Rectangle:
```java
public class Rectangle extends GeometricObject {
    private double width, height;

    public Rectangle(double width, double height, String color, boolean filled) {
        super(color, filled);
        this.width = width;
        this.height = height;
    }
    @Override
    public double getArea() {
        return this.width * this.height;
    }
    @Override
    public double getPerimeter() {
        return 2 * (this.width + this.height);
    }
}
```
- Lớp Main và kết quả:
```java
public class Main {
    public static boolean equalArea(GeometricObject o1, GeometricObject o2) {
        return o1.getArea() == o2.getArea();
    }

    public static void display(GeometricObject o) {
        System.out.println(o.getArea() + " " + o.getPerimeter());
    }

    public static void main(String[] args) {
        GeometricObject ob1 = new Circle("Red", true, 10);
        GeometricObject ob2 = new Rectangle(10, 20, "Green", true);

        System.out.println(equalArea(ob1, ob2));
        display(ob1);
        display(ob2);
    }
}
```
OUTPUT:
false
314.1592653589793 62.83185307179586
200.0 60.0

5. INTERFACE

Khái niệm và đặc điểm:

* Interface trong Java có cấu trúc tương tự như một lớp nhưng chỉ chứa các hằng số và 
phương thức trừu tượng.

* Mối quan hệ giữa lớp và interface được gọi là kế thừa interface, để một lớp kế thừa 
interface ta sử dụng từ khóa implements.

* Interface có vai trò tạo ra những phương thức, hành vi chung cho các lớp tương tự như 
Lớp trừu tượng.

* Bạn không thể tạo ra một đối tượng từ interface thông qua toán tử new.

* Trong UML: Khi một lớp cài đặt một interface thì mối quan hệ này được biểu diễn bởi mũi 
tên nét đứt có tam giác rỗng trỏ từ lớp tới interface; tên interface và phương thức được 
in nghiêng.

Cú pháp khai báo:

modifier interface InterfaceName {
    // constant
    // abstract method
}

public class X implements InterfaceName {
    // Cài đặt các phương thức của InterfaceName
}

Code minh họa:

Ví dụ khai báo cơ bản:
```java
public interface Edible {
    public abstract String howToEat();
    }

public class Dog implements Edible {
    @Override
    public String howToEat() {
        System.out.println("Dog eat");
        return "Dog eat";
    }
}
```
Ví dụ thực thi chi tiết:
```java
public interface Drawable {
    public abstract void draw();
}

public class Circle implements Drawable {
    @Override
    public void draw() {
        System.out.println("Drawing circle");
    }
}

public class Rectangle implements Drawable {
    @Override
    public void draw() {
        System.out.println("Drawing rectangle");
    }
}

public class Main {
    public static void main(String\[\] args) {
        Circle c = new Circle();
        c.draw();
        Rectangle r = new Rectangle();
        r.draw();
    }

}
```
OUTPUT:
Drawing circle
Drawing rectangle

6. ĐA KẾ THỪA TRONG JAVA

* Trong Java không hỗ trợ đa kế thừa thông qua lớp nhưng có thể thông qua interface, 
một lớp có thể cài đặt được nhiều interface cùng lúc.

Code minh họa:
```java
public interface Flyable {
    public abstract void fly();
}

public interface Runable {
    public abstract void run();
}

public class Bird implements Runable, Flyable {
    @Override
    public void run() {
        System.out.println("Bird can run");
    }

    @Override
    public void fly() {
        System.out.println("Bird can fly");
    }
}
```
7. COMPARABLE INTERFACE

Khái niệm và đặc điểm:

* Comparable Interface định nghĩa một phương thức là compareTo để so sánh object.

* Giả sử bạn cần một phương thức chung để tìm đối tượng lớn hơn trong 2 Sinh viên, 
2 hình tròn... để có thể so sánh 2 đối tượng thì chúng cần phải so sánh được với nhau, 
Java hỗ trợ interface Comparable giúp bạn đạt được điều này.

- Định nghĩa trong thư viện Java:

public interface Comparable<E> {
    public int compareTo(E o);
}

Code minh họa:

- Lớp Student cài đặt Comparable interface:

public class Student implements Comparable {
    private String name;
    private double gpa;
    public Student(String name, double gpa) {
        this.name = name;
        this.gpa = gpa;
    }

    public double getGpa() {
        return this.gpa;
    }

    public String getName() {
        return this.name;
    }

    @Override
    public int compareTo(Student o) {
        if (this.gpa < o.getGpa()) return -1;
        else if (this.gpa > o.getGpa()) return 1;
        else return 0;
    }
}

- Drive Class 1 (Sắp xếp tăng dần theo GPA):

public class Main {
    public static void main(String[] args) {
        ArrayList a = new ArrayList<>();
        a.add(new Student("Teo", 3.1));
        a.add(new Student("Nam", 3.4));
        a.add(new Student("Ty", 2.7));
        a.add(new Student("Phuong", 2.1));
        Collections.sort(a);

        for (Student x : a) {
            System.out.println(x.getName() + " " + x.getGpa());
        }
    }
}

OUTPUT 1:
Phuong 2.1
Ty 2.7
Teo 3.1
Nam 3.4

- Drive Class 2 (Sắp xếp giảm dần với reverseOrder):

public class Main {
    public static void main(String\[\] args) {
        ArrayList a = new ArrayList<>();
        a.add(new Student("Teo", 3.1));
        a.add(new Student("Nam", 3.4));
        a.add(new Student("Ty", 2.7));
        a.add(new Student("Phuong", 2.1));
        Collections.sort(a, Collections.reverseOrder());

        for (Student x : a) {
            System.out.println(x.getName() + " " + x.getGpa());
        }
    }
}

OUTPUT 2:
Nam 3.4
Teo 3.1
Ty 2.7
Phuong 2.1

8. COMPARATOR INTERFACE

Khái niệm và đặc điểm:

* Bên cạnh Comparable interface, Java còn cung cấp cho bạn interface là Comparator 
để có thể dễ dàng sắp xếp danh sách các object mà người dùng tự định nghĩa ra theo 
nhiều tiêu chí khác nhau.

- Định nghĩa trong thư viện Java:

@FunctionalInterface
public interface Comparator<T> {
    int compare(T o1, T o2);
    boolean equals(Object obj);
}

Code minh họa:

- Lớp Student:

public class Student {
    private String name;
    private double gpa;
    public Student(String name, double gpa) {
        this.name = name;
        this.gpa = gpa;
    }

    public double getGpa() {
        return this.gpa;
    }

    public String getName() {
        return this.name;
    }
}

- Lớp SortStudentByName implement Comparator interface:

public class SortStudentByName implements Comparator {
    @Override
    public int compare(Student o1, Student o2) {
        return o1.getName().compareTo(o2.getName());
    }
}

- Hàm Main chạy thử:

public class Main {
    public static void main(String[] args) {
        ArrayList a = new ArrayList<>();
        a.add(new Student("Teo", 3.1));
        a.add(new Student("Nam", 3.4));
        a.add(new Student("Ty", 2.7));
        a.add(new Student("Phuong", 2.1));
        Collections.sort(a, new SortStudentByName());

        for (Student x : a) {
            System.out.println(x.getName() + " " + x.getGpa());
        }
    }
}

OUTPUT:
Nam 3.4
Phuong 2.1
Teo 3.1
Ty 2.7

-------------------------------------------------------------------------------------------
1. Java Exception:
-Khi thực thi mã lệnh Java sẽ xuất hiện những lỗi không lường trước được, lỗi
này có thể đến từ người dùng hoặc lập trình viên như : Dữ liệu không hợp lệ,
chia cho 0, truy cập vào chỉ số không hợp lệ trong mảng, đối tượng chưa
được cấp phát bộ nhớ…
- Khi những lỗi này xảy ra trong quá trình thực thi, chương trình của bạn sẽ ném ra một ngoại
lệ thông báo về lỗi gặp phải khiến chương trình bị kết thúc ngay lập tức.

1. Java Exception:
- Để bắt và xử lý ngoại lệ, tránh việc chương trình bị kết thúc khi xảy ra lỗi ta sử dụng try 
và catch. Try sẽ giúp ta định nghĩa các câu lệnh có khả năng sinh ra lỗi và catch giúp xử
lý khi xảy ra lỗi.

2. Try - catch:
Cú pháp:
    try{
        //Code
    }
    catch(Exception e){
        //Code
    }

Ví dụ bắt ngoại lệ chia cho 0:
public static void main(String[] args) {
    try {
        int a = 10, b = 0;
        System.out.println(a / b);
    } catch (Exception e) {
        System.out.println(e);
    }
    System.out.println("Continue !");
}
OUTPUT 
java.lang.ArithmeticException: / by zero
Continue !

-> Mặc dù xảy ra lỗi nhưng chương trình vẫn
sẽ tiếp tục thực thi các câu lệnh bên dưới.

- Bắt ngoại lệ nhập dữ liệu không hợp lệ:

public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    try {
        int n = sc.nextInt();
    }
    catch (InputMismatchException e) {
        System.out.println("Invalid input !");
    }
}

- Bắt ngoại lệ truy cập chỉ số không hợp lệ:

public static void main(String[] args) {
Scanner sc = new Scanner(System.in);
    try {
        int[] a = {1, 2, 3};
        System.out.println(a[4]);
    } catch (ArrayIndexOutOfBoundsException e) {
        System.out.println("Invalid index !");
    }
}

- Bắt ngoại lệ chưa khởi tạo đối tượng:

public static void main(String[] args) {
    try {
        ArrayList<Integer>[] arr = new ArrayList[10];
        arr[0].add(100);
    } catch (Exception e) {
        System.out.println(e);
    }
}

- Bạn có thể bắt cùng lúc nhiều ngoại lệ:
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    try {
        int[] a = {1, 2, 3};
        System.out.println(a[1]);
        int x = 10, y = 0;
        System.out.println(x / y);
    }
    catch (ArrayIndexOutOfBoundsException | ArithmeticException e) {
    System.out.println(e.getMessage());
}

3. Finally:
Câu lệnh bên trong finally luôn được thực thi cho dù có xảy ra ngoại lệ hay không.

Ví dụ 1:
public static void main(String[] args) {
Scanner sc = new Scanner(System.in);
    try {
        int[] a = {1, 2, 3};
        System.out.println(a[4]);
    }
    catch (ArrayIndexOutOfBoundsException e) {
        System.out.println("Invalid index !");
    } 
    finally{
        System.out.println("Finally block is always executed !");
    }
}

3. Finally:
public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    try {
        int[] a = {1, 2, 3};
        System.out.println(a[1]);
    } catch (ArrayIndexOutOfBoundsException e) {
        System.out.println("Invalid index !");
    } finally {
        System.out.println("Finally block is always executed !");
    }
}
OUTPUT 
2
Finally block is always executed 

-------------------------------------------------------------------------------------------
# Đọc ghi Files

Xử lý file trong Java được thực hiện thông qua các luồng (Streams). Có hai loại luồng chính:

- Luồng Ký tự (Character Stream): Đọc/ghi dữ liệu dạng văn bản (text file như .txt, .csv). 
Hỗ trợ Unicode (16-bit). Các lớp đại diện: FileReader, FileWriter, BufferedReader, BufferedWriter.

- Luồng Byte (Byte Stream): Đọc/ghi dữ liệu dạng nhị phân (hình ảnh, video, file thực thi). 
Các lớp đại diện: FileInputStream, FileOutputStream.

Tính chất bắt buộc
- Xử lý ngoại lệ (Exception Handling): Mọi thao tác I/O đều có nguy cơ thất bại, do đó Java 
bắt buộc phải bắt IOException (hoặc FileNotFoundException).

- Đóng luồng (Resource Management): Luôn phải gọi hàm .close() sau khi thao tác xong để giải phóng 
bộ nhớ và mở khóa file. 

1. Lớp Scanner và các hàm Kiểm tra/Đọc dữ liệu

- Cơ chế hoạt động của ScannerScanner hoạt động dựa trên các dấu phân cách (delimiters). 
Mặc định, nó sử dụng khoảng trắng (dấu cách, tab, xuống dòng) để cắt luồng dữ liệu thành 
các khối nhỏ gọi là các token.

- Các hàm của Scanner được chia làm 2 nhóm, luôn đi theo cặp:
+ Nhóm hàm hasNext...(): Hàm kiểm tra (trả về boolean). Nhìn xem token tiếp theo có tồn tại và 
có đúng kiểu dữ liệu yêu cầu hay không. Luôn dùng hàm này trước để tránh lỗi NoSuchElementException.
+ Nhóm hàm next...(): Hàm thực thi. Lấy token tiếp theo, chuyển đổi thành kiểu dữ liệu tương ứng 
và đẩy con trỏ tiến lên

Các hàm phổ biến:
+ hasNext() / next(): Đọc chuỗi (String) cho đến khi gặp khoảng trắng.
+ hasNextLine() / nextLine(): Đọc toàn bộ chuỗi trên 1 dòng cho đến khi gặp ký tự xuống dòng \n.
+ hasNextInt() / nextInt(): Đọc và ép kiểu thành số nguyên (int).
+ hasNextDouble() / nextDouble(): Đọc và ép kiểu thành số thực (double).
+ hasNextBoolean() / nextBoolean(): Đọc giá trị logic (true hoặc false).

- Cách dùng Scanner để đọc File
Sử dụng vòng lặp while(scanner.hasNext()) là kỹ thuật chuẩn để duyệt qua toàn bộ dữ liệu 
trong file mà không biết trước file có bao nhiêu dòng/từ.
```java
import java.io*;

public class test {
    public static void main(String[] args) {
        try (Scanner sc = new Scanner(new File("numbers.txt"))) {

            // Đọc liên tục chừng nào file còn chứa số nguyên
            while (sc.hasNextInt()) {
                int number = sc.nextInt();
                System.out.println("Đọc được số: " + number);
            }
        } catch (FileNotFoundException e) {
            System.out.println("Không tìm thấy file!");
        }
    }
}
```
2. FileWriter là một lớp được sử dụng để ghi dữ liệu dạng ký tự (character-oriented) vào một file. 

- Mục đích: Phù hợp nhất để ghi các file văn bản thông thường (.txt, .csv, .json,...). 
Không dùng FileWriter để ghi dữ liệu nhị phân (hình ảnh, âm thanh, file .exe) – đối với dữ liệu nhị phân, 
phải dùng FileOutputStream.

* Các cách khởi tạo (Constructors)

- Chế độ Ghi đè (Overwrite - Mặc định):
+ Nếu file đã tồn tại, toàn bộ nội dung cũ sẽ bị xóa sạch trước khi ghi nội dung mới. 
+ Nếu file chưa tồn tại, nó sẽ tự động tạo file mới.
    FileWriter fw = new FileWriter("data.txt");

- Chế độ Ghi nối (Append): Thêm tham số true vào constructor. 
+ Nếu file đã có nội dung rồi, nội dung mới sẽ được nối tiếp vào cuối file.
    FileWriter fw = new FileWriter("data.txt", true); 

- Các hàm (Methods) quan trọng:
+ write(String str): Ghi một chuỗi văn bản vào file.
+ write(int c): Ghi một ký tự (thông qua mã ASCII/Unicode của nó).
+ write(char[] cbuf): Ghi một mảng ký tự vào file.
+ write(String str, int off, int len): Ghi một phần của chuỗi (bắt đầu từ vị trí off,
độ dài len).
+ flush(): Đẩy (ép) toàn bộ dữ liệu còn đọng trong bộ đệm (buffer) xuống file ngay lập tức.
+ close(): Bắt buộc! Đóng luồng, giải phóng tài nguyên bộ nhớ và mở khóa file. 
Hàm này sẽ tự động gọi flush() trước khi đóng.

- Cú pháp và Ví dụ thực tế
Vì thao tác với file có thể xảy ra lỗi (VD: ổ cứng đầy, không có quyền ghi), Java bắt buộc bạn 
phải xử lý ngoại lệ IOException.
```java
import java.io.*;

public class FileWriterExample {
    public static void main(String[] args) {
        String data = "Xin chào, đây là nội dung được ghi từ Java!";
        
        try (FileWriter fw = new FileWriter("output.txt")) {
            
            fw.write(data);
            fw.write("\n"); // Ghi ký tự xuống dòng
            fw.write("Đây là dòng thứ 2.");
            
            System.out.println("Ghi file thành công!");
            
        } catch (IOException e) {
            System.out.println("Đã xảy ra lỗi khi ghi file: " + e.getMessage());
        }
    }
}
```
-------------------------------------------------------------------------------------------
* Tùy thuộc vào kiểu dữ liệu của mảng, việc sử dụng constructor (từ khóa new) 
khi khởi tạo các phần tử cụ thể sẽ khác nhau:

- Mảng kiểu đối tượng (Reference types / Objects): Đúng, nếu bạn muốn tạo mới 
phần tử ngay lúc khởi tạo mảng, bạn phải dùng từ khóa new và gọi constructor. 
Bạn đang tạo ra các đối tượng thực sự trong bộ nhớ để xếp vào mảng.
Animal[] animals = {
    new Dog("Milu"), 
    new Cat("Tom")
};

- Truyền biến đã có sẵn vào mảng đối tượng: Nếu các đối tượng đã được khởi tạo 
từ trước, bạn chỉ cần đưa tên biến (tham chiếu) vào mảng mà không cần gọi lại 
constructor.
Dog d1 = new Dog("Milu");
Cat c1 = new Cat("Tom");
Animal[] animals = {d1, c1}; 

- Mảng kiểu nguyên thủy (Primitive types): Đối với các kiểu như int, double, 
char, boolean, bạn chỉ cần truyền trực tiếp giá trị (literal) vì chúng không 
phải là đối tượng. Không có constructor nào ở đây cả.
int[] numbers = {1, 2, 3, 4};
char[] vowels = {'a', 'e', 'i', 'o', 'u'};

- Ngoại lệ với kiểu String: Mặc dù String là một đối tượng, Java hỗ trợ gán 
chuỗi trực tiếp (String literal) mà không bắt buộc phải viết new String(...).
String[] names = {"An", "Bình", "Cường"};

-------------------------------------------------------------------------------------------
* Truyền một tham số vào hàm

1. Đối với Kiểu nguyên thủy (int, float, boolean...)

Bản chất: Hàm tạo ra một bản sao chứa giá trị thực tế của số hoặc chuỗi đó 

Kết quả: Biến gốc chắc chắn không bị thay đổi. 

2. Đối với Kiểu tham chiếu (Object, Array, List...) 

- Trường hợp sửa thuộc tính:

Bản chất: Hàm tạo ra một bản sao "địa chỉ bộ nhớ" của dữ liệu này. Do đó, cả bản sao 
trong hàm và biến gốc ngoài hàm đều dùng chung một chìa khóa mở chung một căn phòng dữ liệu.

Thao tác: Bạn can thiệp vào các thành phần bên trong (ví dụ: nguoi_dung.tuoi = 25, 
mang_so[0] = 99).

Kết quả: Đối tượng/Mảng gốc bị thay đổi, vì bạn đang trực tiếp sửa đổi dữ liệu bên trong
căn phòng chung đó.

- Trường hợp gán mới hoàn toàn:

Bản chất: Vẫn là copy địa chỉ bộ nhớ như trường hợp 2.

Thao tác: Bạn gán trực tiếp biến tham số thành một đối tượng hoặc mảng hoàn toàn mới 
(ví dụ: nguoi_dung = new User(), mang_so = [1, 2, 3]).

Kết quả: Đối tượng/Mảng gốc không bị thay đổi. Phép gán này chỉ làm bản sao trong hàm vứt 
bỏ địa chỉ cũ để trỏ sang một căn phòng mới tinh. Biến gốc bên ngoài vẫn giữ địa chỉ cũ 
và dữ liệu cũ của nó không hề bị ảnh hưởng.
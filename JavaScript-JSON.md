Cách đây khoảng 3 - 4 năm, khi đang học về lập trình Android, tôi đã bắt đầu được tiếp xúc với JSON. Gần đây, tôi mới biết nguồn gốc của nó lại liên quan đến JavaScript - khi tôi bắt đầu học ngôn ngữ này. Vậy JSON là gì? Nó có tác dụng gì ? Và cách sử dụng nó như thế nào? Sau đây, chúng ta sẽ cùng tìm hiểu.

## Tổng quan

JSON viết tắt bởi **JavaScript Object Notation**. Dịch nôm na thì nó là "Kí hiệu object trong JavaScript".

<pre class="lang:default decode:true">{
 "type": "laptop",
 "brand": "Sony",
 "operating system": "Windows 7",
 "graphic card": "NVIDIA"
}</pre>

Nếu bạn đã biết về [JavaScript Object](https://completejavascript.com/javascript-object-last-but-not-least/) thì bạn có thể thấy rằng ví dụ trên cũng chính là biểu diễn cho một Object trong JavaScript. Trong đó, gồm có hai thành phần:

*   keys: _type, brand, operating system, graphic card_
*   values: _laptop, Sony, Windows 7, NVIDIA _

## Áp dụng

JSON thường được dùng trong cơ sở dữ liệu NoSQL (ví dụ như MongoDB) và là một chuẩn giao tiếp trên web. Khi một client gửi request lên server thì server có thể gửi kết quả trả về dạng JSON (hoặc XML). Client bóc tách kết quả đó và dựa vào **key** để lấy ra thông tin cần thiết. Việc sử dụng JSON thay vì XML giúp giảm thời gian truy xuất dữ liệu và giảm dung lượng gói tin. Quay lại ví dụ trên, nếu tôi dùng XML để biểu diễn thì nó sẽ như sau:

<pre class="lang:default decode:true"><type> laptop </type>
<brand> Sony </brand>
<operatin_system> Windows 7 </operating_system>
<graphic_card> NVIDIA </graphic_card></pre>

Rõ ràng, XML phức tạp hơn JSON ở chỗ là XML cần phải có 2 thành phần **thẻ** **đóng** và **thẻ mở **để xác định một thuộc tính. Trong khi JSON thì chỉ cần 1 thành phần là **key**.

## So sánh với JavaScript Object

Mặc dù JSON rất giống JavaScript Object nhưng vẫn có một số giới hạn khác như:

*   **Key**: luôn luôn phải được đóng gói trong cặp dấu ngoặc kép, không phải ngoặc đơn, cũng không được phép là biến số (variable)
*   **Value**: Chỉ được phép là những dữ liệu cơ bản như [numbers](https://completejavascript.com/values-types-va-operators-trong-javascript-phan-1/), [strings, Boolean](https://completejavascript.com/values-types-va-operators-trong-javascript-phan-2/), [array](https://completejavascript.com/javascript-array-co-ban/), [object](https://completejavascript.com/javascript-object-last-but-not-least/), null, không được phép là [function](https://completejavascript.com/tim-hieu-function-javascript/), date, undefined hoặc là một biểu thức tính toán.

Vì vậy, tôi có thể gọi đây chính là phiên bản rút gọn của JavaScript Object.

## Cách sử dụng

JavaScript cung cấp sẵn cho chúng ta hai hàm số là: **JSON.stringify** và **JSON.parse:**

*   **JSON.stringify** dùng để convert một JavaScript Object thành JSON string.
*   **JSON.parse** dùng để convert string biểu diễn JSON thành JavaScript Object.

Hãy xem ví dụ sau:

<pre class="lang:default decode:true">var string = JSON.stringify({name: "X", born: 1990});
console.log(string);
// => {"name":"X","born":1990}

var obj = JSON.parse(string);
console.log(obj.name);
// => X
console.log(obj.born);
// => 1990</pre>

Điều đó đồng nghĩa với việc nếu bạn muốn chỉnh sửa JSON thì có thể convert nó thành Object để sửa đổi các thuộc tính, giá trị. Sau đó convert [JavaScript](https://completejavascript.com/category/javascript-co-ban/) Object đó ngược lại thành JSON.

## Kết luận

JSON là một thành phần quan trọng dùng để lưu trữ dữ liệu và là chuẩn giao tiếp giữa client và server. Hy vọng qua bài viết này bạn hiểu được JSON là gì và cách sử dụng nó. Vì chắc chắn là bạn sẽ phải sử dụng nó nhiều. Hẹn gặp lại bạn ở những [bài viết sau](https://completejavascript.com/lap-trinh-huong-doi-tuong-voi-javascript/) trong series [JavaScript cơ bản](https://completejavascript.com/category/javascript-co-ban/). Thân ái,

## Tham khảo

*   [http://eloquentjavascript.net/05_higher_order.html](http://eloquentjavascript.net/05_higher_order.html)

**Bản gốc:** [Blog Complete JavaScript](https://completejavascript.com/tim-hieu-ve-json-trong-javascript/)
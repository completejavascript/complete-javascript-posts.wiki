Cách đây khoảng 3 - 4 năm, khi đang học về lập trình Android, tôi đã bắt đầu được tiếp xúc với JSON. Gần đây, tôi mới biết nguồn gốc của nó lại liên quan đến JavaScript - khi tôi bắt đầu học ngôn ngữ này. Vậy JSON là gì? Nó có tác dụng gì ? Và cách sử dụng nó như thế nào? Sau đây, chúng ta sẽ cùng tìm hiểu.

## Tổng quan

JSON viết tắt bởi **JavaScript Object Notation**. Dịch nôm na thì nó là "Kí hiệu object trong JavaScript".

```js
{
 "type": "laptop",
 "brand": "Sony",
 "operating system": "Windows 7",
 "graphic card": "NVIDIA"
}
```

Nếu bạn đã biết về [JavaScript Object](https://completejavascript.com/javascript-object-last-but-not-least/) thì bạn có thể thấy rằng ví dụ trên cũng chính là biểu diễn cho một Object trong JavaScript. Trong đó, gồm có hai thành phần:

*   keys: _type, brand, operating system, graphic card_
*   values: _laptop, Sony, Windows 7, NVIDIA _

## Áp dụng

JSON thường được dùng trong cơ sở dữ liệu NoSQL (ví dụ như MongoDB) và là một chuẩn giao tiếp trên web. Khi một client gửi request lên server thì server có thể gửi kết quả trả về dạng JSON (hoặc XML). Client bóc tách kết quả đó và dựa vào **key** để lấy ra thông tin cần thiết. Việc sử dụng JSON thay vì XML giúp giảm thời gian truy xuất dữ liệu và giảm dung lượng gói tin. Quay lại ví dụ trên, nếu tôi dùng XML để biểu diễn thì nó sẽ như sau:

```js
<type> laptop </type>
<brand> Sony </brand>
<operatin_system> Windows 7 </operating_system>
<graphic_card> NVIDIA </graphic_card>
```

Rõ ràng, XML phức tạp hơn JSON ở chỗ là XML cần phải có 2 thành phần **thẻ** **đóng** và **thẻ mở**để xác định một thuộc tính. Trong khi JSON thì chỉ cần 1 thành phần là **key**.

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

```js
var string = JSON.stringify({name: "X", born: 1990});
console.log(string);
// => {"name":"X","born":1990}

var obj = JSON.parse(string);
console.log(obj.name);
// => X
console.log(obj.born);
// => 1990
```

Điều đó đồng nghĩa với việc nếu bạn muốn chỉnh sửa JSON thì có thể convert nó thành Object để sửa đổi các thuộc tính, giá trị. Sau đó convert [JavaScript](https://completejavascript.com/category/javascript-co-ban/) Object đó ngược lại thành JSON.

## Kết luận

JSON là một thành phần quan trọng dùng để lưu trữ dữ liệu và là chuẩn giao tiếp giữa client và server. Hy vọng qua bài viết này bạn hiểu được JSON là gì và cách sử dụng nó. Vì chắc chắn là bạn sẽ phải sử dụng nó nhiều. Hẹn gặp lại bạn ở những [bài viết sau](https://completejavascript.com/lap-trinh-huong-doi-tuong-voi-javascript/) trong series [JavaScript cơ bản](https://completejavascript.com/category/javascript-co-ban/). Thân ái,

## Tham khảo

*   [http://eloquentjavascript.net/05_higher_order.html](http://eloquentjavascript.net/05_higher_order.html)

**Bản gốc:** [Blog Complete JavaScript](https://completejavascript.com/tim-hieu-ve-json-trong-javascript/)

**Bài viết cùng chuyên mục:**
  * [Giới thiệu tổng quan về ngôn ngữ lập trình JavaScript](https://completejavascript.com/gioi-thieu-tong-quan-ve-ngon-ngu-lap-trinh-javascript/)
  * [Values, types và operators trong JavaScript – Phần 1](https://completejavascript.com/values-types-va-operators-trong-javascript-phan-1/)
  * [Values, types và operators trong JavaScript – Phần 2](https://completejavascript.com/values-types-va-operators-trong-javascript-phan-2/)
  * [Cấu trúc chương trình trong JavaScript](https://completejavascript.com/cau-truc-chuong-trinh-trong-javascript/)
  * [Tìm hiểu function JavaScript](https://completejavascript.com/tim-hieu-function-javascript/)
  * [Tìm hiểu JavaScript Closures](https://completejavascript.com/tim-hieu-javascript-closures/)
  * [JavaScript Array cơ bản](https://completejavascript.com/javascript-array-co-ban/)
  * [Array Sorting – vấn đề muôn thuở](https://completejavascript.com/array-sorting-van-de-muon-thuo/)
  * [JavaScript Object – last but not least](https://completejavascript.com/javascript-object-last-but-not-least/)
  * [JavaScript forEach là cái quái gì?](https://completejavascript.com/javascript-foreach-la-cai-quai-gi/)
  * [Phân biệt call, apply và bind trong JavaScript](https://completejavascript.com/phan-biet-call-apply-va-bind-trong-javascript/)
  * [Lập trình hướng đối tượng với JavaScript?](https://completejavascript.com/lap-trinh-huong-doi-tuong-voi-javascript/)
  * [Các khía cạnh lập trình hướng đối tượng trong JavaScript](https://completejavascript.com/cac-khia-canh-lap-trinh-huong-doi-tuong-trong-javascript/)
  * [Debug JavaScript – dễ hay khó?](https://completejavascript.com/debug-javascript-de-hay-kho/)
  * [Một số lỗi khi sử dụng Strict mode JavaScript](https://completejavascript.com/mot-so-loi-khi-su-dung-strict-mode-javascript/)
  * [Tìm hiểu Regular Expression JavaScript](https://completejavascript.com/tim-hieu-regular-expression-javascript/)
  * [Cơ bản về DOM JavaScript](https://completejavascript.com/co-ban-ve-dom-javascript/)
  * [Xử lý một số Event JavaScript cơ bản](https://completejavascript.com/xu-ly-mot-event-javascript-co-ban/)
  * [XMLHttpRequest – Tạo HTTP request đến server trong JavaScript](https://completejavascript.com/xmlhttprequest-tao-http-request-den-server-trong-javascript/)
Với mọi ngôn ngữ lập trình, debug là một hoạt động khó và mất nhiều thời gian nhất. Trong đó, debug [JavaScript](https://completejavascript.com/gioi-thieu-tong-quan-ve-ngon-ngu-lap-trinh-javascript/) là khó khăn hơn cả. Tại sao vậy? Chúng ta sẽ cùng nhau tìm hiểu sau đây.

## Khái niệm chung về bug và debug

Bug là lỗi của chương trình. Nhìn chung, chúng ta có 2 loại bug: lỗi **ngữ pháp** và lỗi **ngữ nghĩa**.

*   Lỗi ngữ pháp: nghĩa là bạn viết sai cú pháp, sai kiểu dữ liệu hay thậm chí là sai chính tả... Đối với những ngôn ngữ lập trình như C/C++ hay Java, bạn sẽ dễ dàng phát hiện và sửa lỗi này vì IDE và trình biên dịch sẽ chỉ ra vị trí lỗi để bạn sửa. Còn đối với JavaScript, bạn sẽ chỉ được thông báo lỗi khi chương trình chạy đến phần đó - vì JavaScript là ngôn ngữ kịch bản, không biên dịch.
*   Lỗi ngữ nghĩa: có thể hiểu là bạn sai về logic, thuật toán hay bị lỗi khi tương tác với hệ thống dẫn đến kết quả bị sai khác so với mong đợi. Lỗi này thì luôn luôn khó phát hiện và bạn sẽ phải kiểm tra lại thật kĩ từng phần trong code để tìm ra vị trí mắc lỗi.

Nếu như bug là lỗi thì debug hay debugging chính là quá trình tìm ra bug.

> Debugging khó gấp 2 lần việc bạn viết ra code. Nếu viết code thông minh quá mức, bạn sẽ không đủ thông minh để debug nó - Brian Kernighan và P.J. Plauger, <cite>The Elements of Programming Style.</cite>

## Strict mode trong JavaScript

Trong con mắt của nhiều lập trình viên, JavaScript là một thứ vô cùng lộn xộn. Lập trình [JavaScript](https://completejavascript.com/category/javascript-co-ban/) chẳng khác nào cực hình. Tuy nhiên, JavaScript có cung cấp cho lập trình viên chế độ "<span style="color: #ff0000;">use strict</span>". Bằng việc khai báo và sử dụng chế độ này, JavaScript sẽ trở nên chính xác và nghiêm ngặt hơn. Do đó, bạn sẽ không thể viết code bừa bãi trong chế độ này. Ví dụ 1: Không sử dụng strict mode

```js
var Infinity = 10;
delete Object.prototype;
```

Ví dụ 2: Sử dụng strict mode

```js
'use strict'
x = 10;
// Uncaught ReferenceError: x is not defined
var Infinity = 10;
// Uncaught TypeError: Cannot assign to read only property 'Infinity' of object '#<Window>'
delete Object.prototype;
// Uncaught TypeError: Cannot delete property 'prototype' of function Object() { [native code] }
```

Qua hai ví dụ trên, ta thấy rằng: khi sử dụng 'use strict', bạn sẽ không thể sử dụng [biến](https://completejavascript.com/values-types-va-operators-trong-javascript-phan-2/) mà không cần khai báo, không thể gán giá trị cho thuộc tính read-only, không thể delete thuộc tính [prototype](https://completejavascript.com/cac-khia-canh-lap-trinh-huong-doi-tuong-trong-javascript/) của đối tượng [object](https://completejavascript.com/javascript-object-last-but-not-least/). Và còn nhiều cái <span style="color: #ff0000;">**KHÔNG**</span> nữa. Vì vậy, tôi quyết định sẽ viết một bài chi tiết hơn về strict mode sau. Như vậy, việc sử dụng strict mode trong lập trình JavaScript sẽ làm giảm thiểu đáng kể những lỗi không mong muốn.

## Testing trước khi debug JavaScript

Khi mà việc sử dụng strict mode hay trình duyệt không thể giúp bạn tìm ra lỗi thì đây là lúc mà bạn cần phải testing - kiểm thử chương trình. Và để tránh phát sinh lỗi khi chương trình mở rộng ra, bạn nên kiểm tra kĩ mỗi khi viết thêm một module, hay một [function](https://completejavascript.com/tim-hieu-function-javascript/). Giả sử tôi có đoạn chương trình sau:

```js
function Vector(x, y) {
  this.x = x;
  this.y = y;
}
Vector.prototype.plus = function(other) {
  return new Vector(this.x + other.x, this.y + other.y);
};
```

Bây giờ tôi sẽ viết một đoạn chương trình khác để kiểm tra xem đối tượng Vector có hoạt động đúng như mong đợi hay không:

```js
function testVector() {
  var p1 = new Vector(10, 20);
  var p2 = new Vector(-10, 5);
  var p3 = p1.plus(p2);

  if (p1.x !== 10) return "fail: x property";
  if (p1.y !== 20) return "fail: y property";
  if (p2.x !== -10) return "fail: negative x property";
  if (p3.x !== 0) return "fail: x from plus";
  if (p3.y !== 25) return "fail: y from plus";
  return "everything ok";
}
console.log(testVector());
// => everything ok
```

Việc viết test như trên gọi là viết <span style="color: #ff0000;">**unit test**</span>. Tuy nhiên, thực tế chúng ta sẽ có những [framework](https://completejavascript.com/top-5-framework-javascript-moi-nhat-cho-phat-trien-web-va-app/) hỗ trợ viết unit test chuyên nghiệp hơn, nhanh gọn hơn.

## Debugging - Debug JavaScript

Một khi đã xác định được chương trình có bug, công việc tiếp theo là tìm ra vị trí gây ra bug và sửa nó. Ví dụ chương trình sau sẽ chuyển một số _n_, cơ số _base_ thành [string](https://completejavascript.com/values-types-va-operators-trong-javascript-phan-2/):

```js
function numberToString(n, base) {
  var result = "", sign = "";
  if (n < 0) {
    sign = "-";
    n = -n;
  }
  do {
    result = String(n % base) + result;
    n /= base;
  } while (n > 0);
  return sign + result;
}
console.log(numberToString(13, 10));
// => 1.5e-3231.3e-3221.3e-3211.3e-3201.3e-3191.3e-3181.3…
```

Rõ ràng là chương trình hoạt động không đúng mong đợi. Bây giờ ta sẽ phải tìm ra đoạn gây ra lỗi và sửa nó. Chiến lược hiệu quả trong trường hợp này là ta sẽ ghi ra log kết quả sau từng đoạn con của chương trình, để xem đoạn bắt đầu gây ra lỗi.

```js
function numberToString(n, base) {
  var result = "", sign = "";
  if (n < 0) {
    sign = "-";
    n = -n;
  }
  console.log("sign:", sign);
  console.log("n:", n);
  do {
    result = String(n % base) + result;
    console.log("result:", result);
    n /= base;
    console.log("n", n);
  } while (n > 0);
  return sign + result;
}
console.log(numberToString(13, 10));
```

Kết quả ta có log như sau:

```js
sign: 
n: 13
result: 3
n 1.3
result: 1.33
n 0.13
result: 0.131.33
...
```

Bạn đã thấy sự bất ổn chưa? Giá trị log thứ 3 cho thấy <span style="color: #ff0000;">n /= base => 1.3</span>. Trong khi giá trị mong đợi phải là 1\. À thì ra JavaScript khác với C/C++ và Java. Nếu như trong C/C++, Java, 13/10 = 1 thì trong JavaScript 13/10=1.3\. Do đó, ta phải sửa thành n = Math.floor(n/base). Chương trình sẽ hoạt động đúng.

```js
function numberToString(n, base) {
  var result = "", sign = "";
  if (n < 0) {
    sign = "-";
    n = -n;
  }
  do {
    result = String(n % base) + result;
    n = Math.floor(n/base);
  } while (n > 0);
  return sign + result;
}
console.log(numberToString(13, 10));
// => 13
```

Đó chính là một cách mà tôi thường làm khi debug JavaScript. Ngoài cách viết log, bạn cũng có thể set breakpoint giống như bạn debug trên IDE khi lập trình C/C++ hay Java. Đây cũng là một cách debug JavaScript khá hay mà tôi mới biết, nên chắc chắn sẽ thử cách này.

## Kết luận

Trên đây là một số cách giúp bạn debug JavaScript. Tôi có thể tóm tắt ngắn ngọn như sau:

*   Sử dụng strict mode giúp giảm thiểu những lỗi không mong muốn.
*   Testing - unit test giúp kiểm tra từng thành phần trong chương trình.
*   Debugging bằng cách ghi ra log hoặc set breakpoint giúp bạn xác định chính xác vị trí lỗi và sửa nó.

Hy vọng qua bài viết này bạn sẽ thấy rằng debug JavaScript không phải là một công việc quá khó khăn. Nó cũng chỉ giống như mọi ngôn ngữ lập trình khác thôi. Cuối cùng, xin chào và hẹn gặp lại ở [bài viết tiếp theo](https://completejavascript.com/mot-so-loi-khi-su-dung-strict-mode-javascript/) trong series [JavaScript cơ bản](https://completejavascript.com/category/javascript-co-ban/). Thân ái,

## Tham khảo

*   [http://eloquentjavascript.net/08_error.html](http://eloquentjavascript.net/08_error.html)
*   [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)

**Bản gốc:** [Blog Complete JavaScript](https://completejavascript.com/debug-javascript-de-hay-kho/)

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
  * [Tìm hiểu về JSON trong JavaScript](https://completejavascript.com/tim-hieu-ve-json-trong-javascript/)
  * [Lập trình hướng đối tượng với JavaScript?](https://completejavascript.com/lap-trinh-huong-doi-tuong-voi-javascript/)
  * [Các khía cạnh lập trình hướng đối tượng trong JavaScript](https://completejavascript.com/cac-khia-canh-lap-trinh-huong-doi-tuong-trong-javascript/)
  * [Một số lỗi khi sử dụng Strict mode JavaScript](https://completejavascript.com/mot-so-loi-khi-su-dung-strict-mode-javascript/)
  * [Tìm hiểu Regular Expression JavaScript](https://completejavascript.com/tim-hieu-regular-expression-javascript/)
  * [Cơ bản về DOM JavaScript](https://completejavascript.com/co-ban-ve-dom-javascript/)
  * [Xử lý một số Event JavaScript cơ bản](https://completejavascript.com/xu-ly-mot-event-javascript-co-ban/)
  * [XMLHttpRequest – Tạo HTTP request đến server trong JavaScript](https://completejavascript.com/xmlhttprequest-tao-http-request-den-server-trong-javascript/)
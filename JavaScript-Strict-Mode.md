Trong [bài viết trước](https://completejavascript.com/debug-javascript-de-hay-kho/), tôi có đề cập tới việc sử dụng Strict mode trong việc giảm thiểu những lỗi ngớ ngẩn của lập trình viên khi lập trình [JavaScript](https://completejavascript.com/category/javascript-co-ban/). Như đã hứa, tôi sẽ đưa ra một số lỗi phổ biến khi sử dụng chế độ này.

## 1\. Sử dụng biến không khai báo

Bình thường khi bạn đưa ra một biến mà không khai báo thì mặc định biến đó sẽ trở thành một thuộc tính của đối tượng global. Đối với browser thì đối tượng global đó chính là **window**.

```js
x = 10;
console.log(window.x);
// => 10
```

Ở chế độ strict mode, bạn sẽ bị lỗi _x chưa được định nghĩa_: **Uncaught ReferenceError: x is not defined**

```js
x = 10;
console.log(window.x);
// => Uncaught ReferenceError: x is not defined
```

## 2\. Gán giá trị cho biến global, thuộc tính chỉ đọc, thuộc tính getter

Ở chế độ bình thường, việc gán giá trị cho biến Global như Infinity, NaN,... hay những thuộc tính chỉ đọc,... sẽ không có thông báo lỗi. Mặc dù việc gán giá trị này là hoàn toàn sai và không có ý nghĩa.

```js
var undefined = 5;
console.log(undefined);
// => undefined

var NaN = 10;
console.log(NaN);
// => NaN

var Infinity = 11;
console.log(Infinity);
// => Infinity 

var obj = {};
Object.defineProperty(obj, 'x', {value: 42, writable: false});
obj.x = 9;
console.log(obj.x);
// => 42 

var obj = {get x(){return 15;}};
obj.x = 10;
console.log(obj.x);
// => 15

var fixed = {};
Object.preventExtensions(fixed);
fixed.x = 10;
console.log(fixed.x);
// => undefined
```

Khi ở strict mode, bạn chắc chắn sẽ nhận được lỗi như:

*   Uncaught TypeError: Cannot assign to read only property 'undefined' of object '#<Window>'
*   Uncaught TypeError: Cannot assign to read only property 'NaN' of object '#<Window>'
*   Uncaught TypeError: Cannot assign to read only property 'Infinity' of object '#<Window>'
*   Uncaught TypeError: Cannot assign to read only property 'x' of object '#<Object>'
*   Uncaught TypeError: Cannot set property x of #<Object> which has only a getter
*   Uncaught TypeError: Cannot add property x, object is not extensible

```js
var undefined = 5;
console.log(undefined);
// => Uncaught TypeError: Cannot assign to read only property 'undefined' of object '#<Window>'

var NaN = 10;
console.log(NaN);
// => Uncaught TypeError: Cannot assign to read only property 'NaN' of object '#<Window>'

var Infinity = 11;
console.log(Infinity);
// => Uncaught TypeError: Cannot assign to read only property 'Infinity' of object '#<Window>'

var obj = {};
Object.defineProperty(obj, 'x', {value: 42, writable: false});
obj.x = 9;
console.log(obj.x);
// => Uncaught TypeError: Cannot assign to read only property 'x' of object '#<Object>'

var obj = {get x(){return 15;}};
obj.x = 10;
console.log(obj.x);
// => Uncaught TypeError: Cannot set property x of #<Object> which has only a getter

var fixed = {};
Object.preventExtensions(fixed);
fixed.x = 10;
console.log(fixed.x);
// => Uncaught TypeError: Cannot add property x, object is not extensible
```

## 3\. Xoá thuộc tính của đối tượng Global

Bình thường, bạn sẽ không thể xoá thuộc tính của một đối tượng Global, mặc dù không có thông báo lỗi nào. Khi ở strict mode, bạn sẽ bị lỗi nếu cố gắng xoá một thuộc tính của đối tượng Global: Ví dụ: Uncaught TypeError: Cannot delete property 'prototype' of function Object() { [native code] }

```js
'use strict';
delete Object.prototype;
// Uncaught TypeError: Cannot delete property 'prototype' of function Object() { [native code] }
```

## 4\. Tên tham số trùng nhau ở khai báo hàm

Strict mode yêu cầu các tham số phải có tên khác nhau. Ngược lại thì bạn sẽ gặp lỗi: Uncaught SyntaxError: Duplicate parameter name not allowed in this context

```js
function sum(a, a, c){
  'use strict'
  return a + b + c;
}
// => Uncaught SyntaxError: Duplicate parameter name not allowed in this context
```

## 5\. Thêm thuộc tính cho những giá trị nguyên thuỷ

Như các bạn đã biết, giá trị nguyên thuỷ bao gồm: [number](https://completejavascript.com/values-types-va-operators-trong-javascript-phan-1/), [string, boolean.](https://completejavascript.com/values-types-va-operators-trong-javascript-phan-2/) Ngược lại, bạn sẽ bị lỗi như:

*   Uncaught TypeError: Cannot create property 'true' on boolean 'false'
*   Uncaught TypeError: Cannot create property 'sailing' on number '14'
*   Uncaught TypeError: Cannot create property 'you' on string 'with'

```js
'use strict';
false.true = false;
// => Uncaught TypeError: Cannot create property 'true' on boolean 'false'

(14).sailing = 'home';
// => Uncaught TypeError: Cannot create property 'sailing' on number '14'

'with'.you = 'far away';
// => Uncaught TypeError: Cannot create property 'you' on string 'with'
```

## 6\. Xoá một biến thông thường ở Strict mode

Strict mode cấm bạn xoá tên biến. Ngược lại, bạn sẽ bị lỗi là: Uncaught SyntaxError: Delete of an unqualified identifier in strict mode.

```js
'use strict';

var x = 10;
delete x;
// => Uncaught SyntaxError: Delete of an unqualified identifier in strict mode.
```

## 7\. Đặt tên biến trùng với từ dự trữ

Ngoài từ khoá, [JavaScript](https://completejavascript.com/gioi-thieu-tong-quan-ve-ngon-ngu-lap-trinh-javascript/) quy định danh sách những từ dự trữ - những từ sẽ được sử dụng làm từ khoá ở những phiên bản tiếp theo, như: implements, interface, let, package, private, protected, public, static, và yield. Do đó, strict mode nghiêm cấm bạn đặt tên biến số trùng với những từ này. Nếu bạn đặt tên biến trùng với từ dự trữ thì bạn sẽ bị lỗi như sau: <span class="console-message-text">Uncaught <span class="object-value-error source-code">SyntaxError: Unexpected strict mode reserved word</span></span>

```js
'use strict';
var implements = 10;
<span class="console-message-text">// => Uncaught <span class="object-value-error source-code">SyntaxError: Unexpected strict mode reserved word</span></span> 
```

## Kết luận

Trên đây là một số lỗi thường gặp phải khi bạn sử dụng JavaScript ở strict mode. Nói vậy, không có nghĩa là tôi khuyên bạn tránh sử dụng strict mode. Ngược lại, chế độ này giúp bạn dễ dàng [phát hiện lỗi](https://completejavascript.com/debug-javascript-de-hay-kho/). Và đây là sự đảm bảo cho code bạn không bị xung đột với những phiên bản JavaScript mới hơn sau này. Bài viết này sẽ dừng lại ở đây. Xin chào và hẹn gặp lại bạn ở [bài viết tiếp theo](https://completejavascript.com/tim-hieu-regular-expression-javascript/) trong series [JavaScript cơ bản](https://completejavascript.com/category/javascript-co-ban/).

## Tham khảo

*   [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)

**Bản gốc:** [Blog Complete JavaScript](https://completejavascript.com/mot-so-loi-khi-su-dung-strict-mode-javascript/)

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
  * [Debug JavaScript – dễ hay khó?](https://completejavascript.com/debug-javascript-de-hay-kho/)
  * [Tìm hiểu Regular Expression JavaScript](https://completejavascript.com/tim-hieu-regular-expression-javascript/)
  * [Cơ bản về DOM JavaScript](https://completejavascript.com/co-ban-ve-dom-javascript/)
  * [Xử lý một số Event JavaScript cơ bản](https://completejavascript.com/xu-ly-mot-event-javascript-co-ban/)
  * [XMLHttpRequest – Tạo HTTP request đến server trong JavaScript](https://completejavascript.com/xmlhttprequest-tao-http-request-den-server-trong-javascript/)
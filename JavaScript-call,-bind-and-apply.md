Gần đây, tôi có đọc được cách sử dụng ba hàm **call**, **apply** và **bind** trong JavaScript. Đọc xong thấy khó hiểu quá nên tôi quyết định viết một bài so sánh về ba hàm này, cũng như là cách sử dụng chúng.

## Prototype của function

Đúng vậy, ba hàm **call**, **apply** và **bind** là các [prototype](https://completejavascript.com/cac-khia-canh-lap-trinh-huong-doi-tuong-trong-javascript/) của [Function](https://completejavascript.com/tim-hieu-function-javascript/). Nên chỉ có Function mới có thể gọi được 3 hàm này. Sở dĩ, một Function có thể gọi function khác vì trong JavaScript, Function cũng là một loại [Object](https://completejavascript.com/javascript-object-last-but-not-least/), mà đã là Object thì sẽ có prototype, hay nói cách khác là gọi được phương thức của nó. Bạn có thể tham khảo về 3 hàm **call**, **apply** và **bind** tại: [Function.prototype.call()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call),  [Function.prototype.apply()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)  và [Function.prototype.bind()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind).

## Tóm tắt nội dung của 3 hàm số

Bạn có thể nhớ nội dung của **call**, **apply** và **bind** một cách ngắn gọn như sau:

### **call**

Gọi hàm và cho phép bạn truyền vào một object và các đối số phân cách nhau bởi dấu phẩy (**C**omma)

```js
function.call(thisArg, arg1, arg2, ...)
```

### **apply**

Gọi hàm và cho phép bạn truyền vào một object và các đối số thông qua mảng (**A**rray)

```js
fun.apply(thisArg, [argsArray])
```

### **bind**

Trả về một hàm số mới, cho phép bạn truyền vào một object và các đối số phân cách nhau bởi dấu phẩy.

```js
var newFunction = fun.bind(thisArg[, arg1[, arg2[, ...]]])
```

## So sánh call, apply và bind thông qua ví dụ

### Hàm call

```js
var person1 = {firstName: 'Jon', lastName: 'Kuperman'};
var person2 = {firstName: 'Kelly', lastName: 'King'};

function say(greeting1, greeting2) {
 console.log(greeting1 + ',' + greeting2 + ' ' + this.firstName + ' ' + this.lastName);
}

say.call(person1, 'Hello', 'Good morning'); // => Hello,Good morning Jon Kuperman
say.call(person2, 'Hello', 'Good morning'); // => Hello,Good morning Kelly King
```

### Hàm apply

```js
var person1 = {firstName: 'Jon', lastName: 'Kuperman'};
var person2 = {firstName: 'Kelly', lastName: 'King'};

function say(greeting0, greeting1) {
 console.log(greeting0 + ',' + greeting1 + ' ' + this.firstName + ' ' + this.lastName);
}

say.apply(person1, ['Hello', 'Good moring']); // => Hello,Good moring Jon Kuperman
say.apply(person2, ['Hello', 'Good moring']); // => Hello,Good moring Kelly King
```

### Hàm bind

```js
var person1 = {firstName: 'Jon', lastName: 'Kuperman'};
var person2 = {firstName: 'Kelly', lastName: 'King'};

function say(greeting0, greeting1) {
 console.log(greeting0 + ',' + greeting1 + ' ' + this.firstName + ' ' + this.lastName);
}

var sayHelloJon = say.bind(person1, 'Hello', 'Good morning');
var sayHelloKelly = say.bind(person2, 'Hello', 'Good morning');

sayHelloJon(); // => Hello,Good morning Jon Kuperman
sayHelloKelly(); // => Hello,Good morning Kelly King
```

## Kết luận

*   Nhìn chung, hàm **call** và **apply** là gần giống nhau. Chúng đều gọi hàm trực tiếp. Chỉ khác ở cách truyền tham số vào (với **c**all thì đối số phân cách bởi dấu phẩy **c**omma và với **a**pply thì đối số cho bởi mảng **a**rray)
*   Hàm **bind** thì hơi khác hơn một chút. Hàm này không gọi hàm trực tiếp mà nó sẽ trả về một hàm mới. Và bạn có thể sử dụng hàm số mới này sau. Về cách truyền tham số vào thì nó giống với hàm **call**.

Trên đây là một số sự khác nhau giữa **call**, **apply** và **bind** trong [JavaScript](https://completejavascript.com/category/javascript-co-ban/). Tôi nghĩ đến đây là đã đủ để bạn thấy được sự khác nhau giữa chúng và cách sử dụng chúng như thế nào. Xin chào và hẹn gặp lại ở [bài viết tiếp theo](https://completejavascript.com/tim-hieu-ve-json-trong-javascript/) trong series [JavaScript cơ bản](https://completejavascript.com/category/javascript-co-ban/). Thân ái,

## Tham khảo

*   [https://codeplanet.io/javascript-apply-vs-call-vs-bind/](https://codeplanet.io/javascript-apply-vs-call-vs-bind/)
*   [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/apply)
*   [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call)
*   [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)
*   [http://eloquentjavascript.net/05_higher_order.html](http://eloquentjavascript.net/05_higher_order.html)

**Bản gốc:** [Blog Complete JavaScript](https://completejavascript.com/phan-biet-call-apply-va-bind-trong-javascript/)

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
  * [Tìm hiểu về JSON trong JavaScript](https://completejavascript.com/tim-hieu-ve-json-trong-javascript/)
  * [Lập trình hướng đối tượng với JavaScript?](https://completejavascript.com/lap-trinh-huong-doi-tuong-voi-javascript/)
  * [Các khía cạnh lập trình hướng đối tượng trong JavaScript](https://completejavascript.com/cac-khia-canh-lap-trinh-huong-doi-tuong-trong-javascript/)
  * [Debug JavaScript – dễ hay khó?](https://completejavascript.com/debug-javascript-de-hay-kho/)
  * [Một số lỗi khi sử dụng Strict mode JavaScript](https://completejavascript.com/mot-so-loi-khi-su-dung-strict-mode-javascript/)
  * [Tìm hiểu Regular Expression JavaScript](https://completejavascript.com/tim-hieu-regular-expression-javascript/)
  * [Cơ bản về DOM JavaScript](https://completejavascript.com/co-ban-ve-dom-javascript/)
  * [Xử lý một số Event JavaScript cơ bản](https://completejavascript.com/xu-ly-mot-event-javascript-co-ban/)
  * [XMLHttpRequest – Tạo HTTP request đến server trong JavaScript](https://completejavascript.com/xmlhttprequest-tao-http-request-den-server-trong-javascript/)
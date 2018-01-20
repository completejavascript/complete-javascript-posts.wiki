Trong <a href="https://completejavascript.com/values-types-va-operators-trong-javascript-phan-1/">bài viết trước</a>, tôi đã giới thiệu với các bạn cơ bản về giá trị (values) và kiểu dữ liệu (numbers). Hôm nay, tôi sẽ tiếp tục giới thiệu về hai kiểu dữ liệu cơ bản khác đó là <strong>strings</strong> và <strong>Booleans</strong>, cùng với một số toán tử (<strong>operators</strong>) phổ biến.
<h3>Strings</h3>
Strings là giá trị dùng để biểu diễn text (văn bản, đoạn văn bản). Strings bao gồm chữ cái (letters), số (numbers), kí tự (symbols), dấu câu (punctuation) và thậm chí là biểu tượng hình ảnh (emoji).

Có thể nói, strings là một kiểu dữ liệu khá phổ biến. Những thứ bạn đang đọc ở đây chính là strings.

Trong <a href="https://completejavascript.com/category/javascript-co-ban/">JavaScript</a>, để biểu diễn strings, bạn có thể đặt chúng trong cặp dấu ngoặc đơn <em>' ' </em>hay trong cặp dấu ngoặc kép <em>" "</em>.

Ví dụ:
<ul>
 	<li>"JavaScript is powerful !!! 👍 😀"</li>
 	<li>'I love JavaScript ❤️ - 05-2017'</li>
</ul>
Đọc đến đây, có thể có bạn sẽ tò mò rằng: <em>nếu tôi muốn đặt dấu " " vào trong string thì sao?</em> Hãy xem ví dụ sau:
<pre class="lang:default decode:true">var str = "Just say "thank you" more";
console.log(str); // =&gt; Uncaught SyntaxError: Unexpected identifier</pre>
Đúng vậy, bạn sẽ nhận được thông báo lỗi như trên nếu như bạn khai báo string kiểu này. Theo như định nghĩa, string phải được đặt trong cặp dấu ngoặc đơn hay ngoặc kép. Do đó, vế phải của phép gán trên chứa 2 string là "Just say " và " more". Còn từ <em>thank you</em> thì đứng bơ vơ nên lỗi là đúng rồi.

Để hiển thị dấu <em>" "</em> nói riêng và các kí tự đặc biệt nói chung trong string, chúng ta có 2 cách:
<ul>
 	<li>Sử dụng dấu backslash (\)</li>
 	<li>Sử dụng kết hợp dấu ngoặc kép và dấu ngoặc đơn.</li>
</ul>
<h4>Chèn một số kí tự đặc biệt sử dụng backslash (\)</h4>
<ul>
 	<li>\' =&gt; '</li>
 	<li>\" =&gt; "</li>
 	<li>\\ =&gt; \</li>
 	<li>\b =&gt; backspace</li>
 	<li>\t =&gt; dấu tab theo chiều ngang</li>
 	<li>\n =&gt; xuống dòng mới</li>
</ul>
Ví dụ:
<pre class="lang:default decode:true">var x = 'It\'s six o\'clock now.';
console.log(x); // =&gt; It's six o'clock now.
var y = "Call me \"JavaScripter\"";
console.log(y); // =&gt; Call me "JavaScripter"
var z = 'It\'s a backslash \\';
console.log(z); // =&gt; It's a backslash \
var z = 'Monday\tTuesday';
console.log(z); // =&gt; Monday    Tuesday
var w = 'January\nFebruary';
console.log(w); 
// =&gt; January
//    February</pre>
Đây chỉ là những kí tự đặc biệt hay sử dụng. Còn nhiều kí tự đặc biệt khác nữa, bạn có thể tự tìm hiểu thêm.
<h4>Sử dụng dấu ngoặc kép kết hợp dấu ngoặc đơn</h4>
Trong ví dụ trên:
<pre class="lang:default decode:true">var x = 'It\'s six o\'clock now.'</pre>
Thay vì sử dụng backslash để chèn kí tự <em>'</em> vào trong string, tôi có thể thay thế cặp dấu ngoặc đơn ở ngoài cùng bằng cặp dấu ngoặc kép.
<pre class="lang:default decode:true">var x = "It's six o'clock now.";
console.log(x); =&gt; It's six o'clock now.</pre>
Tư tưởng ở đây là: <em>nếu bạn muốn chèn kí tự ' trong string thì dùng cặp dấu ngoặc kép để đóng, mở string. Ngược lại, nếu bạn muốn chèn kí tự " vào trong string thì dùng cặp dấu ngoặc đơn để đóng, mở string.</em>
<pre class="lang:default decode:true">var y = 'Call me "JavaScripter"';
console.log(y); // =&gt; Call me "JavaScripter"</pre>
Rõ ràng, việc sử dụng kết hợp dấu ngoặc đơn và ngoặc kép giúp cho việc viết string được ngắn gọn hơn và dễ theo dõi hơn.

Sự linh động này trong việc biểu diễn string là rất đặc biệt trong JavaScript mà C/C++ hay Java không có. Một lần nữa, JavaScript lại tỏ ra khá hiệu quả trong vai trò <a href="https://completejavascript.com/gioi-thieu-tong-quan-ve-ngon-ngu-lap-trinh-javascript/">nâng cao hiệu suất làm việc</a> của lập trình viên.
<h4>Biểu diễn string dài</h4>
Khi lập trình nói chung và lập trình JavaScript nói riêng, để code dễ đọc và dễ theo dõi hơn thì mỗi dòng code chỉ nên dài tối đa 80 kí tự. Vậy nếu string của tôi quá dài ( &gt; 80 kí tự) thì làm sao tôi có thể biểu diễn được tối đa 80 kí tự trên một dòng?

Có hai cách để giải quyết vấn đề này.
<ul>
 	<li>Ghép nối string dùng toán tử <em>+</em>:</li>
 	<li>Sử dụng dấu backslash \: (một vài trình duyệt không hỗ trợ kiểu này)</li>
</ul>
Ví dụ:
<pre class="lang:default decode:true">var x = 'Both single and double quotes can be used to mark strings as 
long as the quotes at the start and the end of the string match.';
console.log(x); // =&gt; Uncaught SyntaxError: Invalid or unexpected token

var y = 'Both single and double quotes can be used to mark strings as' +
'long as the quotes at the start and the end of the string match.';
console.log(y); // OK

var z = 'Both single and double quotes can be used to mark strings as \
long as the quotes at the start and the end of the string match.';
console.log(z) // OK</pre>
Với riêng bản thân, tôi hay sử dụng toán tử + để ghép nối string thay vì sử dụng dấu backslash (\). Cái này là tuỳ thuộc vào sở thích của bạn. Bạn có thể tuỳ ý chọn một trong hai cách.
<h4>Thuộc tính (properties) và phương thức (methods) của strings</h4>
Strings có sẵn một số thuộc tính và phương phức. Qua đó, lập trình viên có thể dễ dàng sử dụng strings một cách hiệu quả.

Thuộc tính <strong>length </strong>dùng để xác định độ dài của string.
<pre class="lang:default decode:true">var x = 'Just for laugh';
console.log(x.length); // =&gt; 14</pre>
Các phương thức của strings bao gồm:
<ul>
 	<li><strong>toLowerCase()</strong>: trả về string mới với tất cả các kí viết thường (số, kí tự không có tác dụng)</li>
 	<li><strong>toUpperCase()</strong>: trả về string mới với tất cả các kí tự viết hoa (số, kí tự không có tác dụng)</li>
 	<li><strong>trim()</strong>: trả về một string mới với tất cả dấu cách ở đầu và cuối bị bỏ đi.</li>
 	<li><strong>concat(str1, str2, str3,...)</strong>: trả về string mới bằng cách lấy string ban đầu ghép với <strong>str1, str2, str3,... </strong>Tương tự như việc sử dụng toán tử +.</li>
 	<li><strong>indexOf(str, [start])</strong>: trả về vị trí của <em>str</em> xuất hiện đầu tiên trong string ban đầu, bắt đầu từ vị trí <em>start</em>. Nếu không tìm thấy thì trả về -1.</li>
 	<li><strong>lastIndexOf(str, [end])</strong>: trả về vị trí của str xuất hiện cuối cùng trong string ban đầu, kết thúc tại vị trí <i>end</i>. Nếu không tìm thấy thì trả về -1.</li>
 	<li><strong>search()</strong>: tương tự như <strong>indexOf() (</strong>tuy nhiên <strong>search()</strong> mạnh mẽ hơn vì nó hỗ trợ Regular Expression, tôi sẽ nói về phần này sau).</li>
 	<li><strong>slice(start, [end])</strong>: trả về string mới là một phần của string ban đầu tính từ vị trí <strong>start</strong> đến <strong>end </strong>(chú ý ở đây là string được cắt tính từ vị trí &gt;= start và &lt; end). Trong đó, <strong>start</strong> và <strong>end</strong> có thể là những số nguyên âm. Khi đó, vị trí được tính từ cuối string. Trường hợp bạn không sử dụng tham số <strong>end</strong> thì mặc định là cắt string đến cuối dãy.</li>
 	<li><strong>substring(start, [end])</strong>: tương tự như <strong>slice()</strong>, nhưng các hệ số không thể là số nguyên âm.</li>
 	<li><strong>substr(start, [length])</strong>: tương tự như <strong>slice()</strong>, tuy nhiên tham số <b>length</b> sẽ là độ dài của string mới.</li>
 	<li><strong>replace(oldString, newString)</strong>: tạo ra string mới bằng cách lấy string ban đầu và thay thế <strong>oldString</strong> bằng <strong>newString</strong>. Mặc định, phương thức này sẽ chỉ thay thế một string đầu tiên. Để thay thế tất cả các string trùng khớp, bạn phải sử dụng Regular Expression (tôi sẽ nói ở các phần sau).</li>
 	<li><strong>charAt(index)</strong>: trả về kí tự tại vị trí <strong>index</strong></li>
 	<li><strong>charCodeAt(index)</strong>: trả về mã Unicode của kí tự tại vị trí <strong>index</strong>.</li>
</ul>
Ví dụ:
<pre class="lang:default decode:true">var x = 'JavaScript is a Object-Based Languague.';
console.log(x.toUpperCase()); // =&gt; JAVASCRIPT IS A OBJECT-BASED LANGUAGUE.
console.log(x.toLowerCase()); // =&gt; javascript is a object-based languague.

var y = '  TrumpScript   '; 
console.log(y.length);        // =&gt; 16
console.log(y.trim().length); // =&gt; 11 : độ dài giảm bớt do bớt đi các kí tự cách phía trước và sau

var t1 = 'Hello';
var t2 = 'World';
var t3 = '!';
console.log(t1.concat(' ', t2, t3)); // =&gt; Hello World!

var z = "We don't talk anymore, we don't love anymore";
console.log(z.indexOf("don't", 1));      // =&gt; 3
console.log(z.indexOf("don't", 22));     // =&gt; 26
console.log(z.indexOf("hehe"));          // =&gt; -1

console.log(z.lastIndexOf("don't", 10)); // =&gt; 3
console.log(z.lastIndexOf("don't", 25)); // =&gt; 3
console.log(z.indexOf("hihi"));          // =&gt; -1
console.log(z.search('anymore'));        // =&gt; 14

console.log(z.slice(9, 13));    // =&gt; talk
console.log(z.slice(9));        // =&gt; talk anymore, we don't love anymore
console.log(z.slice(-12, -8));  // =&gt; love
console.log(z.slice(-12));      // =&gt; love anymore

console.log(z.substring(4, 9)); // =&gt; on't 
console.log(z.substring(4));    // =&gt; on't talk anymore, we don't love anymore

console.log(z.substr(14, 4));   // =&gt; anym
console.log(z.substr(14));      // =&gt; anymore, we don't love anymore

console.log(z.replace('love', 'hate')); // =&gt; We don't talk anymore, we don't hate anymore

console.log(z.charAt(10));     // =&gt; a
console.log(z.charCodeAt(10)); // =&gt; 97</pre>
Trên đây là một số ví dụ cơ bản về các phương thức với strings. Để hiểu rõ và nhớ những phương thức này lâu hơn thì bạn nên <a href="https://completejavascript.com/sau-meo-don-gian-giup-hoc-lap-trinh-javascript-nhanh-hon/">thực hành nhiều hơn</a> và thử các trường hợp có thể để hiểu rõ hoạt động của chúng.
<h3>Booleans</h3>
Tiếp theo là một kiểu dữ liệu cơ bản và cũng khá phổ biến. Đó là <strong>Boolean</strong>. Kiểu dữ liệu Boolean chỉ bao gồm hai giá trị là <strong>true</strong> và <strong>false</strong>.

Boolean thường được sử dụng để lưu các trạng thái <em>on</em> hay <em>off</em>, <em>yes</em> hay <em>no</em>,<em>...</em> Bạn sẽ gặp kiểu dữ này nhiều trong phần điều kiện rẽ nhánh (ở các phần sau).
<pre class="lang:default decode:true">var Friday = true;
console.log(Friday); // =&gt; true;
</pre>
<h4>Một số cách để sinh ra booleans</h4>
<h5>So sánh (Comparisons)</h5>
Các loại so sánh bao gồm: <em>&gt;, &lt;, &gt;=, &lt;=, ==, ===, </em>!=, !==. Và ta có thể áp dụng việc so sánh cho numbers, strings, booleans...
<pre class="lang:default decode:true">console.log(6 &gt; 4);    	          // =&gt; true
console.log(6 &lt; 3);               // =&gt; false
console.log(6 == 6);              // =&gt; true
console.log(8 &gt;= 6);              // =&gt; true
console.log('hello' &gt;= 'hehe');   // =&gt; true
console.log('mama' == 'papa');    // =&gt; false
console.log('olala' === 'olala'); // =&gt; true
console.log('aaa' != 'aaa');      // =&gt; false
console.log(true == true);        // =&gt; true
console.log(NaN == NaN);          // =&gt; false</pre>
<h5>Sử dụng toán tử logic (Logical Operators)</h5>
Trong JavaScript có 3 toán tử logic là: <em>and</em> (&amp;&amp;), <em>or</em> (||), <em>not</em> (!).
<pre class="lang:default decode:true ">console.log(true &amp;&amp; true);   // =&gt; true
console.log(false &amp;&amp; true);  // =&gt; false

console.log(true || false);  // =&gt; true
console.log(false || false); // =&gt; false

console.log(!true);          // =&gt; false
console.log(!false);         // =&gt; true</pre>
Theo tôi, Booleans là một kiểu dữ liệu đơn giản nhất. Tuy nhiên, tầm quan trọng của nó thì không ít. Bạn sẽ tiếp tục thấy kiểu dữ liệu này ở trong các bài viết tiếp theo.
<h2>Operators</h2>
Một thành phần quan trọng tiếp theo là toán tử (<strong>operators</strong>). Thực ra bạn đã nhìn thấy nó nhiều ở các ví dụ phía trên. Phần này sẽ nói rõ hơn về toán tử.

<em>Toán tử là kí tự được sử dụng giữa các giá trị để thực hiện một hành động (cái này là do tôi tự định nghĩa).</em>

Có rất nhiều loại toán tử. Sau đây, tôi sẽ tập trung vào một số loại toán tử phổ biến nhất.
<h3>Toán tử số học (Arithmetic Operators)</h3>
Toán tử số học thực hiện các phép tính số học như: cộng (+), trừ (-), nhân (*), chia (/), chia dư (%) và được áp dụng đối với numbers. Phần này hoàn toàn giống như kiến thức số học mà bạn đã học nên tôi sẽ không giải thích gì thêm.
<pre class="lang:default decode:true">console.log(3 + 5);    // =&gt; 8
console.log(6 - 10.5); // =&gt; -4.5
console.log(4 * 3);    // =&gt; 12
console.log(10 / 3);   // =&gt; 3.3333333333333335
console.log(10 % 4);   // =&gt; 2</pre>
Về độ ưu tiên, bạn chỉ cần nhớ câu <em>nhân chia trước, cộng trừ sau</em>. Nghĩa là phép nhân, phép chia, phép chia dư có cùng độ ưu tiên (I). Phép cộng, trừ có cùng độ ưu tiên (II). Độ ưu tiên của nhóm (I) lớn hơn độ ưu tiên của (II).

Và cái nào có độ ưu tiên lớn hơn thì sẽ được thực hiện trước. Trong trường hợp các toán tử có cùng độ ưu tiên thì sẽ được thực hiện từ trái sang phải. (Khi viết đến đây, tôi chợt nghĩ là không biết mấy nước mà chúng nó viết chữ từ phải sang trái thì sao nhỉ? Chắc là chúng nó cũng tính toán từ phải sang trái luôn. ???)
<pre class="lang:default decode:true">console.log(1 + 2 * 3 - 8 / 4 + 5 % 3); // =&gt; 7
console.log(3 + 4 - 8 - 2 + 6); // =&gt; 3</pre>
<h3>Toán tử ghép nối (Concatenation Operators)</h3>
Toán tử ghép nối (+) chỉ được dùng với strings. Nó dùng để ghép nối 2 strings với nhau.
<pre class="lang:default decode:true">console.log("I" + " " + "love " + 'you'); // =&gt; I love you</pre>
<h3>Toán tử logic (Logical Operators)</h3>
Ở phần trên, tôi đã nhắc tới toán tử logic trong việc tạo ra giá trị <strong>Booleans</strong>. Toán tử logic bao gồm: <em>and</em> (&amp;&amp;), <em>or</em> (||), <em>not</em> (!).
<h3>Toán tử so sánh (Comparison operators)</h3>
Tương tự, toán tử so sánh bao gồm: <em>&gt;, &lt;, &gt;=, &lt;=, ==, ===, </em>!=, !==.
<h3>Toán tử nhóm (Grouping operator)</h3>
Trước khi bàn về toán tử này, tôi muốn các bạn chú ý rằng: các nhóm toán tử trên có độ ưu tiên khác nhau. Nhìn chung, toán tử số học có độ ưu tiên cao nhất, sau đó là toán tử so sánh, và cuối cùng là toán tử logics.

Đối với những biểu thức đơn giản, bạn có thể dễ dàng sử dụng chúng mà không sợ nhầm lẫn gì cả. Tuy nhiên, đối với những phép tính phức tạp, có thể bạn sẽ bị nhầm lẫn trong thứ tự thực hiện các phép toán. Dẫn đến bạn bị sai kết quả.

Để tránh rắc rối này, bạn nên sử dụng toán tử nhóm (). Nghĩa là những thành phần nằm trong cặp dấu ngoặc đơn này sẽ được thực hiện trước.
<pre class="lang:default decode:true">console.log((3 + 4) * 2 - 2); // =&gt; = 7 * 2 - 2 = 12</pre>
<strong>Toán tử gán (Assignement operator)</strong>

Tiếng anh hay nói là "last but not least" hay "last but certainly not least". Tức là <em>cuối cùng nhưng không kém phần quan trọng</em>. Toán tử gán được sử dụng khi bạn muốn gán dữ liệu cho một biến.
<pre class="lang:default decode:true ">var x = 10;
var y = "string";</pre>
Trên đây là những kiến thức cơ bản về strings, booleans và operators. Thực tế, để đào sâu vào từng thành phần thì còn rất nhiều thứ. Nhưng nếu nói hết ở đây thì sau này còn gì để mà nói nữa. Do đó, hy vọng các bạn sẽ tiếp tục theo dõi các <a href="https://completejavascript.com/cau-truc-chuong-trinh-trong-javascript/">bài sau</a> trong series <a href="https://completejavascript.com/category/javascript-co-ban/">JavaScript cơ bản</a>.

Thân ái,
<h2>Tham khảo</h2>
<ul>
 	<li><a href="http://eloquentjavascript.net/01_values.html">http://eloquentjavascript.net/01_values.html</a></li>
 	<li><a href="https://www.javascript.com/learn/javascript/">https://www.javascript.com/learn/javascript/</a></li>
 	<li><a href="https://www.w3schools.com/js/">https://www.w3schools.com/js/</a></li>
</ul>

**Bản gốc:** [Blog Complete JavaScript](https://completejavascript.com/values-types-va-operators-trong-javascript-phan-2/)

**Bài viết cùng chuyên mục:**
  * [Giới thiệu tổng quan về ngôn ngữ lập trình JavaScript](https://completejavascript.com/gioi-thieu-tong-quan-ve-ngon-ngu-lap-trinh-javascript/)
  * [Values, types và operators trong JavaScript – Phần 1](https://completejavascript.com/values-types-va-operators-trong-javascript-phan-1/)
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
  * [Một số lỗi khi sử dụng Strict mode JavaScript](https://completejavascript.com/mot-so-loi-khi-su-dung-strict-mode-javascript/)
  * [Tìm hiểu Regular Expression JavaScript](https://completejavascript.com/tim-hieu-regular-expression-javascript/)
  * [Cơ bản về DOM JavaScript](https://completejavascript.com/co-ban-ve-dom-javascript/)
  * [Xử lý một số Event JavaScript cơ bản](https://completejavascript.com/xu-ly-mot-event-javascript-co-ban/)
  * [XMLHttpRequest – Tạo HTTP request đến server trong JavaScript](https://completejavascript.com/xmlhttprequest-tao-http-request-den-server-trong-javascript/)
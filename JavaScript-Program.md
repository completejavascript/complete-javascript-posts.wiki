Trong các <a href="https://completejavascript.com/values-types-va-operators-trong-javascript-phan-2/">bài viết trước</a>, tôi đã giới thiệu với các bạn những thành phần cơ bản của JavaScript (<a href="https://completejavascript.com/values-types-va-operators-trong-javascript-phan-1/">values</a>, types và operators). Nhưng đây mới chỉ là những nguyên liệu thô. Vậy làm thế nào để kết hợp những thành phần này thành một chương trình hoàn chỉnh. Để giải quyết vấn đề này, chúng ta sẽ cùng tìm hiểu về cấu trúc chương trình trong JavaScript.
<h2>Biểu thức (expressions)</h2>
Theo wikipedia: <em><a href="https://en.wikipedia.org/wiki/Expression">Expression</a> (computer science), an instruction to execute something that will return a value</em>. Tạm dịch như sau: <em>biểu thức là một chỉ dẫn để thực hiện một vài công việc và trả về một giá trị</em>.

Do đó, mỗi giá trị được viết trực tiếp (66, 'hello', true, NaN,...) là một biểu thức (<strong>expression</strong>). Hay việc kết hợp những giá trị với toán tử (1 + 5, 'I' + ' love' + ' you', !false, ...) cũng là những biểu thức.

Biểu thức có thể đơn giản là những phép cộng, trừ,... Hoặc có thể là những công thức toán học, vật lý,... phức tạp. Và trong một biểu thức có thể chứa nhiều biểu thức con.
<h2>Câu lệnh (statements)</h2>
Một biểu thức hoàn chỉnh (tương ứng với một câu) được gọi là một câu lệnh (<strong>statement</strong>). Chương trình thực chất là tập hợp của những câu lệnh.

Trong hầu hết các ngôn ngữ lập trình, một câu lệnh thường được kết thúc bởi dấu chấm phẩy (;). JavaScript cũng vậy. Ngoài ra, JavaScript còn cho phép bạn bỏ qua dấu chấm phẩy. Khi đó, mỗi câu lệnh sẽ ở trên một dòng.

Theo tôi, tốt nhất là chúng ta nên sử dụng dấu chấm phẩy để kết thúc một câu lệnh. Điều này đảm bảo rằng chương trình của chúng ta hoạt động theo đúng ý muốn.
<pre class="lang:default decode:true">true;
1 + 2 * 4 % 3 - 6
'JavaScript ' + 'is ' + ' good';</pre>
<h2>Biến số (variables)</h2>
Tôi đã đưa ra 3 ví dụ về câu lệnh. Các bạn thấy rằng, các câu lệnh được thực hiện. Nhưng chúng hoàn toàn vô nghĩa. Để giải quyết vấn đề này, <a href="https://completejavascript.com/category/javascript-co-ban/">JavaScript</a> đưa ra khái niệm: biến số (<strong>variable</strong>).

Biến số dùng để lưu giữ giá trị. Qua đó, chúng ta có thể sử dụng giá trị này ở những nơi khác của chương trình.

Cách sử dụng biến số:<span style="color: #ff6600;"> var &lt;tên biến&gt; = &lt;biểu thức&gt;</span>;
<pre class="lang:default decode:true">var isFriday = true;
var result = 1 + 2 * 4 % 3 - 6
var str = 'JavaScript ' + 'is ' + ' good';</pre>
Trong ví dụ trên, tôi sử dụng từ khoá (<strong>keyword</strong>) là <em>var</em>, theo sau là tên biến số (<em>isFriday</em>, <em>result</em>, <em>str</em>), toán tử gán (=) và cuối cùng là các biểu thức.

Sau khi đã khai báo như trên, chúng ta có thể sử dụng biến số trong biểu thức thay vì dùng giá trị:
<pre class="lang:default decode:true">var result = 1 + 2 * 4 % 3 - 6; // =&gt; result = -3;
var t = result * result;
console.log(t); // =&gt; 9</pre>
Ngoài ra, sau khi bạn gán giá trị cho một biến số thì bạn vẫn có thể gán biến số đó với một giá trị khác.
<pre class="lang:default decode:true">var x = 5;
console.log(x); // =&gt; 5
x = 10; 
console.log(x); // =&gt; 10</pre>
<h3>Từ khoá (keywords) và từ dự trữ (reserved words)</h3>
Từ khoá (<strong>keywords</strong>) là những từ mang ý nghĩa đặc biệt. Từ <em>var</em> là một từ khoá. Từ khoá <em>var</em> theo sau nó sẽ là một biến số (<em>var</em> là viết tắt của variable).

Từ dự trữ (<strong>reserved words</strong>) là những từ sẽ được dùng làm từ khoá cho những phiên bản sau của JavaScript. Bạn sẽ không thể sử dụng từ khoá hay từ dự trữ để đặt tên cho biến số.

Danh sách những từ khoá và những từ dự trữ:
<pre data-language="text/plain" class="snippet cm-s-default">break case catch class const continue debugger
default delete do else enum export extends false
finally for function if implements import in
instanceof interface let new null package private
protected public return static super switch this
throw true try typeof var void while with yield</pre>
Mỗi từ khoá sẽ mang một ý nghĩa khác nhau. Và tôi sẽ giới thiệu chúng trong những bài viết sau.
<h3>Cách đặt tên cho biến số</h3>
JavaScript có những quy tắc đặt tên cho biến số như sau:
<ul>
 	<li>Bắt đầu bằng chữ cái, dấu gạch dưới (_) hoặc kí tự "đô la" ($)</li>
 	<li>Sau kí tự đầu tiên, ngoài những kí tự trên, bạn có thể sử dụng thêm số (<a href="https://completejavascript.com/values-types-va-operators-trong-javascript-phan-1/">number</a>)</li>
 	<li>Không sử dụng từ khoá và từ dự trữ</li>
</ul>
Ví dụ những tên hợp lệ:
<pre class="lang:default decode:true">var temp = 100;
var _result3 = 10;
var $_$ = 'hehehe';
var I_AM_HUNGRY = true;
var dientichao = 999;</pre>
Ví dụ những tên không hợp lệ:
<pre class="lang:default decode:true">var point% = 50;       // sử dụng kí tự đặc biệt %
var 2you = 'passtion'; // bắt đầu bằng số
var null = 'oh no';    // sử dụng từ khoá</pre>
Trong ví dụ về cách đặt tên hợp lệ, tôi có một ví dụ là: <span style="color: #ff6600;">var dientichao = 999</span>. Về nguyên tắc, cách đặt tên này không sai. Tuy nhiên, khi nhìn vào tên này, có thể bạn sẽ phải mất vài giây để dịch ra ý nghĩa của nó là: diện tích ao. (ví dụ hơi không liên quan một tí)
<h4>Chuẩn hoá cách đặt tên biến số</h4>
Vấn đề tôi muốn đề cập ở đây là cách đặt tên làm sao để khi nhìn vào, bạn biết ngay ý nghĩa của nó. Để giải quyết vấn đề này, có hai trường phái đặt tên như sau:
<ul>
 	<li>Sử dụng dấu gạch dưới để phân tách các từ: dien_tich_ao</li>
 	<li>Sử dụng Camel Case (đơn giản là bạn viết hoa chữ cái đầu tiên của mỗi từ, trừ từ đầu tiên): dienTichAo</li>
</ul>
<img class="alignnone wp-image-204 size-full" title="camel case tại completejavascript.com" src="https://completejavascript.com/wp-content/uploads/2017/05/camel-case-completejavascript.com_.png" alt="camel case tại completejavascript.com" width="220" height="182" />

Theo kinh nghiệm của bản thân, tôi sẽ sử dụng kết hợp cả hai cách trên. Thường thì tôi sẽ sử dụng cách thứ hai (Camel Case). Tuy nhiên, khi muốn sử dụng một biến số như là một hằng số thì tôi sẽ sử dụng cách một. Vì lúc này, tôi sẽ viết hoa tất cả các kí tự.
<pre data-language="text/plain" class="snippet cm-s-default">var MAX_LENGTH = 100001;
var DEFAULT_TITLE = 'Hello World';</pre>
Việc đặt tên theo chuẩn giúp code của bạn giữ được tính thống nhất. Đặc biệt, trong một dự án gồm nhiều lập trình viên tham gia, thử tưởng tượng xem nếu mỗi người đặt tên theo một phong cách khác nhau thì sao? Trời ơi, tôi sẽ không muốn đọc thứ code tạp nham đó!
<h2>Môi trường (enviroment)</h2>
Tập hợp những biến số và giá trị của chúng tại một thời điểm được gọi là môi trường (<strong>enviroment</strong>). Khi chương trình bắt đầu, môi trường của nó không phải trống rỗng. Luôn luôn có những biến số giúp chương trình tương tác với môi trường xung quanh.

Ví dụ như trình duyệt. Luôn có những biến số và hàm số giúp chương trình đọc được trạng thái của chuột và bàn phím.
<h2>Hàm số (<a href="https://completejavascript.com/tim-hieu-function-javascript/">functions</a>)</h2>
Để giúp cho việc lập trình dễ dàng hơn, trình duyệt cung cấp sẵn một số hàm sau đây.
<h3>Hàm alert</h3>
Cú pháp: <span style="color: #ff6600;">alert(message);</span>

Hàm này giúp đưa ra một thông báo tới người dùng. Ví dụ:
<pre class="lang:default decode:true">alert('Say Hello from CompleteJavaScript.com');</pre>
Kết quả:

<img class="size-medium wp-image-205 alignnone" src="https://completejavascript.com/wp-content/uploads/2017/05/Screenshot-from-2017-05-07-06-49-44-300x97.png" alt="Ví dụ hàm alert() tại completejavascript.com" width="300" height="97" />
<h3>Hàm console.log</h3>
Khác với hàm <em>alert</em>, hàm <em>console.log</em> sẽ không đưa ra thông báo trực tiếp tới người dùng. Thông thường hàm này chỉ được sử dụng để ghi lại <strong>log</strong>.

Cú pháp: <span style="color: #ff6600;">console.log(message);</span>

Ở hầu hết các trình duyệt, để xem được log của hàm này, bạn chỉ cấn nhấn <strong>F12</strong> hoặc <strong>Ctr Shift I</strong> hay trên Mac là <strong>Command Option I</strong>. Nếu những phím tắt này không có tác dụng thì bạn có thể tìm trên <strong>menu</strong> thành phần <strong>web console</strong> hay <strong>developer tools</strong><em>.</em>

Trong hầu hết các ví dụ, tôi đều sử dụng hàm <em>console.log</em> để kiểm tra kết quả.
<h3>Hàm confirm</h3>
Tương tự như hàm <em>alert</em>, hàm <em>confirm</em> cũng đưa ra một thông báo trực tiếp tới người dùng. Tuy nhiên, hàm này sẽ yêu cầu người dùng xác nhận bằng cách chọn <em>OK/Cancel</em>. Nếu người dùng chọn <em>OK</em> thì hàm này sẽ trả về <em>true</em>. Ngược lại, nếu người dùng chọn <em>Cancel</em> thì kết quả trả về sẽ là <em>false</em>.

Ví dụ:
<pre class="lang:default decode:true">confirm('Bạn muốn tiếp tục sử dụng chương trình?');</pre>
Kết quả:

<img class="size-medium wp-image-207 alignnone" src="https://completejavascript.com/wp-content/uploads/2017/05/Screenshot-from-2017-05-07-07-01-29-300x95.png" alt="Ví dụ hàm prompt tại completejavascript.com" width="300" height="95" />
<h3>Hàm prompt</h3>
Hàm <em>prompt</em> cũng lại tương tự như hàm <em>confirm</em> nhưng cho phép người dùng nhập vào <a href="https://completejavascript.com/values-types-va-operators-trong-javascript-phan-2/">string</a>.

Ví dụ:
<pre class="lang:default decode:true">prompt('Nhập vào tên của bạn:');

</pre>
Kết quả:

<img class="wp-image-208 size-medium alignnone" src="https://completejavascript.com/wp-content/uploads/2017/05/Screenshot-from-2017-05-07-07-03-21-300x116.png" alt="Ví dụ hàm prompt tại completejavascript.com" width="300" height="116" />

Hai hàm <em>confirm</em> và <em>prompt</em> thường không được sử dụng ở trên trình duyệt hiện đại. Bởi bạn không thể quyết định được giao diện của nó sẽ như thế nào. Tuy nhiên, với mục đích để kiểm tra hay trong một vài chương trình đơn giản thì bạn vẫn có thể sử dụng chúng.
<h2>Luồng điều khiển (control flow)</h2>
Như tôi đã nói ở trên, chương trình là tập hợp của những câu lệnh. Thông thường, chương trình sẽ được thực hiện tuần tự từ trên xuống dưới.

Ví dụ: chương trình sau yêu cầu người dùng nhập vào một số và sau đó hiển thị ra bình phương của số đó.
<pre class="lang:default decode:true">var theNumber = Number(prompt("Nhập vào một số: "));
alert("Bình phương của số đó là: " + theNumber * theNumber);</pre>
Chương trình sẽ thực hiện tuần tự từng câu lệnh. Và luồng điều khiển của chương trình sẽ như sau:

<img class="alignnone wp-image-209 size-medium" title="Luồng điều kiển tuần tự tại completejavascript.com" src="https://completejavascript.com/wp-content/uploads/2017/05/Screenshot-from-2017-05-07-07-11-44-300x60.png" alt="Luồng điều kiển tuần tự tại completejavascript.com" width="300" height="60" />
<h3>Điều kiện rẽ nhánh (conditional execution)</h3>
Thỉnh thoảng chúng ta sẽ muốn chỉ thực hiện câu lệnh nếu một hay nhiều điều kiện thoả mãn. Lúc này chúng ta sẽ sử dụng điều kiện rẽ nhánh.
<h4>Từ khoá if</h4>
Phương pháp hay được sử dụng nhất để rẽ nhánh trong JavaScript là sử dụng <em>if.</em>

Tiếp tục với ví dụ trên, nếu như bây giờ tôi chỉ muốn hiển thị kết quả khi người dùng nhập số. Nếu người dùng nhập vào không phải là số thì tôi sẽ không hiển thị thông báo.
<pre class="lang:default decode:true">var theNumber = Number(prompt("Nhập vào một số: "));
if(!isNaN(theNumber)){
  alert("Bình phương của số đó là: " + theNumber * theNumber);
}</pre>
Nếu người dùng nhập vào số thì hàm <em>isNaN(theNumber)</em> sẽ trả về false. Sau đó !false =&gt; true. Tức là lúc này điều kiện được thoả mãn, nên hàm thông báo <em>alert</em> được thực hiện, ngược lại sẽ không có thông báo nào.

Lúc này luồng điểu khiển:

<img class="alignnone wp-image-210 size-medium" title="Luồng điều khiển rẽ nhánh tại completejavascript.com" src="https://completejavascript.com/wp-content/uploads/2017/05/Screenshot-from-2017-05-07-07-21-26-300x111.png" alt="Luồng điều khiển rẽ nhánh tại completejavascript.com" width="300" height="111" />
<h4>Kết hợp if và else</h4>
Trường hợp, tôi vẫn muốn hiển thị thông báo khi người dùng không nhập số. Tôi sẽ sử dụng thêm từ khoá <em>else</em>:
<pre class="lang:default decode:true">var theNumber = Number(prompt("Nhập vào một số: "));
if(!isNaN(theNumber)){
  alert("Bình phương của số đó là: " + theNumber * theNumber);
}else{
  alert("Bạn nhập vào không phải là số!");
}
</pre>
Nếu như tôi có nhiều lựa chọn thì sao. Tôi sẽ kết hợp nhiều cặp if/else.
<pre class="lang:default decode:true">var theNumber = Number(prompt("Nhập vào một số: "));
if(!isNaN(theNumber)){
  if(theNumber &lt; 10){
     alert('Small');
  }else if(theNumber &lt; 100){
     alert('Medium');
  }else{
     alert('Big');
  }
}else{
  alert("Bạn nhập vào không phải là số!");
}</pre>
Nếu bạn không nhập vào số thì sẽ có một thông báo hiện lên: <em>Bạn nhập vào không phải là số</em>. Ngược lại nếu đó là số thì tôi lại kiểm tra tiếp. Nếu số đó &lt; 10 thì thông báo: <em>Small</em>. Nếu số đó &gt;= 10 và &lt; 100 thì thông báo: <em>Medium</em>. Còn nếu số đó &gt;= 100 thì thông báo: <em>Big</em>.

Lúc này luồng điểu khiển có thể được biểu diễn đơn giản như sau:

<img class="alignnone wp-image-211 size-medium" title="Luồng điều khiển rẽ nhánh nhiều đường tại completejavascript.com" src="https://completejavascript.com/wp-content/uploads/2017/05/Screenshot-from-2017-05-07-07-32-02-300x148.png" alt="Luồng điều khiển rẽ nhánh nhiều đường tại completejavascript.com" width="300" height="148" />
<h4>Từ khoá switch</h4>
Ngoài sử dụng từ khoá <em>if/else</em>, chúng ta còn có thể sử dụng <em>switch</em>. Tuy nhiên, theo như một số tài liệu tôi đọc được, trong JavaScript bạn không nên sử dụng <em>switch</em>. Do đó, tôi sẽ không trình bày chi tiết về phần này. Về lí do thì bạn có thể tự tìm hiểu thêm.
<h3>Vòng lặp (loop)</h3>
Một bài toán đặt ra là: tôi muốn in ra các số từ 1 đến 100. Tôi sẽ phải viết ra 100 câu lệnh:
<pre class="lang:default decode:true">console.log(1);
console.log(2);
console.log(3);
...
console.log(100);</pre>
<em>Nhanh mà, copy-paste một lúc là xong thôi.</em>

Nhưng bây giờ tôi muốn in ra các số từ 1 đến 1000000000. Cứ tính trung bình 1 dòng lệnh hết 1 giây để copy-paste. Suy ra thời gian để viết hết các câu lệnh là 1000000000 / (365 * 24 * 60 * 60) = 31 (năm). Nghĩ đến đây là đã muốn bỏ cuộc rồi.

Nhưng không. Chúng ta có một công cụ rất mạnh mẽ đó là: vòng lặp (<strong>loop</strong>).

Vòng lặp giúp giải quyết những bài toán có tính lặp lại theo quy luật. Với bài toán trên, quy luật là số sau sẽ bằng số đằng trước nó cộng thêm 1.

Luồng điều khiển lúc này sẽ là:

<img class="alignnone wp-image-212 size-full" title="Vòng lặp điều khiển tại completejavascript.com" src="https://completejavascript.com/wp-content/uploads/2017/05/Screenshot-from-2017-05-07-07-57-24.png" alt="Vòng lặp điều khiển tại completejavascript.com" width="273" height="117" />

Như vậy, khi áp dụng vòng lặp thì bài toán trên sẽ giải quyết thế nào?
<h4>Vòng lặp while</h4>
<pre class="lang:default decode:true">var number = 1;
while(number &lt;= 100){
  console.log(number);
  number = number + 1;
}</pre>
Đoạn code trên có thể diễn tả bằng lời như sau: <em>Cho number = 1. Kiểm tra điều kiện nếu number &lt;= 100 thì sẽ ghi ra log số number. Rồi sau đó, tăng number lên 1 đơn vị. Tiếp tục quá trình kiểm tra điều kiện, log, tăng number cho đến khi nào number &gt; 100 thì dừng lại.</em>

Ở đây, từ khoá <em>while</em> chính là đại diện cho vòng lặp. Tiếp sau, trong cặp dấu ngoặc đơn là điều kiện để vòng lặp được thực hiện. Do đó, nếu như điều kiện trong dấu ngoặc kép luôn luôn đúng thì vòng lặp sẽ chạy vô hạn. Ngược lại, nếu ngay từ đầu điều kiện đã sai thì những lệnh trong vòng lặp sẽ không được thực hiện, dù chỉ một lần.
<h4>Vòng lặp do/while</h4>
Vòng lặp <em>do/while</em> cũng tương tự vòng lặp <em>while</em>. Chỉ khác là nó sẽ chắc chắn thực hiện ít nhất một lần.
<pre class="lang:default decode:true">var number = 1;
do{
  console.log(number);
  number = number + 1;
}while(number &lt;= 100);</pre>
Nhìn chung, hai cách trên không khác nhau. Bạn có thể lựa chọn một trong hai cách trong từng trường hợp cụ thể sao cho hợp lý (còn riêng tôi thì hầu như không sử dụng vòng lặp <em>do/while</em>).
<h4>Vòng lặp for</h4>
Nếu để ý thì bạn sẽ thấy cấu trúc chung khi sử dụng vòng lặp là:
<ul>
 	<li>Khởi tạo giá trị đếm (number = 1)</li>
 	<li>So sánh giá trị đếm với giới hạn tối đa (number &lt;= 100)</li>
 	<li>Tăng giá trị đếm (number = number + 1)</li>
</ul>
Để ngắn gọn, JavaScript sinh ra vòng lặp <em>for</em>.
<pre class="lang:default decode:true ">for(var number = 1; number &lt;= 100; number = number + 1){
  console.log(number);
}</pre>
Bạn có thể thấy là cấu trúc của vòng lặp vẫn được duy trì mà nhìn code gọn gàng hơn rất nhiều.

Cấu trúc chung của vòng lặp for như sau:
<pre class="lang:default decode:true ">for([khởi tạo]; [điều kiện]; [cập nhật]){
  statement1;
  statement2;
  ...
}</pre>
<ul>
 	<li>[Khởi tạo]: được thực hiện một lần lúc bắt đầu vòng lặp</li>
 	<li>[Điều kiện]: được kiểm tra mỗi lần vòng lặp được lặp lại</li>
 	<li>[Cập nhật]: Thực hiện ở cuối mỗi vòng lặp.</li>
</ul>
<h4>Thoát vòng lặp</h4>
Trong các ví dụ trên, ta luôn luôn có điều kiện để thoát khỏi vòng lặp. Tuy nhiên, nếu như tôi không biết trước khi nào sẽ thoát vòng lặp thì sao. Lúc này, tôi sẽ phải sử dụng <strong>vòng lặp vô hạn</strong>. Nghĩa là điều kiện thực hiện vòng lặp luôn là true.

Vậy khi nào thì vòng lặp được dừng lại? Và dừng lại bằng cách nào?

Câu trả lời là: khi gặp điều kiện thoả mãn để kết thúc vòng lặp. Và sử dụng từ khoá <strong>break</strong> để thoát vòng lặp.

Ví dụ sau, tôi sẽ tìm bội số nhỏ nhất của 7 bắt đầu từ 8:
<pre class="lang:default decode:true">for(var number = 8; ; number++){
  if(number % 7 == 0){
    console.log(number); // =&gt; 14
    break;
  }
}</pre>
Trong vòng lặp <em>for</em> trên, tôi bỏ qua phần điều kiện. Lúc này có thể hiểu là: sẽ không kiểm tra điều kiện trước khi thực hiện vòng lặp. Hay vòng lặp luôn luôn được thực hiện. Mỗi vòng lặp tôi sẽ kiểm tra xem nếu số đó chia hết cho 7 (số dư khi chia cho 7 == 0) thì đó chính là số cần tìm. Cuối cùng, tôi dùng <em>break</em> để thoát khỏi vòng lặp.

Tương tự, bạn cũng có thể áp dụng từ khoá <em>break</em> đối với vòng lặp <em>while</em>, <em>do/while</em>.
<h5>Từ khoá continue</h5>
Có một từ khoá khác gần giống break cũng hay được sử dụng là <em>continue</em>. Nếu như <em>break</em> là để thoát khỏi vòng lặp thì <em>continue</em> dùng để dừng lượt lặp hiện tại và chuyển tới lượt tiếp theo.

Ví dụ tôi muốn tìm bội số nhỏ nhất của 7, bắt đầu từ 8 và là số lẻ.
<pre class="lang:default decode:true">for(var number = 8; ; number++){
  if(number % 2 == 0) continue;
  if(number % 7 == 0) {
    console.log(number);  // =&gt; 21
    break;
  }
}</pre>
Khác với ví dụ trước, ví dụ này cần phải tìm ra bội số là số lẻ. Do đó, trước tiên tôi sẽ kiểm tra xem số hiện tại là chẵn hay lẻ. Nếu <em>number % 2 == 0</em>, suy ra đó là số chẵn. Chắc chắn trường hợp này không thoả mãn nên tôi không cần phải chạy tiếp các câu lệnh tiếp theo, mà chuyển ngay sang lượt lặp tiếp theo.
<h2>Chú thích (comments)</h2>
Khi viết code, có những lúc bạn khó có thể sử dụng code của mình để diễn tả cho người khác hiểu. Hoặc thậm chí là chính bạn, khi đọc lại code của mình cũng sẽ không hiểu tại sao mình viết như vậy.

Lúc này, bạn phải viết lại chú thích (<strong>comment</strong>).

Có 2 kiểu viết chú thích là:
<ul>
 	<li>Chú thích 1 dòng, sử dụng //</li>
 	<li>Chú thích nhiều dòng, sử dụng /**/</li>
</ul>
Khi chạy chương trình, trình duyệt sẽ bỏ qua thành phần chú thích này.

Có nhiều quan điểm về việc có nên viết chú thích hay không. Bản thân tôi thì tôi sẽ chỉ viết chú thích khi cần thiết. Một vài trường hợp tôi viết chú thích:
<ul>
 	<li>Việc đặt tên biến không diễn tả được hết ý nghĩa của nó (muốn đầy đủ ý nghĩa thì nó lại quá dài)</li>
 	<li>Sử một công thức đã được chứng minh (nếu không chú thích lại sẽ không biết công thức đó ở đâu ra)</li>
 	<li>Giải thích ý nghĩa của một hàm số (tại sao lại phải viết hàm này...)</li>
 	<li>...</li>
</ul>
<h2>Kết luận</h2>
Trên đây là những thành phần cơ bản trong cấu trúc chương trình JavaScript. Nếu bạn đã từng biết một ngôn ngữ lập trình nào khác thì bạn sẽ thấy chúng chẳng khác gì nhau. Ngược lại, nếu đây là lần đầu tiên bạn tiếp xúc với ngôn ngữ lập trình thì tôi khuyên bạn nên thực hành nhiều để làm quen với những thành phần cơ bản này.

Dưới đây là một số ví dụ từ cơ bản đến nâng cao để giúp bạn làm quen với những thành phần cơ bản trong cấu trúc chương trình JavaScript.

Các cụ ta có câu: <em>Học đi đôi với hành</em>. Thực hành sẽ giúp bạn nhanh làm chủ ngôn ngữ lập trình hơn. Tin tôi đi.
<h2>Bài tập thực hành</h2>
<h3>Bài 1:</h3>
Sử dụng <em>console.log</em> để in ra hình tam giác như sau:
<pre class="">#
##
###
####
#####
######
#######</pre>
Xem code tại <a href="https://github.com/completejavascript/practical-javascript/blob/master/program_structure_triangle_1.js">đây</a>.
<h3>Bài 2:</h3>
Sử dụng <em>prompt</em> để yêu cầu người dùng nhập vào một số. Nếu người dùng nhập vào không phải là số thì hiển thị ra thông báo: <em>Bạn nhập vào không phải là số</em>. Nếu người dùng nhập vào là số thì hiển thị ra thông báo: <em>Số bạn nhập vào quá nhỏ</em> khi số đó &lt; 10. Ngược lại thì dừng thông báo.

Xem code tại <a href="https://github.com/completejavascript/practical-javascript/blob/master/program_structure_prompt_2.js">đây</a>.
<h3>Bài 3:</h3>
1. Sử dụng <em>console.log</em> để in ra hình bàn cờ vua kích thước (8 x 8) như sau:
<pre class="">#_#_#_#_
_#_#_#_#
#_#_#_#_ 
_#_#_#_#
#_#_#_#_ 
_#_#_#_#
#_#_#_#_ 
_#_#_#_#</pre>
Xem code tại <a href="https://github.com/completejavascript/practical-javascript/blob/master/program_structure_chess_board_3_1.js">đây</a>.

2. Yêu cầu người dùng nhập vào một số <strong>size (size &gt; 0)</strong>. Sau đó hiển thị ra hình bàn cờ vua như trên với kích thước là <strong>size x size</strong>.

Xem code tại <a href="https://github.com/completejavascript/practical-javascript/blob/master/program_structure_chess_board_3_2.js">đây</a>.
<h3>Bài 4:</h3>
Yêu cầu người dùng nhập vào một số. Nếu người dùng nhập vào một số &gt; 0 thì hiển thị ra thông báo xem số đó có phải số nguyên tố hay không.

Xem code tại <a href="https://github.com/completejavascript/practical-javascript/blob/master/program_structure_prime_4.js">đây</a>.

<strong><span style="color: #ff0000;">Chú ý:</span></strong>

Bạn nên tự <a href="https://completejavascript.com/sau-meo-don-gian-giup-hoc-lap-trinh-javascript-nhanh-hon/">thực hành</a> để giải quyết bài toán trước khi tham khảo code. Khi đấy bạn sẽ hiểu và nhớ kiến thức lâu hơn.

Nếu bạn đã giải quyết được hết những bài toán cơ bản này thì chúc mừng bạn đã nắm được những thành phần cơ bản trong cấu trúc chương trình JavaScript rồi.

Hẹn gặp lại bạn ở những <a href="https://completejavascript.com/tim-hieu-function-javascript/">bài viết tiếp theo</a> trong series <a href="https://completejavascript.com/category/javascript-co-ban/">JavaScript cơ bản</a>.

Thân ái,
<h2>Tham khảo</h2>
<ul>
 	<li><a href="http://eloquentjavascript.net/02_program_structure.html">http://eloquentjavascript.net/02_program_structure.html</a></li>
</ul>

**Bản gốc:** [Blog Complete JavaScript](https://completejavascript.com/cau-truc-chuong-trinh-trong-javascript/)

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
  * [Một số lỗi khi sử dụng Strict mode JavaScript](https://completejavascript.com/mot-so-loi-khi-su-dung-strict-mode-javascript/)
  * [Tìm hiểu Regular Expression JavaScript](https://completejavascript.com/tim-hieu-regular-expression-javascript/)
  * [Cơ bản về DOM JavaScript](https://completejavascript.com/co-ban-ve-dom-javascript/)
  * [Xử lý một số Event JavaScript cơ bản](https://completejavascript.com/xu-ly-mot-event-javascript-co-ban/)
  * [XMLHttpRequest – Tạo HTTP request đến server trong JavaScript](https://completejavascript.com/xmlhttprequest-tao-http-request-den-server-trong-javascript/)
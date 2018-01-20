Xin chào các bạn! Không biết các bạn đã từng nghe về **Offline Web App** chưa? Có thể bạn đã biết hoặc chưa. Hiểu một cách đơn giản, Offline Web App là một ứng dụng web có thể chạy ngay cả khi không có kết nối internet. Bây giờ, tôi phân tích chút xíu nhé. Có 2 thứ cần thiết để web app có thể chạy được là: resources (html, js, css, ảnh,...) và định tuyến. Thì thằng mà chúng ta sẽ tìm hiểu sau đây là **JavaScript Service Worker** có thể đáp ứng được cả hai việc đó. Vậy...

## JavaScript Service Worker là gì?

Service Worker là một script mà trình duyệt chạy ở dưới background, tách khỏi trang web và giúp thực hiện các tính năng không cần đến trang web, hay tương tác người dùng. Service Worker có một số đặc điểm quan trọng là:

*   Không liên kết với một trang cụ thể
*   Không truy cập đến [DOM](https://completejavascript.com/co-ban-ve-dom-javascript/)
*   Có thể dừng khi không sử dụng và chạy khi cần thiết.
*   Chỉ hỗ trợ HTTPS

Với Service Worker chúng ta có thể:

*   Làm cho trang web chạy nhanh hơn và có thể chạy offline
*   Thực hiện một số tính năng ở background như: [push message](http://updates.html5rocks.com/2015/03/push-notificatons-on-the-open-web) và [background synchronization](https://github.com/slightlyoff/BackgroundSync/blob/master/explainer.md).

Có lẽ đến đây thì bạn đã hiểu phần nào về JavaScript Service Worker rồi. Tiếp theo, chúng ta sẽ tìm hiểu về cách sử dụng nó.

## Đăng ký JavaScript Service Worker

Giả sử, tôi có một trang web đơn giản và cấu trúc các tệp tin như sau:

```
index.html
service_worker.js
main.js
style.css
```

Lúc này, tôi sẽ đăng ký Service Worker trong file _**main.js**_:

```js
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('service_worker.js')
  .then(reg => {
    console.log('Registered service worker');
  }).catch(err => {
    console.log('Register service worker failed', err);
  });
}
```

Có một số lưu ý quan trọng khi đăng ký Service Worker là:

*   Vị trí của file _**service_worker.js**_ quyết định đến URL của các trang mà nó điều khiển. Ở đây, tôi đặt file _**service_worker.js**_ cùng thư mục với **_index.html_**. Có nghĩa là Service Worker sẽ quản lý URL của toàn bộ trang web. Ngược lại, nếu tôi đặt nó ở một thư mục khác, giả sử là: _**/apps/service_worker.js**_ thì Service Worker sẽ chỉ quản lý các URL bắt đầu từ _**/apps/**_.
*   Hàm đăng ký _**.register**_ trả về một [Promise](https://www.tutorialspoint.com/es6/es6_promises.htm).
*   Trang đăng ký Service Worker phải là HTTPS.
*   Service Worker phải nằm trên cùng trang web đăng ký nó (same origin). Vì vậy, bạn không thể đặt file _**service_worker.js**_ ở một nơi khác, rồi sử dụng [importScripts()](https://developer.mozilla.org/en-US/docs/Web/API/WorkerGlobalScope/importScripts) được.

Tôi có tham khảo được một ví dụ mẫu về cách triển khai JavaScript Service Worker như sau (tôi không nhớ mình tham khảo được ở đâu, chỉ nhớ là của Google, nên mong tác giả của script thông cảm):

```js
/*
 Copyright 2016 Google Inc. All Rights Reserved.
 Licensed under the Apache License, Version 2.0 (the "License");
 you may not use this file except in compliance with the License.
 You may obtain a copy of the License at
     http://www.apache.org/licenses/LICENSE-2.0
 Unless required by applicable law or agreed to in writing, software
 distributed under the License is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the License.
*/

// Names of the two caches used in this version of the service worker.
// Change to v2, etc. when you update any of the local resources, which will
// in turn trigger the install event again.
const PRECACHE = 'my-precache-v1';
const RUNTIME = 'my-runtime';

// A list of local resources we always want to be cached.
const PRECACHE_URLS = [
  'index.html',
  './', // Alias for index.html
  'style.css',
  'main.js'
];

// The install handler takes care of precaching the resources we always need.
self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(PRECACHE)
      .then(cache => cache.addAll(PRECACHE_URLS))
      .then(self.skipWaiting())
  );
});

// The activate handler takes care of cleaning up old caches.
self.addEventListener('activate', event => {
  const currentCaches = [PRECACHE, RUNTIME];
  event.waitUntil(
    caches.keys().then(cacheNames => {
      return cacheNames.filter(cacheName => !currentCaches.includes(cacheName));
    }).then(cachesToDelete => {
      return Promise.all(cachesToDelete.map(cacheToDelete => {
        return caches.delete(cacheToDelete);
      }));
    }).then(() => self.clients.claim())
  );
});

// The fetch handler serves responses for same-origin resources from a cache.
// If no response is found, it populates the runtime cache with the response
// from the network before returning it to the page.
self.addEventListener('fetch', event => {
  // Skip cross-origin requests, like those for Google Analytics.
  if (event.request.url.startsWith(self.location.origin)) {
    event.respondWith(
      caches.match(event.request).then(cachedResponse => {
        if (cachedResponse) {
          return cachedResponse;
        }

        return caches.open(RUNTIME).then(cache => {
          return fetch(event.request).then(response => {
            // Put a copy of the response in the runtime cache.
            return cache.put(event.request, response.clone()).then(() => {
              return response;
            });
          });
        });
      })
    );
  }
});
```

Sau khi đăng ký thành công, Service Worker sẽ được download về phía client và thực hiện những việc sau đây.

## JavaScript Service Worker - Install

Đoạn code dùng để install Service Worker:

```js
const PRECACHE = 'my-precache-v1'; 
const RUNTIME = 'my-runtime'; // A list of local resources we always want to be cached. 
const PRECACHE_URLS = [ 
  'index.html', 
  './', // Alias for index.html 
  'style.css', 
  'main.js' 
];

// The install handler takes care of precaching the resources we always need.
self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(PRECACHE)
      .then(cache => cache.addAll(PRECACHE_URLS))
      .then(self.skipWaiting())
  );
});
```

Mục đích của của việc **install** là để lưu một số resources được định nghĩa ở [array](https://completejavascript.com/javascript-array-co-ban/) _**PRECACHE_URLS** _vào bộ nhớ đệm **cache** với tên định nghĩa bởi **_PRECACHE_. ** Sau khi lưu xong hết tất cả các resources cần thiết, hàm [self.skipWaiting()](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerGlobalScope/skipWaiting) dùng để dừng công việc hiện tại lại và chuyển ngay sang công việc tiếp theo.

## JavaScript Service Worker - activate

Đoạn code dùng để active Service Worker là:

```js
// The activate handler takes care of cleaning up old caches.
self.addEventListener('activate', event => {
  const currentCaches = [PRECACHE, RUNTIME];
  event.waitUntil(
    caches.keys().then(cacheNames => {
      return cacheNames.filter(cacheName => !currentCaches.includes(cacheName));
    }).then(cachesToDelete => {
      return Promise.all(cachesToDelete.map(cacheToDelete => {
        return caches.delete(cacheToDelete);
      }));
    }).then(() => self.clients.claim())
  );
});
```

Mục đích của công việc **activate** này là để xóa đi bộ nhớ đệm **cache** cũ, và giữ lại **cache** mới nhất, cuối cùng là kích hoạt Service Worker. Giả sử ban đầu bạn có hai cache là: _**PRECACHE = my-precache-v1**_ và _**RUNTIME**_. Bây giờ, bạn muốn thay đổi resources. Làm sao để cập nhật được những resources mới này vào cache? Bạn cần thay đổi tên của _**PRECACHE**_, ví dụ là: _**my-precache-v2.**_ Lúc này _**currentCaches = ['my-precache-v2', RUNTIME].**_ Bây giờ chỉ cần dùng [filter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter) để lọc ra tên của cache không có trong _**currentCaches**_:

```js
cacheNames.filter(cacheName => !currentCaches.includes(cacheName));
```

Đó chính là _**my-precache-v1.**_ Tiếp theo, xóa cache này đi:

```js
.then(cachesToDelete => {
      return Promise.all(cachesToDelete.map(cacheToDelete => {
        return caches.delete(cacheToDelete);
      }));
```

Cuối cùng là kích hoạt Service Worker sử dụng [self.clients.claim()](https://developer.mozilla.org/en-US/docs/Web/API/Clients/claim). Bạn có thể kiểm tra lại bằng cách nhấn **Ctrl Shift I** hoặc **F12** (tùy thuộc trình duyệt) để vào phần Công cụ dành cho nhà phát triển: 

![Google Dev Tool - Check Service Worker](https://completejavascript.com/wp-content/uploads/2018/01/google-dev-tool-service-worker-check.png) 

Theo như hình trên thì bạn có thể thấy là Service Worker đã được kích hoạt (**activated**) và đang chạy (**running**).

## JavaScript Service Worker - fetch

Đoạn code xử lý lệnh fetch:

```js
// The fetch handler serves responses for same-origin resources from a cache.
// If no response is found, it populates the runtime cache with the response
// from the network before returning it to the page.
self.addEventListener('fetch', event => {
  // Skip cross-origin requests, like those for Google Analytics.
  if (event.request.url.startsWith(self.location.origin)) {
    event.respondWith(
      caches.match(event.request).then(cachedResponse => {
        if (cachedResponse) {
          return cachedResponse;
        }

        return caches.open(RUNTIME).then(cache => {
          return fetch(event.request).then(response => {
            // Put a copy of the response in the runtime cache.
            return cache.put(event.request, response.clone()).then(() => {
              return response;
            });
          });
        });
      })
    );
  }
});
```

Đoạn code trên có thể mô tả thành lời như sau:

1.  Khi có request từ phía client (trình duyệt): Nếu url không thuộc cùng origin (không cùng trang web) thì bỏ qua.
2.  Ngược lại, kiểm tra trong bộ nhớ đệm cache xem đã có response tương ứng với request chưa. Nếu tồn tại, thì trả về response đó cho trình duyệt.
3.  Ngược lại, gửi request đó lên server, rồi lấy response trả về.
4.  Clone response đó và lưu vào _**RUNTIME**_ cache để phục vụ cho lần request tiếp theo, rồi sau đó trả về response đó cho trình duyệt.

Toàn bộ quá trình có thể được mô phỏng thông qua hình vẽ dưới đây:
[![Offline workflow](https://mdn.mozillademos.org/files/7311/lifeOfOffline-05.svg)](https://mdn.mozillademos.org/files/7311/lifeOfOffline-05.svg) 
Tham khảo tại [https://developer.mozilla.org/en-US/Apps/Fundamentals/Offline](https://developer.mozilla.org/en-US/Apps/Fundamentals/Offline)

## Kết luận

Trên đây là những kiến thức cơ bản về JavaScript Service Worker mà tôi tìm hiểu được, và còn rất nhiều vấn đề liên quan khác cần nghiên cứu thêm. Đến đây có thể đã giải đáp được cho vấn đề đưa ra ở đầu bài viết: c_ó 2 thứ cần thiết để web app có thể chạy được là: resources (html, js, css, ảnh,...) và định tuyến_.

*   Dùng listener _**install**_ và _**activate**_ để lưu resources vào bộ nhớ đệm cache.
*   Dùng listener _**fetch**_ để định tuyến.

Nếu bạn có <span style="color: #ff0000;">**thắc mắc**</span> gì, vui lòng để lại bình luận để mọi người có thể cùng trao đổi. Tôi không hứa là sẽ giải đáp ngay cho bạn. Nhưng tôi hứa sẽ tìm hiểu để giải quyết cùng bạn. Xin chào và hẹn gặp lại bạn trong bài viết tiếp theo  trong series [JavaScript nâng cao](https://completejavascript.com/category/javascript/javascript-nang-cao/). Thân ái,

## Tham khảo

*   [Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)
*   [Using Service Workers](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API/Using_Service_Workers)
*   [Service Workers: an Introduction](https://developers.google.com/web/fundamentals/primers/service-workers/)
*   [Introduction to Service Worker](https://developers.google.com/web/ilt/pwa/introduction-to-service-worker)
*   [Service Worker CookBook](https://serviceworke.rs/)
*   [Working offline](https://developer.mozilla.org/en-US/Apps/Fundamentals/Offline)
*   [Adding a Service Worker and Offline into your Web App](https://developers.google.com/web/fundamentals/codelabs/offline/)
*   [Service Worker Explainer](https://github.com/w3c/ServiceWorker/blob/master/explainer.md)

**Bản gốc:** [Blog Complete JavaScript](https://completejavascript.com/javascript-service-worker-co-ban/) 
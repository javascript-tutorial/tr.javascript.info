
# Fetch: İptal Etme

Bir `fetch` isteğini iptal etmek biraz zahmetlidir. Hatırlayın, `fetch` bir promise döndürür. JavaScript'te ise genel olarak bir promise'i "iptal etme" diye bir kavram yoktur. Peki bir fetch isteğini nasıl iptal edebiliriz?

Bu tür amaçlar için özel, yerleşik bir nesne vardır: `AbortController`.

Kullanımı oldukça basittir:

- 1. adım: bir controller oluşturun:

    ```js
    let controller = new AbortController();
    ```

    Controller son derece basit bir nesnedir. Tek bir `abort()` metodu ve tek bir `signal` özelliği vardır. `abort()` çağrıldığında `controller.signal` üzerinde `abort` olayı tetiklenir:

    Şöyle:

    ```js run
    let controller = new AbortController();
    let signal = controller.signal;

    // controller.abort() çağrıldığında tetiklenir
    signal.addEventListener('abort', () => alert("abort!"));

    controller.abort(); // abort!

    alert(signal.aborted); // true (iptalden sonra)
    ```

- 2. adım: `signal` özelliğini `fetch` seçeneklerine verin:

    ```js
    let controller = new AbortController();
    fetch(url, {
      signal: controller.signal
    });
    ```

    Artık `fetch` bu sinyali dinler.

- 3. adım: iptal etmek için `controller.abort()` metodunu çağırın:

    ```js
    controller.abort();
    ```

    Bu kadar: `fetch`, olayı `signal` üzerinden alır ve isteği iptal eder.

Bir fetch iptal edildiğinde, döndürdüğü promise `AbortError` adlı bir hatayla reddedilir (reject), bu yüzden bu hatayı ele almalıyız:

```js run async
// 1 saniye sonra iptal et
let controller = new AbortController();
setTimeout(() => controller.abort(), 1000);

try {
  let response = await fetch('/article/fetch-abort/demo/hang', {
    signal: controller.signal
  });
} catch(err) {
  if (err.name == 'AbortError') { // abort() durumunu ele al
    alert("İptal edildi!");
  } else {
    throw err;
  }
}
```

**`AbortController` ölçeklenebilirdir, birden fazla fetch isteğini aynı anda iptal etmeye olanak tanır.**

Örneğin burada birçok `urls` adresini paralel olarak çekiyoruz ve controller hepsini birden iptal ediyor:

```js
let urls = [...]; // paralel olarak çekilecek url listesi

let controller = new AbortController();

let fetchJobs = urls.map(url => fetch(url, {
  signal: controller.signal
}));

let results = await Promise.all(fetchJobs);

// başka bir yerden:
// controller.abort() tüm fetch isteklerini durdurur
```

`fetch` dışında kendi işlerimiz de varsa, bunları fetch istekleriyle birlikte durdurmak için tek bir `AbortController` kullanabiliriz.


```js
let urls = [...];
let controller = new AbortController();

let ourJob = new Promise((resolve, reject) => {
  ...
  controller.signal.addEventListener('abort', reject);
});

let fetchJobs = urls.map(url => fetch(url, {
  signal: controller.signal
}));

let results = await Promise.all([...fetchJobs, ourJob]);

// başka bir yerden:
// controller.abort() tüm fetch isteklerini ve ourJob'ı durdurur
```

# TextDecoder ve TextEncoder

Ya ikili (binary) veri aslında bir string ise? Örneğin, metin içeren bir dosya aldık.

Yerleşik [TextDecoder](https://encoding.spec.whatwg.org/#interface-textdecoder) nesnesi, buffer ve kodlama (encoding) verildiğinde değeri gerçek bir JavaScript string'ine okumamızı sağlar.

Önce onu oluşturmamız gerekir:
```js
let decoder = new TextDecoder([label], [options]);
```

- **`label`** -- kodlama; varsayılan olarak `utf-8`, ancak `big5`, `windows-1251` ve daha birçoğu da desteklenir.
- **`options`** -- isteğe bağlı nesne:
  - **`fatal`** -- boolean; `true` ise geçersiz (çözülemeyen) karakterler için hata fırlatır, aksi halde (varsayılan) bu karakterleri `\uFFFD` karakteriyle değiştirir.
  - **`ignoreBOM`** -- boolean; `true` ise BOM'u (isteğe bağlı unicode bayt sırası işareti) yok sayar, nadiren gerekir.

...Ardından çözümleyelim (decode):

```js
let str = decoder.decode([input], [options]);
```

- **`input`** -- çözümlenecek `BufferSource`.
- **`options`** -- isteğe bağlı nesne:
  - **`stream`** -- akışları (stream) çözümlerken, yani `decoder` gelen veri parçalarıyla tekrar tekrar çağrıldığında `true` verilir. Bu durumda çok baytlı bir karakter bazen parçalar arasında bölünebilir. Bu seçenek, `TextDecoder`'a "tamamlanmamış" karakterleri hatırlamasını ve bir sonraki parça geldiğinde çözümlemesini söyler.

Örneğin:

```js run
let uint8Array = new Uint8Array([72, 101, 108, 108, 111]);

alert( new TextDecoder().decode(uint8Array) ); // Hello
```


```js run
let uint8Array = new Uint8Array([228, 189, 160, 229, 165, 189]);

alert( new TextDecoder().decode(uint8Array) ); // 你好
```

Buffer'ın bir kısmını, o kısım için bir alt dizi (subarray) görünümü oluşturarak çözümleyebiliriz:


```js run
let uint8Array = new Uint8Array([0, 72, 101, 108, 108, 111, 0]);

// string ortada yer alıyor
// hiçbir şey kopyalamadan onun üzerinde yeni bir görünüm oluştur
let binaryString = uint8Array.subarray(1, -1);

alert( new TextDecoder().decode(binaryString) ); // Hello
```

## TextEncoder

[TextEncoder](https://encoding.spec.whatwg.org/#interface-textencoder) tersini yapar -- bir string'i baytlara dönüştürür.

Sözdizimi şöyledir:

```js run
let encoder = new TextEncoder();
```

Desteklediği tek kodlama "utf-8"'dir.

İki metodu vardır:
- **`encode(str)`** -- bir string'den `Uint8Array` döndürür.
- **`encodeInto(str, destination)`** -- `str`'yi, `Uint8Array` olması gereken `destination` içine kodlar.

```js run
let encoder = new TextEncoder();

let uint8Array = encoder.encode("Hello");
alert(uint8Array); // 72,101,108,108,111
```

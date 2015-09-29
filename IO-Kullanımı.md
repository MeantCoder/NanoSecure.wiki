**NanoSecure Geliştirci Klavuzu**
> I/O Nedir
* PCB üzerindeki "Genel kullanıma" açık Giriş/Çıkış Birimleridir ve "**io.***" parametresi ile kullanılır.

>I/O Değişkenleri ve Anlamları

* **io.HIGH(1)** = I/O Pin'e 1 değeri verir.
* **io.LOW(1)** = I/O Pin'e 0 değeri verir.
* **io.IN(1)** = I/O Pin'i Giriş olarak ayarlar.
* **io.OUT(1)** = I/O Pin'i Çıkış olarak ayarlar.
* **io.mode(1, io.IN)** = I/O Pin'i Giriş olarak belirler.
* **io.mode(1, io.OUT)** = I/O Pin'i Çıkış olarak belirler.
* **io.read(1)** = Giriş Tipli I/O'dan değer okur.
* **io.write(1, io.HIGH)** Çıkış Tipli I/O'ya 1'değeri atar.

>I/O Kullanım Örnekleri

__I/O OUTPUT__

`io.mode(1, io.OUT)`

* Burdaki "**1**" I/O pinidir. "io.**OUT**" ise veri çıkışı yapılacağını belirtir.

__I/O INPUT__

`io.mode(2, io.IN)`

* Buradaki "**2**" I/O pinidir. "io.**IN**" ise veri girişi yapılacağını belirtir.

__I/O READ__

`io.read(2)`
* Buradaki "**2**" I/O pinidir. io.**read**" ise 2 numaralı I/O'dan veri okunacağını belirtir.

__I/O WRITE__

`io.write(1, io.HIGH)`
* Buradaki "**1**" I/O pinidir. io.**write** ise 1 numaralı I/O'ya değer yollar "**HIGH**" çıkış verir.

__Basit I/O Örneği__

* Elimizde 1 PIR (Positive Infra-Red) Sensör olduğunu varsayalım ve bu sensör 2. numaralı I/O pinindedir.
* PIR sensörü hareket algıladığında 1 numaralı I/O pinine bağlı LED (Light Emitting Diode) yansın.


```lua
var pir = 2
var led = 1
int deger = 0 
deger = io.read(2) -- 2 numaralı IO pinine bağlı PIR'den veri okuduk ve deger değişkenine attık.
if(deger == 1)
io.write(led, io.HIGH) -- 2 numaralı IO 1 değerini gönderdiyse LED yandı
else if(deger == 0)
io.write(led, io.LOW) -- 2 numaralı IO 0 değerini gönderdiyse LED söndü
```

* Bu şekilde yaparsak PIR 0 değerinde iken yani hareket yokken led kapalı, PIR 1 değerinde ise led açık
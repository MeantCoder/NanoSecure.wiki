**NanoSecure Geliştirci Klavuzu**


> I/O Kullanımı
* I/O Genel kullanıma açıktır ve "**io.***" parametresi ile kullanılır.

__I/O OUTPUT__

`io.mode(1, io.OUT)`

* Burdaki "**1**" I/O pinidir. "io.**OUT**" ise veri çıkışı yapılacağını belirtir.

__I/O INPUT__

`io.mode(2, io.IN)`

* Buradaki "**2**" I/O pinidir. "io.**IN**" ise veri girişi yapılacağını bilirtir.

__I/O READ__

`io.read(2)`
* Buradaki "**2**" I/O pinidir. io.**read**" ise 2 numaralı I/O'dan veri okunacağını belirtir.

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
io.write(led, io.LOW)
```

* Bu şekilde yaparsak PIR 0 değerinde iken yani hareket yokken led kapalı, PIR 1 değerinde ise şed açık
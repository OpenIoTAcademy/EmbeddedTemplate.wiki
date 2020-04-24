Open IoT Academy kod gelistirirken belirli stile gore gelistirir, buradaki amac ayni anda birden fazla kisi tarafindan gelistirilen yazilimda belirli tutarliligin ve disiplinin olmasidir. Bu tutarlilik kodun okunmasini ve bakimini kolaylastiracaktir. 

## C Coding Style

### 1. Kodlama Standardi
Kodlamada C99 standardi kullanilmalidir.

### 2. Satir Genisligi

Bir satir 80 karakter ile sinirlandirilmalidir. Her ne kadar DOS gunlerinden kalmis bir gelenek olsa da, bu tercih edilen bir kisitlamadir boylece bir ekran bolunerek ayni anda birden fazla dosya ile calisilabilir. 

Bu kural cok kati bir kural degildir, eger satiri cok fazla bolmek okunabilirligi bozuyor ise okunabilirlik oncelikle olmalidir ve satir 80 karakteri gecebilir. 

_Gunumuzde bir cok modern IDE (Keil uVision, Visual Studio, Eclipse) editorlerde satir limitini (bizim durumumuzda 80 karakter) gosteren dikey bir cizgi cizebilmektedir. Kodlamaya baslamadan once IDE uzerinde bu ayarin yapilmasi tavsiye edilir._

### 3. Parantezler
Tutarlilik acisindan parantezler dikey olarak hizzalanmalidir. 

```
void function(void)
{
}
```

```
if (condition)
{
}
```
   
```
do
{
} while (condition);
```

if kosullarinin icerigi tek satir da olsa yine de parantez kullanilmalidir. 

```
if (condition)
{
    return 0;
}
```

### 4. Girinti (Indentation)
Intendation icin 4 bosluk(space) karakteri kullanilmamalidir. Kesinlikle TAB kullanilMAmalidir.

```
void function(void)
{
    if (condition)
    {
    }
}
```

_Modern IDE'ler TAB'lari bosluk karakteri ile otomatik degistirecek opsiyonlari sunmaktadir, ayrica bir TAB'in kac bosluk karakteri ile degistirilmesi gerektigi secilebilmektedir. Burada TAB, 4 bosluk karakteri ile degistirilecek sekilde ayarlarin yapilmasi gerekmektedir._

switch case'lerde case switch'in alt alani oldugu icin, tutarlilik acisindan case anahtar kelimesi icin switch den sonra tekrar bir indentation eklenmelidir. Ayrica break, case'den sonra tekrar bir intendation a sahip olmalidir.

```
switch (expression)
{
    case constant1:
        break;
​    case constant2:
​        break;
    default:
        break;
}
```

### 5. Bosluklar
Her keyword ve operand/operator arasinda bosluk birakilmalidir. 

```
for (int i = 0; i < 10; i++) 
{
    if (i % 2 == 0)  { }
}
```

### 6. Isimlendirme
Degiskenler ve fonksiyonlar icin isimlendirmeler Camel Case formatinda olmalidir boylece birden fazla kelimeden olusan isimlerde kelimeler kolayca ayirt edilebilir.

Isimlendirmeler de okunabilirligi dusuren kisaltmalar (e.g. memcmp) ya da yaygin kullanilsa da anlam belirtmeyen isimler (i ve j gibi) isimlendirmeler kullanilmamalidir.

Isimlendirmeler olabilidigince acik olmalidir, uzun olmasi problem degildir, self-commenting code extradan herhangi bir aciklamaya dahi ihtiyac duymadan anlasilabilir olmalidir. 

Dosyaya ozgu (static/private) nesneler kucuk harfle baslamalidir. 

```
   static void getUartHWInstance(void)
   {
   ​    int index;
   ​    int stateForCase;
   }
```
   
Tum projeden erisilebilir (public) degiskenler buyuk harfler ile baslamalidir. 

```
   void UartSend()
   {
   }
```

Projeler hiyerarsiye ve modulleri iceren tasarimsal bloklara sahip olabilir bu durumda her bir katman alt cizgi ile ayrilabilir. 

```
   void Kernel_FWUpgrade_StartDownload()
   {
   }
```

Constant degiskenler yine Camel Case formatinda olmalidir ama yerel bir nesne de olsa buyuk harf ile baslamalidir. Sadece eger fonksiyon parametresi ise kucuk harf ile baslayabilir. 

```
   void function (int valInt, const char* valConstChar)
   {
   ​    const unsigned int ConstantVal = 0xFFFFFFFF;
   ​    int nonConstantVal;
   }
```

C definelari ve macrolar tamamen buyuk harfler ile tanimlanmalidir. 

```
   #define XMODEM_STX		0x2

   #define GET_FIELD_OFFSET(...)
```

### 7. Fonksiyonlardan Geri Donus

Eger bir fonksiyon herhangi bir dinamik kaynak yaratmiyor ve yonetmiyorsa, herhangi bir anda(ornegin hata) fonksiyondan return anahtar kelimesi ile geri donebilir. 

Aksi halde fonksiyonlar tum yaratilan kaynaklari iade edecegi bir block olusturmali ve hata durumunda goto anahtar kelimesi once kaynaklari iade etmeli sonra da hata mesaji donmeli.

```
   int function()
   {
   ​    uint8* data1;
   ​    uint8* data2;
   ​    uint8* data3;
   ​    int result;

   ​    data1 = malloc(10);
   ​    if (data1 == NULL)
   ​    {
   ​        result = -1;
   ​        goto error;
   ​    }

   ​    data2 = malloc(10);
   ​    if (data2 == NULL)
   ​    {
   ​        result = -2;
   ​        goto error;
   ​    }

   ​    data3 = malloc(10);
   ​    if (data3 == NULL)
   ​    {
   ​        result = -3;
   ​        goto error;
   ​    }

   ​    return 0;

   error:
      if (data1 != NULL)
      {
   ​        free(data1);
      }
      if (data2 != NULL)
      {
   ​        free(data2);
      }
      if (data3 != NULL)
      {
   ​        free(data3);
      }
     return result;
   }
```
   

### 8. Header File Guards

Header (.h) dosyalari pre-processor koruyuculara sahip olmalidir. 

Ornegin dosya adi DrvUart ise asagidaki gibi olmalidir. 

```
   #ifndef __DRV_UART_H
   #define __DRV_UART_H

   /* Header content here */

   #endif /* __DRV_UART_H */
```

### 9. Yorumlar

Tum yorumlar sadece /* ile baslamali ve */ ile bitmelidir. // ile baslayan yorumlar olmamalidir.

```
    void function (void)
    {
    ​    /* Comments Here */
    }
```

### 10. Dosya ve Fonksiyon Headerlari
Koddan API a dair otomatik dokumantasyon hazirlamak icin Dosya ve Fonksiyon headerlari doxygen sitilinde olmalidirlar. 

Ornekler asagidaki gibidir.

Dosya Headeri
```
/**
 * @file Uart.h
 * @brief Uart Driver Interface
 *
 */
```

Fonksiyon Headeri
```
/**
 * @brief This function does something
 *
 * @param arg1 Argument 1
 * @param arg2 Argument 2
 * @param arg3[out] Argument 3 to get something out
 *
 * @retval 0 if success
 * @retval 1 if case 1 fails
 * @retval 2 if case 2 fails
 */
int function(char arg1, int arg2, int* arg3)
{
    if (fail1)
    {
        return -1;
    }

    if (fail2)
    {
        return -2;
    }

    return 0;
}
```
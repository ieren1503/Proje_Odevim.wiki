
Bu proje, Raspberry Pi 3 ile Bigisayar arasındaki haberleşmeyi sağlamak üzere tasarlanmıştır.

Bu projede veri olarak karşı tarafa gönderilen zaman ve lokasyon bilgisidir. Bu sadece bir örnektir. İstediğiniz tipte, istediğiniz yapıda veri alışverişi TCP/IP ekosistemi ile yapılabilir.

Burada iki tane cihaz kullanılmasına rağmen teorik olarak birden fazla cihazla da server/client yapısı bağlamında bir sistem oluşturulabilir.

**Server Tarafı **


İlk olarak Rasberry cihazımızı ayarlıyoruz. Burada Geany IDEsinden yararlandık.

![geany kurulumu](https://github.com/ieren1503/Proje_Odevim/blob/main/geany1.png)

Daha sonra ise Geany de dosya açıyoruz.
![](https://github.com/ieren1503/Proje_Odevim/blob/main/geany2.png)

Daha sonra ise proje dosyamızı oluşturmaya başlıyoruz.

![](https://github.com/ieren1503/Proje_Odevim/blob/main/geany3.png)


- "serversocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)" yapısı ile socket nesnesi oluşturulmuştur.

- " host = '192.168.1.38' " Bu tanım ile rasperry ait olmak zorunda olan(client o çünkü) ip adresi tanımlanmıştır.

- "port = 2613" Bu tanım ile yukarıda belirtilen ip adresine ait port numarası oluşturulmuştur. Bu port üzerinden haberleşme sağlanmıştır. Herhangi bir 
   port numarası belirlenebilir.
- " serversocket.bind((host, port)) " yukarıda belirtilen bilgilere göre server soketi oluşturulmuştur.

- Projede birden fazla değer almak için "while" döngüsü kullanılmıştır. "Try-Exception" yapısı ise olası bağlantı problemlerini ortadan kaldırmak için kullanılmıştır.

- " g = geocoder.ip('me') " kendi ip numaramıza bağlı lokasyon bilgisini geocoder kütüphanesi vasıtası ile bu şekilde alınmıştır.

- string_1 = str(g.city)

- string_2 = str(datetime.datetime.now())  yapıları ile hem şehir bilgisini hemde o zamana ait olan gün ve saat bilgisini birer string değişkenine argüman olarak aktarılmıştır. 

- " (clientsocket, address) = serversocket.accept() " bu satırda soket doğrulaması tamamlanmıştır ve veri gönderilmesi işlemine geçilecektir.

- " data_total = string_1 + string_2 " iki string değişkeni de birleştirilmiştir.

- " clientsocket.send(data_total.encode()) " client için yukarıdaki toplam string argümanı gönderilmiştir.

**Client Tarafı**

Bu kısımda Anaconda yapısı ve onunla birlikte de Spyder IDE'sini kullanmış bulunmaktayım. Windows tarafında belirli olduğu için kurulum aşamaları sadece anaconda navigator kısmından bu ideyi nasıl kurarız onu resim ile göstermek istiyorum. Bilgisayarın başlat kısmında anaconda yazarsanız orada navigator programını göreceksiniz. 

![](https://github.com/ieren1503/Proje_Odevim/blob/main/anaconda_2.png)

Daha sonra ise buradan Spyder IDE sinin açılımını yapabilirsiniz.

![](https://github.com/ieren1503/Proje_Odevim/blob/main/anaconda.png)


Daha sonra ise Spyder vasıtası ile programınızı yazabilirsiniz. 

![](https://github.com/ieren1503/Proje_Odevim/blob/main/spyder_2.png)

- Başlangıç tanımlamaları yani ip ve port numaraları server tarafı ile aynı olmak mecburiyetindedir.
- " clientsocket.connect((host,port)) " yapısı ile belirtilen ip ve port numarasına bağlanmıştır.
- " start_time = time() " server verisinden alınan gecikme zamanı ölçümü için bu nesne oluşturulmuştur.
- "clientsocket.recv(1024)" ile gelen veri alınmıştır.
- "print("Trial {}, delay: {} seconds ".format(i,time() - start_time)) " veri alındıktan sonra gönderilme ve alınma zamanı arasındaki gecikme - hesaplanmıştır.
- Bu kısımda da herhangi bir bağlantı problemini engellemek için try-exception yapısı kullanılmıştır.

Sonuç olarak Raspberry tarafında bu ekran;

![](https://github.com/ieren1503/Proje_Odevim/blob/main/server_k%C4%B1sm%C4%B1.png)


- Windows Tarafında ise bu ekran çıkmalıdır.

![](https://github.com/ieren1503/Proje_Odevim/blob/main/client_k%C4%B1sm%C4%B1.png)


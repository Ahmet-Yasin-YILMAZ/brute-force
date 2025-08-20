# Brute Force Saldırı Raporu - DVWA (Damn Vulnerable Web Application)


# Hedef
- IP: `http://10.0.2.15`
- Uygulama: DVWA
- Modül: Brute Force (Login Saldırı Modülü)
- Güvenlik Seviyesi: Low

# Kullanılan Araçlar
- Kali Linux
- Burp Suite Community Edition
- Web Browser (Firefox)
- Wordlist (password wordlist)


-------------------


# 1. Sniper Attack Yöntemi

## Amaç:
Kullanıcı adı kısmı sabit bırakılıp parola alanında tek parametreye payload uygulanarak doğru parolanın bulunması amaçlanmıştır.

## Yapılandırma:
- Request Type: `GET`
- Target: `/DVWA/vulnerabilities/brute/`
- Position: `password` parametresi
- Payloads: [`admin` , `123456` , `qwerty` , `abcde` , `toor` , `password` , `root` , `dvwa`]


## Sonuç:
- Doğru şifre başarıyla bulundu.
- Response uzunluğu (`length`) değeri analiz edilerek tespit yapıldı. Yanlış şifre denemelerinde `length` değerleri 5029 ve 5030 dönerken, doğru şifre kullanımında `length` değeri 5073 dönmüştür. Intruder'dan çıkan değerler Repeater'a gönderilmiştir. Repeater'ın Render kısmında sonuçlar değerlendirilmiş ve doğru şifrenin doğru ekran görüntüsü ile eşleşip başarılı giriş yapıldığı gözlemlenmiştir.


-------------------


# 2. Cluster Bomb Attack Yöntemi

## Amaç:
Hem kullanıcı adı hem de şifre alanlarına kombinasyonlu brute force uygulanması.

## Yapılandırma:
- Position: `username` ve `password`
- Payload Set 1: [`merhaba`, `qwerty`, `abcde`, `admin`]
- Payload Set 2: [`admin` , `123456` , `qwerty` , `abcde` , `toor` , `password` , `root` , `dvwa`]

## Sonuç:
- `username=admin` ve `password=password` kombinasyonu doğru giriş olarak belirlendi.
- Cevap boyutu ve `length` farklarıyla analiz edildi. Yanlış kullanıcı adı ve şifre denemelerinde `length` değerleri 5029 ve 5030 dönerken, doğru denemlerde `length` değeri 5073 dönmüştür. Intruder'dan çıkan değerler Repeater'a gönderilmiştir. Repeater'ın Render kısmında sonuçlar değerlendirilmiş ve doğru şifrenin doğru ekran görüntüsü ile eşleşip başarılı giriş yapıldığı gözlemlenmiştir.



## Önerilen Güvenlik Önlemleri
- Brute force koruması için CAPTCHA entegrasyonu
- Hesap kilitleme mekanizması (ör. 5 yanlış denemede geçici bloke)



-------------------


# Hazırlayan
**Ad Soyad:** Ahmet Yasin YILMAZ
**Tarih:**  28.07.2025
**Araçlar:** Burp Suite – DVWA – Kali Linux

# Active Directory Centralized Management

![Active Directory Diagram](active-directory-centralized-management.drawio%20(1).png)


## 📌 Proje Hakkında

Bu proje, Microsoft Active Directory Domain Services (AD DS) kullanılarak oluşturulan merkezi yönetim mimarisini göstermektedir.

Diyagram, bir kuruluş içerisindeki kullanıcıların, departmanların ve yönetim hesaplarının merkezi olarak nasıl yönetildiğini görselleştirmek amacıyla hazırlanmıştır.

---

## 🏛️ Mimari Bileşenler

### Active Directory Domain Controller (DC)

Domain içerisindeki kullanıcıların, bilgisayarların ve güvenlik politikalarının merkezi olarak yönetildiği sunucudur.

### Domain Admin

Domain üzerinde en yüksek yetkiye sahip yönetici hesabıdır. Kullanıcı yönetimi, grup ilkeleri ve sistem yönetim işlemlerini gerçekleştirir.

### Domain

```text
abc.local
```

Active Directory ortamının etki alanı (domain) adıdır.

### Organizational Units (OU)

Departmanların mantıksal olarak ayrılmasını sağlar.

Bu diyagramda:

- Pazarlama Birimi (OU)
- Muhasebe Birimi (OU)

yer almaktadır.

### Domain Users

Domain içerisinde kimlik doğrulaması yapan kullanıcı hesaplarıdır.

Örnek kullanıcılar:

```text
abc\ali
abc\mehmet
abc\ayşe
abc\beyza
abc\melih
```

---

## ⚠️ Saldırı Senaryosu

Diyagramda örnek olarak bir saldırgan (Attacker) gösterilmiştir.

Bu senaryo, saldırganların genellikle yüksek yetkili hesapları (Domain Admin) hedefleyerek Active Directory ortamına erişmeye çalıştığını anlatmak amacıyla eklenmiştir.

---

## 🛠️ Kullanılan Araçlar

- draw.io (diagrams.net)
- GitHub

---

## 🎯 Amaç

Bu çalışma;

- Active Directory mantığını öğrenmek,
- Merkezi yönetim kavramını anlamak,
- Domain yapısını görselleştirmek,
- Siber güvenlik ve sistem yönetimi çalışmalarında referans oluşturmak

amacıyla hazırlanmıştır.

---




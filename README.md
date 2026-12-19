# Web_Security_and_BugBounty_notes-SKYWARE
Personal Web Security &amp; Bug Bounty study notes in Azerbaijani (OWASP, XSS, SQLi, SSRF, Request Smuggling, Deserialization &amp; more).

> **Şəxsi Tədris Qeyd Dəftəri (Daim Yenilənən Sənəd)**  
> Bu qeydləri hazırlamaq üçün **3 ay** vaxt sərf etdim. Əvvəlcə tamamilə özüm üçün — web-in necə işlədiyini dərindən başa düşmək, müsahibələrə hazırlaşmaq və lab-ları həll edərkən istinad etmək məqsədilə Azərbaycan dilində (texniki terminlər İngilis dilində olmaqla) yazmışam. Sonradan öyrənən digər insanlara da faydalı olması üçün ictimai şəkildə paylaşmağa qərar verdim. Öyrəndikcə və yeni lab-lar tamamladıqca bu sənədi yeniləməyə və genişləndirməyə davam edəcəyəm.

## Təşəkkür və İstifadə Olunan Mənbələr

Bu 3 aylıq müddətdə mövzuların məntiqini düzgün qavramağımda və öyrənmə yol xəritəmi (roadmap) qurmağımda mənə ən böyük dəstək olan **MDI Sec (Mehmet Dursun İnce)** və **Gökhan Güzelkokar**-a xüsusi təşəkkür edirəm. Onların dərslərini şəxsən izləyərək bu qeydləri hazırladım və hər ikisi mənim üçün əla bir bələdçi oldu.

* **MDI Sec (Mehmet Dursun İnce)** — Xüsusi təşəkkür
* **Gökhan Güzelkokar** — Xüsusi təşəkkür

Digər dəyərli platformalar və mənbələr:

* **PortSwigger Web Security Academy**
* **HackerOne**
* **OverTheWire (Natas)**
* **NahamSec**
* **HEXDUMP** və **Ryan John**
* **GitHub İcması:** [LeonardoE95/OSCP](https://github.com/LeonardoE95/OSCP) və [ssrdio/SecureBank](https://github.com/ssrdio/SecureBank)

---

## Xəbərdarlıq (Disclaimer)

Bu repozitoriyadakı bütün qeydlər, payload-lar və texnikalar yalnız **təhsil məqsədilə** və **icazəli testlər** (CTF-lər, şəxsi lab-lar və açıq scope-u olan legal bug bounty proqramları) üçün nəzərdə tutulub.

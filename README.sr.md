# MB Contact Form

[![Package version](https://img.shields.io/badge/package-1.2.3-0A66C2.svg)](composer.json)
[![Magento](https://img.shields.io/badge/Magento-2.4.9-EE672F.svg?logo=magento&logoColor=white)](https://github.com/marvikonvic/MB_ContactForm)
[![PHP](https://img.shields.io/badge/PHP-8.1--8.6-777BB4.svg?logo=php&logoColor=white)](https://www.php.net/)
[![License](https://img.shields.io/badge/license-GPL--3.0--or--later-6F42C1.svg)](LICENSE.md)

**Srpski** · [English](README.md)

MB Contact Form omogućava prilagođavanje kontakt forme kroz Magento administraciju, bez menjanja koda.

## Sadržaj

- [1. O modulu](#mb-contact-form)
- [2. Šta je novo](#2-šta-je-novo)
- [3. Ključne funkcije, tehnologije, preduslovi i kompatibilnost](#3-ključne-funkcije-tehnologije-preduslovi-i-kompatibilnost)
  - [3.1 Zašto je modul koristan za administratore prodavnica?](#31-zašto-je-modul-koristan-za-administratore-prodavnica)
  - [Ključne funkcije](#ključne-funkcije)
  - [Tehnologije](#tehnologije)
  - [Preduslovi](#preduslovi)
  - [Kompatibilnost](#kompatibilnost)
- [4. Instalacija](#4-instalacija)
  - [Instalacija putem Composera](#instalacija-putem-composera)
  - [Ručna instalacija](#ručna-instalacija)
  - [Aktiviranje modula](#aktiviranje-modula)
- [5. Ažuriranje](#5-ažuriranje)
- [6. Uklanjanje](#6-uklanjanje)
- [7. Upotreba](#7-upotreba)
  - [Prvo podešavanje](#prvo-podešavanje)
  - [CMS Widget](#cms-widget)
  - [Validacija](#validacija)
  - [Cache i bezbednost](#cache-i-bezbednost)
- [8. Konfiguracija](#8-konfiguracija)
  - [Naslov i uvodni tekst emaila](#naslov-i-uvodni-tekst-emaila)
- [9. Demo i snimci ekrana](#9-demo-i-snimci-ekrana)
  - [Demo](#demo)
  - [Snimci ekrana](#snimci-ekrana)
- [10. Preuzimanje arhive](#10-preuzimanje-arhive)
- [11. Dokumentacija](#11-dokumentacija)
- [12. Licenca](#12-licenca)

## 2. Šta je novo

Composer metapodaci na grani `main` navode verziju paketa **1.2.3** i prošireni PHP opseg 8.1–8.6. Ovaj repozitorijum nudi GitHub arhivu grane. Opcija za prikaz podataka o prodavnici nalazi se na zasebnoj grani `feature/store-information`.

[Pogledajte granu sa Store Information funkcijom](https://github.com/marvikonvic/MB_ContactForm-StoreInformation/tree/feature/store-information).

## 3. Ključne funkcije, tehnologije, preduslovi i kompatibilnost

### 3.1 Zašto je modul koristan za administratore prodavnica?

Administratori prodavnice mogu da upravljaju poljima forme, isporukom mejla i zaštitom od spama iz Magento Admin panela.

### Ključne funkcije

- Full Page Cache kompatibilan CMS widget.
- Responsive i Hyvä kompatibilan storefront bez RequireJS-a, jQuery-ja i Knockout-a.
- Konfiguracija po Default, Website i Store View nivou.
- Vidljivost forme po customer grupama, uključujući `NOT LOGGED IN`.
- Dodavanje polja, podešavanje obaveznih unosa i pravila validacije.
- Izmenjivi nazivi standardnih polja i mogućnost dodavanja `text`, `textarea` i `select` polja.
- Izmenjivi `Sender Email`, `Sender Name` i `Recipient Email`.
- Magento `Email Template` izbor za izgled email obaveštenja.
- Google reCAPTCHA v2 Checkbox i Cloudflare Turnstile sa serverskom proverom tokena.
- Prilagodljiva success poruka, success URL i newsletter URL.
- Engleski izvorni tekstovi i srpski Latinica prevodi preko `sr_Latn_RS.csv`.
- Admin konfiguracija dostupna samo Full Access administratorima.
- Mogućnost prijave na newsletter nakon slanja poruke.
- Instalacija i ažuriranje preko GitHuba i Composera.

### Tehnologije

Magento CMS widgeti, Magento šabloni transakcionih mejlova, PHP i JavaScript na prodavnici.

### Preduslovi

Magento instalacija, PHP verzija koju podržava to Magento izdanje i Composer ili arhiva modula. Opseg zavisnosti paketa je u [Composer zahtevima](composer.json).

### Kompatibilnost

- **PHP:** Composer manifesti dozvoljavaju PHP 8.1.x, 8.2.x, 8.3.x, 8.4.x, 8.5.x i 8.6.x. PHP 8.6.x obuhvaćen je izdvojenim proverama u MB_ContactForm. Izabrana verzija PHP-a mora odgovarati instaliranoj Magento verziji.
- **Magento:** potvrđeno na Magento 2.4.7-p3 i Magento 2.4.9.
- **Teme:** podrška za Hyvä, Luma i Breeze Evolution. Staging provera na Hyvä okruženju navedena je ispod; na Breeze Evolution temi potvrđeni su slanje kontakt forme i uspešna isporuka mejla.

#### Kompatibilnost i testovi u MB_ContactForm

Na grani `main` repozitorijuma MB_ContactForm Composer manifesti navode verziju **1.2.5** i dozvoljavaju PHP **8.1–8.6**. Za Magento 2.4.9 staging provera koristi PHP **8.5.4**. PHP 8.6 obuhvaćen je izdvojenim proverama modula. [README za MB_ContactForm](https://github.com/marvikonvic/MB_ContactForm/blob/main/docs/magento-php-compatibility.md#srpski)

| Magento serija | PHP verzije za `main` | Potvrđene provere modula |
| --- | --- | --- |
| 2.4.4 | 8.1.x | Originalne 2.4.4 klase + PHP 8.1.34: 67 testova / 198 provera |
| 2.4.5 | 8.1.x | Originalne 2.4.5 klase + PHP 8.1.34: 67 testova / 198 provera |
| 2.4.6 | 8.1.x, 8.2.x | Originalne 2.4.6 klase + PHP 8.1.34 i 8.2.33: po 67 testova / 198 provera |
| 2.4.7 | 8.2.x, 8.3.x | Staging: 2.4.7-p3 + PHP 8.3.33; izolovano: 2.4.7-p8 + PHP 8.2.33 |
| 2.4.8, uključujući 2.4.8-p5 | 8.3.x, 8.4.x | Originalne 2.4.8-p5 klase + PHP 8.4.27: 67 testova / 333 provere |
| 2.4.9 | 8.5.x | Staging: 2.4.9 + PHP 8.5.4 |

Staging tabela u MB_ContactForm za Magento **2.4.7-p3** i PHP **8.3.33** navodi modul **1.2.4** i Hyvä Theme Module **1.5.5**. Dodatna staging kombinacija je **Magento 2.4.9 sa PHP 8.5.4**. [Staging okruženja u MB_ContactForm](https://github.com/marvikonvic/MB_ContactForm/blob/main/docs/magento-php-compatibility.md#srpski)

- [Detalji izdvojenih Magento i PHP provera](https://github.com/marvikonvic/MB_ContactForm/blob/main/docs/magento-php-compatibility.md#srpski)
- [Rezultati funkcionalnih i osnovnih bezbednosnih testova](https://github.com/marvikonvic/MB_ContactForm/blob/main/docs/functional-security-test-results.md#srpski)
- [Dodatne QA provere od 10. septembra 2026.](https://github.com/marvikonvic/MB_ContactForm/blob/main/docs/qa-checks-2026-09-10.md#srpski)

#### Testirano na staging okruženju

| Komponenta | Verzija |
| --- | --- |
| MB Contact Form | 1.2.3 |
| PHP | 8.3.33 / 8.5.4 |
| Magento | 2.4.7-p3 / 2.4.9 |
| Hyvä Theme Module | 1.5.2 / 1.5.5 |
| Breeze Evolution | Tačna verzija nije potvrđena; Composer opseg: `^3.1` |

## 4. Instalacija

Izaberite jedan način instalacije. Composer i Magento komande pokrenite iz korena Magento projekta.

### Instalacija putem Composera

```bash
composer config repositories.mb-contact-form vcs https://github.com/marvikonvic/MB_ContactForm-StoreInformation.git
composer require mb/module-contact-form:dev-main --prefer-dist
```

### Ručna instalacija

Preuzmite [arhivu izvornog koda](https://github.com/marvikonvic/MB_ContactForm-StoreInformation/archive/refs/heads/main.zip) i kopirajte direktorijum `app/code/MB/ContactForm/` iz arhive u `app/code/MB/ContactForm/` u Magento projektu. Datoteka `registration.php` mora da se nalazi direktno u tom direktorijumu.

### Aktiviranje modula

```bash
bin/magento module:enable MB_ContactForm
bin/magento setup:upgrade
bin/magento cache:clean
```

U produkciji pokrenite `bin/magento setup:di:compile` i rasporedite statičke resurse za aktivne teme i jezike kroz redovan proces objave.

## 5. Ažuriranje

Za Composer instalaciju sa ove grane pokrenite `composer update mb/module-contact-form --with-dependencies` iz korena Magenta. Za ručnu instalaciju zamenite `app/code/MB/ContactForm/` aktuelnom kopijom iz ovog repozitorijuma. Zatim pokrenite Magento komande za nadogradnju, pripremu i keš iz odeljka Instalacija. Pri prelasku sa 1.0.x proverite prilagođene šablone i nazive polja jer od 1.2.0 polje `name` zamenjuje `firstname` i `lastname`.

## 6. Uklanjanje

Uklonite widget iz CMS stranica i blokova koji ga koriste. Pokrenite `bin/magento module:disable MB_ContactForm` iz korena projekta. Zatim pokrenite `composer remove mb/module-contact-form` za Composer instalaciju ili premestite direktorijum ručno instaliranog modula iz `app/code`. Potom pokrenite `bin/magento setup:upgrade` i `bin/magento cache:clean`, kao i redovne produkcione korake ako su primenljivi.

## 7. Upotreba

### Prvo podešavanje

Uključite kontakt formu za izabrani Store View, podesite adresu primaoca i pošaljite probnu poruku posle dodavanja widgeta.

### CMS Widget

Widget se može dodati kroz Page Builder / Insert Widget ili direktno u sadržaj CMS stranice ili bloka:

```text
{{widget type="MB\ContactForm\Block\Widget\Form"}}
```

### Validacija

Pravila ispod su početna pravila; za opciona standardna polja mogu se promeniti u tabeli.

- Poruka: latinična i ćirilična slova, ASCII brojevi, razmaci, novi redovi i interpunkcija.
- Ime i prezime: latinična i ćirilična slova i razmaci.
- Email: stroga browser i serverska email validacija.
- Kompanija: latinična i ćirilična slova, ASCII brojevi i razmaci.
- Telefon: samo ASCII brojevi.
- Kinesko, tajlandsko, hebrejsko, arapsko, grčko i druga nepodržana pisma se odbijaju u poljima ograničenim na slova.

Ista pravila se primenjuju u browseru i ponovo na serveru.

### Cache i bezbednost

- Widget ostaje cacheable i poštuje Magento customer-group HTTP context.
- Success stranica je namerno `cacheable="false"` jer jednokratno čita poslati email iz sesije.
- POST endpoint proverava form key, status modula, customer grupu, sva polja i CAPTCHA token.
- Korisnički podaci se escape-uju u PHTML i email template-u.
- CSP pravila dozvoljavaju CAPTCHA hostove, dok se newsletter `form-action` origin dodaje dinamički samo na success stranici.
- Success stranica koristi `NOINDEX,FOLLOW`.

## 8. Konfiguracija

Konfiguracija se nalazi na:

```text
Stores > Configuration > MB Contact Form > Contact Form
```

Tu se podešavaju:

1. status modula i dozvoljene customer grupe;
2. naslov forme i nazivi polja;
3. email pošiljaoca, primaoca i Magento Email Template;
4. dodatna polja i njihova validacija;
5. Google reCAPTCHA ili Cloudflare Turnstile ključevi;

   **Napomena:** pre unosa ključeva izaberite odgovarajući **Store View** u biraču scope-a. Proverite CAPTCHA provajdera i oba ključa za prodavnicu na kojoj je forma prikazana; obratite pažnju na nasleđivanje vrednosti. Sačuvajte konfiguraciju, očistite cache i proverite slanje forme.

6. success poruka, success URL i newsletter podešavanja.

### Naslov i uvodni tekst emaila

U **General Settings** podesite **Email Subject** i **Email Introduction** za odgovarajući Store View. Subject podržava `%store_name`; prazan Subject koristi podrazumevani naslov. Uvod je običan tekst sa prelomima redova; prazna vrednost ga skriva. Ugrađeni email šablon automatski koristi oba polja.

Za već kopiran šablon u **Marketing > Communications > Email Templates**, postavite Template Subject na `{{var email_subject|raw}}`, a postojeći uvodni pasus zamenite sledećim:

```html
{{depend email_intro}}
<p>{{var email_intro|escape|nl2br}}</p>
{{/depend}}
```

Dostupno od verzije `1.2.3`.

## 9. Demo i snimci ekrana

### Demo

[Isprobajte kontakt formu](https://stagento.com/kontakt) — Trenutno samo Frontend.

### Snimci ekrana

Prikazi sa staging okruženja.

#### Kontakt forma na Hyvä temi

![Kontakt forma na Hyvä temi](docs/screenshots/contact-form.png)

#### Mobilni prikaz — naslov i polja forme

<img src="docs/screenshots/contact-form-mobile-top.png" alt="Mobilni prikaz kontakt forme — naslov i polja" width="390">

#### Mobilni prikaz — dodatna polja, Turnstile i Submit

<img src="docs/screenshots/contact-form-mobile-submit.png" alt="Mobilni prikaz dodatnih polja, Turnstile zaštite i Submit dugmeta" width="390">

#### Popunjena forma sa dodatnim poljima i Turnstile zaštitom

![Popunjena forma sa dodatnim poljima i Turnstile zaštitom](docs/screenshots/contact-form-filled.png)

#### Validacija imena i prezimena

![Validacija imena i prezimena](docs/screenshots/name-validation.png)

#### Validacija email adrese

![Validacija email adrese](docs/screenshots/email-validation.png)

#### Potvrda slanja i newsletter prijava

![Potvrda slanja i newsletter prijava](docs/screenshots/success-newsletter.png)

#### Email obaveštenje sa porukom i dodatnim poljima

![Email obaveštenje sa porukom i dodatnim poljima](docs/screenshots/email-notification.png)

#### Admin podešavanja, dodatna polja i CAPTCHA

![Admin podešavanja, dodatna polja i CAPTCHA](docs/screenshots/admin-settings.png)

#### Zaštita od spama

![Zaštita od spama](docs/screenshots/spam-protection.png)

#### CMS widget kod

![CMS widget kod](docs/screenshots/widget-code.png)

#### Field Labels

![Field Labels](docs/screenshots/field-labels.png)

#### Email zaglavlja i Mailpit HTML compatibility provera

Screenshot prikazuje `From`, `To` i `Reply-To` zaglavlja koja dobijaju email klijenti, kao i Mailpit `HTML Check` rezultat kompatibilnosti ugrađenog email šablona.

![Email zaglavlja i Mailpit HTML compatibility provera](docs/screenshots/mobile-form.png)

## 10. Preuzimanje arhive

[Preuzmite ZIP arhivu grane main](https://github.com/marvikonvic/MB_ContactForm-StoreInformation/archive/refs/heads/main.zip).

## 11. Dokumentacija

Kompletna tehnička dokumentacija i staging kontrolna lista nalaze se u [README fajlu modula](app/code/MB/ContactForm/README.md).

- [Istorija verzija](docs/changelog.sr.md)
- [Izveštaj o kompatibilnosti i proverama u osnovnom repozitorijumu](https://github.com/marvikonvic/MB_ContactForm/blob/main/docs/magento-php-compatibility.md#srpski)

## 12. Licenca

Modul se distribuira pod [GNU General Public License, verzija 3 ili bilo koja novija verzija](LICENSE.md) (`GPL-3.0-or-later`). Copyright © 2026 MB.

Nosilac autorskih prava dozvoljava korišćenje i ranijih izdanja MB Contact Form modula pod licencom GPL-3.0-or-later.

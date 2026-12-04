# Dunav GP

3D F1 trka za TV i telefon. TV prikazuje stazu i bolid iz kokpita, a telefon je samo kontroler: naginješ ga levo-desno da skrećeš, a gas i kočnicu doziraš palčevima.

**Igraj:** https://raw.githack.com/freelife0305ab-tech/invisibleblocks/ccr-39c19f29-v8yl4p/f1-igra/index.html

## Kako da igraš na TV-u (telefon je samo kontroler)

Potrebni su Android telefon sa Chrome-om i Chromecast ili TV sa ugrađenim Chromecast-om, na istoj Wi-Fi mreži.

1. Otvori link na telefonu u Chrome-u.
2. Pritisni **Poveži TV (Chromecast)** i izaberi svoj TV. TV sam otvara igru.
3. Na telefonu izaberi tim i pritisni **START TRKE NA TV-u**.
4. Dok se pale svetla, drži telefon pravo, tada se volan kalibriše.

Ako nemaš Chromecast (na primer na iPhone-u), igra radi i uz obično preslikavanje ekrana. Tada se trka vidi i na telefonu.

## Kontrole

| Kontrola | Šta radi |
|---|---|
| Nagib telefona | Volan |
| Desna pedala | Gas; što je palac više, to je jači |
| Leva pedala | Kočnica; drži je kad stojiš da kreneš u rikverc |
| DRS | Otvara zadnje krilo na pravcu kada si manje od 1 s iza auta ispred |
| BATERIJA | Boost od 120 kW iz baterije od 4 MJ |
| CAM | Kokpit (podrazumevano, bez HALO-a), TV kamera, T-cam |

## Fizika

- Model sa 4 točka i Pacejka krivom guma. Ima elipsu trenja, prenos opterećenja napred-nazad i levo-desno, i osetljivost gume na opterećenje.
- Aerodinamika:
  - Potisak i otpor rastu sa kvadratom brzine.
  - Otvoren DRS smanjuje otpor i potisak na zadnjem krilu.
  - Iza drugog auta dobijaš zavetrinu, ali i prljav vazduh koji smanjuje potisak.
- Pogon i energija:
  - V6 od 575 kW sa 8 brzina.
  - MGU-K od 120 kW puni bateriju kočenjem.
  - Brake-by-wire drži zadati balans kočenja.
  - Gorivo se troši.
- Gume i podloga:
  - Temperatura guma ima radni prozor za meke, srednje i tvrde gume.
  - Gume se habaju (srednje oko 2–3 % po krugu); posle oko 70 % grip naglo pada.
  - Ivičnjaci, trava i šljunak imaju različit grip.
- Oštećenje prednjeg krila smanjuje potisak napred.
- Podešavanja: grip guma (50–150 %), kontrola proklizavanja i ABS.

Izmereno u igri:

| Merenje | Vrednost |
|---|---|
| 0–100 km/h | 2,7 s |
| 0–300 km/h sa baterijom | 10,8 s |
| Maksimalna brzina | 308 km/h, sa DRS-om 322 km/h |
| Kočenje 300→0 km/h | 104 m, do 5,5 g |
| Bočno ubrzanje | oko 2 g na 80 km/h, 4,7 g na 300 km/h |

Timovi, vozači i staza su izmišljeni.

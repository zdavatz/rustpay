# rustpay

Verkauf von PDFs gegen **Schweizer QR-Rechnung**, in Rust. Zuerst für die
deutsche Übersetzung von Murray Bowens «Familientherapie in der klinischen
Praxis» (adhs.expert / ganglion.ch), gedacht für alle PDFs von adhs.expert.

## Ablauf

1. **Produktseite** `/p/<id>`: Käufer gibt Name und Mailadresse an.
2. Die Kasse legt eine **Bestellung** mit eigener SCOR-Referenz (ISO 11649,
   `RF.. K00000001`) an, erzeugt die **QR-Rechnung** (SIX IG 2.3, Zahlteil mit
   Empfangsschein) und **mailt** sie mit PDF-Anhang; Kopie an `mail.kopie`.
3. **Freigabe von Hand**: Zahlung im E-Banking anhand der Referenz prüfen,
   auf `/admin` (HTTP Basic Auth) «bezahlt – Link senden» klicken.
4. Der Käufer erhält einen **Download-Link** (`/d/<64 Hex-Zeichen>`),
   `gueltig_tage` lang gültig. Die PDFs liegen ausserhalb des
   Webverzeichnisses; die Kasse liefert sie aus und zählt die Downloads.

Die SCOR-Referenz erlaubt später einen automatischen Abgleich mit
camt.053/054-Auszügen (etwa über den EBICS-Client von taxtsueri).

## Bauen und testen

```bash
cargo build --release
cargo test --release            # u.a. ganzer Ablauf Bestellung → Freigabe → Download
                                # (zwei Tests brauchen Arial am macOS-Pfad, auf Linux schlagen sie fehl)
cp kasse.toml.beispiel kasse.toml   # ausfüllen
./target/release/rustpay --konfig kasse.toml --pruefen
./target/release/rustpay --konfig kasse.toml
```

## Betrieb auf ganglion.ch

- Binary nach `/usr/local/bin/rustpay`, Konfiguration `/etc/rustpay/kasse.toml`
  (Rechte 0640, Benutzer `rustpay`), Datenbank in `/var/lib/rustpay`.
- `betrieb/rustpay.service` (systemd) und `betrieb/apache-kasse.conf`
  (`ProxyPass /kasse/ http://127.0.0.1:3001/`).
- Mail über `/usr/sbin/sendmail` (msmtp → Google-Workspace-Relay, wie das
  Kontaktformular von ganglion.ch). Der Absender muss zur Domain dieses
  Workspace gehören: auf ganglion.ch nur `@ganglion.ch` (in Betrieb:
  `udavatz@ganglion.ch`). `zdavatz@ywesee.com` lehnte das Relay mit «550
  Mail relay denied» ab, rustpay meldete das als «Broken pipe» von sendmail.
  Vor dem Umstellen von Hand testen:
  `printf 'Subject: t\n\nx' | /usr/sbin/sendmail -i -f <absender> -- <an>`.
- Auf ganglion.ch: `/usr/bin/rustc` ist 1.75 und zu alt; bauen mit
  `RUSTC=/snap/bin/rustc /snap/bin/cargo build --release`. Ohne root kein
  `ProxyPass`: die Kasse hängt hinter `doc/kasse/index.php` (PHP-Proxy, im
  Repository ganglion), `basis_url = "https://ganglion.ch/kasse/index.php"`.
  Läuft im screen `rustpay`, Betriebsordner `~/rustpay-betrieb/`.
- Auf ganglion.ch läuft das Programm aus `~/rustpay-betrieb/bin/rustpay`, nicht
  aus `target/`: Im Dezember 2026 war `target/` gelöscht und gcc durch ein
  `apt-get autoremove --purge` entfernt; die Kasse lief nur noch aus dem
  Speicher. Nach dem Bauen also dorthin kopieren und neu starten:
  `screen -dmS rustpay ~/rustpay-betrieb/bin/rustpay --konfig ~/rustpay-betrieb/kasse.toml`.
  Das ist auch nach einem Neustart des Servers von Hand nötig.
- Zum Linken braucht der Build `gcc` und `libc6-dev`.
- `signatur` unter `[mail]` ist der Schluss jeder Mail samt Gruss, mehrzeilig mit
  `\n`. Ohne Angabe: «Freundliche Grüsse» und der Name des Gläubigers.
- Schriften: auf Ubuntu `fonts-liberation` (Liberation Sans).

## Sicherheit

- Download- und Rechnungs-Schlüssel: 32 Zufallsbytes aus dem Betriebssystem.
- Admin: Basic Auth, zeitkonstanter Vergleich; Freigaben nur mit passendem
  `Origin`/`Referer` (gegen Formulare von fremden Seiten).
- Mailadressen werden geprüft (keine Zeilenumbrüche, nur eine Adresse).
- `kasse.toml` (Admin-Passwort) gehört nicht ins Repository.

## Lizenz

GPL-3.0-or-later.

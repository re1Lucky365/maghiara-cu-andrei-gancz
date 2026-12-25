47501Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done
Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
      - Architecture: Deterministic, offline high-horizon forward modeling
        and global data monitoring pipeline (jump-ahead state projection,
        immutable SHA-256 hash chains, invariant policy gates, and tiered
        SQLite + ZFS rollup storage)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3.
# Nebuló — Maghiară, pas cu pas

Lecții de limba maghiară pentru vorbitori de română, într-o ediție de studiu adaptată
după [Nebuló.ro](https://www.nebulo.ro/). Site-ul este accesibil, adaptat telefoanelor
și poate fi instalat pentru învățare offline.

**[Deschide cursul](https://costineest.github.io/maghiara-cu-andrei-gancz/)**

## Cuprins

- [Ce găsești în curs](#ce-găsești-în-curs)
- [Cum îl folosești](#cum-îl-folosești)
- [Instalare și acces offline](#instalare-și-acces-offline)
- [Ce am schimbat](#ce-am-schimbat)
- [Autori și atribuire](#autori-și-atribuire)
- [Licențe](#licențe)
- [Contribuții și întreținere](#contribuții-și-întreținere)

## Ce găsești în curs

- **50 de lecții:** 11 introductive și 39 din „Maghiara cu András”.
- **76 de pagini de referință:** gramatică, vocabular, comunicare, alfabet și pronunție.
- **371 de exerciții și lecturi suplimentare**.
- **131 de înregistrări MP3**, ilustrații didactice și **87 de arhive suplimentare**
  disponibile local pentru descărcare.

[Pagina principală](https://costineest.github.io/maghiara-cu-andrei-gancz/) reunește
lecțiile și resursele și permite căutarea lor. Forumul și celelalte secțiuni comunitare
ale sursei nu sunt incluse.

## Cum îl folosești

Începe cu lecțiile introductive sau urmează cursul „Maghiara cu András”. Referințele și
exercițiile asociate se deschid din fiecare lecție.

Lecțiile au numere cu trei cifre în cadrul fiecărui curs (de exemplu, **Lecția 001**).
Cele 371 de activități au un index separat, **001–371**, în ordinea lecțiilor și apoi
a temelor de referință. Sub fiecare titlu apar toate lecțiile sau temele asociate.
Numărul activității este un reper în cuprins, nu numărul lecției; adresele paginilor
au fost păstrate.

Poți vedea răspunsurile fără să completezi mai întâi exercițiul. Pentru corectarea
automată, completează sau alege răspunsurile și apasă **„Verifică răspunsurile”**. Întrebările
cu puține variante le afișează direct și permit o singură alegere. Accentele maghiare
contează: `o`, `ö` și `ő` sunt litere diferite.

În exercițiile de completare, scrie în câmpurile subliniate din propoziții. Câmpul se
lărgește pe măsură ce scrii. Unele exerciții oferă liste cu variante de răspuns.

Pentru folosire locală, din directorul proiectului:

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Deschide apoi [http://127.0.0.1:8765/](http://127.0.0.1:8765/). Lectura funcționează și
prin deschiderea fișierului `index.html`; instalarea și salvarea offline necesită însă
un server local sau HTTPS.

## Instalare și acces offline

Pe pagina principală, secțiunea **„Învață și fără internet”** oferă două opțiuni:

1. **Adaugă site-ul pe ecranul principal**, dacă browserul permite acest lucru. Poți folosi și opțiunea
   de instalare sau adăugare pe ecranul principal din meniul browserului.
2. **Salvează cursul offline** și așteaptă confirmarea descărcării. Pachetul are
   aproximativ **22 MB** și include lecțiile, exercițiile, imaginile, fonturile și
   înregistrările MP3.

Instalarea și salvarea cursului sunt acțiuni separate. Poți opri și relua salvarea.
Arhivele RAR/ZIP, videoclipurile și serviciile externe nu sunt incluse în pachetul
offline. Jocurile din arhive necesită dezarhivare, iar compatibilitatea lor cu
browserele actuale poate varia. Vezi [ghidul pentru arhive](referinte/cum-deschizi-arhivele.html).

Browserul poate elimina datele salvate la curățarea stocării sau când spațiul este
insuficient. Verifică starea salvării înainte de a rămâne fără internet. Când apare
**„Actualizează site-ul”**, termină exercițiul curent înainte de actualizare și
verifică din nou salvarea offline.

## Ce am schimbat

- Am reorganizat materialele într-un site fără framework-uri, cu un cuprins, căutare și
  navigare comună între lecții.
- Am revizuit îndrumări și explicații în română, păstrând exemplele maghiare și
  atribuirea surselor.
- Am adaptat exercițiile pentru tastatură, am recuperat răspunsurile lipsă și am adăugat
  feedback de corectare.
- Am transcris capturile cu text în HTML, cu etichete de limbă pentru română și
  maghiară, și am păstrat materialele audio și vizuale utile.
- Am adăugat fontul Literata, text mai mare, o identitate vizuală cu măr SVG și afișare
  adaptată telefoanelor.
- Am adăugat instalare, acces offline și metadate pentru distribuirea paginilor.

Detalii despre proveniența materialelor:
[Despre ediție și surse](https://costineest.github.io/maghiara-cu-andrei-gancz/referinte/despre-editie.html).

## Autori și atribuire

Materialele originale sunt atribuite autorilor indicați de
[Nebuló.ro](https://www.nebulo.ro/faq.html#autori), un proiect
[Lkozma.net](https://www.lkozma.net/):

- **László Kozma:** site-ul, materialele și prima serie de lecții.
- **András (Andrei) Gancz:** cursul, vocabularul, comunicarea și corectura lecțiilor.
- **Judit Kozma (Vass):** materiale, ilustrații și înregistrări audio.
- **Ágnes Kozma:** înregistrări audio.

Cursul pentru vorbitori de română adaptează
[Le hongrois avec András](https://hongroisavecandras.blog4ever.com/).
[Prezentarea lui Andrei Gancz](https://costineest.github.io/maghiara-cu-andrei-gancz/referinte/despre-autor.html)
este păstrată în ediție.

Ediția este inițiată și întreținută de **Constantin Câmpean
([costinEEST](https://github.com/costinEEST))**, cu asistență tehnică OpenAI Codex. Este
o adaptare independentă; nu implică aprobarea autorilor originali.

## Licențe

Site-ul oficial [declară](https://www.nebulo.ro/faq.html#licenta) licența **Creative
Commons Atribuire–Distribuire în Condiții Identice 3.0 România (CC BY-SA 3.0 RO)**.
Materialele adaptate și contribuțiile de adaptare din această ediție păstrează aceeași
licență. Redistribuirea și adaptarea, inclusiv comercială, impun respectarea atribuirii
și a condițiilor licenței.

Vezi [LICENSE.txt](LICENSE.txt) și
[textul licenței](https://creativecommons.org/licenses/by-sa/3.0/ro/). Materialele
terților își păstrează propriile drepturi și condiții.

Fontul **Literata**, realizat de TypeTogether / The Literata Project Authors, este
inclus separat sub [SIL Open Font License 1.1](assets/fonts/literata/OFL.txt).

## Contribuții și întreținere

Sunt binevenite corecturile de conținut, îmbunătățirile de accesibilitate și sesizările
despre linkuri sau exerciții. Include pagina și un exemplu concret; conținutul nu a
trecut printr-o revizie lingvistică integrală.

Site-ul folosește HTML, CSS și JavaScript simplu, fără un pas de build pentru lectură.
Fișierele HTML sunt sursele întreținute. Fonturile și resursele necesare lecturii sunt
locale.

După modificări, formatează sursele și actualizează pachetul offline:

```sh
npx -y @biomejs/biome@2.6.8 format --write .
node tools/build-offline.mjs
npx -y @biomejs/biome@2.6.8 format --write offline-assets.js
node tools/build-offline.mjs --check
```

Instrucțiunile detaliate și comenzile de verificare sunt în [AGENTS.md](AGENTS.md) și în
skillurile locale:

- [Formatare cu Biome](.agents/skills/nebulo-biome-format/SKILL.md).
- [Unelte Python, audituri și teste](.agents/skills/nebulo-python-tools/SKILL.md).

Biome este folosit pentru formatare, Ruff pentru formatarea și lintingul Python, iar ty
pentru verificarea tipurilor. Uneltele, testele și rapoartele de audit nu sunt incluse
în cache-ul PWA.

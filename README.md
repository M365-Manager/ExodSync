<div align="center">

<img src="https://exodsync.com/assets/logo-mark.png" alt="ExodSync" width="76" height="76" />

# ExodSync

**Excel / CSV / ODS to Microsoft 365 (Entra ID) Synchronization — 100% Local on Windows**  
*Synchronisation Excel / CSV / ODS vers Microsoft 365 (Entra ID) — 100 % local sur Windows*

Built for **SMBs, schools, nonprofits, and IT service providers (MSPs)** · Freeware · Zero subscription · Zero third-party server

[![Release v2.5.0](https://img.shields.io/badge/Release-v2.5.0-1F4E79?style=for-the-badge)](https://github.com/M365-Manager/ExodSync/releases/tag/v2.5.0)
[![Windows 10/11 64-bit](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-0F172A?style=for-the-badge)](https://github.com/M365-Manager/ExodSync/releases/download/v2.5.0/Install_ExodSync_Windows.exe)
[![VirusTotal](https://img.shields.io/badge/VirusTotal-Verified_SHA--256-10B981?style=for-the-badge)](https://www.virustotal.com/gui/file/9fde724bb70407693b512ab80655a6eb522f518da15d3f38c4ed0e12dcabcc97)
[![Website](https://img.shields.io/badge/Website-exodsync.com-1F4E79?style=for-the-badge)](https://exodsync.com/en/)

[English](#english) · [Français](#francais) · [Download v2.5.0](https://github.com/M365-Manager/ExodSync/releases/latest) · [Documentation](https://exodsync.com/en/docs.html)

</div>

---

<a id="english"></a>
<details open>
<summary><h2>🇬🇧 English</h2></summary>

<div align="center">

![ExodSync v2.5.0 — Complete 5-step workflow overview](./assets/exodsync-demo-overview-en.gif)

*Raw Excel file → File Health & Pre-Sync Diagnostic → Dry-Run Preview, Auto-Licensing & 15% Safety Lock → RAM PDF/QR Credential Slips → Clean Directory & SHA-256 Audit Receipt*

</div>

### Why ExodSync?

Managing Microsoft 365 / Entra ID accounts from Excel or CSV exports usually means juggling PowerShell scripts, brittle CSV encoding bugs, or expensive cloud SaaS connectors.

**ExodSync `v2.5.0`** is a native **Windows 10 / 11 (64-bit)** desktop application that runs **100% locally** on your workstation and communicates directly with **Microsoft Graph API** using interactive delegated sign-in (OAuth 2.0 / PKCE, MFA-compatible). Every synchronization goes through an interactive **Dry-Run preview** with human validation before any change is written to your tenant.

For **schools and education tenants**, ExodSync also provides a free, zero-telemetry local alternative (or companion) to **Microsoft School Data Sync (SDS)** and per-user paid consoles such as **Teamy** for synchronizing Excel/CSV rosters (ProEco, Creos, Siècle, Pronote) to Microsoft Entra ID, automating multi-SKU licensing, printing RAM-only PDF/QR slips, and delegating front-office password resets.

### Key Capabilities (`v2.5.0`)

| Area | What ExodSync does |
| :--- | :--- |
| **Excel / CSV / ODS Sync & Cleanup** | Create, update, and clean up Microsoft Entra ID user accounts from `.xlsx`, `.xls`, `.ods`, or `.csv` files. Pseudonymized SHA-256 anchors prevent duplicates, handle homonyms cleanly, and isolate malformed rows into *Skipped rows* before any write. |
| **Pre-Sync Diagnostic & 15% Safety Lock** | Live pre-flight checks verify Microsoft Graph permissions, available license quotas, verified domains, and your signed-in role before execution. A built-in **15% mass-deletion safety lock** prevents accidental wipes from truncated exports; deletions remain reversible in the **30-day Entra ID Recycle Bin** (1-click restore built in). |
| **Automatic Multi-SKU Licensing** | Automatically assign the right Microsoft 365 SKU per profile on user creation or restoration, with automatic `usageLocation` detection, granular service-plan toggles, and non-blocking incremental consent (`LicenseAssignment.ReadWrite.All`). |
| **RAM Credential Slips (Word / PDF / QR / Outlook)** | Print millimeter-calibrated Avery labels (`.docx` / PDF) and credential slips with `office.com` QR codes, or prepare Outlook draft emails with PDF slips attached. Temporary passwords stay **strictly in RAM** (never written to logs, audit history, or persistent disk cache). |
| **2-Click Password Reset Delegation (Native Entra RBAC)** | Delegate day-to-day password resets to helpdesk or administrative staff using native Microsoft Entra ID roles (**Password Administrator** / **Helpdesk Administrator**). Restricted staff only see *Active Users* (password reset only) and *About*. |
| **Substitutes, Groups & SHA-256 Audit Receipts** | Onboard temporary staff with cloud-native protected expiry metadata (zero hidden background service), manage and archive stale groups/classes (100% compatible with free Office 365 A1, plus no-code dynamic rules on Entra ID P1/A3), and export verifiable local **SHA-256 audit receipts** (HTML/PDF, zero passwords stored). |

### Installation & Cryptographic Verification (`v2.5.0`)

- **Direct installer (Windows 10 / 11 64-bit, per-user, no UAC prompt):**  
  👉 [Download `Install_ExodSync_Windows.exe` (v2.5.0)](https://github.com/M365-Manager/ExodSync/releases/download/v2.5.0/Install_ExodSync_Windows.exe)
- **Windows Package Manager (Winget):** *(once published to `microsoft/winget-pkgs`)*
  ```powershell
  winget install ExodSync.ExodSync
  ```
- **Verify integrity (SHA-256):**
  ```powershell
  Get-FileHash .\Install_ExodSync_Windows.exe -Algorithm SHA256
  ```
  - **Official SHA-256 (`v2.5.0`):** `9fde724bb70407693b512ab80655a6eb522f518da15d3f38c4ed0e12dcabcc97`
  - **VirusTotal Scan Report:** [View independent scan on VirusTotal](https://www.virustotal.com/gui/file/9fde724bb70407693b512ab80655a6eb522f518da15d3f38c4ed0e12dcabcc97)

*Note: If Microsoft Defender SmartScreen shows a prompt on a newly released build, click **More info** → **Run anyway** after verifying the SHA-256 hash above.*

### Security & Privacy Architecture

- **100% local execution:** Zero third-party cloud relay, zero telemetry, zero analytics inside the desktop app.
- **Interactive delegated Microsoft Entra ID auth:** Standard 1-click multi-tenant public client (`OAuth 2.0 / PKCE`, MFA-ready) or your own custom Entra ID App Registration.
- **Strict Entra ID RBAC:**
  - **Global Administrator:** Full access (Sync, *Settings*, *Groups & Classes*, *Substitutes*, *Print & Labels*, multi-tenant profiles).
  - **User Administrator:** Daily sync, *Substitutes*, *Groups & Classes*, *Print & Labels*, *History* (*Settings* protected by local Master Password).
  - **Password Administrator / Helpdesk Administrator:** Strictly locked to *Active Users* (password resets only) and *About*.
- **Mandatory verified updates:** Update checks query `https://exodsync.com/version.json` (GitHub Releases fallback) with mandatory SHA-256 verification of every installer.

### Documentation & Practical Guides

- 🌐 **Official Website:** [exodsync.com/en/](https://exodsync.com/en/)
- 📖 **Setup & Entra ID Documentation:** [exodsync.com/en/docs.html](https://exodsync.com/en/docs.html)
- 🧭 **All Guides:** [exodsync.com/en/guides.html](https://exodsync.com/en/guides.html)
  - [Bulk Create Microsoft 365 Users from Excel / CSV](https://exodsync.com/en/guide-bulk-create-microsoft-365-users-excel.html)
  - [Clean Up Inactive & Stale Microsoft 365 Accounts](https://exodsync.com/en/guide-clean-up-inactive-microsoft-365-accounts.html)
  - [Delegate Microsoft 365 Password Resets Safely](https://exodsync.com/en/guide-delegate-microsoft-365-password-reset-non-it.html)
- ⚖️ **Alternatives & Comparison:** [exodsync.com/en/alternatives.html](https://exodsync.com/en/alternatives.html)
  - 🎓 [ExodSync vs Teamy & Microsoft School Data Sync (SDS)](https://exodsync.com/en/teamy-alternative.html)

### License

ExodSync is **free proprietary software (Freeware)** published by Guillaume Duchateau (Liège, Belgium) and is not affiliated with Microsoft Corporation. The source code is closed and natively compiled; reverse engineering, decompiling, modifying, or reselling is prohibited except where permitted by applicable law.  
See the full [End User License Agreement (EULA)](https://exodsync.com/en/eula.html) and [Legal Notice & GDPR](https://exodsync.com/en/legal.html).

</details>

---

<a id="francais"></a>
<details>
<summary><h2>🇫🇷 Français</h2></summary>

<div align="center">

![ExodSync v2.5.0 — Aperçu complet du parcours en 5 étapes](./assets/exodsync-demo-overview-fr.gif)

*Fichier Excel brut → Santé du fichier & Diagnostic Pré-Synchro → Aperçu Dry-Run, Licences Auto & Verrou 15 % → Fiches PDF/QR en RAM → Annuaire propre & Reçu d'audit SHA-256*

</div>

### Pourquoi ExodSync ?

Gérer des comptes Microsoft 365 / Entra ID depuis des fichiers Excel ou CSV oblige souvent à jongler entre scripts PowerShell, erreurs d'encodage d'accents ou plateformes SaaS coûteuses par utilisateur.

**ExodSync `v2.5.0`** est une application de bureau native **Windows 10 / 11 (64-bit)** qui s'exécute **100 % en local** sur votre poste et dialogue directement avec l'**API Microsoft Graph** en authentification interactive déléguée (OAuth 2.0 / PKCE, compatible MFA). Chaque synchronisation passe par une **prévisualisation humaine interactive (*Dry-Run*)** avant toute écriture dans votre tenant.

Dans l'**enseignement (Microsoft 365 Education)**, ExodSync constitue également une alternative locale gratuite et sans télémétrie (ou un complément) à **Microsoft School Data Sync (SDS)** et aux consoles facturées par utilisateur comme **Teamy** pour synchroniser vos exports Excel/CSV (ProEco, Creos, Siècle, Pronote) vers Entra ID, attribuer des licences multi-SKU, imprimer des fiches PDF/QR en RAM et déléguer les mots de passe au secrétariat.

### Fonctionnalités Clés (`v2.5.0`)

| Domaine | Ce que fait ExodSync |
| :--- | :--- |
| **Création, mise à jour & nettoyage Excel / CSV / ODS** | Importez vos fichiers `.xlsx`, `.xls`, `.ods` ou `.csv` pour créer, mettre à jour et nettoyer vos comptes Microsoft Entra ID. L'ancrage pseudonymisé SHA-256 évite les doublons, gère les homonymes et isole les lignes incomplètes dans les *Lignes écartées* avant toute action. |
| **Diagnostic Pré-Synchro & Verrou 15 %** | Contrôle en direct avant envoi : permissions Microsoft Graph, quotas de licences disponibles, domaines vérifiés et rôle connecté. Un **verrou de sécurité à 15 %** bloque toute suppression massive accidentelle ; les comptes supprimés restent récupérables **30 jours** dans la corbeille Entra ID (restauration en 1 clic intégrée). |
| **Licences Automatiques Multi-SKU** | Attribution automatique de la licence Microsoft 365 choisie par profil lors de la création ou de la restauration d'un compte, avec détection automatique du pays (`usageLocation`), sélection fine des applications incluses et consentement incrémental non bloquant (`LicenseAssignment.ReadWrite.All`). |
| **Fiches Identifiants PDF / Word / QR en RAM** | Imprimez en 1 clic des planches d'étiquettes Avery calibrées au millimètre (`.docx` / PDF) et des fiches d'identifiants avec QR code `office.com`, ou préparez des brouillons Outlook avec les fiches PDF jointes. Les mots de passe temporaires restent **uniquement en mémoire vive (RAM)** — jamais écrits sur disque ni dans l'historique. |
| **Délégation Mots de Passe en 2 Clics (RBAC Entra ID)** | Confiez la réinitialisation de mots de passe au support ou au secrétariat via les rôles natifs Microsoft Entra ID (**Administrateur de mots de passe** / **Administrateur du support technique**), avec accès strictement verrouillé à *Utilisateurs actifs* (réinitialisation uniquement) et *À propos*. |
| **Remplaçants, Groupes & Reçu d'Audit SHA-256** | Accueillez des comptes temporaires avec date de fin protégée stockée sur Entra ID (zéro service caché en arrière-plan), gérez et archivez vos groupes/classes (100 % compatible Office 365 A1 gratuit + règles dynamiques sans code sur Entra ID P1/A3), et conservez un **reçu d'audit local signé SHA-256** (export HTML/PDF, zéro mot de passe stocké). |

### Installation & Vérification Cryptographique (`v2.5.0`)

- **Installeur direct (Windows 10 / 11 64-bit, par utilisateur, sans élévation UAC) :**  
  👉 [Télécharger `Install_ExodSync_Windows.exe` (v2.5.0)](https://github.com/M365-Manager/ExodSync/releases/download/v2.5.0/Install_ExodSync_Windows.exe)
- **Gestionnaire de paquets Windows (Winget) :** *(dès validation sur `microsoft/winget-pkgs`)*
  ```powershell
  winget install ExodSync.ExodSync
  ```
- **Vérifier l'intégrité (SHA-256) :**
  ```powershell
  Get-FileHash .\Install_ExodSync_Windows.exe -Algorithm SHA256
  ```
  - **Empreinte SHA-256 officielle (`v2.5.0`) :** `9fde724bb70407693b512ab80655a6eb522f518da15d3f38c4ed0e12dcabcc97`
  - **Rapport d'analyse VirusTotal :** [Consulter l'analyse indépendante sur VirusTotal](https://www.virustotal.com/gui/file/9fde724bb70407693b512ab80655a6eb522f518da15d3f38c4ed0e12dcabcc97)

*Note : Si Microsoft Defender SmartScreen affiche un avertissement sur une nouvelle version, cliquez sur **Informations complémentaires** → **Exécuter quand même** après avoir vérifié l'empreinte SHA-256 ci-dessus.*

### Sécurité & Respect du RGPD

- **Exécution 100 % locale :** Aucun serveur relais tiers, zéro télémétrie, zéro traceur dans l'application.
- **Authentification interactive déléguée Microsoft Entra ID :** Connexion standard en 1 clic via l'application multi-tenant officielle (`OAuth 2.0 / PKCE`, compatible MFA) ou via votre propre App Registration.
- **RBAC strict calé sur Microsoft Entra ID :**
  - **Administrateur général :** Accès complet (Synchronisation, *Paramètres*, *Groupes & Classes*, *Remplaçants*, *Impressions*, multi-organisations).
  - **Administrateur d'utilisateurs :** Synchronisation quotidienne, *Remplaçants*, *Groupes & Classes*, *Impressions*, *Historique* (*Paramètres* protégés par le Mot de Passe Maître local).
  - **Administrateur de mots de passe / Support technique :** Strictement limité à *Utilisateurs actifs* (réinitialisation de mot de passe uniquement) et *À propos*.
- **Mises à jour obligatoires vérifiées :** Contrôle via `https://exodsync.com/version.json` (repli GitHub Releases) et vérification cryptographique SHA-256 obligatoire de chaque installeur.

### Documentation & Guides Pratiques

- 🌐 **Site Officiel :** [exodsync.com](https://exodsync.com/)
- 📖 **Documentation & Configuration Entra ID :** [exodsync.com/docs.html](https://exodsync.com/docs.html)
- 🧭 **Tous les Guides :** [exodsync.com/guides.html](https://exodsync.com/guides.html)
  - [Créer des comptes Microsoft 365 en masse depuis Excel / CSV](https://exodsync.com/guide-creer-comptes-microsoft-365-excel.html)
  - [Nettoyer les anciens comptes Microsoft 365 sans risque](https://exodsync.com/guide-nettoyer-anciens-comptes-microsoft-365.html)
  - [Déléguer la réinitialisation de mot de passe Microsoft 365](https://exodsync.com/guide-deleguer-reinitialisation-mot-de-passe-microsoft-365.html)
- ⚖️ **Alternatives & Comparatif :** [exodsync.com/alternatives.html](https://exodsync.com/alternatives.html)
  - 🎓 [ExodSync vs Teamy & Microsoft School Data Sync (SDS)](https://exodsync.com/alternative-teamy.html)

### Licence

ExodSync est un **logiciel propriétaire gratuit (Freeware)** édité par Guillaume Duchateau (Liège, Belgique), non affilié à Microsoft Corporation. Le code source est fermé et compilé nativement ; toute rétro-ingénierie, décompilation, modification ou revente est interdite, sous réserve des exceptions légales impératives.  
Consultez le [Contrat de Licence Utilisateur Final (CLUF)](https://exodsync.com/eula.html) et les [Mentions Légales & RGPD](https://exodsync.com/legal.html).

</details>

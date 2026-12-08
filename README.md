<details open>
<summary><h2>🇬🇧 English</h2></summary>

## ⚡ ExodSync — Excel & CSV to Microsoft Entra ID
**ExodSync** is a native **Windows 10 / 11 (64-bit)** desktop application designed to provision and synchronize Microsoft 365 / Entra ID user accounts safely from standard Excel or CSV exports. Every synchronization goes through an interactive **Dry-Run preview** with human validation before any change is sent to Microsoft Graph.

🌐 **Official Website:** [exodsync.com](https://exodsync.com/en/)  
📖 **Official Documentation:** [exodsync.com/en/docs.html](https://exodsync.com/en/docs.html)

[![Download ExodSync Windows](https://img.shields.io/badge/Download-ExodSync_Windows-blue?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0NDggNTEyIiBmaWxsPSJ3aGl0ZSI+PHBhdGggZD0iTTAgOTMuN2wxODMuNi0yNS4zdjE3Ny40SDBWOTMuN3ptMCAzMjQuNmwxODMuNiAyNS4zVjI2OC40SDB2MTQ5Ljl6bTIwMy44IDI4TDQ0OCA0ODBWMjY4LjRIMjAzLjh2MTc3Ljl6bTAtMzgwLjZ2MTgwLjFINDQ4VjMyTDIwMy44IDY1Ljd6Ii8+PC9zdmc+)](https://github.com/M365-Manager/ExodSync/releases/latest)

---

## 🌟 Key Features
- **100% Local & GDPR-Friendly:** Zero third-party cloud intermediary and zero telemetry. ExodSync communicates directly from your Windows workstation to Microsoft Graph API.
- **Smart Identity Matching & File Health Guard:** Links your Excel (`.xlsx`, `.xls`), LibreOffice Calc (`.ods`), or CSV rows to existing Microsoft Entra ID accounts using pseudonymized SHA-256 anchors, preventing duplicates, isolating invalid rows into *Skipped rows*, and handling homonyms cleanly.
- **Pre-Sync Diagnostic & Human-in-the-Loop Preview (*Dry-Run*):** Synchronization is always manual and supervised. Review live pre-sync diagnostics (permissions, license quotas, verified domains) and inspect creations, updates, conflicts, and reversible soft-deletions—protected by a 15% mass-deletion safety lock—before confirming execution.
- **Automatic Multi-SKU Licensing:** Automatically assign a configured Microsoft 365 license per sub-profile on account creation or restoration, with service-plan toggles and non-blocking incremental consent (`LicenseAssignment.ReadWrite.All`).
- **1-Click Word `.docx` Labels & RAM Credential Slips (PDF / QR / Outlook):** Print millimeter-calibrated Avery label sheets and badges directly in Microsoft Word or PDF, prepare Outlook draft emails with PDF slips attached, and keep temporary passwords strictly in RAM with automatic GDPR cleanup of temporary files.
- **Substitutes & Temporary Accounts (Protected Expiry):** Onboard temporary staff, substitutes, or contractors in seconds with cloud-native expiry metadata stored directly on the Entra ID account (zero background service or hidden task). Active assignments are automatically protected from full-sync deletion and flagged for 1-click extension or 30-day recycle bin offboarding when expired.
- **Groups & Classes (Free Office 365 A1 Compatible):** Synchronize assigned class/department groups with Dry-Run preview, detect and archive/clean up stale past-year or empty groups in bulk (100% compatible with free Office 365 A1), or build no-code dynamic group rules on Entra ID P1 / A3 tenants (`Group.ReadWrite.All` optional incremental consent).
- **1-Click 30-Day Recycle Bin & SHA-256 Audit Receipts:** Restore soft-deleted users in one click inside *Active Users*, and verify every batch operation with a locally signed **SHA-256 audit receipt** (HTML/PDF export + simulated restoration preview, zero passwords saved).
- **100% Microsoft Entra ID RBAC:** Interactive delegated sign-in (MFA compatible, zero local passwords) aligned with native Microsoft directory roles:
  - **Global Administrator:** Full access, including *Settings*, *Groups & Classes*, *Substitutes*, *Print & Labels*, and multi-organization profiles.
  - **User Administrator:** Day-to-day synchronization, *Substitutes*, *Groups & Classes*, *Print & Labels*, and *History*, with *Settings* protected by the local Master Password.
  - **Password Administrator / Helpdesk Administrator:** Strictly restricted to *Active Users* (password resets only) and *About*.
- **Verified Mandatory Updates:** Built-in currency check via `https://exodsync.com/version.json` (with GitHub Releases fallback) and mandatory cryptographic **SHA-256** verification of every installer.

---

## Quick Installation (Windows 10 / 11 64-bit)

You can download the latest official installer using the badge above or from the **[Releases](../../releases/latest)** page.

1. Download **`Install_ExodSync_Windows.exe`** from the [Releases page](https://github.com/M365-Manager/ExodSync/releases/latest).
2. Launch the setup wizard:
   - Double-click **`Install_ExodSync_Windows.exe`** to install ExodSync on Windows 10 or Windows 11 (64-bit).
   - *Note:* If Microsoft Defender SmartScreen displays a warning, click **"More info"**, then **"Run anyway"**.

## Microsoft Entra ID Configuration & First Steps

To connect ExodSync to your Microsoft 365 tenant using interactive delegated sign-in, follow our illustrated step-by-step setup guide:

**[Read the Official Documentation & Setup Guide](https://exodsync.com/en/docs.html)**

---

## ©️ Intellectual Property and License
This software is a proprietary work. The source code is closed and natively compiled.
Reverse engineering, decompiling, reselling, or modifying this software is prohibited except where expressly permitted by applicable law for interoperability.

Please refer to the [End User License Agreement (EULA)](https://exodsync.com/en/eula.html) for full legal terms.

</details>

<br>
<hr>
<br>

<details>
<summary><h2>🇫🇷 Français</h2></summary>

## ⚡ ExodSync — Excel & CSV vers Microsoft Entra ID
**ExodSync** est une application de bureau native pour **Windows 10 / 11 (64-bit)** conçue pour créer et synchroniser en toute sécurité vos comptes utilisateurs Microsoft 365 / Entra ID depuis vos exports Excel ou CSV. Chaque opération repose sur une **prévisualisation humaine interactive (*Dry-Run*)** avant tout envoi vers Microsoft Graph.

🌐 **Site Officiel :** [exodsync.com](https://exodsync.com/)  
📖 **Documentation Officielle :** [exodsync.com/docs.html](https://exodsync.com/docs.html)

[![Télécharger ExodSync Windows](https://img.shields.io/badge/T%C3%A9l%C3%A9charger-ExodSync_Windows-blue?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA0NDggNTEyIiBmaWxsPSJ3aGl0ZSI+PHBhdGggZD0iTTAgOTMuN2wxODMuNi0yNS4zdjE3Ny40SDBWOTMuN3ptMCAzMjQuNmwxODMuNiAyNS4zVjI2OC40SDB2MTQ5Ljl6bTIwMy44IDI4TDQ0OCA0ODBWMjY4LjRIMjAzLjh2MTc3Ljl6bTAtMzgwLjZ2MTgwLjFINDQ4VjMyTDIwMy44IDY1Ljd6Ii8+PC9zdmc+)](https://github.com/M365-Manager/ExodSync/releases/latest)

---

## 🌟 Fonctionnalités Principales
- **100 % Local & Conforme RGPD :** Aucun serveur tiers intermédiaire et zéro télémétrie. ExodSync dialogue directement depuis votre poste Windows vers l'API Microsoft Graph.
- **Rapprochement Intelligent & Rapport Santé du Fichier :** Relie vos lignes Excel (`.xlsx`, `.xls`), LibreOffice Calc (`.ods`) ou CSV aux comptes Microsoft Entra ID existants par ancrage pseudonymisé SHA-256, isole les lignes douteuses dans les *Lignes écartées* et gère proprement les homonymes.
- **Diagnostic Pré-Synchronisation & Aperçu Humain (*Dry-Run*) :** La synchronisation est toujours manuelle et supervisée. Consultez le diagnostic pré-synchro en direct (permissions, quotas de licences, domaines vérifiés) et vérifiez étape par étape les créations, mises à jour, conflits et suppressions réversibles — protégées par un verrou de sécurité à 15 % — avant validation.
- **Licences Microsoft 365 Automatiques (Multi-SKU) :** Attribuez automatiquement la licence Microsoft 365 choisie par sous-profil lors de la création ou de la restauration d'un compte, avec gestion fine des applications incluses et consentement incrémental non bloquant (`LicenseAssignment.ReadWrite.All`).
- **Étiquettes Word `.docx` 1 Clic & Fiches d'Identifiants PDF / QR / Outlook en RAM :** Imprimez en 1 clic des planches d'étiquettes Avery ou badges calibrés au millimètre dans Microsoft Word ou PDF, ouvrez des brouillons Outlook avec les fiches PDF jointes, et gardez les mots de passe temporaires uniquement en mémoire vive (RAM) avec purge RGPD automatique.
- **Remplaçants & Comptes Temporaires (Échéance Protégée) :** Accueillez un remplaçant, stagiaire ou intervenant en quelques secondes avec date de fin ancrée directement sur le compte Microsoft Entra ID (zéro service caché en arrière-plan). Le compte est protégé par bouclier pendant sa mission lors des synchronisations complètes, puis signalé à l'échéance pour prolongation ou clôture vers la corbeille 30 jours.
- **Groupes & Classes (Compatible Office 365 A1 Gratuit) :** Synchronisez vos groupes affectés par classe ou service avec aperçu avant envoi, détectez et archivez/nettoyez en lot les anciens groupes (100 % compatible Office 365 A1 gratuit), ou créez des groupes dynamiques sans code sur tenants Entra ID P1 / A3 (consentement incrémental `Group.ReadWrite.All`).
- **Corbeille 30 Jours 1 Clic & Reçus d'Audit SHA-256 :** Restaurez un compte supprimé en 1 clic dans *Utilisateurs actifs* et conservez pour chaque opération un **reçu d'audit local signé SHA-256** (export HTML/PDF + simulation de restauration, zéro mot de passe stocké).
- **RBAC 100 % Microsoft Entra ID :** Connexion interactive déléguée (compatible MFA, zéro mot de passe applicatif local) alignée sur les rôles natifs Microsoft :
  - **Administrateur général :** Accès complet incluant *Paramètres*, *Groupes & Classes*, *Remplaçants*, *Impressions* et multi-organisations.
  - **Administrateur d'utilisateurs :** Synchronisation quotidienne, *Remplaçants*, *Groupes & Classes*, *Impressions* et *Historique*, avec *Paramètres* protégés par le mot de passe maître local.
  - **Administrateur de mots de passe / Support technique :** Accès strictement restreint à *Utilisateurs actifs* (réinitialisation de mot de passe uniquement) et *À propos*.
- **Mises à Jour Obligatoires Vérifiées :** Contrôle de version via `https://exodsync.com/version.json` (avec repli GitHub Releases) et vérification cryptographique **SHA-256** obligatoire de chaque installeur.

---

## Installation Rapide (Windows 10 / 11 64-bit)

Vous pouvez télécharger la dernière version officielle via le bouton en haut de cette page ou depuis la section **[Releases](../../releases/latest)**.

1. Téléchargez **`Install_ExodSync_Windows.exe`** depuis la [page des Releases](https://github.com/M365-Manager/ExodSync/releases/latest).
2. Lancez l'assistant d'installation :
   - Double-cliquez sur **`Install_ExodSync_Windows.exe`** pour installer ExodSync sur Windows 10 ou Windows 11 (64-bit).
   - *Note :* Si l'écran Microsoft Defender SmartScreen apparaît, cliquez sur **« Informations complémentaires »**, puis sur **« Exécuter quand même »**.

## Configuration Microsoft Entra ID & Premiers Pas

Pour relier ExodSync à votre tenant Microsoft 365 en authentification interactive déléguée, suivez notre guide complet illustré :

**[Consulter la Documentation Officielle et le Guide de Démarrage](https://exodsync.com/docs.html)**

---

## ©️ Propriété Intellectuelle et Licence
Ce logiciel est une œuvre propriétaire. Le code source est fermé et compilé nativement.
Il est interdit de rétro-concevoir (*reverse-engineer*), décompiler, revendre ou modifier ce logiciel, sous réserve des exceptions impératives prévues par la loi applicable à des fins d'interopérabilité.

Veuillez consulter notre [Contrat de Licence Utilisateur Final (CLUF)](https://exodsync.com/eula.html) pour l'intégralité des conditions juridiques.

</details>

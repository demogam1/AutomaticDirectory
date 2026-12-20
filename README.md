# AutomaticDirectory

Boîte à outils **PowerShell** pour automatiser le déploiement d'un domaine **Active Directory** sous Windows Server (installation AD DS, création de forêt, ajout d'un contrôleur de domaine secondaire) ainsi que l'administration quotidienne des **utilisateurs**, **groupes** et **exports/imports CSV**.

## Structure du dépôt

```text
.
├── ad_installation_dependency/   # Configuration réseau, installation AD DS et promotion DC
│   ├── ADPackageInstallor.ps1
│   ├── CreateNewForestDomainController.ps1
│   └── JoinExistingDomainController.ps1
├── user_scripts/                 # Gestion des comptes utilisateurs AD (et mot de passe local)
│   ├── UserCreation.ps1
│   ├── EditUserAttribut.ps1
│   ├── ReadUserInformation.ps1
│   ├── ReadDataBaseInformation.ps1
│   ├── ResetUserPassword.ps1
│   └── UserCreation.md
├── group_scripts/                # Gestion des groupes de sécurité et de distribution AD
│   ├── CreateGroup.ps1
│   ├── CreateDistributionGroup.ps1
│   ├── AddUserToGroup.ps1
│   ├── RemoveUserToGroup.ps1
│   ├── ListUserInGroup.ps1
│   ├── ImportGroup.ps1
│   ├── ModifyGroup.ps1
│   ├── ReadGroupInformation.ps1
│   ├── ReadEveryGroupInformation.ps1
│   └── createGroup.md
└── data_base_script/             # Import / export CSV de l'annuaire
    ├── LoadDataBase.ps1
    └── SaveDataBase.ps1
```

## Fonctionnalités détaillées

### 1. Déploiement Active Directory (`ad_installation_dependency/`)
1. **`ADPackageInstallor.ps1`** : Configure une IP/DNS statique sur la première interface active et installe le rôle `AD-Domain-Services` avec les outils d'administration.
2. **`CreateNewForestDomainController.ps1`** : Vérifie/installe `AD-Domain-Services` puis promeut le serveur en tant que premier contrôleur de domaine d'une nouvelle forêt (`Install-ADDSForest`) avec DNS intégré.
3. **`JoinExistingDomainController.ps1`** : Configure l'IP/DNS statique, installe `AD-Domain-Services`, joint un domaine existant en tant que contrôleur de domaine supplémentaire (`Install-ADDSDomainController`) et liste les DC du domaine.

### 2. Gestion des utilisateurs (`user_scripts/`)
- **`UserCreation.ps1`** : Crée un utilisateur AD dans une OU cible avec mot de passe temporaire saisi de façon sécurisée (`-ChangePasswordAtLogon $true`) et l'ajoute à un groupe.
- **`EditUserAttribut.ps1`** : Met à jour un attribut AD sur un utilisateur (`Set-ADUser -Replace`).
- **`ReadUserInformation.ps1`** : Affiche un attribut donné pour un compte utilisateur précis.
- **`ReadDataBaseInformation.ps1`** : Recherche des utilisateurs (filtre `*` ou partiel sur `SamAccountName`) et affiche l'attribut demandé.
- **`ResetUserPassword.ps1`** : Réinitialise le mot de passe d'un **compte Windows local** (`Get-LocalUser` / `Set-LocalUser`) avec double confirmation.

### 3. Gestion des groupes (`group_scripts/`)
- **`CreateGroup.ps1` / `CreateDistributionGroup.ps1`** : Crée un groupe de **sécurité** ou de **distribution** (`Global`, `DomainLocal` ou `Universal`) dans une OU donnée.
- **`AddUserToGroup.ps1` / `RemoveUserToGroup.ps1`** : Ajoute ou retire un utilisateur d'un groupe après vérification de leur existence.
- **`ListUserInGroup.ps1`** : Liste les utilisateurs (`objectClass -eq "user"`) membres d'un groupe.
- **`ImportGroup.ps1`** : Copie les membres d'un groupe source vers un groupe destination en évitant les doublons.
- **`ModifyGroup.ps1`** : Modifie un attribut d'un groupe (`Set-ADGroup -Replace`).
- **`ReadGroupInformation.ps1` / `ReadEveryGroupInformation.ps1`** : Consulte les propriétés d'un groupe spécifique ou de l'ensemble des groupes AD.

### 4. Import / Export CSV (`data_base_script/`)
- **`LoadDataBase.ps1`** : Importe un fichier CSV avec délimiteur personnalisé, affiche un aperçu formaté et stocke les données dans `$Global:LoadedData`.
- **`SaveDataBase.ps1`** : Exporte l'ensemble des utilisateurs et groupes AD avec les propriétés choisies vers un fichier CSV encodé en UTF-8.

## Prérequis

- Windows Server (pour la promotion DC) ou poste Windows joint au domaine avec **RSAT**
- **PowerShell 5.1+** exécuté avec les droits **Administrateur**
- Modules PowerShell : `ActiveDirectory`, `ServerManager`, `ADDSDeployment`

## Utilisation

1. Cloner le dépôt :
   ```powershell
   git clone https://github.com/demogam1/AutomaticDirectory.git
   cd AutomaticDirectory
   ```

2. Autoriser l'exécution des scripts si nécessaire :
   ```powershell
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   ```

3. Exemples d'exécution :
   ```powershell
   # Promouvoir un nouveau contrôleur de domaine / nouvelle forêt
   .\ad_installation_dependency\CreateNewForestDomainController.ps1 -DomainAddress "domolia-ad.corp" -NetbiosName "DOMOLIA-AD"

   # Créer un groupe de sécurité
   .\group_scripts\CreateGroup.ps1 -GroupName "IT_Admins" -OU "OU=Groups,DC=domolia-ad,DC=corp" -GroupScope "Global" -Description "Administrateurs IT"

   # Créer un utilisateur AD et l'ajouter au groupe
   .\user_scripts\UserCreation.ps1 -AccountName "jdupont" -OrganizationalUnit "OU=Users,DC=domolia-ad,DC=corp" -DesiredGroup "IT_Admins"

   # Exporter les utilisateurs et groupes AD vers un CSV
   .\data_base_script\SaveDataBase.ps1 -Path "C:\export_ad.csv" -Delimiter ";" -Properties "Name","SamAccountName","DistinguishedName","ObjectClass"
   ```

> **Note :** Avant toute exécution en environnement cible, pensez à adapter les paramètres réseau/domaine dans `ad_installation_dependency/` et `user_scripts/UserCreation.ps1` (domaine `domolia-ad.corp`, IP `192.168.1.x`).

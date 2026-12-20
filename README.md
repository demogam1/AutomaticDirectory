# AutomaticDirectory — Active Directory Scripting

Projet d'automatisation Windows Server réalisé dans le cadre du cursus **42** (en partenariat avec **Microsoft** — *Active Directory Scripting*). L'objectif est de remplacer les opérations graphiques sur **Active Directory (AD DS)** par une suite de scripts **PowerShell** couvrant le déploiement des contrôleurs de domaine, la sauvegarde/restauration CSV et l'administration des utilisateurs et des groupes.

## Architecture du dépôt

```text
.
├── ad_installation_dependency/   # IV.1 — Installation AD DS et promotion de contrôleurs de domaine
│   ├── ADPackageInstallor.ps1
│   ├── CreateNewForestDomainController.ps1
│   └── JoinExistingDomainController.ps1
├── data_base_script/             # IV.2 — Sauvegarde et chargement CSV de l'annuaire
│   ├── SaveDataBase.ps1
│   └── LoadDataBase.ps1
├── user_scripts/                 # IV.3 — Gestion des utilisateurs
│   ├── UserCreation.ps1
│   ├── ResetUserPassword.ps1
│   ├── EditUserAttribut.ps1
│   ├── ReadUserInformation.ps1
│   ├── ReadDataBaseInformation.ps1
│   └── UserCreation.md
└── group_scripts/                # IV.4 — Gestion des groupes (sécurité & distribution)
    ├── CreateGroup.ps1
    ├── CreateDistributionGroup.ps1
    ├── ModifyGroup.ps1
    ├── ListUserInGroup.ps1
    ├── AddUserToGroup.ps1
    ├── RemoveUserToGroup.ps1
    ├── ImportGroup.ps1
    ├── ReadGroupInformation.ps1
    ├── ReadEveryGroupInformation.ps1
    └── createGroup.md
```

## Catalogue des scripts

### 1. Installation & Promotion Active Directory (`ad_installation_dependency/`)

| Script | Rôle | Paramètres |
| :--- | :--- | :--- |
| `ADPackageInstallor.ps1` | Configure l'IP/DNS statique et installe le rôle `AD-Domain-Services` + outils RSAT | Aucun (config réseau en tête de script) |
| `CreateNewForestDomainController.ps1` | Installe AD DS si absent et promeut le serveur en créant une nouvelle forêt + DNS | `-DomainAddress`, `-NetbiosName` |
| `JoinExistingDomainController.ps1` | Configure le réseau, installe AD DS et joint un domaine existant en tant que DC | `-DomainAddress` |

### 2. Sauvegarde & Chargement CSV (`data_base_script/`)

| Script | Rôle | Paramètres |
| :--- | :--- | :--- |
| `SaveDataBase.ps1` | Exporte tous les utilisateurs et groupes AD vers un fichier `.csv` (UTF-8) | `-Path`, `-Delimiter`, `-Properties` |
| `LoadDataBase.ps1` | Charge un fichier `.csv`, affiche un aperçu formaté et le stocke dans `$Global:LoadedData` | `-Path`, `-Delimiter` |

### 3. Gestion des utilisateurs (`user_scripts/`)

| Script | Rôle | Paramètres |
| :--- | :--- | :--- |
| `UserCreation.ps1` | Crée un utilisateur AD dans une OU (email `prenom.nom@domolia-ad.corp`, mot de passe saisi de manière masquée, changement exigé à la 1re connexion) et l'ajoute à un groupe | `-AccountName`, `-OrganizationalUnit`, `-DesiredGroup` |
| `ResetUserPassword.ps1` | Réinitialise le mot de passe d'un compte Windows local avec confirmation sécurisée | `-AccountName` |
| `EditUserAttribut.ps1` | Modifie la valeur d'un attribut AD sur un utilisateur | `-AccountName`, `-AttributeName`, `-DesiredValue` |
| `ReadUserInformation.ps1` | Récupère la valeur d'un attribut spécifique pour un utilisateur AD | `-AccountName`, `-Filter` |
| `ReadDataBaseInformation.ps1` | Recherche des utilisateurs AD (`*` ou filtre partiel) et affiche l'attribut demandé | `-AccountName` *(défaut `*`)*, `-Filter` |

### 4. Gestion des groupes (`group_scripts/`)

| Script | Rôle | Paramètres |
| :--- | :--- | :--- |
| `CreateGroup.ps1` | Crée un groupe de **sécurité** (`Global`, `DomainLocal` ou `Universal`) | `-GroupName`, `-OU`, `-GroupScope`, `-Description` |
| `CreateDistributionGroup.ps1` | Crée un groupe de **distribution** pour la messagerie | `-GroupName`, `-OU`, `-GroupScope`, `-Description` |
| `ModifyGroup.ps1` | Modifie un attribut d'un groupe existant | `-GroupName`, `-Attribute`, `-NewValue` |
| `ListUserInGroup.ps1` | Liste les utilisateurs membres d'un groupe | `-GroupName` |
| `AddUserToGroup.ps1` | Ajoute un utilisateur à un groupe (bloque si l'utilisateur ou le groupe n'existe pas) | `-UserName`, `-GroupName` |
| `RemoveUserToGroup.ps1` | Retire un utilisateur d'un groupe (vérifie l'appartenance au préalable) | `-UserName`, `-GroupName` |
| `ImportGroup.ps1` | Copie les membres d'un groupe source vers un groupe destination sans doublons | `-OriginGroupName`, `-DestinationGroupName` |
| `ReadGroupInformation.ps1` | Affiche une propriété ou l'ensemble des propriétés d'un groupe | `-GroupName`, `-PropertyName` *(optionnel)* |
| `ReadEveryGroupInformation.ps1` | Affiche une propriété ou l'ensemble des propriétés de tous les groupes du domaine | `-PropertyName` *(optionnel)* |

## Prérequis & Utilisation

### Prérequis
- **Windows Server** (rôle AD DS / DNS) ou poste Windows avec **RSAT**
- **PowerShell 5.1+** exécuté en **Administrateur**
- Modules : `ActiveDirectory`, `ServerManager`, `ADDSDeployment`

### Démarrage rapide

1. Cloner le dépôt :
   ```powershell
   git clone https://github.com/demogam1/AutomaticDirectory.git
   cd AutomaticDirectory
   ```

2. Déployer le premier contrôleur de domaine :
   ```powershell
   .\ad_installation_dependency\ADPackageInstallor.ps1
   .\ad_installation_dependency\CreateNewForestDomainController.ps1 -DomainAddress "domolia-ad.corp" -NetbiosName "DOMOLIA-AD"
   ```

3. Créer un groupe, un utilisateur et exporter la base :
   ```powershell
   .\group_scripts\CreateGroup.ps1 -GroupName "DevOps" -OU "OU=Groups,DC=domolia-ad,DC=corp" -GroupScope "Global" -Description "Equipe DevOps"
   .\user_scripts\UserCreation.ps1 -AccountName "Jean Dupont" -OrganizationalUnit "OU=Users,DC=domolia-ad,DC=corp" -DesiredGroup "DevOps"
   .\data_base_script\SaveDataBase.ps1 -Path "C:\backup_ad.csv" -Delimiter ";" -Properties "Name","SamAccountName","UserPrincipalName","ObjectClass"
   ```

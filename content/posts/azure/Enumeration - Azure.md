---
title: "Enumeration Azure"
date: 2026-03-06T10:00:00+02:00
draft: false
tags: ["Azure", "Entra ID", "cloud"]
categories: ["Cloud", "Azure"]
summary: "Conn tez-vous au portail Azure après avoir effectué des attaques réussies"
showToc: true
tocOpen: true
---

###  Login azure portal

Conn  tez-vous au portail Azure après avoir effectué des attaques réussies [: https://portal.azure.com/](https://portal.azure.com/)

#### Énumérer les utilisateurs, les groupes, les appareils, les rôles d'annuaire et les applications d'entreprise


### Enumerate the key vault

Utilisez l'outil microburst pour énumérer le nom du coffre-fort de clés

1. Utilisez les commandes suivantes ci-dessous pour énumérer le sous-domaine :

```
Import-Module MicroBurst.psm1
Invoke-EnumerateAzureSubDomains -Base "<KEY_VAULT_NAME>"
```

2. Connectez-vous en tant qu'utilisateur Azure AD à l'aide de la commande suivante :

```
$pass = ConvertTo-SecureString "<USER_PASSWORD>" -AsPlainText -Force


```

```
$cred = New-Object System.Management.Automation.PSCredential("<USER_PRINCIPAL_ID>", $pass)
```

```
Connect-AzAccount -Credential $cred
```

3. Pour lister la ressource, utilisez la commande suivante :

```
Get-AzResource
```

4. Pour lister le secret du coffre-fort de clés, utilisez la commande suivante :

```
Get-AzKeyVaultSecret -VaultName "<VAULT_NAME>"
```

5. Pour afficher la valeur secrète du coffre-fort de clés, nous utilisons la commande suivante en utilisant le nom secret obtenu à partir de la sortie de la commande précédente :

```
Get-AzKeyVaultSecret -VaultName "<VAULT_NAME>" -Name "<SECRET_NAME>" -AsPlainText
```

## Connexion interactive

Pour vous connecter de manière interactive, utilisez le cmdlet `Connect-AzAccount`. À compter du module Az PowerShell version 12.0.0, Windows systèmes utilisent le Gestionnaire de comptes web (WAM) et les systèmes Linux et macOS utilisent la connexion basée sur le navigateur par défaut.

```
Connect-AzAccount
```

https://learn.microsoft.com/fr-fr/powershell/azure/authenticate-interactive?view=azps-15.6.0


## Vérifiez si un locataire Azure est utilisé, son nom et la fédération.

```
https://login.microsoftonline.com/getuserrealm.srf?login
=[USERNAME@DOMAIN]&xml=1
```


# outils

https://github.com/Gerenios/AADInternals
https://github.com/NetSPI/MicroBurst/tree/master


## information sur l'identifiant du locataire 

Nous pouvons utiliser l'outil AADInternals pour recueillir des informations

```
Get-AADIntLoginInformation -UserName admin@defcorphq.onmicrosoft.com
```

### Récupérer l'identifiant du locataire

```
Get-AADIntTenantID -Domain defcorphq.onmicrosoft.com
```


Pour énumérer les services

```
Invoke-EnumerateAzureSubDomains -Base defcorphq -Verbose
```


### Énumérer les utilisateurs avec l'api Graph 


```
$GraphToken = 'eyJ0e.....'
```

```
Connect-MgGraph -AccessToken ($GraphToken | ConvertTo-SecureString -AsPlainText -Force)
```

```
# Enumeration des utilisateurs 

Get-MgUser -All

#Pour afficher uniquement les UPN des utilisateurs

Get-MgUser -All | select UserPrincipalName

```

### Énumérer les groupes

```
Get-MgGroup -All
```


### Énumérer les appareils

```
Get-MgDevice -All
```

Pour obtenir la liste de tous les administrateurs globaux, utilisez la commande ci-dessous

```
$RoleId = (Get-MgDirectoryRole -Filter "DisplayName eq 'Global Administrator'").Id

(Get-MgDirectoryRoleMember -DirectoryRoleId $RoleId).AdditionalProperties

```

### Énumérer les rôles personnalisé 
Utilisez la commande ci-dessous pour lister tous les rôles d'annuaire personnalisés

```
Get-MgRoleManagementDirectoryRoleDefinition | ?{$_.IsBuiltIn -eq $False} | select DisplayName
```


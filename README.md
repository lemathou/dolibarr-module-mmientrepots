# MMIEntrepots — Entrepôts MMI : gestion multi-entrepôts, transferts et valorisation.

> Module Dolibarr **MMIEntrepots** (version 1.1), branche `20.0`.

## Fonctionnalités

### Fonctionnalités principales

- Multi-entrepôts, transferts et valorisation.
- Menus et configuration entrepôts.

### Écrans et menus

- **Entrepots/Emplacements** — `/mmientrepots/mmientrepotsindex.php` (menu mmientrepots, droit `1`)

### Pages

- `admin/about.php`
- `admin/setup.php`
- `db_insert_sql.php`
- `db_inventaire.php`
- `mmientrepotsindex.php`

### Configuration

| Constante | Type | Rôle |
|---|---|---|
| `SHIPPING_PDF_LOCATION` | yesno | Afficher l'emplacement dans le dépôt sur le PDF d'expédition |

### Classes et composants

- `lib/mmientrepots.lib.php`

## Prérequis

- Dolibarr >= 11.0 (branche `20.0` : Dolibarr 20.0).
- Modules MMI : `mmicommon`. **`mmicommon` doit être activé en premier.**
- Modules cœur : `categorie`.

## Installation

1. Copier le module dans `htdocs/custom/mmientrepots` :

   ```sh
   cd htdocs/custom
   git clone <dépôt> mmientrepots
   ```

2. Dans Dolibarr : **Configuration → Modules**, activer d'abord `mmicommon`, puis ce module.
3. Vérifier les permissions dans la fiche des utilisateurs concernés.

## Licence

GPLv3 ou ultérieure — voir `COPYING`. Documentation sous GFDL.

## Changelog

Voir [CHANGELOG.md](CHANGELOG.md) (évolutions datées).

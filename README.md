# Plug-in Claude « Finance Nouvelle-Calédonie »

Le contexte financier local pour Claude : **TGC, impôts DSF, paie CAFAT, clôture, XPF**.
À utiliser **en complément** des plug-ins Finance d'Anthropic.

## Installer dans Claude (claude.ai ou application de bureau)
1. **Plug-ins** › **Ajouter** › **Ajouter une marketplace**
2. **Ajouter depuis un dépôt** › coller l'URL :
   ```
   https://github.com/adrienbock-sys/claude-finance-nc
   ```
3. Installer le plug-in **finance-nc**.

## Installer dans Claude Code
```
/plugin marketplace add adrienbock-sys/claude-finance-nc
/plugin install finance-nc@finance-nc
```

## Contenu
| Skill | Rôle |
|---|---|
| `contexte-nc` | XPF, institutions (DSF, CAFAT, ISEE, IEOM), sources officielles |
| `tgc` | Taux, contrôle des factures, écritures |
| `impots-dsf` | IS, patente, CCS, IRVM, calendrier fiscal |
| `paie-cafat` | Contrôle des variables de paie |
| `cloture-nc` | Checklist de clôture, ratios, comparaison ISEE / IEOM |

## Le personnaliser
Faites un **fork** du dépôt, modifiez les fichiers `SKILL.md` (votre plan de comptes, vos seuils, votre convention collective), puis ajoutez **votre** dépôt comme marketplace.

## Avertissement
Les taux et seuils sont donnés **à titre indicatif** et doivent être vérifiés sur dsf.gouv.nc et cafat.nc à la date d'utilisation. Ce plug-in ne remplace pas un expert-comptable.

Formation « IA générative en finance » · Caledon·IA

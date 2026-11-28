---
name: tgc
description: Calcul, contrôle et comptabilisation de la TGC (taxe générale sur la consommation) de Nouvelle-Calédonie sur des factures, devis, déclarations ou écritures. Utiliser pour tout calcul HT/TGC/TTC en XPF.
---

# TGC, taxe générale sur la consommation

La TGC remplace la TVA en Nouvelle-Calédonie. **Taux à vérifier sur dsf.gouv.nc avant usage.**

| Taux | Usage indicatif |
|---|---|
| 22 % | taux spécifique (certains produits, ex. alcools, tabac) |
| 11 % | **taux normal** (cas général des services et biens) |
| 6 % | taux réduit |
| 3 % | taux super réduit |
| 0 % / exonéré | exportations, opérations exonérées listées par la loi |

## Contrôles systématiques sur une facture
1. HT × taux = TGC, arrondie à l'unité XPF ; HT + TGC = TTC.
2. Le taux correspond à la nature du bien ou du service.
3. Mentions : RIDET du fournisseur, numéro, date, détail par taux.
4. Doublons : même fournisseur, même montant, même date.

## Comptabilisation (convention du cabinet, à adapter au plan de comptes de l'entreprise)
- Achat : 6xx (HT) + 44566x TGC déductible / 401 fournisseur (TTC).
- Vente : 411 client (TTC) / 70x (HT) + 44571x TGC collectée.

## Déclaration
Périodicité et formulaire selon le régime de l'entreprise : vérifier sur dsf.gouv.nc. Ne jamais déposer une déclaration : préparer le brouillon pour validation humaine.

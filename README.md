# Application-ventilation-

Application de calcul de diamètres de ventilation selon la **NF DTU 65.14** :
tableur de dimensionnement + dessin de réseau de gaines, **sans aucune installation**
(un seul fichier HTML autonome, idéal sur clé USB ou via GitHub Pages).

## Utilisation

- **Hors-ligne / clé USB** : double-cliquez sur `ventilation.html`, il s'ouvre dans le navigateur. Aucune connexion Internet requise (sauf import PDF de fond de plan).
- **En ligne (GitHub Pages)** : [ouvrir l'application](https://xianos51.github.io/Application-ventilation-/ventilation.html)

## Contenu

| Fichier | Rôle |
|---|---|
| `ventilation.html` | Application complète (HTML + CSS + JS, zéro dépendance) |
| `diametres_nf.json` | Configuration de référence NF DTU 65.14 (importable dans l'appli) |
| `DOCUMENTATION.md` | Formules, architecture, historique des versions |
| `intrsuctions.txt` | Cahier des charges original |

## Fonctionnalités principales

- **Tableur** : débit → diamètre commercial NF (rond ou rectangulaire), vitesse réelle, pertes de charge linéaires ; préréglages de vitesse max dont **NR (niveau de bruit)** ; export CSV / PDF.
- **Dessin de réseau** : caissons, bouches, jonctions, gaines en **angles droits X/Y par défaut**, calcul automatique des débits, diamètres (**sélectionnables selon le NR voulu**), vitesses et pertes de charge. **Détection automatique des singularités** : un tube qui part d'une gaine crée un T, chaque angle compte un coude. **Tableau des tronçons éditable** sous le schéma (débit, Ø, longueur corrigibles, pertes recalculées). Chemin critique, fond de plan image/PDF avec calibrage d'échelle ; export PDF / DXF / CSV / JSON.

Voir [DOCUMENTATION.md](DOCUMENTATION.md) pour le détail des calculs et des évolutions.

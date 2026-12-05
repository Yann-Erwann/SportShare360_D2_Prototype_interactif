# SportShare360

SportShare360 est un prototype pédagogique de service de sport circulaire. On peut y louer du matériel, revendre un équipement ou acheter un article reconditionné, puis passer de l’espace client à une borne en magasin. Les stocks, les paiements et les bons d’achat sont fictifs.

**[Ouvrir la démonstration SportShare360](https://yann-erwann.github.io/SportShare360_D2_Prototype_interactif/)**

## Essayer une location jusqu’au retour

1. Dans **Louer**, choisissez vos dates et votre magasin, puis cliquez sur **Rechercher**. Ouvrez un équipement disponible avec **Voir et réserver**, puis **Continuer ma réservation**.
2. Acceptez les conditions, gardez **Paiement accepté** et validez le paiement simulé. Sur l’écran **Réservation confirmée**, notez la référence qui commence par `SS-`.
3. Dans le même onglet et avec le même magasin, ouvrez **Mode borne magasin** puis **Retirer ou retourner**. Saisissez votre référence, cliquez sur **Rechercher la réservation**, puis sur **Simuler le retour**.
4. Cliquez sur **Quitter** pour revenir à l’espace client. Dans **Mes activités**, la location porte maintenant le statut **Retourné**.

## Autres parcours

| Depuis l’interface | Ce que vous pouvez essayer |
| --- | --- |
| **Revendre** | Estimer un équipement selon sa catégorie, son année et son état, puis accepter l’offre après le contrôle atelier simulé pour obtenir un bon d’achat. |
| **Seconde vie** | Filtrer les articles reconditionnés, consulter leur état et leur historique, puis simuler un achat. |
| **Mes activités** | Retrouver les opérations du profil fictif de Camille et ouvrir la facture ou le bon d’achat d’une opération confirmée. |

L’historique est enregistré dans le navigateur lorsque le stockage local est disponible. L’espace client indique si les données sont conservées seulement dans l’onglet ou en mémoire. Pour recommencer, utilisez **Réinitialiser la démo** en bas de page, puis confirmez.

## Lancer le prototype en local

Ouvrez [index.html](index.html) dans un navigateur avec JavaScript activé. Ce fichier contient l’interface, les styles, les illustrations et les données de démonstration. Une fois téléchargé, il fonctionne hors ligne.

Pour le servir en HTTP avec Python 3, exécutez cette commande depuis la racine du dépôt, puis ouvrez <http://127.0.0.1:3000/> dans votre navigateur.

```sh
python3 -m http.server 3000 --bind 127.0.0.1
```

## Publication et contributions

Sur les pull requests vers `main`, GitHub Actions vérifie la syntaxe du JavaScript intégré. Après un push sur `main`, le workflow publie uniquement `index.html` sur GitHub Pages si la validation réussit. Les actions sont épinglées à leur SHA complet et Dependabot vérifie leurs versions chaque semaine. [Workflow Pages](.github/workflows/pages.yml) · [Configuration Dependabot](.github/dependabot.yml)

Les conventions de contribution et les conditions d’utilisation figurent dans le [guide de contribution](CONTRIBUTING.md) et la [licence](LICENSE).

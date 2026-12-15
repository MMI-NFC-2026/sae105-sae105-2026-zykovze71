# Notes de projet

Pour chaque section, note au fil de la semaine tes choix et tes difficultés : ce que tu as essayé, ce qui n’a pas marché, ce que tu as retenu. Quelques lignes suffisent, mais aucune section ne reste vide.

## La maquette

J’ai repris la page d’accueil mobile de Figma : fond quadrillé, titres en dégradé, cartes et témoignage sombre.

## Le HTML

J’ai gardé les balises sémantiques déjà présentes et relié les sept pages à une feuille CSS commune.

## Le CSS

Les couleurs, polices, tailles de texte et espacements utiles sont regroupés en variables dans `style.css`. La mise en page s’adapte aux petits écrans.

## Le défi de ma charte

Le quadrillage est fait avec `repeating-linear-gradient()` et le titre principal utilise un dégradé avec `background-clip: text`.

## L’accessibilité

Le lien d’évitement et les textes alternatifs sont conservés. J’ai ajouté un focus visible et gardé les cases à cocher à leur taille native.

## Le poids des pages

Les photos n’ont pas été réexportées pendant cette étape ; il faudra vérifier leurs dimensions et leur poids.

## Le JavaScript

Je n’ai pas ajouté de JavaScript : la mise en page est faite en CSS et les liens gardent leur fonctionnement HTML.

## L’IA

J’ai utilisé Copilot pour préparer les styles, puis vérifié le rendu sur mobile et corrigé le débordement horizontal.

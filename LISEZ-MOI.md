# Gold Rain — mise en ligne

Le dossier contient un site statique complet. Il n'y a rien à installer ni à compiler.

| Fichier | Outil |
|---|---|
| `index.html` | Page d'accueil (tuiles vers tous les outils) |
| `sources.html` | Sources des données, méthodes, avertissement, vie privée |
| `investment-calculator.html` | Calculateur d'investissement |
| `withdrawal-calculator.html` | Calculateur de décaissement (international) |
| `retirement-canada.html` / `retraite-canada.html` | Retraite, édition canadienne (EN / FR) |
| `retirement-usa.html` | Retraite, édition américaine |
| `debt-calculator.html` | Remboursement de dettes |
| `stock-market.html` | Le coffre à la bourse (S&P 500 depuis 1871) |
| `vault.html`, `vault-3d.html` | **The Gold Rain** (2D, 3D — bouton pour passer de l'un à l'autre) |
| `vault-christmas.html`, `vault-3d-christmas.html` | The Gold Rain, édition de Noël (2D, 3D) |
| `vault-pharaoh.html`, `vault-3d-pharaoh.html` | The Gold Rain, édition Pharaon (2D, 3D) — série « trésors antiques » |
| `vault-mansa-musa.html`, `vault-3d-mansa-musa.html` | The Gold Rain, édition Afrique de l'Ouest — trésor de Mansa Musa (2D, 3D) |
| `vault-emperor.html`, `vault-3d-emperor.html` | The Gold Rain, édition Empereur — trésor de la Chine impériale (2D, 3D) |
| `vault-americas.html`, `vault-3d-americas.html` | The Gold Rain, édition Amériques — trésors aztèques, mayas et incas : le cénote sacré en 2D, la chambre de la rançon d'Atahualpa en 3D |
| `vault-nights.html`, `vault-3d-nights.html` | The Gold Rain, édition 1001 Nuits — trésors des Mille et Une Nuits : le jardin du palais et le Trône du Paon en 2D, la caverne d'Ali Baba et le djinn de la lampe en 3D |
| `vault-india.html`, `vault-3d-india.html` | The Gold Rain, édition Inde — trésors de l'Inde : le puits à degrés (baori) du Rajasthan et l'échiquier du sage en 2D, le Sheesh Mahal, palais des miroirs, en 3D |
| `vault-tsars.html`, `vault-3d-tsars.html` | The Gold Rain, édition Tsars — trésors de la Russie impériale : la place Rouge sous la neige et l'œuf Fabergé géant en 2D, la Chambre d'ambre du palais Catherine en 3D |
| `vault-shogun.html`, `vault-3d-shogun.html` | The Gold Rain, édition Shogun — trésors du Japon d'Edo : le Pavillon d'or (Kinkaku-ji) sous la neige et le bateau au trésor en 2D, le pavillon de thé doré de Hideyoshi en 3D |
| `vault-pirate.html`, `vault-3d-pirate.html` | The Gold Rain, édition Pirate — trésors de l'âge d'or de la piraterie : la grotte marine d'une île des Caraïbes au coucher du soleil en 2D, la grande cabine du capitaine d'un galion en 3D |
| `og-image-pharaoh.jpg` | Image d'aperçu des partages pour l'édition Pharaon (2D) |
| `og-image-pharaoh-3d.jpg` | Image d'aperçu des partages pour l'édition Pharaon 3D |
| `og-image-mansa-musa.jpg` | Image d'aperçu des partages pour l'édition Afrique de l'Ouest 2D |
| `og-image-mansa-musa-3d.jpg` | Image d'aperçu des partages pour l'édition Afrique de l'Ouest 3D |
| `og-image-emperor.jpg` | Image d'aperçu des partages pour l'édition Empereur 2D |
| `og-image-emperor-3d.jpg` | Image d'aperçu des partages pour l'édition Empereur 3D |
| `og-image-americas.jpg` | Image d'aperçu des partages pour l'édition Amériques 2D |
| `og-image-americas-3d.jpg` | Image d'aperçu des partages pour l'édition Amériques 3D |
| `og-image-nights.jpg` | Image d'aperçu des partages pour l'édition 1001 Nuits 2D |
| `og-image-nights-3d.jpg` | Image d'aperçu des partages pour l'édition 1001 Nuits 3D |
| `og-image-india.jpg` | Image d'aperçu des partages pour l'édition Inde 2D |
| `og-image-india-3d.jpg` | Image d'aperçu des partages pour l'édition Inde 3D |
| `og-image-tsars.jpg` | Image d'aperçu des partages pour l'édition Tsars 2D |
| `og-image-tsars-3d.jpg` | Image d'aperçu des partages pour l'édition Tsars 3D |
| `og-image-shogun.jpg` | Image d'aperçu des partages pour l'édition Shogun 2D |
| `og-image-shogun-3d.jpg` | Image d'aperçu des partages pour l'édition Shogun 3D |
| `og-image-pirate.jpg` | Image d'aperçu des partages pour l'édition Pirate 2D |
| `og-image-pirate-3d.jpg` | Image d'aperçu des partages pour l'édition Pirate 3D |
| `og-image-gold-rain.jpg` | Image d'aperçu des partages pour The Gold Rain 2D |
| `og-image-gold-rain-3d.jpg` | Image d'aperçu des partages pour The Gold Rain 3D |
| `og-image-christmas.jpg` | Image d'aperçu des partages pour l'édition de Noël (2D et 3D) |

## Option 1 — GitHub Pages (gratuit, recommandé)

1. Créez un compte sur github.com.
2. Créez un nouveau dépôt **public**, par exemple `goldrain`.
3. Dans le dépôt, choisissez **Add file → Upload files**, glissez-y tous les fichiers du dossier, puis cliquez sur **Commit changes**.
4. Allez dans **Settings → Pages**. Sous *Build and deployment*, choisissez **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`. Cliquez sur **Save**.
5. Après une minute ou deux, le site est en ligne à l'adresse `https://VOTRE-NOM.github.io/goldrain/`.

Pour mettre un outil à jour, téléversez simplement le nouveau fichier sous le même nom : il remplace l'ancien.

## Option 2 — Netlify Drop (le plus rapide)

Ouvrez app.netlify.com/drop et glissez-y le dossier complet. Le site est en ligne tout de suite. Créez un compte gratuit pour garder l'adresse et la renommer.

## Votre propre nom de domaine (facultatif)

Achetez le domaine chez un registraire (par exemple `goldrain.ca` s'il est libre). Ensuite, dans GitHub (**Settings → Pages → Custom domain**) ou dans Netlify (**Domain settings**), entrez le domaine et suivez les instructions DNS affichées.

## À garder en tête

- Tout fonctionne dans le navigateur : aucune donnée n'est envoyée nulle part.
- Les pages 3D sont plus lourdes : un vieux téléphone peut ralentir.
- Les données de Statistique Canada exigent l'attribution, déjà présente dans `sources.html` et au bas du calculateur canadien.

## Référencement Google (SEO)

Chaque page contient déjà un titre et une description pour Google, des données structurées (application et FAQ) et un texte explicatif avec FAQ sous l'outil. `sitemap.xml`, `robots.txt` et `og-image.png` (l'image d'aperçu pour les partages) sont prêts. The Gold Rain (2D et 3D) et chaque édition (Noël, Pharaon, Afrique de l'Ouest, Empereur, Amériques, 1001 Nuits, Inde, Tsars, Shogun) ont leur propre image d'aperçu (voir le tableau plus haut) ; les autres pages utilisent `og-image.png`.

Quand le nom de domaine sera choisi :
1. Dans `sitemap.xml` et `robots.txt`, remplacez `https://YOUR-DOMAIN` par votre adresse (par exemple `https://goldrain.ca`). Ou demandez à Claude de le faire : il ajoutera aussi les liens canoniques, les liens FR/EN (hreflang) et l'image d'aperçu dans chaque page.
2. Inscrivez le site dans **Google Search Console** (search.google.com/search-console), vérifiez la propriété, puis soumettez `sitemap.xml`.
3. Partagez les outils là où les gens en parlent (forums de finances personnelles, groupes d'enseignants) : les liens d'autres sites sont ce qui fait le plus monter un site dans Google.

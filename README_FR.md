# RSS-News-by-artist-on-agnes-ai-model — copie de Mahamat

## À quoi correspond ce code
Un seul HTML autonome, **Style Journal — Actualité en 4 tableaux**, sans README d'origine. On charge une image de référence quelconque (œuvre, photo, dessin) ou on décrit un style en texte (Egon Schiele, Picasso période bleue, cyberpunk néon…), l'IA en extrait un bloc de style réutilisable et modifiable, puis chaque actualité récupérée (Free News API, sujet libre ou actualité France par défaut) est illustrée en **4 tableaux** dans ce style.

On s'en sert ainsi : 1) ouvrir le HTML ; 2) coller ses clés Agnes ; 3) charger une référence ou écrire le style, analyser/résoudre le style et l'ajuster ; 4) choisir le sujet et le nombre d'actualités ; 5) lancer le journal.

Clés API : Agnes (`https://apihub.agnes-ai.com/v1`, vision pour le style, texte pour les scènes, images pour les tableaux) avec rotation de clés ; actualités sans clé. Limites visibles : la référence ne sert qu'à extraire le style, jamais envoyée au générateur ; qualité très dépendante du bloc de style obtenu.

Utilité pour Mahamat : la brique « extraire un style d'une référence puis l'appliquer en série » est directement utile pour Vitrine IA (charte visuelle d'un commerce appliquée à tous ses visuels). Le journal d'actualité lui-même est secondaire ; c'est le mécanisme de style verrouillé qui vaut le détour.
## Fonctionnalités (d'après l'origine)
Voir description ci-dessus et README d'origine s'il existe. Ne pas supposer de fonction non présente dans les fichiers.

## Comment le lancer
HTML autonome : ouvrir le fichier .html principal dans le navigateur (téléphone ou PC), coller tes clés Agnes/Mistral dans les réglages de l'outil, jamais dans le code.

## Prérequis et clés
- Clés API Agnes et/ou Mistral de Mahamat, à coller uniquement dans les réglages de l'outil ou en variable locale, jamais en dur dans le code, jamais dans GitHub.
- Connexion internet pour les API Agnes/Mistral, sauf moteur local.
- Respecter les quotas fournisseurs : parallélisme oui, contournement non.

## Origine exacte
- Auteur : Laurent Voanh
- Dépôt d'origine : laurentvoanhofficiel-jpg/RSS-News-by-artist-on-agnes-ai-model
- Lien source : https://github.com/laurentvoanhofficiel-jpg/RSS-News-by-artist-on-agnes-ai-model
- Copie prévue : https://github.com/mahamattahir37200-spec/RSS-News-by-artist-on-agnes-ai-model
- Date de copie préparée : 17 décembre 2026
- Licence écrite dans le dépôt d'origine : aucune détectée. Autorisation publique de copier et améliorer rapportée par Mahamat (vidéos TikTok de Laurent) ; trace à conserver. Usage personnel de Mahamat, pas de vente du code, pas de publication sous le nom de Laurent.

## Problèmes détectés et corrections
Aucune clé réelle détectée au scan du 17/12/2026 (seuls des exemples fictifs de format sk- dans les placeholders, le cas échéant). Aucune correction de code faite : copie telle quelle selon la règle de Mahamat.


## À quoi ça peut servir dans ton outil autonome
Vidéos et visuels pour vitrine ia commerces de tours et contenu manettes sans visage ; contenu d'actualité et scripts, à adapter hors politique pour les commerces.

# Tailoring Assistant

**For World of Warcraft: Forever.** A small window that shows your next Tailoring step from 1 to 300, the cloth and thread you need for the rest of the climb, and all 393 Tailoring recipes of WoW Forever with their materials and where to get each pattern.

## Features

- Detects your Tailoring skill and shows the current step of the route: the item to make, about how many crafts are left, where to learn the recipe and the materials you need, with how many you already have.
- Says where to get each material: the level of the humanoids that drop each cloth, Trade Supplies vendors for thread and dyes, Alchemy for the new dyes, elementals, Skinning, Mining, Enchanting and more.
- Reminds you to train the next rank when you reach it, with the Tailoring trainers of your faction who teach it (in WoW Forever a trainer teaches every rank below its own: Journeyman trainers teach Apprentice, Expert trainers teach up to Journeyman, Artisan trainers up to Expert and Master trainers up to Artisan).
- **To craft and wear yourself**: on the step page, up to 3 pieces to craft for your level, one per slot (cloth armor for Mages, Priests and Warlocks, cloaks for every class), with where to get the pattern. Pieces you already have, or slots where you already wear something as good, are left out; known recipes and recipes that still give skill points come first.
- **Shopping tab**: everything you still need from your skill to 300, with what you already have in your bags (and your bank once opened). The bolts the route uses more of than it makes are listed as extra bolts to make, and their cloth is counted. A button hides what is ready.
- **Auction House prices**: each missing material shows what it costs at the Auction House, with the total for the current step and for the whole shopping list. Prices come from your own Auction House searches, from Gold Rush when it is installed (full scans), or from Auctionator or TSM. The tooltip shows the price of one unit, where it comes from and how old it is. Materials sold by a merchant (threads, dyes, salt, flux, vials, spices...) are left out. Can be turned off in the settings.
- **Recipes tab**: all 393 Tailoring recipes, with the skill they need, their materials and where to get each pattern: trainer; vendor with faction and zone; monster with zone and level; quest with zone and level; container. Recipes you know are shown in green, and a button hides them.
- The 67 patterns sold for Merchant's Favor at the camps of the Azeroth Commerce Authority (Alliance) and Durotar Supply and Logistics (Horde) show their Favor cost, the reputation they need and how to earn Merchant's Favor.
- Opens next to the profession window when you open Tailoring, and closes when you switch to another profession or close it. Once you have moved the window, it always reopens where you left it. You can turn this off in the settings.
- Item, recipe and zone names come from the game, so they appear in your client's language. The interface is in English and French.
- **Camp tab**: the camp objects of the profession (Faction Banner (trainer, skill 20), Spinning Wheel (blueprint from the Unstable Sentinel, skill 140) and Loom (blueprint from Baroness Anastari, Stratholme, skill 300; its Bottled Screams also drop from her)), whether you know each one, and its materials. Below, every reputation your recipes ask for: your standing, how much you still need, and how to gain it (repeatable turn-ins with the items and how many, quests and zones). Recipes sold against a reputation also show how much you still need.

## Commands

- `/tail`, `/tailoring` or `/couture`: show or hide the window
- `/tail list` or `/tail courses`: open the shopping tab
- **Prix à l'hôtel des ventes** : chaque composant qui manque affiche son prix à l'hôtel des ventes, avec le total pour l'étape en cours et pour toute la liste de courses. Les prix viennent de tes propres recherches à l'hôtel des ventes, de Gold Rush s'il est installé (relevés complets), ou d'Auctionator ou TSM. L'infobulle montre le prix d'une unité, d'où il vient et de quand il date. Les composants vendus par un marchand (fils, teintures, sel, flux, fioles, épices…) sont laissés de côté. Se désactive dans les réglages.
- `/tail recipes` or `/tail recettes`: open the recipes tab
- `/tail reset`: move the window back to its default position
- `/tail minimap` or `/tail minicarte`: show or hide the minimap button
- `/tail news`: what's new in the latest version (this window also opens once after each update)
- `/tail help` or `/tail aide`: list the commands

## Minimap button and settings

- A button sits around the minimap: left click opens or closes the window, right click opens the settings, and you can drag it around the minimap.
- Tailoring Assistant has its own page in the game menu: Options > AddOns > Tailoring Assistant. It has a checkbox for the minimap button and one for opening the window automatically.

## Notes

- The bank is only counted after you have opened it once in the session.
- The route follows Wowhead's Tailoring leveling guide for WoW Forever (updated 4 November 2026). From 234 it uses patterns sold by Darnall (Moonglade), Pexmit (Mount Hyjal) and Mishta (Silithus).
- Recipes, materials and where to get each pattern come from Wowhead's WoW Forever database (1 December 2026). The trainers come from Wowhead's Tailoring Overview for WoW Forever (21 November 2026).
- For Pattern: Scarlet Augur's Vestments, Wowhead only says it drops in the Scarlet Enclave and lists no monster yet (checked again on 3 December 2026): the addon says so instead of guessing.
- Patterns that need a reputation show the faction and the standing needed (Thorium Brotherhood, Cenarion Circle, Timbermaw Hold, Zandalar Tribe, Argent Dawn and the new WoW Forever factions).

## License

MIT. Made by Aipickk.

## Names in French

On a French client, the names of vendors, trainers, monsters, quests, containers and reputations are shown in French. They come from Wowhead's French WoW Forever pages and from the French World of Warcraft Classic database of pfQuest (github.com/shagu/pfQuest, MIT license).

## Fonts

The window uses Playfair Display SC and Lora, under the SIL Open Font License (license files in Media/Fonts).

---

# Assistant Couture

**Pour World of Warcraft: Forever.** Une petite fenêtre qui affiche ta prochaine étape de Couture de 1 à 300, le tissu et le fil nécessaires pour la suite, et les 393 recettes de Couture de WoW Forever avec leurs composants et où trouver chaque patron.

## Fonctions

- Détecte ta compétence de Couture et affiche l'étape actuelle de la route : l'objet à fabriquer, à peu près combien de fabrications il reste, où apprendre la recette et les composants nécessaires, avec combien tu en as déjà.
- Dit où trouver chaque composant : le niveau des humanoïdes qui donnent chaque tissu, les marchands de fournitures de métier pour le fil et les teintures, l'Alchimie pour les nouvelles teintures, les élémentaires, le Dépeçage, le Minage, l'Enchantement et plus encore.
- Te rappelle d'apprendre le rang suivant au bon moment, avec les maîtres tailleurs de ta faction qui l'enseignent (dans WoW Forever, un maître enseigne tous les rangs en dessous du sien : les maîtres Compagnon enseignent Apprenti, les maîtres Expert jusqu'à Compagnon, les maîtres Artisan jusqu'à Expert et les grands maîtres jusqu'à Artisan).
- **À fabriquer pour t'équiper** : sur la page de l'étape, jusqu'à 3 pièces à fabriquer pour ton niveau, une par emplacement (armure en tissu pour les Mages, Prêtres et Démonistes, capes pour toutes les classes), avec où trouver le patron. Les pièces que tu as déjà, ou les emplacements où tu portes déjà aussi bien, sont écartés ; les recettes connues et celles qui donnent encore des points passent en premier.
- **Onglet Courses** : tout ce qu'il te faut encore de ta compétence jusqu'à 300, avec ce que tu as déjà dans tes sacs (et ta banque une fois ouverte). Les rouleaux que la route utilise plus qu'elle n'en fabrique apparaissent comme rouleaux à faire en plus, et leur tissu est compté. Un bouton masque ce qui est prêt.
- **Onglet Recettes** : les 393 recettes de Couture, avec la compétence demandée, leurs composants et où trouver chaque patron : maître ; vendeur avec sa faction et sa zone ; monstre avec sa zone et son niveau ; quête avec sa zone et son niveau ; conteneur. Les recettes connues sont en vert, et un bouton les masque.
- Les 67 patrons vendus contre de la Faveur marchande aux camps de l'Autorité commerciale d'Azeroth (Alliance) et des Transports logistiques Durotar (Horde) affichent leur coût en Faveur, la réputation demandée et comment gagner de la Faveur marchande.
- S'ouvre à côté de la fenêtre de métier quand tu ouvres la Couture, et se ferme quand tu passes à un autre métier ou que tu la fermes. Une fois que tu as déplacé la fenêtre, elle se rouvre toujours là où tu l'as laissée. Tu peux le désactiver dans les réglages.
- Les noms des objets, des recettes et des zones viennent du jeu, dans la langue de ton client. L'interface est en français et en anglais.
- **Onglet Camp** : les objets de camp du métier (Bannière de faction (maître, compétence 20), Rouet (plan sur la Sentinelle instable, compétence 140) et Métier à tisser (plan sur la Baronne Anastari, Stratholme, compétence 300 ; ses Cris en bouteille tombent aussi sur elle)), si tu connais chacun, et ses composants. En dessous, chaque réputation que demandent tes recettes : où tu en es, combien il te manque et comment la gagner (objets à rendre en boucle et combien, quêtes et zones). Les recettes vendues contre une réputation indiquent aussi combien il te manque.

## Commandes

- `/couture`, `/tail` ou `/tailoring` : afficher ou cacher la fenêtre
- `/couture courses` ou `/couture list` : ouvrir l'onglet Courses
- `/couture recettes` ou `/couture recipes` : ouvrir l'onglet Recettes
- `/couture reset` : replacer la fenêtre à sa position de départ
- `/couture minicarte` ou `/couture minimap` : afficher ou cacher le bouton de la minicarte
- `/couture nouveautes` : les nouveautés de la dernière version (cette fenêtre s'ouvre aussi une fois après chaque mise à jour)
- `/couture aide` ou `/couture help` : lister les commandes

## Bouton de la minicarte et réglages

- Un bouton se trouve autour de la minicarte : clic gauche pour ouvrir ou fermer la fenêtre, clic droit pour les réglages, et tu peux le faire glisser autour de la minicarte.
- Assistant Couture a sa page dans le menu du jeu : Options > AddOns > Assistant Couture. Elle contient une case pour le bouton de la minicarte et une pour l'ouverture automatique.

## Remarques

- La banque n'est comptée qu'après l'avoir ouverte une fois dans la session.
- La route suit le guide de la Couture de Wowhead pour WoW Forever (mis à jour le 4 novembre 2026). À partir de 234, elle utilise des patrons vendus par Darnall (Reflet-de-Lune), Pexmit (mont Hyjal) et Mishta (Silithus).
- Les recettes, les composants et où trouver chaque patron viennent de la base WoW Forever de Wowhead (1er décembre 2026). Les maîtres viennent de la présentation de la Couture de Wowhead pour WoW Forever (21 novembre 2026).
- Pour le patron « Scarlet Augur's Vestments » (nom anglais), Wowhead dit seulement qu'il tombe dans l'Enclave écarlate, sans nommer de monstre pour l'instant (vérifié à nouveau le 3 décembre 2026) : l'addon le dit au lieu de deviner.
- Les patrons qui demandent une réputation affichent la faction et le niveau de réputation demandé (Confrérie du thorium, Cercle cénarien, Grumegueules, Tribu Zandalar, Aube d'argent et les nouvelles factions de WoW Forever).

## Licence

MIT. Fait par Aipickk.

## Noms en français

Sur un client français, les noms des vendeurs, des maîtres, des monstres, des quêtes, des conteneurs et des réputations sont en français. Ils viennent des pages françaises WoW Forever de Wowhead et de la base française de World of Warcraft Classic de pfQuest (github.com/shagu/pfQuest, licence MIT).

## Polices

La fenêtre utilise Playfair Display SC et Lora, sous licence SIL Open Font License (fichiers de licence dans Media/Fonts).

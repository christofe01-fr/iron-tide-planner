# Operation Iron Tide: package planner

**English** | [Français](#français)

Free, unofficial companion tool for the DCS World campaign *F/A-18C & F-14 Operation Iron Tide* by Sandman Simulations. It is a single HTML page that runs in your browser, in English or French.

**Unofficial tool, shared with the kind permission of Sandman Simulations, the author of the campaign. It is not made or supported by them.**

> Flown through a complete campaign: 14 missions, victory. Feedback is still welcome.

## What it does

- Tick what the briefing announces: available pairs, active SAM sites, bases, targets, CAS requests.
- Choose your objectives: the page proposes the packages, the squadrons that can take them, and the push offsets between SEAD, escort and strike.
- Choose the task you fly yourself (Hornet or Tomcat): loadout and flight plan, plus target coordinates and a DTC cartridge file for the Hornet.
- The plan proposes the base closest to each target; a “Departure base” column lets you choose another one yourself.
- An “In-game tasking” block lists the F10 menu entries in the order the campaign asks for them, and a “Push list” gives the pushes in order.
- Save your plans as named scenarios.

## How to use it

1. Click **Code**, then **Download ZIP**, and extract the files into one folder.
2. Open `iron-tide-planner.html` in Edge, Chrome or Firefox. There is nothing to install.
3. On first use, load two files from your own installation, in `DCS World\Mods\campaigns\FA-18C & F-14 Iron Tide`:
   - any one of the four `Dynamic mission ....miz` files (required);
   - `Doc\Operation Iron Tide - Documentation.pdf` (recommended, for target names, coordinates and elevations).

Full instructions: [iron-tide-planner-manual.pdf](iron-tide-planner-manual.pdf).

### Add-on: the 14 plans of a winning campaign (optional)

`iron-tide-campaign-14-missions-en.json` holds the fourteen plans, M1 to M14, of a campaign played by the author from start to finish and won at mission 14. In **Saved scenarios**, click **Import a file**, choose the file, then **Load** the plan you want.

Each plan keeps the situation of the author's campaign at the time of the flight. Yours will differ: after loading one, paste or tick the situation of your own briefing, and the plan adapts. Not all of these plans reached all their targets in the game, and M6 and M14 were adjusted in the briefing room: take them as a guideline, not as a recipe.

## Good to know

- **You must own the campaign.** The page ships without the mission file or the documentation.
- Your files are read on your computer and nothing is uploaded. Reading the PDF needs an internet connection once, to download the pdf.js reader.
- The results are estimates: the campaign logic is not read.
- Found a problem? Open an [issue](https://github.com/christofe01-fr/iron-tide-planner/issues), in English or French. Please do not attach campaign files.

## Licence

By Wolf (Discord: Wolf). [CC BY-NC 4.0](LICENSE): free to use, share and adapt with credit, no commercial use. Campaign names and the campaign images shown in the manuals belong to their owners and are not covered by this licence.

Not affiliated with Sandman Simulations or Eagle Dynamics.

---

## Français

Outil gratuit et non officiel pour la campagne DCS World *F/A-18C & F-14 Operation Iron Tide* de Sandman Simulations. C'est une seule page HTML qui s'ouvre dans le navigateur, en français ou en anglais.

**Outil non officiel, partagé avec l'aimable autorisation de Sandman Simulations, auteur de la campagne, qui n'en assure ni la réalisation ni le support.**

> Éprouvé sur une campagne complète : 14 missions, victoire. Vos retours restent les bienvenus.

### Ce qu'il fait

- Cochez ce qu'annonce le briefing : paires disponibles, sites sol-air actifs, bases, cibles, demandes de CAS.
- Choisissez vos objectifs : la page propose les paquets, les escadrons possibles et les écarts de push entre SEAD, escorte et frappe.
- Choisissez la tâche que vous volez (Hornet ou Tomcat) : emport et plan de vol, avec en plus les coordonnées des cibles et une cartouche DTC pour le Hornet.
- Le plan propose la base la plus proche de chaque cible ; une colonne « Base de départ » permet d'en choisir une autre vous-même.
- Un bloc « Saisie dans le jeu » donne les lignes du menu F10 dans l'ordre où la campagne les demande, et une « Liste des push » donne les push dans l'ordre.
- Enregistrez vos plans sous forme de scénarios.

### Utilisation

1. Cliquez sur **Code**, puis **Download ZIP**, et décompressez les fichiers dans un même dossier.
2. Ouvrez `iron-tide-planner.html` dans Edge, Chrome ou Firefox. Il n'y a rien à installer.
3. Au premier lancement, chargez deux fichiers de votre installation, dans `DCS World\Mods\campaigns\FA-18C & F-14 Iron Tide` :
   - un des quatre fichiers `Dynamic mission ....miz` (obligatoire) ;
   - `Doc\Operation Iron Tide - Documentation.pdf` (conseillé, pour les noms, coordonnées et altitudes des cibles).

Mode d'emploi complet : [manuel-planificateur-iron-tide.pdf](manuel-planificateur-iron-tide.pdf).

#### Complément : les 14 plans d'une campagne gagnée (facultatif)

`iron-tide-campaign-14-missions-fr.json` contient les quatorze plans, M1 à M14, d'une campagne jouée par l'auteur du début à la fin et gagnée à la mission 14. Dans **Scénarios enregistrés**, cliquez sur **Importer un fichier**, choisissez le fichier, puis **Charger** le plan voulu.

Chaque plan garde la situation de la campagne de l'auteur au moment du vol. La vôtre sera différente : après l'avoir chargé, collez ou cochez la situation de votre propre briefing, et le plan s'adapte. Ces plans n'ont pas tous atteint toutes leurs cibles en jeu, et M6 et M14 ont été ajustés en salle de briefing : prenez-les comme un fil conducteur, pas comme une recette.

### Bon à savoir

- **Il faut posséder la campagne.** La page est fournie sans le fichier de mission ni la documentation.
- Vos fichiers sont lus sur votre ordinateur, rien n'est envoyé. La lecture du PDF demande une connexion internet une fois, pour télécharger le lecteur pdf.js.
- Les résultats sont des estimations : la logique de la campagne n'est pas lue.
- Un problème ? Ouvrez une [issue](https://github.com/christofe01-fr/iron-tide-planner/issues), en français ou en anglais, sans y joindre de fichier de la campagne.

### Licence

Par Wolf (Discord : Wolf). [CC BY-NC 4.0](LICENSE) : utilisation, partage et adaptation libres en citant l'auteur, sans usage commercial. Les noms de la campagne et ses images visibles dans les manuels appartiennent à leurs propriétaires et ne sont pas couverts par cette licence.

Sans lien avec Sandman Simulations ni Eagle Dynamics.

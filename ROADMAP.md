# Roadmap

The open subjects first, then the longer notes.

## Open subjects

| scope | detail |
| --- | --- |
| security | critical severity, low exposure: a CLI parsing its own argv on a workstation |
| métier | repatriate the business logic into `agnostic/` and `node/` of lm-tools, keep only the CLI shell. **To review when the work on the team tools starts**: what moves, from where and in which direction, is decided then |
| dispatcher | `npx @design-edito/cli <sub> --option` forwards nothing — no `argument('[args...]')`, no `allowExcessArguments`. The workspace works around it with `npx -p` |
| templates | put `make-template` back on its feet |
| CMS | automate publication through the in-house CMS — a design phase before a single line, and a good part of the year behind it |

**Pending, not urgent:** a version bump and `npm publish` are owed — `status`/`pull`'s
default-quiet behavior on non-git directories, `status`'s new `-a/--all` flag
(`942f836`, `a9719d4`, `9a3d90c`), and the recursion fix for a gitignored container
directory that holds repositories rather than being one (`8a064d9`) are committed but
still unpublished as of `0.1.17`, the version installed globally. Until this ships, the
`lm-maxfab` workspace's own `status`/`pull` scripts cannot actually see any repository
under `lm-design-edito/`.

## Chantiers

Après lm-link. Dans l'ordre.

1. **Rapatrier la logique métier dans lm-tools.** lm-cli est censé orchestrer des
   fonctions de `@design-edito/tools`, pas en porter — c'est déjà ce que dit le
   README du workspace. Chaque commande devrait se réduire à sa coquille : lire des
   arguments, appeler une fonction publiée, rendre un résultat. Le tri se fait
   commande par commande.

2. **Remettre les templates de `make-template` d'aplomb.** Ils ont vieilli, et ils
   sont livrés tels quels dans les projets échafaudés — donc chaque défaut se
   propage. Le plus visible : plusieurs `tsconfig.json` gardent `baseUrl` et le
   `"moduleResolution": "Node"` de node10, dépréciés et voués à casser en TypeScript
   7. Vérifier par template si un import s'appuie réellement sur `baseUrl` avant de
   le retirer, et choisir `nodenext` ou `bundler` selon le type de projet :
   `express/src/tsconfig.json`, `express-api/src/tsconfig.json`,
   `node-ts/src/tsconfig.json`, `react/src/tsconfig.json`,
   `react/scripts/tsconfig.json`. Le reste des templates est à relire dans la foulée.

3. **Automatiser la publication via le CMS maison.** Le gros morceau, et ce à quoi
   une bonne partie du reste de l'année est destinée : des outils pour interagir
   programmatiquement avec le CMS, et publier notre production sans passer par
   l'interface. **Une phase de conception est à mener avant d'écrire quoi que ce
   soit** — le périmètre sera clarifié à ce moment-là, pas ici.

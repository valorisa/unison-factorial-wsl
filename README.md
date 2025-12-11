# unison-factorial-wsl

Petit projet d'exemple pour découvrir le langage [Unison](https://www.unison-lang.org) sous WSL (Ubuntu/Debian).  
L'objectif : calculer des factorielles en Unison avec trois fonctions simples (`factorial`, `factorialsUpTo`, `run`) puis les exécuter via `ucm`.

## Prérequis

- WSL installé sur Windows (Ubuntu ou Debian recommandés).
- Un éditeur de texte dans WSL (`nano`, `vim`, `nvim`, VS Code Remote, etc.).
- Git installé dans WSL (`sudo apt install git`).
- GitHub CLI installé et authentifié (`gh auth login`).

## Installation d'Unison dans WSL

Dans un terminal WSL :

```bash
curl https://debian.unison-lang.org/public.gpg | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/unison-computing.gpg
echo 'deb [arch=amd64 signed-by=/etc/apt/trusted.gpg.d/unison-computing.gpg] https://debian.unison-lang.org/ trixie main' | sudo tee /etc/apt/sources.list.d/unison-computing.list
sudo apt update
sudo apt install unisonweb
```

Vérifiez que `ucm` est disponible :

```bash
ucm
```

Vous devez voir le prompt Unison. Quittez avec `Ctrl+C` si nécessaire.

## Structure du projet

Dans WSL :

```bash
mkdir -p ~/unison-factorial-wsl
cd ~/unison-factorial-wsl
```

Le projet contient un seul fichier source :

- `factorial.u` : définitions des fonctions `factorial`, `factorialsUpTo`, `run`.

## Contenu du fichier `factorial.u`

Créez/éditez `factorial.u` avec votre éditeur (exemple avec `nano`) :

```bash
cd ~/unison-factorial-wsl
nano factorial.u
```

Collez le contenu suivant :

```haskell
factorial : Nat -> Nat
factorial n =
  match n with
    0 -> 1
    _ -> n * factorial (n - 1)

factorialsUpTo : Nat -> [Nat]
factorialsUpTo n =
  List.map factorial (List.range 0 (n + 1))

run : Nat -> [Nat]
run n =
  factorialsUpTo n
```

Points importants :

- Aucune indentation devant `factorial`, `factorialsUpTo`, `run` (colonne 0).
- Les lignes sous chaque `… =` sont toutes alignées avec la même indentation (Unison est sensible au layout).

Sauvegardez et quittez :

- `Ctrl+O`, Entrée  
- `Ctrl+X`

## Lancer `ucm` et charger le code

Dans un terminal WSL (dans le dossier du projet) :

```bash
cd ~/unison-factorial-wsl
ucm
```

Au prompt `ucm` :

```haskell
scratch/main> load factorial.u
scratch/main> add
```

- `load factorial.u` lit et type-checke le fichier.  
- `add` enregistre `factorial`, `factorialsUpTo`, `run` dans la codebase Unison.

## Exécuter le calcul des factorielles

Toujours dans `ucm` :

```haskell
scratch/main> run 10
```

- `run 10` appelle `factorialsUpTo 10`.  
- `factorialsUpTo` construit la liste de 0 à 10 avec `List.range` puis applique `factorial` à chaque élément via `List.map`.

Vous obtenez la liste des factorielles de 0 à 10.

Pour modifier le code :

1. Éditez `factorial.u` dans votre éditeur.  
2. Dans `ucm` :

   ```haskell
   scratch/main> load factorial.u
   scratch/main> update
   scratch/main> run 10
   ```

## Conclusion

Ce projet démontre l'essentiel d'Unison en 20 lignes de code :

- **Syntaxe fonctionnelle** : pattern matching, récursion, fonctions d'ordre supérieur (`List.map`).
- **Workflow `ucm`** : édition dans des fichiers `.u`, `load`/`add`/`update`, REPL interactif.
- **Compilation incrémentielle** : Unison ne recompile que ce qui change grâce aux hashes de contenu.
- **WSL natif** : installation simple via APT, workflow terminal classique.

C'est un point de départ parfait pour explorer Unison : ajoutez des tests, des types personnalisés, des effets (`ability`), ou portez-le vers Unison Cloud pour du calcul distribué !

[![Unison](https://img.shields.io/badge/Unison-1.0-blue?logo=unison)](https://www.unison-lang.org) [![WSL](https://img.shields.io/badge/WSL-Ubuntu-green?logo=ubuntu)](https://learn.microsoft.com/en-us/windows/wsl/)

Voilà, le `README.md` est maintenant complet avec une conclusion qui résume les apports du projet et incite à l'extension !

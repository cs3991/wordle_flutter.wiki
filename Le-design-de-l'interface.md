## Design

On commence par designer une interface simple sur [Figma](https://www.figma.com): 

![](https://i.imgur.com/bbAHZFj.png)

## Implémentation du thème

Après avoir créé un nouveau projet et supprimé l'exemple d'application compteur de base dans `main.dart`, on peut commencer à coder. Dans `main.dart`, on commence par importer le package de base pour pouvoir utiliser les widgets : 
```dart
import 'package:flutter/material.dart';
```

Ensuite, toute application écrite en Dart doit implémenter une fonction `main`. On lui demande de lancer `MyApp`, un widget que l'on va créer de suite après : 
```dart
void main() {
  runApp(const MyApp());
}
```

`MyApp` sera en fait un `MaterialApp`, c'est à dire un widget de base qui permet de régler de nombreux paramètres de l'application comme le thème et qui est souvent nécessaire pour d'autres widgets que l'on placera dedans. On crée donc une nouvelle classe qui hérite de `StatelessWidget` : 
```dart
class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Wordle',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Color(0x241541)),
      ),
      home: const WordlePage(),
    );
  }
}
```

On peut voir que le thème de l'application est défini en donnant une couleur "seed" avec laquelle Flutter génére automatiquement une palette qui va bien avec cette couleur. 

> ⚠️ cette fonctionnalité nécessite Flutter 2.10, pensez à mettre à jour votre installation de Flutter en tapant `flutter upgrade` dans un terminal

Tout est maintenant prêt pour commencer la grille.

## La page de jeu

Dans le précédent fragment de code, on appelle `WordlePage()` en paramètre de `MaterialApp` : c'est en fait le point d'entrée de l'application. C'est à dire que lorsque l'application va démarrer, on arrivera sur la page `WordlePage` : la page conçu précédemment sur Figma. On va donc maintenant l'implémenter.

On crée un nouveau fichier (c'est une bonne pratique de créer un fichier par classe) qu'on nomme `wordle_page.dart` (c'est aussi une bonne pratique de nommer les fichiers sans majuscule et avec des underscores contrairement aux noms de classe qu'il faut mettre en CamelCase). Dans ce fichier, on crée alors la classe (en fait le widget) `WordlePage` : 
```dart
import 'package:flutter/material.dart';

import 'grid/ui/grid.dart';

class WordlePage extends StatelessWidget {
  const WordlePage({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Theme.of(context).colorScheme.surface,
        title: Text('Wordle', style: Theme.of(context).textTheme.titleLarge),
        centerTitle: true,
        elevation: 0,
        actions: [
          Padding(
            padding: const EdgeInsets.all(16.0),
            child: Icon(
              Icons.settings,
              color: Theme.of(context).colorScheme.onSurface,
            ),
          )
        ],
      ),
      body: Container(
        color: Theme.of(context).colorScheme.background,
        child: Center(
          child: Grid(),
        ),
      ),
    );
  }
}
```

Plusieurs choses sont à retenir de ce bout de code : 
- Premièrement, la façon d'utiliser les couleurs du thème : remarquez les lignes de la forme `Theme.of(context)`. Cette expression va chercher un attribut en particulier du thème que l'on a défini plus haut à l'aide de la couleur seed. L'avantage d'utiliser cette méthode plutôt que de mettre une couleur directement codée comme `backgroundColor: Color(0xFFFFFF)` est que c'est bien plus facile de changer le thème. Si jamais on veut intégrer un autre thème ou si on veut changer complètement les couleurs de l'application, c'est possible sans modifier tous les endroits où l'on utilise les couleurs.
- Ensuite on a utilisé un `Scaffold`. Il s'agit d'un template d'application un peu classique sur Android. Il permet de définir une barre de titre en haut, un bouton flottant en bas, un "drawer" sur le côté, etc. Ici on implémente une `AppBar`, c'est à dire la barre de titre, et le `body`, qui sera le jeu en lui même, c'est à dire la grille et le clavier. Le reste des paramètres est uniquement à but esthétique.
- Si on regarde la structure du code, on remarque la façon typique de coder des interfaces dans Flutter : en imbriquant des widgets. `Scaffold` est un widget, dans lequel on a mis une `AppBar` et un `Container` (le paramètre `body`). Dans l'`AppBar`, on met un `Text`, etc. Ainsi, tous ces noms correspondent à des widget de base, définis dans `material.dart`, le package que l'on importe dans tous nos fichiers. On les imbrique en utilisant le paramètre `child` ou `children` (ou autre...) selon les widgets.

## La grille

Pour plus de cohérence, de lisibilité et pou pouvoir facilement faire évoluer notre application, on va créer un dossier par fonctionnalité de notre application dans le dossier `lib`. On crée donc un dossier `grid` où on mettra tous les fichiers correspondants à la grille de mots.

On remarque que la grille est constituée de 6 mots qui sont eux-mêmes constitués de 6 lettres chacun. Cette décomposition nous donne la structure de classes que l'on va créer : un widget pour la grille `Grid`, un widget pour les mots `Word`, et un widget pour les lettres `LetterTile`.

Allons du plus petit au plus global : voyons en premier `LetterTile` : 
```dart
import 'package:flutter/material.dart';

class LetterTile extends StatelessWidget {
  const LetterTile({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 1, vertical: 0),
      child: Container(
        decoration: BoxDecoration(
          color: Theme.of(context).colorScheme.tertiaryContainer,
          borderRadius: BorderRadius.circular(16),
        ),
        height: 56,
        width: 56,
        child: Center(
          child: Text(
            'L',
            style: Theme.of(context).textTheme.titleLarge,
          ),
        ),
      ),
    );
  }
}
```

C'est tout simplement le design créé sur Figma traduit sur Flutter. Pour l'instant, on garde un "L" dans toutes les tuiles, mais on changera ça lorsqu'on implémentera la logique, c'est à dire l'algorithme du jeu. Idem pour les couleurs des tuiles.
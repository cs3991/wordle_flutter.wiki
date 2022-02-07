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

`MyApp` sera en fait un `MaterialApp`, c'est à dire un widget de base qui permet de régler de nombreux paramètres de l'application comme le thème et qui est souvent nécessaire pour d'autres widgets que l'on placera dedans.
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
      home: const GridPage(),
    );
  }
}
```
On peut voir que le thème de l'application est défini en donnant une couleur "seed" avec laquelle Flutter génére automatiquement une palette qui va bien avec cette couleur. 

> ⚠️ cette fonctionnalité nécessite Flutter 2.10, pensez à mettre à jour votre installation de Flutter en tapant `flutter upgrade` dans un terminal
Input Buffer — préparation Geometry Dash 2.2091 (Windows)

Ce dossier contient le code source original et les métadonnées ciblant :
- Geometry Dash Windows 2.2091
- Geode SDK 6.2.0

IMPORTANT :
- Ce ZIP est un projet source, pas un fichier .geode installable.
- Le binaire fourni dans l'archive d'origine (2.2081) a volontairement été retiré.
- Le changement des métadonnées ne garantit pas la compatibilité des hooks.
- Il faut compiler avec Geode SDK 6.2.0 puis tester le mod en jeu sur GD 2.2091.
- Si la compilation échoue, les erreurs de compilation devront être corrigées dans le code C++.

Compilation Windows :
1. Installer Visual Studio 2022 avec les outils C++.
2. Installer Geode CLI/SDK 6.2.0 et ses binaires.
3. Ouvrir un terminal dans ce dossier.
4. Exécuter :
   geode sdk install 6.2.0
   geode sdk install-binaries
   cmake -B build -A x64
   cmake --build build --config RelWithDebInfo

Le workflow GitHub Actions inclus peut également servir à lancer une compilation Windows.

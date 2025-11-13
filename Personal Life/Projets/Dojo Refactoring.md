# La méthode Mikado
1. Le but est de commencer à implémenter l'objectif de notre refactoring et on notre cet objectif sur une feuille de papier.
2. Si quelque chose bloque (compilation, test, etc...), alors on revert nos changement et on note sur la feuille de papier la dépendance.
3. Ensuite on essaie d'implémenter cette dépendance, encore une fois si quelque-chose bloque -> **retour à l'étape 2.**
4. Si rien ne bloque, on commit nos changements et on passe à une autre dépendance qui semble indépendante de quoi que ce soit.
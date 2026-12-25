

- **Le TP utilise `javax.persistence` 2.2 + Hibernate 5.4.30**, qui ne compile pas sur JDK 17 (modules JAXB supprimés). Le projet utilise **Jakarta Persistence 3.1 + Hibernate 6.5**, avec un code JPA identique — seuls les imports changent. C'est documenté dans le `pom.xml`.
- **`persistence.xml` doit lister les entités explicitement** : sans `exclude-unlisted-classes`, Hibernate scanne le classpath et échoue sur les dépendances de test.
- **La requête de comptage doit réutiliser les mêmes prédicats** que la requête de données, sinon `totalPages` ne correspond pas au contenu réel. D'où l'extraction de `buildPredicates`.
- **Un créneau adjacent ne doit pas bloquer** : une réservation 10-12 n'empêche pas de réserver 12-14. Le test `adjacentSlotIsNotAnOverlap` verrouille cette règle, et une comparaison stricte (`<`, `>`) plutôt que `<=`/`>=` est indispensable.
- **`page` invalide** (0 ou négatif) provoquerait un `setFirstResult` négatif et une exception Hibernate : le repository normalise `page < 1` en `1` et `size < 1` en `10`.
- **Un test initialement faux** attendait 1 résultat pour « bâtiment A ET capacité ≥ 30 » alors que `TD 1` a exactement 30 places. Corrigé en 2 résultats + ajout d'un test « aucun résultat » sur le bâtiment B.

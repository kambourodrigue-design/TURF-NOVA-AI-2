# Turf Nova AI V2.3 — consolidation du moteur et du backtest

## Périmètre

Cette version conserve les pondérations initiales V2.2, le classement statistique, les huit chevaux sélectionnés, les interfaces existantes et les archives D1. Elle change l'identifiant du moteur en `2.3.0` afin que les résultats V2.3 soient recalculés séparément des résultats V2.2.

## Corrections

1. **Ex-aequo** : les valeurs identiques (cotes, chronos, poids) reçoivent maintenant le même score de rang moyen. Le numéro PMU ne départage plus artificiellement deux chevaux sur un critère identique.
2. **Historique pré-course** : les performances de `historique_json` ne sont retenues que si elles ont une date exploitable strictement antérieure à la date de la course testée. Les entrées sans date sont écartées.
3. **Musique et cote finale** : la musique et la cote stockées dans l'archive après la course ne sont plus injectées dans le classement statistique rétrospectif. En l'absence d'instantané pré-course horodaté, le composant marché du moteur reste neutre dans le backtest.
4. **Référence marché séparée** : la sélection des huit plus petites cotes archivées reste calculée séparément, mais l'administration précise qu'il s'agit de cotes archivées potentiellement finales, et non d'une information pré-course garantie.
5. **Erreurs et données insuffisantes** : les lignes portent désormais un statut distinct (`termine`, `erreur`, `abandonne`), un compteur de tentatives et un message. Une erreur ne compte pas comme un résultat évalué ; elle est retentée après un délai de 15 minutes, au maximum trois fois, sans bloquer les courses suivantes. Les erreurs persistantes restent visibles dans l'administration.
6. **Indicateur premier gagnant** : ajout des taux de réussite du premier cheval classé comme gagnant, pour le moteur et la référence marché. Les colonnes sont ajoutées automatiquement si elles manquent, y compris la version de méthode de calibration et les champs de suivi des erreurs du backtest.
7. **Calibration chronologique** : séparation en 60 % apprentissage, 20 % validation intermédiaire et 20 % test final chronologique. Les nouveaux poids ne sont activés que si le gain est confirmé sur la validation et sur le test final.
8. **Calibration non répétée à l'identique** : la méthode V2.3 et les bornes/nombres de courses sont enregistrés ; le même échantillon ne peut pas réactiver une calibration répétée à l'identique. Une nouvelle calibration attend un échantillon qui a évolué.
9. **Version affichée** : le tableau d'administration indique la version du backtest.

## Migration D1

Aucune commande SQL manuelle n'est nécessaire pour les nouvelles colonnes du backtest : `assurerTableBacktestMoteur()` ajoute `premier_gagne` et `marche_premier_gagne` avec `ALTER TABLE` si elles sont absentes. Les anciennes lignes restent intactes. Les résultats V2.2 restent consultables en base ; V2.3 écrit sous sa propre clé de version.

## Limites à connaître

- Les archives historiques existantes ne contiennent pas un instantané complet et horodaté de toutes les données exactement au moment de la prise de pari. Pour cette raison, V2.3 exclut du classement rétrospectif les champs `musique` et `cote` non horodatés.
- La référence marché utilise les cotes disponibles dans l'archive, potentiellement finales. Elle doit être lue comme une comparaison descriptive avec le marché de clôture, pas comme un benchmark strictement disponible à l'heure du pronostic.
- Les historiques sans date exploitable sont volontairement ignorés. Le score historique peut donc être moins documenté sur certaines courses, mais il ne doit pas profiter d'une donnée temporellement douteuse.
- La calibration doit être lancée avec parcimonie. Une validation indépendante dans un même historique ne remplace pas une période future réellement jamais consultée.
- Cette livraison est un correctif local du code. Aucun déploiement Cloudflare, aucune lecture de la D1 distante et aucun test PMU en production n'ont été effectués.

## Contrôles locaux

- `node --check worker.js`.
- Vérification syntaxique des scripts JavaScript intégrés à `public/admin.html`.
- Vérification des colonnes et du nombre de paramètres SQL de l'écriture V2.3.

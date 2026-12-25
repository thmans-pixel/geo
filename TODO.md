# Tâches de Où suis-je ?

Feuille de route lue par la page Projets de Rick. Une tâche faite : remplacer `[ ]` par `[x]`. Priorité : **P1** maintenant, **P2** ensuite, **P3** plus tard. Ne pas modifier ni dupliquer l'identifiant en fin de ligne (`<!-- … -->`). Une tâche **Terrain** ou **Décision** revient à Thibault.

## 0. Mise en ligne

Maintenant · environ 1,2 j · **Fini quand** : les critères 16, 30 et 31 de la spec 001 sont constatés.

- [ ] **Mettre en ligne avec les vraies clés et un plafond** — Terrain · `geo` · 1 j · P1 <!-- p0-mise-en-ligne -->  
  Guide deploiement/LISEZMOI.md : deux clés, quota réglé chez le fournisseur, partie à deux dont un en 4G.
- [ ] **Vérifier qu'un en-tête d'identité truqué est ignoré** — Terrain · `geo` · 0,2 j · P1 <!-- p0-en-tete-truque -->  
  Spec 001, critère 16, et contrôle des journaux.

## 1. Ce qui a été reporté

Ensuite · environ 4 j · **Fini quand** : les points reportés à l'étape 4 sont codés et testés.

- [ ] **Politique de sécurité du contenu (CSP)** — Code · `geo` · 1 j · P1 <!-- p1-csp -->  
  Reportée à l'étape 4. Les images de rue doivent continuer à s'afficher ; test sur les en-têtes.
- [ ] **File d'envoi bornée pour chaque membre d'un salon** — Code · `geo` · 1 j · P2 <!-- p1-file-envoi -->  
  Un joueur lent ne doit pas faire grossir la mémoire du serveur.
- [ ] **Exclusion d'un compte par l'administrateur** — Code · `geo` · 1 j · P2 <!-- p1-exclusion-compte -->  
  Reportée depuis l'étape 2 ; pas de suppression des données.
- [ ] **Badge invité ou compte dans le salon** — Code · `geo` · 0,5 j · P3 <!-- p1-badge -->  
  Reporté à l'étape 4.
- [ ] **Dire au joueur que son pseudo est refusé** — Code · `geo` · 0,5 j · P2 <!-- p1-pseudo-refuse -->  
  Aujourd'hui il devient « Invité » sans explication ; message neutre, sans répéter le mot.

## 2. Qualité

Ensuite · environ 0,5 j · **Fini quand** : chaque PR est testée toute seule.

- [ ] **Lancer les tests à chaque PR sur GitHub** — Code · `geo` · 0,5 j · P2 <!-- p2-ci -->  
  Suite pytest ; les tests de navigateur quand Chrome est là. Aucun appel au vrai fournisseur d'images.

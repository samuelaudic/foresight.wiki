# 🔐 Authentification & Sécurité

Cette page documente la stratégie d’authentification retenue pour le projet **Foresight**.  
Elle explique **les choix effectués**, **leur justification**, **le moment d’introduction de la sécurité** et **les impacts sur l’API**.

Ce document est volontairement **orienté décisions** et non implémentation.

---

## 1. Objectifs & Contraintes

### Objectifs principaux
- Sécuriser l’API sans freiner le développement initial
- Conserver une architecture évolutive et maintenable
- Éviter toute complexité prématurée
- Préparer une sécurité compatible production

### Contraintes
- Phase MVP très précoce
- Aucun frontend à ce stade
- Logique métier encore en évolution
- Développement solo / petite équipe

---

## 2. Stratégie d’authentification retenue

### Choix principal
- **Authentification par JWT**
- **API stateless**
- Token transmis via l’en-tête HTTP  
  `Authorization: Bearer <token>`

### Pourquoi JWT ?
- Stateless par nature (pas d’état côté serveur)
- Scalabilité horizontale facilitée
- Standard largement adopté
- Excellente intégration avec Spring Security
- Compatible avec des clients futurs (web, mobile, CLI)

### Pourquoi pas des sessions ?
- Les sessions introduisent de l’état serveur
- Plus complexes à maintenir et scaler
- Moins adaptées à une API REST pure

---

## 3. Stratégie “Mock User” en phase initiale

### Objectif
Dans les premières phases, la priorité est :
- Valider la logique métier
- Stabiliser les contrats API
- Itérer rapidement

Introduire une authentification complète trop tôt :
- Ajoute de la friction
- Complexifie inutilement le développement
- Couple la logique métier à la sécurité

### Décision
- Utilisation d’un **utilisateur simulé (mock user)**
- Injection d’une identité fixe dans le contexte de requête
- Aucune validation JWT à ce stade

### Avantages
- Développement plus rapide
- Tests simplifiés
- Logique métier plus lisible
- API conçue sans dépendance directe à la sécurité

### Limites
- Non sécurisé
- Pas de contrôle d’accès réel
- Strictement temporaire

### Condition de sortie
Le mock user est supprimé lorsque :
- Les endpoints métier sont stabilisés
- La logique métier est validée
- Les besoins d’authentification sont clairement définis

---

## 4. Introduction de Spring Security

### Quand ?
Spring Security est introduit **après** :
- Implémentation des endpoints métier principaux
- Stabilisation des contrats API
- Définition claire des flux d’authentification

### Pourquoi différer Spring Security ?
Spring Security :
- Introduit une chaîne de filtres complexe
- Impacte le cycle de vie des requêtes
- Nécessite des flux bien définis

L’introduire plus tard permet :
- Une configuration plus juste
- Moins de refactorisation
- Une sécurité alignée avec les besoins réels

---

## 5. Flux d’authentification cible (état final)

### Inscription
1. L’utilisateur soumet ses identifiants
2. Le mot de passe est hashé (BCrypt)
3. L’utilisateur est persisté
4. Un JWT est généré

### Connexion
1. Vérification des identifiants
2. Génération d’un JWT
3. Le client conserve le token

### Requête authentifiée
1. Le client envoie le JWT dans le header
2. Le token est validé
3. L’utilisateur est injecté dans le Security Context
4. La requête atteint le contrôleur

---

## 6. Impacts sur l’API

### Endpoints publics
- `/api/v1/auth/register`
- `/api/v1/auth/login`
- `/actuator/health`

### Endpoints protégés
- Tous les endpoints métier
- Données utilisateur
- Comptes, transactions, budgets

### Principes de design API
- Aucun `userId` passé explicitement dans les requêtes garanties
- L’identité utilisateur provient du contexte de sécurité
- Séparation claire entre sécurité et logique métier

---

## 7. Principes de sécurité appliqués

- Authentification stateless
- Aucun mot de passe stocké en clair
- Messages d’erreur génériques
- Surface d’exposition minimale
- Responsabilités clairement séparées

---

## 8. Hors périmètre (pour le MVP)

Les éléments suivants sont volontairement exclus :
- Refresh tokens
- Vérification email
- Réinitialisation de mot de passe
- OAuth2 / login social
- Gestion fine des permissions

Ils pourront être ajoutés ultérieurement.

---

## 9. Risques & arbitrages

### Risques
- Le mock user peut masquer certains problèmes de sécurité
- Les tests de sécurité arrivent plus tard

### Mesures de mitigation
- Phase mock courte
- Critères de sortie clairs
- Documentation explicite des décisions

---

## 10. Synthèse des décisions

| Sujet | Décision |
|------|---------|
Authentification | JWT
Framework sécurité | Spring Security (introduit ultérieurement)
Phase initiale | Mock user
Hash mot de passe | BCrypt
Gestion de session | Stateless
Autorisation | Basique (rôles)

---

## 11. Prochaines étapes

1. Finaliser le modèle utilisateur
2. Implémenter le mock user
3. Développer les endpoints métier
4. Introduire Spring Security
5. Remplacer le mock user par JWT

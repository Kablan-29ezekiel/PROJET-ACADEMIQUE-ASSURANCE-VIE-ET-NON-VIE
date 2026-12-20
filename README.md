# Théorie de la Ruine en Assurance : Loi intégrée et série de Pollaczek–Khinchine

**Master 2 Finance Quantitative et Actuariat  — Institut Universitaire d'Abidjan (IUA)**  
**Auteur :** KABLAN KOUAME EZEKIEL  
**Groupe :** Groupe 2  
**Année académique :** 2026–2027

---

## 1. Objectif de l'exposé

Démontrer que la probabilité de ruine à horizon infini \(\psi(u)\) dans le modèle de Cramér–Lundberg peut être représentée **exactement** par une série de convolutions de la **loi intégrée** \(F_I\), via l'équation de renouvellement — sans exiger de condition de queue légère.

### Les 4 questions traitées

1. **Q1** : Construire la loi intégrée \(F_I\) et vérifier que c'est une fonction de répartition ; définir ses convolutions \(F_I^{*n}\).
2. **Q2** : Établir par récurrence la décomposition tronquée de \(H = 1 - \psi\) avec reste convolé.
3. **Q3** : Borner le reste (\(\le \rho^m\)), passer à la limite \(m \to \infty\), obtenir la série pour \(\psi(u)\).
4. **Q4** : Déduire \(\psi(0) = \rho\) et montrer que la méthode n'exige pas \(M_X(r)\) pour \(r > 0\).

---

## 2. Formules clés

### Loi intégrée
\[
F_I(u) = \frac{1}{\mu} \int_0^u [1 - F(x)] \, dx, \qquad u \ge 0.
\]

### Équation de renouvellement (admise)
\[
H(u) = 1 - \rho + \rho \int_0^u H(u-x) \, dF_I(x), \qquad H(u) = 1 - \psi(u).
\]

### Série de Pollaczek–Khinchine
\[
\psi(u) = (1 - \rho) \sum_{n=1}^{\infty} \rho^n \left[1 - F_I^{*n}(u)\right].
\]

### Probabilité de ruine à capital nul
\[
\psi(0) = \rho = \frac{\lambda \mu}{c} \qquad (\text{si } X > 0 \text{ p.s.}).
\]

---

## 3. Importance pour une compagnie d'assurance

- **Dimensionnement du capital interne** : calibrer \(u\) tel que \(\psi(u) \le \varepsilon\).
- **Gestion des risques extrêmes (queue lourde)** : la méthode reste valable pour les lois de Pareto, lognormale, etc., où la borne de Lundberg échoue.
- **Comparaison prime / rétention / réassurance** : la série dépend de \(\rho\) et de \(F_I\).
- **Lien avec la série de Pollaczek–Khinchine** : interprétation probabiliste du déficit maximal \(L = \sum_{i=1}^{K} Y_i\), \(K \sim \text{Géom}(1-\rho)\), \(Y_i \sim F_I\).
- **Robustesse et documentation des hypothèses** : seules \(\mu < \infty\) et \(\rho < 1\) sont requises.
- **Contexte CIMA** : indicateur interne de solvabilité, complémentaire au calcul réglementaire.

---

## 4. Limites

- L'équation de renouvellement est **admise** (non démontrée dans l'exposé).
- La méthode donne \(\psi(u)\) à **horizon infini**, pas \(\psi_T(u)\) à horizon fini.
- **Convergence lente** de la série quand \(\rho \to 1\).
- **Calcul coûteux** des convolutions \(F_I^{*n}\) en général (pas de forme close).
- \(\psi(0) = \rho\) suppose \(X > 0\) p.s.
- Le cas **queue lourde** (Pareto) n'est pas traité numériquement dans les pages disponibles.
- Pas de référence bibliographique (Pollaczek 1930, Khinchine 1932, Asmussen 2000, Grandell 1991).

---

## 5. Application numérique (cas exponentiel)

Données du cours : \(\lambda = 100\), \(\mu = 1\) M FCFA, \(c = 125\) M FCFA/an, \(u = 20\) M FCFA.

- \(\rho = 100/125 = 0{,}8\)
- \(F_I = F\) (loi exponentielle stable par intégration)
- \(F_I^{*n}\) = loi d'Erlang \((n, 1/\mu)\)
- La série se resomme :

\[
\psi(u) = \rho \exp\left(-\frac{(1-\rho)u}{\mu}\right) = 0{,}8 \, e^{-0{,}2 u}.
\]

| Formule | Valeur à \(u = 20\) |
|---|---|
| Borne de Lundberg (\(R = 0{,}2\)) | \(e^{-Ru} = 1{,}83\%\) |
| Valeur exacte (série) | \(\rho e^{-Ru} = 1{,}47\%\) |

On retrouve \(R = (1-\rho)/\mu = 0{,}2\) et \(\psi(0) = \rho = 0{,}8\).

---

## 6. Contenu du dépôt

- `EXPOSE_THEORIE_DE_RUINE_EN_ASSURANCE.pdf` — support de l'exposé (24 diapositives)
- `code_R/` — scripts R de simulation et calculs
- `README.md` — ce fichier

---

## 7. Références

- Pollaczek, F. (1930). *Über die höhere Mathematik und ihre Anwendungen*.
- Khinchine, A. (1932). *Mathematisches über die Warteschlange*.
- Asmussen, S. (2000). *Ruin Probabilities*. World Scientific.
- Grandell, J. (1991). *Aspects of Risk Theory*. Springer.
- Cours « Théorie de la ruine LNK », IUA, Master 2 Actuariat.

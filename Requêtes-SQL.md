# Analyse de données sur les valeurs foncières en France


## 1. Le nombre d'appartement vendu au premier semestre 2020 en France

La requête SQL est la suivante : 

```SQL
SELECT count(id_vente) as nb_total_vente_appartement 
FROM vente
JOIN bienimmo USING (id_art) 
WHERE bienimmo.type_local='Appartement'
AND date_vente BETWEEN '2020-01-01' AND '2020-06-30';
```


## 2. La proportion de vente d'un bien immobiliers par nombre de pièce

La requête SQL est la suivante : 

```SQL
SELECT bienimmo.nb_piece as nb_piece, 
ROUND(count(id_vente) * 100.0 /(SELECT count(*) from vente),3)
AS nb_vente
FROM vente 
JOIN bienimmo USING (id_art)
GROUP BY bienimmo.nb_piece
ORDER BY bienimmo.nb_piece ASC
```

## 3. Classement des 10 départements les plus onéreux basé sur le prix au m2

La requête SQL est la suivante : 

```SQL
SELECT commune.code_departement as departement,
AVG(prix / bienimmo.surfart) as prix_metre_carre 

FROM vente
JOIN bienimmo USING (id_art) 
JOIN commune USING (id_commune)
GROUP BY commune.code_departement
ORDER BY prix_metre_carre DESC
LIMIT 10;
```


## 4. Le prix au m2 des maisons vendues en Ile-De-France 

La requête SQL est la suivante : 

```SQL
CREATE TEMP TABLE IF NOT EXISTS table_dep_prix AS 

SELECT commune.code_departement as departement,
AVG(prix / bienimmo.surfart) as prix_moyen_mettre2 

FROM vente
JOIN bienimmo USING (id_art)
JOIN commune USING (id_commune)
WHERE bienimmo.type_local='Maison'
GROUP BY departement;

SELECT departement, prix_moyen_mettre2
FROM table_dep_prix
WHERE departement IN (92, 93,  95, 75, 78, 91, 94);
```
## 5. Top 10 des bien immobiliers les plus cher avec le departement et la surface

La requête SQL est la suivante : 

```SQL
SELECT bienimmo.id_art as appartement, 
commune.code_departement as departement,
bienimmo.surfart as surface

FROM bienimmo
JOIN vente USING (id_art)
JOIN commune USING (id_commune)
ORDER BY vente.prix DESC
LIMIT 10;
```

## 6. Le taux d'évolution du nombre de vente entre le 1er et le 2ème trimestre 2020

La requête SQL est la suivante : 

```SQL
CREATE TEMP TABLE IF NOT EXISTS nb_vente_1t AS

SELECT count(*) AS nb_vente_1t
FROM vente
WHERE date_vente BETWEEN '2020-01-01' AND '2020-03-30';
	

CREATE TEMP TABLE IF NOT EXISTS nb_vente_2t AS
SELECT count(*) AS nb_vente_2t
FROM vente
WHERE date_vente BETWEEN '2020-04-01' AND '2020-06-30';

SELECT ROUND((nb_vente_2t - nb_vente_1t) * 100.0 / nb_vente_1t,2) AS taux_evolution
FROM nb_vente_1t 
CROSS JOIN nb_vente_2t;
```



## 7. Les départements concernés par une hausse des ventes d'au moins 20% entre le 1er et le 2ème trimestre

La requête SQL est la suivante : 

```SQL
CREATE TEMP TABLE IF NOT EXISTS tmp_table_1t AS
SELECT commune.code_departement as departement, count(*) as nb_vente_1t
FROM vente
JOIN bienimmo USING (id_art)
JOIN commune USING (id_commune)
WHERE date_vente BETWEEN '2020-01-01' AND '2020-03-30'
GROUP BY departement;

CREATE TEMP TABLE IF NOT EXISTS tmp_table_2t AS 
SELECT commune.code_departement as departement, count(*) as nb_vente_2t
FROM vente
JOIN bienimmo USING(id_art)
JOIN commune USING(commune)
WHERE date_vente BETWEEN '2020-04-01' AND '2020-06-30'
GROUP BY departement;
		
SELECT departement, (nb_vente_2t - nb_vente_1t)/nb_vente_1t::real * 100 as taux_evolution
FROM tmp_table_1t 
JOIN tmp_table_2t USING (departement)
WHERE (nb_vente_2t - nb_vente_1t)/nb_vente_1t::real * 100 > 20;
```

## 8. Le ratio du prix au m2 d'un bien immobiliers 2 pièces avec un bien immobiliers 3 pièces

La requête SQL est la suivante : 

```SQL
CREATE TEMP TABLE IF NOT EXISTS tmp_table_1t AS
SELECT commune.code_departement as departement, count(*) as nb_vente_1t
FROM vente
JOIN bienimmo USING (id_art)
JOIN commune USING (id_commune)
WHERE date_vente BETWEEN '2020-01-01' AND '2020-03-30'
GROUP BY departement;

CREATE TEMP TABLE IF NOT EXISTS tmp_table_2t AS 
SELECT commune.code_departement as departement, count(*) as nb_vente_2t
FROM vente
JOIN bienimmo ON bienimmo.id_art = vente.id_art
JOIN commune ON commune.id_commune = bienimmo.id_commune
WHERE date_vente BETWEEN '2020-04-01' AND '2020-06-30'
GROUP BY departement;
		
SELECT departement, (nb_vente_2t - nb_vente_1t)/nb_vente_1t::real * 100 as taux_evolution
FROM tmp_table_1t 
JOIN tmp_table_2t USING (departement)
WHERE (nb_vente_2t - nb_vente_1t)/nb_vente_1t::real * 100 > 20;
```

## 9. Top 3 des communes les plus onéreuses pour les départements 6,13,33,59,69

La requête SQL est la suivante : 

```SQL
CREATE TEMP TABLE prix_moyen_commune AS
SELECT commune.libellé as nom_commune, 
commune.code_departement as departement,
AVG(prix) as prix_moyen
FROM vente 
JOIN bienimmo USING (id_art)
JOIN commune USING (id_commune)
GROUP BY nom_commune, departement;

CREATE TEMP TABLE ranking_commune AS

SELECT  
RANK() OVER (

		PARTITION BY departement
		ORDER BY prix_moyen DESC

) as ranking, nom_commune, departement, prix_moyen		
FROM prix_moyen_commune
WHERE departement IN (6,13,33,59,69);

SELECT * FROM ranking_commune
WHERE ranking < 4
```














Dos 32 "estados" da Colômbia, somente 6 podem ser referenciados pela primeira letra sem ambiguidade: 'H','L','P', 'Q','R' e 'T'.  Difícil encurtar.

Nomes de cidade, todavia são criativos. Na resolução de nomes, ~90% poderia ser direto, por exemplo "CO-Bogota". 
Por tanto a resolução da regular expression NGINX `CO\-([a-zA-Z]+)` pede uma função especializada. 
Apenas 138 (dos ~1200) se repetem, assim podemos detectar se é ou não exceção para dar erro: se estiver nessa lista não pode.

São eles, os 61 nomes utilizados 2 vezes ou mais, resultando em 138 repetições: Alban, Albania, Argelia, Armenia, Balboa, Barbosa, Belen, Betulia, Bolivar, Briceno, Buenavista, Cabrera, Calamar, Caldas, Candelaria, Chima, Colon, Concepcion, Concordia, Cordoba, ElCarmen, ElPenon, ElTambo, Granada, Guadalupe, Guamal, Jerico, LaPaz, LaUnion, LaVictoria, Miraflores, Morales, Mosquera, Narino, Paez, Palestina, PuertoCarreno, PuertoRico, Restrepo, Ricaurte, Rionegro, Riosucio, Sabanalarga, Salamina, SanBernardo, SanCarlos, SanCayetano, SanFrancisco, SanLuis, SanMartin, SanMiguel, SanPablo, SanPedro, SantaBarbara, SantaMaria, SantaRosa, Santiago, Sucre, Valparaiso, Venecia, Villanueva.

Para esses 138 municipios, podemos usar apenas a primeira letra do estado, exceto por 4 deles. Por exemplo  "CO-A-Betulia" ("A" invés de "ANT") e CO-S-Betulia" ("S" invés de "SAN"). Abaixo as 4 exceções, que exigem nome completo.

Name | n_dup | states | states1leter
-----|-------|--------|----------
Sabanalarga  | 3 | {ATL,CAS,ANT}     | {A,C}
Sucre        | 3 | {SAN,CAU,SUC}     | {C,S}
Guamal       | 2 | {MAG,MET}         | {M}
Riosucio     | 2 | {CHO,CAL}         | {C}

```sql
CREATE VIEW vwlixo_municipios_unicos AS
  SELECT substring(isolabel_ext,8) as dupname
  FROM optim.jurisdiction
  WHERE isolevel>2 AND isolabel_ext like 'CO%'
  GROUP BY 1 having count(*)=1 order by 1
;  -- 891 municipios com nomes distintos
-------
CREATE VIEW vwlixo_municipios_duplicados AS
  SELECT substring(isolabel_ext,8) as dupname,
         count(*) n,
         array_agg( substring(isolabel_ext,4,3) ) s,
         array_agg(distinct substring(isolabel_ext,4,1) ) s1
  FROM optim.jurisdiction
  WHERE isolevel>2 AND isolabel_ext like 'CO%'
  GROUP BY 1 HAVING count(*)>1 ORDER BY 2 DESC, 1
;
SELECT count(*), sum(n) FROM vwlixo_municipios_duplicados; --    61 | 138

SELECT array_agg(dupname) FROM vwlixo_municipios_duplicados t;  -- Alban, Albania, Argelia, Armenia, ... Villanueva.
```

## Função para resolução de nomes encurtados
São dois tipos de resolução especial no NGINX, 

1. `CO\-([a-zA-Z]+)` resolvido pela SQL-VIEW *vwlixo_municipios_unicos* (acima) e 

2. `CO\-([a-zA-Z])\-([a-zA-Z]+)` resolvido pela SQL-VIEW *vwlixo_municipios_reduced*, abaixo

A função apenas confere se a string é válida:

```sql
drop VIEW vwlixo_municipios_reduced;
CREATE VIEW vwlixo_municipios_reduced AS
  SELECT  substring(isolabel_ext,4,1) ||'-'|| substring(isolabel_ext,8) as isolabel_reduced, isolabel_ext
  FROM optim.jurisdiction
  WHERE isolevel>2 AND isolabel_ext like 'CO-%' AND name not in ('Sabanalarga', 'Sucre', 'Guamal', 'Riosucio')
;
```

----

## ATENÇÃO arrumar base

```sql
select osm_id,isolabel_ext from optim.jurisdiction where isolabel_ext like '%,%'; -- CO-ANT-LaEstrella,Antioquia
UPDATE optim.jurisdiction 
   SET isolabel_ext='CO-ANT-LaEstrella'
WHERE osm_id=1307284;
```

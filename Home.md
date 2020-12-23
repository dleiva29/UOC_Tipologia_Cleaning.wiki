## Pràctica 2: Neteja, validació i anàlisi de les dades
### Descripció
Es realitzarà l'anàlisi exploratori (EDA) del dataset https://archive.ics.uci.edu/ml/datasets/HCC+Survival on es recopila informació demogràfica i analítica de pacients amb carcinoma hepatocelullar i la seva supervivència a l'any a l'Hospital Universitari de Coimbra (Portugal). Aquesta tasca es realitzarà amb R mitjançant RStudio.

### Metodologia
* S'estudia la distribució dels valors desconeguts de les diferents variables. 
* Es corregeixen errors de valors que condicionen l'aparició de diferentes valors extrems
* S'asignen als valors desconeguts:
> * de les variables quantitatives: el valor mitjà de la variable
> * de les variables qualitatives: el valor més pròxim amb l'algoritme kNN
* Es realitza un anàlisi exploratori de les distribucions de les variables
* Es comprova la normalitat i homogeneitat de la variança
* Es realitza un anàlisi univariant per estudiar si hi han diferències significatives entre el subgrup de supervivents i els que no ho fan. Es seleccionen per un anàlisi multivariant els atributs amb p<0.10
* S'afegeix la variable calculada MELD 
* Es realitza un anàlisi multivariant amb regressió logística amb totes les variables seleccionades
* Es selecciona un model amb menys atributs amb selecció pas a pas enrera (backward)




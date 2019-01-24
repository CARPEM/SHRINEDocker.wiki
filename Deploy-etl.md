# Récupérer la branche de chargement des données depuis le 

A la racine du projet (hors des containers)
```bash
 fetch
 checkout dataloader
 pull
 ```
# Mettre à jour 

* Sauver les certificats ==> Dans le docker shrine ```bash ./backup-cert.sh```                        
* Supprimer shrine de la stack ```bash sudo docker-compose rm -f -s shrine```                        
```bash
sudo docker-compose build shrine                                                                           
sudo docker-compose up -d                                                                                     
```
* Restorer les certificats ==> Dans le docker shrine ```bash./restore-cert.sh```                     
```bash
sudo docker-compose restart shrine                                                                        
```
*Vérifier que la connexion avec le hub est toujours fonctionnelle (requête depuis shrine doit renvoyer une erreur de mapping pour votre noeuds)

# Charger les donnée
## Métadonnées

A la racine du projet (hors des containers)

```bash
./setOsirisMetadataData.sh
```

## Données
** Les valeurs doivent respecter le format définis dans les le modèle OSIRIS ** [Voir le wiki](https://github.com/siric-osiris/OSIRIS/wiki)

 * Déposer les fichiers dans ./osirisDataLoader/data_to_load/
 ### Patient
 * Le fichier doit être nommé : OSIRIS_pivot_Patient.csv
 * Le séparateur doit être la virgule
 * Les colonnes doivent être nommées Patient_Id,Instance_Id,Patient_Gender,Patient_Ethnicity,Patient_BirthDate,Patient_DeathDate,Patient_ProviderCenterId,Patient_OriginCenterId,Patient_CauseOfDeath,Patient_LastNewsDate,Patient_LastNewsStatus

 ### TumorPathologyEvent
 * Le fichier doit être nommé : OSIRIS_pivot_TumorPathologyEvent
 * Le séparateur doit être la virgule
 * Les colonnes doivent être nommées : Patient_Id,Instance_Id,TumorPathologyEvent_ParentRef,TumorPathologyEvent_Type,TumorPathologyEvent_StartDate,TumorPathologyEvent_PerformanceStatus,TumorPathologyEvent_G8,TumorPathologyEvent_T,TumorPathologyEvent_N,TumorPathologyEvent_M,TumorPathologyEvent_TNMVersion,TumorPathologyEvent_TNMType,TumorPathologyEvent_HistologicalGradeType,TumorPathologyEvent_HistologicalGradeValue,TumorPathologyEvent_StadeType,TumorPathologyEvent_StadeValue,TumorPathologyEvent_DiagnosisDate,TumorPathologyEvent_TopographyCode,TumorPathologyEvent_MorphologyCode,TumorPathologyEvent_Laterality            

```bash
./loadOsirisData.sh
```
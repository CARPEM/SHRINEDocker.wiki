# Récupérer la branche de chargement des données depuis le 

A la racine du projet (hors des containers)
```bash
 fetch
 checkout dataloader
 pull
 ```
# Mettre à jour 

* Sauver les certificats ==> Dans le docker shrine 
```bash 
./backup-cert.sh
```                        
* Supprimer shrine de la stack ```sudo docker-compose rm -f -s shrine```                        
```bash
sudo docker-compose build shrine                                                                           
sudo docker-compose up -d                                                                                     
```
* Restorer les certificats ==> Dans le docker shrine 
```bash
./restore-cert.sh
```                     
```bash
sudo docker-compose restart shrine                                                                        
```
*Vérifier que la connexion avec le hub est toujours fonctionnelle (requête depuis shrine doit renvoyer une erreur de mapping pour votre noeuds)

# Charger les données
## Métadonnées

A la racine du projet (hors des containers)

```bash
./setOsirisMetadataData.sh
```

## Données
**Les valeurs doivent respecter le format définis dans le modèle OSIRIS** [Voir le wiki](https://github.com/siric-osiris/OSIRIS/wiki)

 * Déposer les fichiers dans ./osirisDataLoader/data_to_load/
 ### Patient
 * Le fichier doit être nommé : OSIRIS_pivot_Patient.csv
 * Le séparateur doit être la virgule
 * Les colonnes doivent être nommées Patient_Id,Instance_Id,Patient_Gender,Patient_Ethnicity,Patient_BirthDate,Patient_DeathDate,Patient_ProviderCenterId,Patient_OriginCenterId,Patient_CauseOfDeath,Patient_LastNewsDate,Patient_LastNewsStatus

 ### TumorPathologyEvent
 * Le fichier doit être nommé : OSIRIS_pivot_TumorPathologyEvent.csv
 * Le séparateur doit être la virgule
 * Les colonnes doivent être nommées : Patient_Id,Instance_Id,TumorPathologyEvent_Parent_Ref,TumorPathologyEvent_Type,TumorPathologyEvent_StartDate,TumorPathologyEvent_EndDate,TumorPathologyEvent_PerformanceStatus,TumorPathologyEvent_DiagnosisDate,TumorPathologyEvent_TopographyCode,TumorPathologyEvent_MorphologyCode,TumorPathologyEvent_G8,TumorPathologyEvent_HistologicalGradeType,TumorPathologyEvent_HistologicalGradeValue,TumorPathologyEvent_StadeType,TumorPathologyEvent_StadeValue,TumorPathologyEvent_Laterality

 ### Treatment
 * Le fichier doit être nommé : OSIRIS_pivot_Treatment.csv
 * Le séparateur doit être la virgule
 * Les colonnes doivent être nommées : Patient_Id,Instance_Id,TumorPathologyEvent_Ref,Treatment_StartDate,Treatment_EndDate,Treatment_Type,Treatment_ActivityCode,Treatment_SurgeryNature,Treatment_SurgeryResectionQuality,Treatment_ClinicalTrialContext,Treatment_ClinicalTrialName,Treatment_ClinicalTrialId,Treatment_LineNumber

 ### Drug
 * Le fichier doit être nommé : OSIRIS_pivot_Drug.csv
 * Le séparateur doit être la virgule
 * Les colonnes doivent être nommées : Patient_Id,Instance_Id,Treatment_Ref,Drug_Code,Drug_Name

```bash
./loadOsirisData.sh
```
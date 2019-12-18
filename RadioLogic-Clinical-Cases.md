The first clinical cases for the RadioLogic project were created in August 2015 with [Osirix](https://www.osirix-viewer.com/), the world famous medical images viewer.

OsiriX has been developed since 2003 by Dr. [Antoine Rosset](https://www.linkedin.com/in/rossetantoine/), a senior radiologist at the LaTour1 Hospital in Geneva, who has been assisted since 2005 by [Joris Heuberger](https://www.linkedin.com/in/jorisheuberger/), a mathematician and computer scientist who graduated from the University of Geneva.  

Antoine Rosset designed the software during a sabbatical year spent at the University of California at Los Angeles (UCLA). The application runs on Mac OSX and brought an Apple Design Award in June 2005 to its author. At UCLA, Antoine Rosset was welcomed by Professor [Osman Ratib](https://www.linkedin.com/in/osman-ratib-7433659a/), one of the pioneers of medical imaging. After several years in California, Osman Ratib returned to Geneva in 2005 where he is currently a professor at Geneva University Hospitals.

In 2008, Osman Ratib, together with Antoine Rosset and Joris Heuberger, created the [OsiriX Foundation](http://foundation.osirixfoundation.com) which aims to democratize digital imaging technologies for the entire medical community.

In February 2010, the initial developers of OsiriX created the company [Pixmeo](https://www.osirix-viewer.com) which sells the medical certifications of the software. Antoine Rosset is CEO and Joris Heuberger is CTO of the company.

Two groups of teaching files, **MSK** and **SPINE**, have been created at the start of the RadioLogic project by [Dr Guillaume Bierry](https://www.linkedin.com/in/guillaume-bierry-62bb9ab6/), professor of radiology at the CHU Strasbourg.

MSK stands for the [human musculoskeletal system](https://en.wikipedia.org/wiki/Human_musculoskeletal_system), 
also known as the locomotor system. 

SPINE stands for the [vertebral column](https://en.wikipedia.org/wiki/Vertebral_column), also called backbone, 
which is part of the [axial skeleton](https://en.wikipedia.org/wiki/Axial_skeleton).

## Nomenclature
The nomenclature for a clinical case is defined as follows:

`NAME_Px_Cy`

P stands for pathology, C stands for case. The first group MSK contains 5 cases with a same pathology, named MSK_P1_C1 to MSK_P1_C5. Here comes the list with the multiple choice questionnaires:

#### MSK_P1_C1
Case description: Douleur genou gauche, 20 ans (F)

Number of instances: 127  

* Métastase vertébrale
* `Ostéosarcome`
* Sarcome d'Ewing
* Ostéomyélite à pyogènes
* Chondrome sous périosté

#### MSK_P1_C2
Case description: Douleur genou droit, 25 ans (F)

Number of instances: 167  

* Ostéosarcome conventionnel
* `Ostéosarcome télangectasique`
* Sarcome d'Ewing   
* Ostéomyélite tuberculeuse
* Kyste anévrysmal

#### MSK_P1_C3  
Case description: Hanche gauche, 40 ans (M)

Number of instances: 254 

* Métastase vertébrale
* Lymphome
* `Dysplasie fibreuse`
* Chondrome
* Fracture de fatigue

#### MSK_P1_C4 
Case description: Douleur inflammatoire du genou droit, 17 ans (M)

Number of instances: 107 

* Granulome éosinophile
* Lymphome
* Arthrite septique
* `Chondroblastome`
* Tumeur à cellules géante

#### MSK_P1_C5
Case description: Bilan de gonologies mécaniques, 37 ans (F)

Number of instances: 94 

* Lymphome
* `Chondrome`    
* Infarctus osseux
* Métastase de carcinome mammaire
* Dysplasie fibreuse

The second group SPINE contains 3 cases with a different pathology, named SPINE_P1_C1 to SPINE_P3_C1.

#### SPINE_P1_C1
Case description: Douleur abdominale et lambadaire, 65 ans (M)

Number of instances: 131 

* Métastases vertébrales
* Spondylarthropathie inflammatoire
* Hernie intraspongieuse
* Myélome
* `Spondylodiscite à pyogènes`

#### SPINE_P2_C1</h4>
Case description: Douleur inflammatoire au niveau dorsal, 42 ans (M)

Number of instances: 118 

* Métastase vertébrale
* Spondylarthropathie inflammatoire
* `Ostéoblastome`
* Kyste anévrysmal
* Spondylodiscite tuberculeuse 

#### SPINE_P3-C1
Case description: Douleur inflammatoire dorsale et cervicale basse, 60 ans (M)

Number of instances: 186 

* Métastases vertébrales
* `Spondylarthropathie inflammatoire`
* Myélome
* Spondylodiscite multifocale à pyogènes
* Arthrose disco-vertébrale

## Sessions
The DICOM Teaching files are grouped into sessions. In our example the first session includes the five MSK cases and the second session includes the three SPINE cases. The membership of a clinical case to a specific session is defined with [Orthanc metadata](https://book.orthanc-server.com/faq/features.html) and can be changed anytime without changing the clinical case itself. 

Here is the related [metadata configuration file](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicArchive/config/radiologic-metadata.json):

```json   
{    
  "UserMetadata" : {    
    "RadioLogicSessions" : 4321   
  },   
  "UserContentType" : {      
    "RadioLogicAssessmentResults" : [4321, "application/json"]    
  }   
} 
```     

You are free to group the cases per session as you like. In our example you can mix MSK cases with SPINE cases.
You are also free to use your own nomenclature. There are absolutely no constraints to follow.

[Radiopaedia.org](https://radiopaedia.org/about?lang=us) proposes the following classification for clinical cases with medical images (in alphabetical order): 

1. Breast
1. Cardiac
2. Central Nervous System
3. Chest
4. Gastrointestinal
5. Gynaecology
6. Haematology
7. Head & Neck
8. Hepatobiliary
9. Interventional
10. Musculoskeletal
11. Obstetrics
12. Paediatrics
13. Spine
14. Urogenital
15. Vascular

In the next chapter we will explore how to use RadioLogic for [teaching files not related to 
health](https://github.com/mbarnig/RadioLogic/wiki/Quizzes-not-related-to-health).

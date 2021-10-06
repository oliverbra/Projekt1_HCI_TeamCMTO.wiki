Dieser Abschnitt befasst sich mit der Architektur der „Grow-Up“ Applikation. Zunächst erfolgt eine Beschreibung der API. Dabei wird die API veranschaulicht und im Kontext unseres Projektes erörtert. Unsere API beinhaltet den gesamten CRUD Kontext (Create, Read, Update und Delete) und dient somit als Schnittstelle zu unserem Frontend. Die API umfasst sieben Java Klassen. Hierbei repräsentiert jede Klasse einen Fachlichen Kontext.

# USER API Spezifikation

## GET

### Einen speziellen User erhalten  
``` 
GET:[Server URL]:[Server PORT]/user/{id}  
```  
* Request: *Integer  Id*  
* Response: *User*

### Alle User erhalten  
``` 
GET:[Server URL]:[Server PORT]/users  
```  
* Request: *-*  
* Response: *Liste von User*

## POST
### Einen User anlegen  
``` 
POST:[Server URL]:[Server PORT]/users  
```  
* Request: *-*  
* Response: *User*

## PUT
### Einen speziellen User modifizieren  
``` 
PUT:[Server URL]:[Server PORT]/users  
```  
* Request: *-*  
* Response: *User*

## DELETE
### Einen speziellen User Löschen
``` 
DELETE:[Server URL]:[Server PORT]/users/{id} 
```  
* Request: *Integer id*  
* Response: *-*


# REVIEW API Spezifikation

## GET

### Einen spezielle Review erhalten  
``` 
GET:[Server URL]:[Server PORT]/reviews/{id}  
```  
* Request: *Integer  Id*  
* Response: *Review*

### Alle Reviewes erhalten  
``` 
GET:[Server URL]:[Server PORT]/reviews
```  
* Request: *-*  
* Response: *Liste von Review*

### Alle Reviewes anhand der Growspace Id erhalten
``` 
GET:[Server URL]:[Server PORT]/growspaces/{growspaceId}/reviews
```  
* Request: *GrowSpace Id*  
* Response: *Liste von Review*

### Alle Reviewes anhand der User Id erhalten
``` 
GET:[Server URL]:[Server PORT]/users/{userId}/reviews
```  
* Request: *Integer Id*  
* Response: *Liste von Review*

## POST
### Eine Review anlegen  
``` 
POST:[Server URL]:[Server PORT]/reviews  
```  
* Request: *-*  
* Response: *Review*

## PUT
### Eine spezielle Review modifizieren  
``` 
PUT:[Server URL]:[Server PORT]/reviews
```  
* Request: *-*  
* Response: *Review*

## DELETE
### Eine spezielle review Löschen
``` 
DELETE:[Server URL]:[Server PORT]/reviews/{id} 
```  
* Request: *Integer id*  
* Response: *-*

# Plants API Spezifikation

## GET

### Eine spezielle Plants erhalten  
``` 
GET:[Server URL]:[Server PORT]/plants/{id}  
```  
* Request: *Integer Id*  
* Response: *Plants*

### Alle Plants erhalten  
``` 
GET:[Server URL]:[Server PORT]/plants  
```  
* Request: *-*  
* Response: *Liste von Plants*

## POST
### Eine Plants anlegen  
``` 
POST:[Server URL]:[Server PORT]/plants  
```  
* Request: *-*  
* Response: *Plants*

## PUT
### Eine spezielle Plants modifizieren  
``` 
PUT:[Server URL]:[Server PORT]/plants  
```  
* Request: *-*  
* Response: *Plants*

## DELETE
### Eine spezielle Plants Löschen
``` 
DELETE:[Server URL]:[Server PORT]/plants/{id} 
```  
* Request: *Integer Id*  
* Response: *-*

# Level API Spezifikation

## GET

### Eine spezielles Level erhalten  
``` 
GET:[Server URL]:[Server PORT]/levels/{id}  
```  
* Request: *Integer Id*  
* Response: *Level*

### Alle Level erhalten  
``` 
GET:[Server URL]:[Server PORT]/levels  
```  
* Request: *-*  
* Response: *Liste von Level*

## POST
### Ein Level anlegen  
``` 
POST:[Server URL]:[Server PORT]/Level  
```  
* Request: *-*  
* Response: *Level*

## PUT
### Ein spezielles Level modifizieren  
``` 
PUT:[Server URL]:[Server PORT]/Levels  
```  
* Request: *-*  
* Response: *Level*

## DELETE
### Ein spezielles Level Löschen
``` 
DELETE:[Server URL]:[Server PORT]/Level/{id} 
```  
* Request: *Integer id*  
* Response: *-*

# GrowSpace API Spezifikation

## GET

### Eine spezielles GrowSpace erhalten  
``` 
GET:[Server URL]:[Server PORT]/GrowSpaces /{id}  
```  
* Request: *Integer Id*  
* Response: *GrowSpace *

### Alle GrowSpace erhalten  
``` 
GET:[Server URL]:[Server PORT]/GrowSpaces 
```  
* Request: *-*  
* Response: *Liste von GrowSpace *

### Zufälliges GrowSpace erhalten  
``` 
GET:[Server URL]:[Server PORT]/growspaces/random/{id} 
```  
* Request: *Integer Id*  
* Response: *GrowSpace *

## POST
### Ein GrowSpace anlegen  
``` 
POST:[Server URL]:[Server PORT]/GrowSpaces 
```  
* Request: *-*  
* Response: *GrowSpace *

## PUT
### Ein spezielles GrowSpace modifizieren  
``` 
PUT:[Server URL]:[Server PORT]/GrowSpaces 
```  
* Request: *-*  
* Response: *GrowSpace *

## DELETE
### Ein spezielles GrowSpace Löschen
``` 
DELETE:[Server URL]:[Server PORT]/GrowSpaces/{id} 
```  
* Request: *Integer id*  
* Response: *-*


# FileUpload API Spezifikation

## POST
### Ein File Hochladen  
``` 
POST:[Server URL]:[Server PORT]/uploadFile
```  
* Request: *-*  
* Response: *File*

### Mehrere File Hochladen  
``` 
POST:[Server URL]:[Server PORT]/uploadMultipleFiles
```  
* Request: *-*  
* Response: *File*

## FileDownloadAPI Spezifikation

## GET

### Eine spezielles File herunterladen  
``` 
GET:[Server URL]:[Server PORT]/FileDownload{id}  
```  
* Request: *Integer Id*  
* Response: *File*

![Architektur](img/architektur.png)

### [REST Kommunikation](https://github.com/oliverbra/Projekt1_HCI_TeamCMTO/wiki/REST-Kommunikation)
### [ER-Diagramm](https://github.com/oliverbra/Projekt1_HCI_TeamCMTO/wiki/ER-Diagramm)
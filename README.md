# 🛗 PLC-Based Elevator Control & Monitoring System

Acest proiect reprezintă dezvoltarea unui sistem automatizat de control și monitorizare a unui lift, utilizând **CODESYS**, **OPC UA**, **Python** și **Microsoft SQL Server**.

Sistemul urmărește simularea funcționării unui lift cu 10 etaje, prin implementarea logicii de control la nivel PLC și integrarea acesteia cu un serviciu de achiziție a datelor și o aplicație web de monitorizare.

Arhitectura permite colectarea informațiilor despre starea liftului, comenzile înregistrate, deplasările efectuate și alarmele generate, oferind o imagine centralizată asupra funcționării sistemului.

Proiectul este în dezvoltare și face parte dintr-o lucrare universitară de licență.

---

## 🚀 Funcționalități Principale

* **Control automatizat prin PLC:** Implementarea logicii de funcționare a liftului în CODESYS, utilizând limbajele Structured Text (ST), Sequential Function Chart (SFC) și Ladder Diagram (LD).
* **Interfață HMI:** Vizualizarea stării sistemului, a alarmelor și a informațiilor operaționale prin intermediul CODESYS Visualization.
* **Comunicație OPC UA:** Schimbul de date dintre PLC și aplicația externă prin intermediul unui server OPC UA.
* **Achiziție asincronă de date:** Un client Python bazat pe biblioteca `asyncua` citește variabilele runtime și se abonează la evenimentele de alarmă.
* **Monitorizarea deplasărilor:** Colectarea informațiilor despre cursele liftului, etajele de plecare și destinație și comenzile înregistrate.
* **Gestionarea alarmelor:** Detectarea și înregistrarea evenimentelor precum suprasarcina, problemele ușilor și alte condiții anormale.
* **Persistența datelor:** Integrarea cu Microsoft SQL Server pentru stocarea stării liftului, istoricului deplasărilor, comenzilor și alarmelor.
* **Monitorizare web:** O aplicație web permite vizualizarea datelor operaționale și consultarea istoricului sistemului.
* **Modelare CAD 3D:** Proiectarea unui model tridimensional al prototipului în Autodesk Fusion 360, cu pregătirea componentelor mecanice pentru imprimare 3D și asamblare fizică.

---

## ⚙️ Arhitectura Sistemului

Sistemul este organizat în mai multe componente independente, care comunică pentru a asigura controlul, achiziția și monitorizarea datelor.

### 1. PLC Control Layer – CODESYS

Logica de control este implementată în CODESYS, folosind limbajele IEC 61131-3:

* **Structured Text (ST):** Implementarea logicii de control și a operațiilor de procesare.
* **Sequential Function Chart (SFC):** Organizarea secvențelor de funcționare ale liftului.
* **Ladder Diagram (LD):** Implementarea logicii de comandă prin diagrame Ladder.
* **CODESYS Visualization:** Interfața HMI pentru afișarea stării liftului, a alarmelor și a informațiilor operaționale.

PLC-ul gestionează logica de funcționare și expune variabilele relevante prin intermediul serverului OPC UA.

### 2. OPC UA Communication & Data Acquisition

Pentru comunicarea cu PLC-ul a fost dezvoltat un client OPC UA în Python, folosind biblioteca `asyncua`.

Serviciul de achiziție funcționează asincron și realizează:

* Conectarea la serverul OPC UA configurat în CODESYS.
* Citirea periodică a variabilelor runtime.
* Monitorizarea stării liftului, inclusiv etajul curent, direcția de deplasare, starea ușilor și greutatea.
* Colectarea informațiilor despre comenzile și deplasările înregistrate.
* Abonarea la evenimentele OPC UA pentru detectarea alarmelor.

Evenimentele sunt procesate separat, astfel încât starea alarmelor să poată fi urmărită și înregistrată în baza de date.

### 3. Database Layer – Microsoft SQL Server

Datele colectate sunt stocate într-o bază de date relațională Microsoft SQL Server.

Structura bazei de date include următoarele entități principale:

| Tabel | Rol |
| :--- | :--- |
| `Elevator` | Starea curentă și informațiile operaționale ale liftului. |
| `Calls` | Înregistrarea comenzilor de deplasare. |
| `CallsQueue` | Gestionarea comenzilor aflate în coadă. |
| `Trips` | Istoricul deplasărilor efectuate de lift. |
| `AlarmHistory` | Istoricul alarmelor și al evenimentelor asociate. |

Serviciile Python gestionează operațiile de citire și actualizare a datelor, menținând informațiile din baza de date sincronizate cu starea sistemului.

### 4. Web Monitoring Application

Aplicația web oferă o interfață centralizată pentru monitorizarea sistemului.

Printre informațiile urmărite se numără:

* Starea curentă a liftului și etajul la care se află.
* Direcția de deplasare și starea ușilor.
* Comenzile aflate în coadă.
* Istoricul deplasărilor.
* Alarmele active și istoricul evenimentelor.

Această componentă permite separarea procesului de control de cel de monitorizare și analiză a datelor.

---

## 🧩 Modelarea 3D a Prototipului

Modelul mecanic al liftului este proiectat în **Autodesk Fusion 360**, având în vedere realizarea unui prototip fizic de dimensiuni reduse.

Modelarea urmărește:

* Proiectarea cabinei și a structurii de susținere.
* Definirea componentelor mecanice și a sistemului de deplasare.
* Organizarea ansamblului în componente separate.
* Pregătirea pieselor pentru imprimare 3D și asamblare.

Modelul CAD reprezintă baza pentru dezvoltarea ulterioară a prototipului fizic.

---

## 🛠️ Tehnologii și Instrumente

| Componentă | Tehnologii |
| :--- | :--- |
| PLC Programming | CODESYS, IEC 61131-3 |
| PLC Languages | Structured Text, SFC, Ladder Diagram |
| HMI | CODESYS Visualization |
| Industrial Communication | OPC UA |
| Data Acquisition | Python, `asyncua`, `asyncio` |
| Database | Microsoft SQL Server, SQL |
| Database Connectivity | `pyodbc` |
| Web Monitoring | React, TypeScript |
| 3D CAD Design | Autodesk Fusion 360 |

---

## ▶️ Configurare și Utilizare

Proiectul utilizează mai multe componente software independente, care trebuie configurate înainte de executarea sistemului integrat.

### Cerințe preliminare

* CODESYS Development System.
* Python 3.x.
* Microsoft SQL Server.
* Driver ODBC compatibil cu SQL Server.
* Node.js și npm pentru aplicația web.

### Pași generali de configurare

1. Deschide proiectul PLC în CODESYS și verifică configurația aplicației.
2. Configurează și pornește serverul OPC UA.
3. Creează baza de date în Microsoft SQL Server utilizând scripturile SQL furnizate.
4. Configurează conexiunea Python către instanța locală SQL Server.
5. Instalează dependențele Python necesare.
6. Pornește serviciul de achiziție a datelor.
7. Configurează și pornește aplicația web de monitorizare.

**Notă:** Proiectul este încă în dezvoltare. Configurațiile locale, dependențele și pașii de instalare vor fi complet documentați într-o versiune ulterioară.

---

## 🎯 Obiective și Direcții de Dezvoltare

Prin realizarea acestui proiect sunt urmărite:

* Implementarea unei logici de control pentru un sistem automatizat utilizând un PLC.
* Aplicarea limbajelor IEC 61131-3 în dezvoltarea aplicațiilor industriale.
* Integrarea comunicației OPC UA între un sistem de control și aplicații externe.
* Dezvoltarea unui serviciu asincron de achiziție și procesare a datelor.
* Proiectarea și utilizarea unei baze de date pentru stocarea informațiilor operaționale.
* Dezvoltarea unei aplicații web pentru monitorizarea sistemului.
* Proiectarea și realizarea unui prototip mecanic prin modelare CAD și imprimare 3D.

Proiectul urmărește integrarea conceptelor de automatizare industrială, comunicație între sisteme, achiziție de date și monitorizare într-o singură arhitectură.

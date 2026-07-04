

<!-- <style>
 p,li {
    font-size: 12pt;
  }
</style>  -->

<!-- <style>
 pre {
    font-size: 8pt;
  }
</style>  -->


---


**Temat:** System obslugi dla apteki

**Autorzy:** Oleksandr Barabash, Volodymyr Karaniuk

--- 

# 1.  Zakres i krótki opis systemu

Celem projektu jest zaprojektowanie i implementacja relacyjnej bazy danych wspierającej działanie apteki. System ma na celu usprawnienie zarządzania lekami, obsługę pacjentów i recept, rejestrowanie sprzedaży oraz kontrolę stanów magazynowych.
 
System obejmuje następujące obszary funkcjonalne:
 
- Zarządzanie katalogiem leków i produktów aptecznych (leki na receptę, OTC, suplementy diety, wyroby medyczne).
- Obsługa pacjentów – rejestracja danych osobowych, historia zakupów i realizowanych recept.
- Obsługa recept – rejestrowanie recept papierowych i elektronicznych (e-Recepta), weryfikacja ważności.
- Ewidencja pracowników apteki (farmaceuci, technicy farmaceutyczni).
- Kontrola stanów magazynowych, śledzenie dat ważności, generowanie alertów niskich stanów.
- Rejestrowanie transakcji sprzedaży.
Baza danych będzie stanowiła podstawę dla systemu informatycznego apteki, zapewniając integralność danych, bezpieczeństwo transakcji.

# 2.	Wymagania i funkcje systemu

### 2.1 Historyjki użytkownika

- Jako farmaceuta chcę wyszukać lek po nazwie lub kodzie EAN, aby szybko sprawdzić jego dostępność i cenę. Wynik wyszukiwania zwracany w czasie < 1 s; widoczna ilość na stanie i cena.
- Jako farmaceuta chcę zarejestrować receptę pacjenta (papierową lub e-Receptę) i wydać przepisane leki, aby zapewnić prawidłową obsługę recepty. System weryfikuje ważność recepty i blokuje realizację przeterminowanej.
- Jako farmaceuta chcę zarejestrować sprzedaż leku OTC bez recepty, aby udokumentować transakcję i zaktualizować stan magazynowy. Stan magazynowy zmniejsza się natychmiast po zatwierdzeniu sprzedaży.
- Jako farmaceuta chcę sprawdzić listę leków z kończącą się datą ważności (< 30 dni), aby wycofać je ze sprzedaży. Lista generowana na żądanie; możliwość oznaczenia partii jako wycofanej.
- Jako kierownik apteki chcę generować raport sprzedaży za wybrany okres, aby analizować przychody i popularność produktów. Raport zawiera sumę przychodów, liczbę transakcji i top 10 leków

### 2.2 Wymagania funkcjonalne

**WF-01 – Zarządzanie katalogiem leków**  
System musi umożliwiać dodawanie, edycję i usuwanie leków. Każdy lek posiada: nazwę międzynarodową, nazwę handlową, kod EAN, formę farmaceutyczną, dawkę, kategorię (Rx/OTC), cenę, dostępność na receptę.

**WF-02 – Rejestracja i obsługa recept**  
System musi obsługiwać recepty papierowe i e-Recepty. Każda recepta powiązana jest z pacjentem, lekarzem wystawiającym, datą wystawienia i datą ważności.

**WF-03 – Obsługa sprzedaży i transakcji**  
System rejestruje każdą sprzedaż wraz z datą, pracownikiem obsługującym, listą sprzedanych produktów, ilościami i cenami. Automatycznie aktualizuje stan magazynowy.

**WF-04 – Zarządzanie magazynem**  
System śledzi stany magazynowe według partii (numer partii, data ważności). Generuje alerty niskich stanów.

**WF-05 – Zarządzanie pracownikami**  
System rejestruje dane pracowników apteki (imię, nazwisko, stanowisko, uprawnienia, nr prawa wykonywania zawodu).

**WF-06 – Raportowanie**  
System generuje raporty: sprzedaży, stanów magazynowych, leków z kończącą się datą ważności, realizowanych recept.

### 2.3 Wymagania niefunkcjonalne

- **Wydajność:** zapytania do bazy danych zwracają wyniki w czasie < 2 sekund dla typowych operacji.
- **Bezpieczeństwo:** dostęp do danych pacjentów tylko dla uprawnionych pracowników (RODO). Hasła przechowywane w postaci zaszyfrowanej.
- **Integralność danych:** zastosowanie kluczy głównych, obcych, ograniczeń CHECK i transakcji ACID.
- **Skalowalność:** baza danych powinna obsłużyć co najmniej 100 000 rekordów leków i 500 000 transakcji.
- **Dostępność:** system dostępny 24/7 z przerwą techniczną max. 2 h/miesiąc.
- **Audytowalność:** wszystkie operacje na danych wrażliwych logowane z datą, godziną i identyfikatorem użytkownika.

# 3.	Projekt bazy danych

## Database Schema

Poniższy diagram przedstawia schemat relacyjnej bazy danych systemu apteki. Baza składa się z 10 tabel obejmujących: katalog leków, dane pacjentów i lekarzy, obsługę recept, zarządzanie pracownikami, stany magazynowe oraz rejestrację sprzedaży.

```mermaid
erDiagram
  STOCK_BATCHES {
    int BatchID PK
    int MedicationID FK
    string BatchNumber
    date ExpiryDate
    int CurrentStock
    int InitialStock
  }
 
  MEDICATIONS {
    int MedicationID PK
    string InternationalName
    string TradeName
    string EANCode
    string PharmaceuticalForm
    string Dosage
    decimal RetailPrice
    bit PrescriptionRequired
    int CategoryID FK
    int MinimumStockLevel
  }
 
  PRESCRIPTION_ITEMS {
    int ItemID PK
    int PrescriptionID FK
    int MedicationID FK
    int Quantity
    string DosageInstructions
  }
 
  MEDICATION_CATEGORIES {
    int CategoryID PK
    string Name
    string Description
  }

  EMPLOYEES {
    int EmployeeID PK
    string FirstName
    string LastName
    string Position
    string LicenseNumber
    string Phone
    string Email
    string PasswordHash
  }
 
  PRESCRIPTIONS {
    int PrescriptionID PK
    string PrescriptionNumber
    string PrescriptionType
    date IssueDate
    date ExpiryDate
    string Status
    int PatientID FK
    int DoctorID FK
    int EmployeeID FK
  }
 
  TRANSACTIONS {
    int TransactionID PK
    datetime TransactionDate
    string PaymentMethod
    int PatientID FK
    int EmployeeID FK
  }
 
  PATIENTS {
    int PatientID PK
    string FirstName
    string LastName
    date DateOfBirth
    string NationalID
    string Phone
    string Email
    string Address
  }
 
  DOCTORS {
    int DoctorID PK
    string FirstName
    string LastName
    string Specialization
    string LicenseNumber
    string Phone
  }
 
  TRANSACTION_ITEMS {
    int ItemID PK
    int TransactionID FK
    int BatchID FK
    int PrescriptionItemID FK
    int Quantity
    decimal UnitPrice
    decimal Discount
  }
 
  EMPLOYEES ||--o{ PRESCRIPTIONS : ""
  EMPLOYEES ||--o{ TRANSACTIONS : ""
  PRESCRIPTIONS }o--|| PATIENTS : ""
  PRESCRIPTIONS }o--|| DOCTORS : ""
  PRESCRIPTIONS ||--o{ PRESCRIPTION_ITEMS : ""
  PRESCRIPTION_ITEMS }o--|| MEDICATIONS : ""
  PRESCRIPTION_ITEMS ||--o{ TRANSACTION_ITEMS : ""
  TRANSACTIONS }o--o| PATIENTS : ""
  TRANSACTIONS ||--o{ TRANSACTION_ITEMS : ""
  TRANSACTION_ITEMS }o--|| STOCK_BATCHES : ""
  STOCK_BATCHES }o--|| MEDICATIONS : ""
  MEDICATIONS }o--|| MEDICATION_CATEGORIES : ""
```

## Opis poszczególnych tabel

---

### Nazwa tabeli: `MEDICATION_CATEGORIES`

Opis: Słownik kategorii leków (np. antybiotyki, leki przeciwbólowe, suplementy). Umożliwia grupowanie produktów w katalogu.

| Nazwa atrybutu | Typ          | Opis/Uwagi                               |
|----------------|--------------|------------------------------------------|
| CategoryID     | INT          | Klucz główny, auto-increment             |
| Name           | VARCHAR(100) | Nazwa kategorii (unikalna, NOT NULL)     |
| Description    | TEXT         | Opcjonalny opis kategorii                |

```sql
CREATE TABLE MEDICATION_CATEGORIES (
    CategoryID INT IDENTITY(1,1) PRIMARY KEY,
    Name VARCHAR(100) NOT NULL UNIQUE,
    Description TEXT
);
```

---

### Nazwa tabeli: `MEDICATIONS`

Opis: Centralny katalog leków i produktów aptecznych. Przechowuje dane identyfikacyjne, farmaceutyczne i handlowe każdego produktu.

| Nazwa atrybutu | Typ          | Opis/Uwagi                                                        |
|----------------------|---------------|------------------------------------------------------------|
| MedicationID         | INT           | Klucz główny, auto-increment                               |
| InternationalName    | VARCHAR(200)  | Międzynarodowa nazwa niezastrzeżona (INN), NOT NUL         |
| TradeName            | VARCHAR(200)  | Nazwa handlowa preparatu, NOT NULL                         |
| EANCode              | VARCHAR(13)   | Kod kreskowy EAN-13, unikalny                              |
| PharmaceuticalForm   | VARCHAR(100)  | Np. tabletki, kapsułki, syrop, maść                        |
| Dosage               | VARCHAR(50)   | Stężenie/dawka np. 500mg, 10mg/5ml                         |
| RetailPrice          | DECIMAL(10,2) | Cena sprzedaży detalicznej, NOT NULL                       |
| PrescriptionRequired | BOOLEAN       | Flaga: czy wymagana recepta, NOT NULL                      |
| CategoryID           | INT           | FK → MEDICATION_CATEGORIES(CategoryID)                     |
| MinimumStockLevel    | INT           | Próg minimalny – po jego przekroczeniu generowany alert    |

```sql
CREATE TABLE MEDICATIONS (
    MedicationID INT IDENTITY(1,1) PRIMARY KEY,
    InternationalName VARCHAR(200) NOT NULL,
    TradeName VARCHAR(200) NOT NULL,
    EANCode VARCHAR(13) UNIQUE,
    PharmaceuticalForm VARCHAR(100),
    Dosage VARCHAR(50),
    RetailPrice DECIMAL(10,2) NOT NULL,
    PrescriptionRequired BIT NOT NULL,
    CategoryID INT,
    MinimumStockLevel INT,

    FOREIGN KEY (CategoryID) REFERENCES MEDICATION_CATEGORIES(CategoryID)
);
```

---

### Nazwa tabeli: `PATIENTS`

Opis: Dane osobowe pacjentów apteki. Powiązane z receptami i transakcjami sprzedaży. Objęte ochroną RODO.

| Nazwa atrybutu | Typ          | Opis/Uwagi                                 |
|----------------|--------------|--------------------------------------------|
| PatientID      | INT          | Klucz główny, auto-increment               |
| FirstName      | VARCHAR(100) | Imię pacjenta, NOT NULL                    |
| LastName       | VARCHAR(100) | Nazwisko pacjenta, NOT NULL                |
| DateOfBirth    | DATE         | Data urodzenia                             |
| NationalID     | CHAR(11)     | Numer PESEL (unikalny, zaszyfrowany)       |
| Phone          | VARCHAR(20)  | Numer telefonu kontaktowego                |
| Email          | VARCHAR(150) | Adres e-mail                               |
| Address        | VARCHAR(300) | Adres zamieszkania                         |

```sql
CREATE TABLE PATIENTS (
    PatientID INT IDENTITY(1,1) PRIMARY KEY,
    FirstName VARCHAR(100) NOT NULL,
    LastName VARCHAR(100) NOT NULL,
    DateOfBirth DATE,
    NationalID CHAR(11) UNIQUE,
    Phone VARCHAR(20),
    Email VARCHAR(150),
    Address VARCHAR(300)
);
```

---

### Nazwa tabeli: `DOCTORS`

Opis: Dane lekarzy wystawiających recepty. Potrzebne do weryfikacji i ewidencji recept.

| Nazwa atrybutu | Typ          | Opis/Uwagi                                              |
|----------------|--------------|---------------------------------------------------------|
| DoctorID       | INT          | Klucz główny, auto-increment                            |
| FirstName      | VARCHAR(100) | Imię lekarza, NOT NULL                                  |
| LastName       | VARCHAR(100) | Nazwisko lekarza, NOT NULL                              |
| Specialization | VARCHAR(150) | Specjalizacja medyczna                                  |
| LicenseNumber  | VARCHAR(20)  | Numer prawa wykonywania zawodu (unikalny, NOT NULL)     |
| Phone          | VARCHAR(20)  | Kontakt do lekarza                                      |

```sql
CREATE TABLE DOCTORS (
    DoctorID INT IDENTITY(1,1) PRIMARY KEY,
    FirstName VARCHAR(100) NOT NULL,
    LastName VARCHAR(100) NOT NULL,
    Specialization VARCHAR(150),
    LicenseNumber VARCHAR(20) NOT NULL UNIQUE,
    Phone VARCHAR(20)
);
```

---

### Nazwa tabeli: `EMPLOYEES`

Opis: Dane pracowników apteki (farmaceuci, technicy, kierownicy). Zawiera dane uwierzytelniające do systemu.

| Nazwa atrybutu | Typ          | Opis/Uwagi                                                   |
|----------------|--------------|--------------------------------------------------------------|
| EmployeeID     | INT          | Klucz główny, auto-increment                                 |
| FirstName      | VARCHAR(100) | Imię pracownika, NOT NULL                                    |
| LastName       | VARCHAR(100) | Nazwisko pracownika, NOT NULL                                |
| Position       | VARCHAR(100) | Np. farmaceuta, technik farmaceutyczny, kierownik            |
| LicenseNumber  | VARCHAR(20)  | Numer uprawnień zawodowych                                   |
| Phone          | VARCHAR(20)  | Telefon służbowy                                             |
| Email          | VARCHAR(150) | Email służbowy, unikalny                                     |
| PasswordHash   | VARCHAR(255) | hasła, NOT NULL                                              |

```sql
CREATE TABLE EMPLOYEES (
    EmployeeID INT IDENTITY(1,1) PRIMARY KEY,
    FirstName VARCHAR(100) NOT NULL,
    LastName VARCHAR(100) NOT NULL,
    Position VARCHAR(100),
    LicenseNumber VARCHAR(20),
    Phone VARCHAR(20),
    Email VARCHAR(150) UNIQUE,
    PasswordHash VARCHAR(255) NOT NULL
);
```

---

### Nazwa tabeli: `PRESCRIPTIONS`

Opis: Recepty papierowe i e-Recepty zarejestrowane w systemie. Zawiera dane identyfikacyjne, daty ważności i status realizacji.
| Nazwa atrybutu | Typ          | Opis/Uwagi                                                                          |
|--------------------|-------------|----------------------------------------------------------------------------------|
| PrescriptionID     | INT         | Klucz główny, auto-increment                                                     |
| PrescriptionNumber | VARCHAR(50) | Numer recepty (unikalny, NOT NULL)                                               |
| PrescriptionType   | VARCHAR(20) | Typ: `papierowa` lub `e-Recepta`, CHECK, NOT NULL                                |
| IssueDate          | DATE        | Data wystawienia recepty, NOT NULL                                               |
| ExpiryDate         | DATE        | Data ważności recepty, NOT NULL                                                  |
| Status             | VARCHAR(20) | Status: `oczekująca` / `zrealizowana` / `anulowana` / `przeterminowana`          |
| PatientID          | INT         | FK → PATIENTS(PatientID), NOT NULL                                               |
| DoctorID           | INT         | FK → DOCTORS(DoctorID), NOT NULL                                                 |
| EmployeeID         | INT         | FK → EMPLOYEES(EmployeeID) – epracownik realizujący receptę                      |

```sql
CREATE TABLE PRESCRIPTIONS (
    PrescriptionID INT IDENTITY(1,1) PRIMARY KEY,
    PrescriptionNumber VARCHAR(50) NOT NULL UNIQUE,
    PrescriptionType VARCHAR(20) NOT NULL CHECK (PrescriptionType IN ('papierowa', 'e-Recepta')),
    IssueDate DATE NOT NULL,
    ExpiryDate DATE NOT NULL,
    Status VARCHAR(20) CHECK (Status IN ('oczekująca', 'zrealizowana', 'anulowana', 'przeterminowana')),
    PatientID INT NOT NULL,
    DoctorID INT NOT NULL,
    EmployeeID INT,

    FOREIGN KEY (PatientID) REFERENCES PATIENTS(PatientID),
    FOREIGN KEY (DoctorID) REFERENCES DOCTORS(DoctorID),
    FOREIGN KEY (EmployeeID) REFERENCES EMPLOYEES(EmployeeID)
);
```

---

### Nazwa tabeli: `PRESCRIPTION_ITEMS`

Opis: Pozycje leków na recepcie. Każda recepta może zawierać wiele leków (relacja recepta–lek).

| Nazwa atrybutu | Typ          | Opis/Uwagi                                                   |
|---------------------|--------------|---------------------------------------------------------|
| ItemID              | INT          | Klucz główny, auto-increment                            |
| PrescriptionID      | INT          | FK → PRESCRIPTIONS(PrescriptionID), NOT NULL            |
| MedicationID        | INT          | FK → MEDICATIONS(MedicationID), NOT NULL                |
| Quantity            | INT          | Przepisana ilość, CHECK > 0                             |
| DosageInstructions  | VARCHAR(200) | Instrukcja dawkowania (np. 1 tabl. 3x dziennie)         |

```sql
CREATE TABLE PRESCRIPTION_ITEMS (
    ItemID INT IDENTITY(1,1) PRIMARY KEY,
    PrescriptionID INT NOT NULL,
    MedicationID INT NOT NULL,
    Quantity INT CHECK (Quantity > 0),
    DosageInstructions VARCHAR(200),

    FOREIGN KEY (PrescriptionID) REFERENCES PRESCRIPTIONS(PrescriptionID),
    FOREIGN KEY (MedicationID) REFERENCES MEDICATIONS(MedicationID)
);
```

---

### Nazwa tabeli: `STOCK_BATCHES`

Opis: Stany magazynowe według partii. Każda dostawa tworzy nową partię z numerem, datą ważności i aktualnym stanem. Generuje alerty niskiego stanu.

| Nazwa atrybutu | Typ          | Opis/Uwagi                                                         |
|-------------------|-------------|------------------------------------------------------------------|
| BatchID           | INT         | Klucz główny, auto-increment                                     |
| MedicationID      | INT         | FK → MEDICATIONS(MedicationID), NOT NULL                         |
| BatchNumber       | VARCHAR(50) | Numer partii producenta, NOT NULL                                |
| ExpiryDate        | DATE        | Data ważności partii, NOT NULL                                   |
| CurrentStock      | INT         | Bieżący stan magazynowy, CHECK >= 0                              |
| InitialStock      | INT         | Stan na początku (przy przyjęciu dostawy)                        |

```sql
CREATE TABLE STOCK_BATCHES (
    BatchID INT IDENTITY(1,1) PRIMARY KEY,
    MedicationID INT NOT NULL,
    BatchNumber VARCHAR(50) NOT NULL,
    ExpiryDate DATE NOT NULL,
    CurrentStock INT CHECK (CurrentStock >= 0),
    InitialStock INT,

    FOREIGN KEY (MedicationID) REFERENCES MEDICATIONS(MedicationID)
);
```

---

### Nazwa tabeli: `TRANSACTIONS`

Opis: Nagłówek każdej transakcji sprzedaży (paragon/faktura). Rejestruje datę, pracownika, pacjenta i łączną kwotę.

| Nazwa atrybutu | Typ          | Opis/Uwagi                                                                     |
|-----------------|---------------|------------------------------------------------------------------------------|
| TransactionID   | INT           | Klucz główny, auto-increment                                                 |
| TransactionDate | DATETIME      | Data i godzina transakcji, NOT NULL, DEFAULT NOW()                           |
| PaymentMethod   | VARCHAR(20)   | Np. gotówka, karta, BLIK                                                     |
| PatientID       | INT           | FK → PATIENTS(PatientID) – opcjonalne (sprzedaż anonimowa)                   |
| EmployeeID      | INT           | FK → EMPLOYEES(EmployeeID), NOT NULL                                         |

```sql
CREATE TABLE TRANSACTIONS (
    TransactionID INT IDENTITY(1,1) PRIMARY KEY,
    TransactionDate DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PaymentMethod VARCHAR(20),
    PatientID INT,
    EmployeeID INT NOT NULL,

    FOREIGN KEY (PatientID) REFERENCES PATIENTS(PatientID),
    FOREIGN KEY (EmployeeID) REFERENCES EMPLOYEES(EmployeeID)
);
```

---

### Nazwa tabeli: `TRANSACTION_ITEMS`

Opis: Szczegóły sprzedanych produktów w danej transakcji. Powiązane z konkretnymi partiami magazynowymi, co umożliwia śledzenie dat ważności.

| Nazwa atrybutu | Typ          | Opis/Uwagi                                                |
|--------------------|---------------|------------------------------------------------------|
| ItemID             | INT           | Klucz główny, auto-increment                         |
| TransactionID      | INT           | FK → TRANSACTIONS(TransactionID), NOT NULL           |
| BatchID            | INT           | FK → STOCK_BATCHES(BatchID), NOT NULL                |
| PrescriptionItemID | INT           | FK → PRESCRIPTION_ITEMS(ItemID)                      |
| Quantity           | INT           | Sprzedana ilość, CHECK > 0                           |
| UnitPrice          | DECIMAL(10,2) | Cena w momencie sprzedaży, NOT NULL                  |
| Discount           | DECIMAL(5,2)  | Rabat procentowy, DEFAULT 0.00                       |

```sql
CREATE TABLE TRANSACTION_ITEMS (
    ItemID INT IDENTITY(1,1) PRIMARY KEY,
    TransactionID INT NOT NULL,
    BatchID INT NOT NULL,
    PrescriptionItemID INT,
    Quantity INT CHECK (Quantity > 0),
    UnitPrice DECIMAL(10,2) NOT NULL,
    Discount DECIMAL(5,2) DEFAULT 0.00,

    FOREIGN KEY (TransactionID) REFERENCES TRANSACTIONS(TransactionID),
    FOREIGN KEY (BatchID) REFERENCES STOCK_BATCHES(BatchID),
    FOREIGN KEY (PrescriptionItemID) REFERENCES PRESCRIPTION_ITEMS(ItemID)
);
```
---


# 4.	Implementacja

## Widoki

### Nazwa Widoka: `vw_CurrentStock`

Opis: Aktualne stany magazynowe leków zsumowane ze wszystkich aktywnych partii. Łączy dane produktów z ich kategoriami i automatycznie generuje alerty w przypadku przekroczenia progu minimalnego.

```sql
CREATE VIEW vw_CurrentStock AS
SELECT 
    m.MedicationID,
    m.TradeName,
    m.InternationalName,
    c.Name AS CategoryName,
    m.Dosage,
    m.RetailPrice,
    COALESCE(SUM(sb.CurrentStock), 0) AS TotalQuantity,
    m.MinimumStockLevel,
    CASE 
        WHEN COALESCE(SUM(sb.CurrentStock), 0) <= m.MinimumStockLevel THEN 'Niski stan!' 
        ELSE 'W normie' 
    END AS StockAlert
FROM MEDICATIONS m
LEFT JOIN MEDICATION_CATEGORIES c ON m.CategoryID = c.CategoryID
LEFT JOIN STOCK_BATCHES sb ON m.MedicationID = sb.MedicationID
GROUP BY 
    m.MedicationID, 
    m.TradeName, 
    m.InternationalName, 
    c.Name, 
    m.Dosage, 
    m.RetailPrice, 
    m.MinimumStockLevel;
```

---

### Nazwa Widoka: `vw_TransactionDetails`

Opis: Szczegółowa historia transakcji sprzedaży (odpowiednik pełnych pozycji na paragonie lub fakturze). Łączy dane pracownika, pacjenta oraz sprzedanych partii leków, obliczając cenę końcową z uwzględnieniem rabatów.

```sql
CREATE VIEW vw_TransactionDetails AS
SELECT 
    t.TransactionID,
    t.TransactionDate,
    t.PaymentMethod,
    CONCAT(e.FirstName, ' ', e.LastName) AS EmployeeName,
    CONCAT(p.FirstName, ' ', p.LastName) AS PatientName,
    m.TradeName AS MedicationName,
    sb.BatchNumber,
    ti.Quantity,
    ti.UnitPrice,
    ti.Discount,
    ROUND((ti.Quantity * ti.UnitPrice) * (1 - (ti.Discount / 100)), 2) AS FinalPrice
FROM TRANSACTIONS t
JOIN TRANSACTION_ITEMS ti ON t.TransactionID = ti.TransactionID
JOIN STOCK_BATCHES sb ON ti.BatchID = sb.BatchID
JOIN MEDICATIONS m ON sb.MedicationID = m.MedicationID
JOIN EMPLOYEES e ON t.EmployeeID = e.EmployeeID
LEFT JOIN PATIENTS p ON t.PatientID = p.PatientID;
```

---

### Nazwa Widoka: `vw_PrescriptionDetails`

Opis: Kompletne informacje o zarejestrowanych receptach i przypisanych do nich pozycjach leków. Agreguje dane pacjenta (w tym PESEL), lekarza wystawiającego (z numerem prawa wykonywania zawodu) oraz instrukcje dawkowania.

```sql
CREATE VIEW vw_PrescriptionDetails AS
SELECT 
    pr.PrescriptionID,
    pr.PrescriptionNumber,
    pr.PrescriptionType,
    pr.Status,
    pr.IssueDate,
    pr.ExpiryDate,
    CONCAT(p.FirstName, ' ', p.LastName) AS PatientName,
    p.NationalID AS PatientPESEL,
    CONCAT(d.FirstName, ' ', d.LastName) AS DoctorName,
    d.LicenseNumber AS DoctorLicenseNumber,
    m.TradeName AS PrescribedMedication,
    pi.Quantity,
    pi.DosageInstructions
FROM PRESCRIPTIONS pr
JOIN PRESCRIPTION_ITEMS pi ON pr.PrescriptionID = pi.PrescriptionID
JOIN PATIENTS p ON pr.PatientID = p.PatientID
JOIN DOCTORS d ON pr.DoctorID = d.DoctorID
JOIN MEDICATIONS m ON pi.MedicationID = m.MedicationID;
```

---

### Nazwa Widoka: `vw_ExpiringBatches`

Opis: Wykaz partii leków znajdujących się na magazynie, których termin ważności upływa w ciągu najbliższych 90 dni. Potrzebne do bieżącej kontroli przeterminowań i zarządzania asortymentem apteki.

```sql
CREATE VIEW vw_ExpiringBatches AS
SELECT 
    sb.BatchID,
    m.TradeName,
    sb.BatchNumber,
    sb.ExpiryDate,
    sb.CurrentStock,
    m.RetailPrice
FROM STOCK_BATCHES sb
JOIN MEDICATIONS m ON sb.MedicationID = m.MedicationID
WHERE sb.CurrentStock > 0 
  AND sb.ExpiryDate <= DATEADD(day, 90, CAST(GETDATE() AS DATE));
```


## Procedury/funkcje

### Nazwa procedury: `p_AddStockBatch`

Opis: Rejestruje nową dostawę leku na magazyn. Tworzy nową partię ze wskazanym numerem, datą ważności oraz ilością. Automatycznie ustawia CurrentStock i InitialStock na tę samą wartość początkową.

```sql
CREATE PROCEDURE p_AddStockBatch
    @p_MedicationID INT,
    @p_BatchNumber VARCHAR(50),
    @p_ExpiryDate DATE,
    @p_Quantity INT
AS
BEGIN
    SET NOCOUNT ON;

    IF @p_MedicationID IS NULL OR @p_BatchNumber IS NULL OR @p_ExpiryDate IS NULL OR @p_Quantity IS NULL
    BEGIN
        RAISERROR ('Błąd: Wszystkie parametry są wymagane.', 16, 1);
        RETURN;
    END

    IF NOT EXISTS (SELECT 1 FROM MEDICATIONS WHERE MedicationID = @p_MedicationID)
    BEGIN
        RAISERROR ('Błąd: Lek o podanym MedicationID nie istnieje.', 16, 1);
        RETURN;
    END

    IF @p_Quantity <= 0
    BEGIN
        RAISERROR ('Błąd: Ilość (Quantity) musi być większa niż 0.', 16, 1);
        RETURN;
    END

    IF @p_ExpiryDate < CAST(GETDATE() AS DATE)
    BEGIN
        RAISERROR ('Błąd: Nie można przyjąć na magazyn przeterminowanych leków.', 16, 1);
        RETURN;
    END

    IF EXISTS (SELECT 1 FROM STOCK_BATCHES WHERE MedicationID = @p_MedicationID AND BatchNumber = @p_BatchNumber)
    BEGIN
        RAISERROR ('Błąd: Partia o takim numerze już istnieje dla tego leku.', 16, 1);
        RETURN;
    END

    INSERT INTO STOCK_BATCHES (MedicationID, BatchNumber, ExpiryDate, CurrentStock, InitialStock)
    VALUES (@p_MedicationID, @p_BatchNumber, @p_ExpiryDate, @p_Quantity, @p_Quantity);

    PRINT 'Nowa partia towaru została pomyślnie dodana.';
END;
```

---

###  Nazwa procedury: `p_UpdatePrescriptionStatus`

Opis: Zmienia status istniejącej recepty w systemie (np. na zrealizowana, anulowana). Upraszcza proces obsługi pacjenta przy okienku bez konieczności ręcznego pisania pełnych zapytań UPDATE.

```sql
CREATE PROCEDURE p_UpdatePrescriptionStatus
    @p_PrescriptionID INT,
    @p_NewStatus VARCHAR(20)
AS
BEGIN
    SET NOCOUNT ON;

    IF @p_PrescriptionID IS NULL OR @p_NewStatus IS NULL
    BEGIN
        RAISERROR ('Błąd: ID recepty i nowy status są wymagane.', 16, 1);
        RETURN;
    END

    IF @p_NewStatus NOT IN ('Oczekująca', 'Przeterminowana', 'Zrealizowana', 'Anulowana')
    BEGIN
        RAISERROR ('Błąd: Nieznany status. Dozwolone: Oczekująca, Przeterminowana, Zrealizowana, Anulowana.', 16, 1);
        RETURN;
    END

    DECLARE @CurrentStatus VARCHAR(20);

    SELECT @CurrentStatus = Status
    FROM PRESCRIPTIONS
    WHERE PrescriptionID = @p_PrescriptionID;

    IF @@ROWCOUNT = 0
    BEGIN
        RAISERROR ('Błąd: Nie znaleziono recepty o podanym ID.', 16, 1);
        RETURN;
    END

    IF @CurrentStatus = @p_NewStatus
    BEGIN
        PRINT 'Status jest już ustawiony na podaną wartość. Brak zmian.';
        RETURN;
    END

    IF @CurrentStatus IN ('Zrealizowana', 'Anulowana', 'Przeterminowana')
    BEGIN
        RAISERROR ('Błąd: Nie można zmienić statusu recepty, która została już zrealizowana, anulowana lub przeterminowana.', 16, 1);
        RETURN;
    END

    UPDATE PRESCRIPTIONS
    SET Status = @p_NewStatus
    WHERE PrescriptionID = @p_PrescriptionID;

    PRINT 'Status recepty został zaktualizowany.';
END;
```

---

### Nazwa funkcji: `f_GetTotalStock`

Opis: Oblicza i zwraca łączną dostępną ilość konkretnego leku na magazynie ze wszystkich ważnych partii. Ignoruje partie, których termin ważności już minął. Przydatne do szybkiej weryfikacji przed sprzedażą.

```sql
CREATE FUNCTION f_GetTotalStock (@p_MedicationID INT)
RETURNS INT
AS
BEGIN
    DECLARE @TotalStock INT;

    SELECT @TotalStock = COALESCE(SUM(CurrentStock), 0)
    FROM STOCK_BATCHES
    WHERE MedicationID = @p_MedicationID 
      AND ExpiryDate >= CAST(GETDATE() AS DATE);
      
    RETURN @TotalStock;
END;
```

---

### Nazwa funkcji: `f_GetTransactionTotal`

Opis: Oblicza łączną kwotę do zapłaty dla danego paragonu/transakcji (na podstawie ID). Funkcja automatycznie uwzględnia ceny jednostkowe, ilości sprzedanych leków oraz nałożone rabaty (w procentach).

```sql
CREATE FUNCTION f_GetTransactionTotal (@p_TransactionID INT)
RETURNS DECIMAL(10,2)
AS
BEGIN
    DECLARE @TotalAmount DECIMAL(10,2);
    
    SELECT @TotalAmount = COALESCE(SUM(ROUND((Quantity * UnitPrice) * (1 - (Discount / 100.0)), 2)), 0)
    FROM TRANSACTION_ITEMS
    WHERE TransactionID = @p_TransactionID;
    
    RETURN @TotalAmount;
END;
```

---

## Triggery

### Nazwa triggera: `tr_DecreaseStockOnSale`

Tabela powiązana: TRANSACTION_ITEMS (Działanie: AFTER INSERT)

Opis: Automatycznie aktualizuje stan magazynowy w tabeli STOCK_BATCHES (odejmuje sprzedaną ilość) natychmiast po dodaniu nowej pozycji do paragonu. Eliminuje konieczność ręcznego modyfikowania stanów z poziomu aplikacji. (Uwaga: jeśli sprzedaż przekroczy dostępny stan, wbudowany w tabelę STOCK_BATCHES warunek CHECK >= 0 automatycznie zablokuje operację).

```sql
CREATE TRIGGER tr_DecreaseStockOnSale
ON TRANSACTION_ITEMS
AFTER INSERT
AS
BEGIN
    SET NOCOUNT ON;

    UPDATE sb
    SET sb.CurrentStock = sb.CurrentStock - i.TotalSold
    FROM STOCK_BATCHES sb
    INNER JOIN (
        SELECT BatchID, SUM(Quantity) AS TotalSold
        FROM inserted
        GROUP BY BatchID
    ) i ON sb.BatchID = i.BatchID;
END;
```

---

### Nazwa triggera: `tr_PreventExpiredBatchSale`

Tabela powiązana: TRANSACTION_ITEMS (Działanie: AFTER INSERT)

Opis: Wyzwalacz walidacyjny (obronny). Sprawdza datę ważności partii leku w momencie dodawania jej do transakcji. Jeśli pracownik spróbuje sprzedać lek z partii, której termin ważności upłynął, system zgłosi błąd krytyczny i wycofa całą operację (ROLLBACK).

```sql

CREATE TRIGGER tr_PreventExpiredBatchSale
ON TRANSACTION_ITEMS
AFTER INSERT
AS
BEGIN
    SET NOCOUNT ON;

    IF EXISTS (
        SELECT 1
        FROM inserted i
        INNER JOIN STOCK_BATCHES sb ON i.BatchID = sb.BatchID
        WHERE sb.ExpiryDate < CAST(GETDATE() AS DATE)
    )
    BEGIN
        RAISERROR ('Błąd krytyczny: Próba sprzedaży przeterminowanej partii leku! Transakcja odrzucona.', 16, 1);
        ROLLBACK TRANSACTION;
    END
END;
```

---

### Nazwa triggera: `tr_IncreaseStockOnReturn`

Tabela powiązana: TRANSACTION_ITEMS (Działanie: AFTER DELETE)

Opis: Automatycznie aktualizuje stan magazynowy w tabeli STOCK_BATCHES (przywraca zwróconą lub usuniętą ilość leku) natychmiast po usunięciu pozycji z paragonu. Eliminuje konieczność ręcznego modyfikowania stanów z poziomu aplikacji w przypadku pomyłki kasjerskiej lub zwrotu towaru.

```sql
CREATE TRIGGER tr_IncreaseStockOnReturn
ON TRANSACTION_ITEMS
AFTER DELETE
AS
BEGIN
    SET NOCOUNT ON;

    UPDATE sb
    SET sb.CurrentStock = sb.CurrentStock + d.TotalReturned
    FROM STOCK_BATCHES sb
    INNER JOIN (
        SELECT BatchID, SUM(Quantity) AS TotalReturned
        FROM deleted
        GROUP BY BatchID
    ) d ON sb.BatchID = d.BatchID;
END;
```




# Tehnologii și Platforme Java pentru Aplicații Distribuite

## Program de Master: Semestrul 1 (2026-2027)

**Titular de curs**:  
Lect. Dr. Ioan Badarinza

Email: ioan.badarinza@cs.ubbcluj.ro

Cod Teams: 5845hyf

---

## Prezentarea Cursului

Acest curs are ca scop familiarizarea studenților cu tehnologiile Java esențiale pentru dezvoltarea aplicațiilor
distribuite. Vor fi acoperite concepte de sisteme distribuite, utilizarea platformelor Java EE, EJB, JPA, și servleturi,
împreună cu practica de deploy pe diverse servere de aplicații.

---

## Cerințe pentru Promovarea Cursului

Există **5 cerințe obligatorii**, fiecare dintre ele necesitând o notă de trecere pentru a promova cursul:

[TODO pentru 2027]: 

1. In momentul in care studentul prezinta o tema, trebuie sa stie sa raspunda la intrebari si sa modifice codul.
2. O intrebare la care studentul nu stie sa raspunda, scade nota cu 2 puncte. 
3. Pentru o modificare de cod pe care studentul nu stie sa o faca, se scad 2 puncte. 

1. **Examen Scris**
    - Examenul va acoperi toată materia predată în timpul cursului și va fi susținut în sesiune.

2. **Tema Servlet**
    - Instalarea / configurarea pe calculatoarele proprii a unor servere de aplicații (AS): containerele Tomcat, Jetty
      și WildFly.

   - Realizarea unei aplicații relevante (sa nu fie magazin online) ce folosește servleturi. Sunt necesare minimum două servleturi (deployed in containere diferite) care să comunice
     între ele (comunicare prin requesturi HTTP/Mesaje/etc. (similar cum ar comunica niste microservicii intre ele)). 
   - Deploy și execuție a aplicației pe urmatoarele servere in acelasi timp: Tomcat, Jetty și WildFly (nu din IDE (ex. IntelliJ))
   - este necesara o interfata grafica de interactiune cu utilizatorul (User Interface)
   - Elaborarea unei documentații a aplicației care să respecte niște [cerințe minimale](docs/cerinte-minimale.md)! (trebuie sa includa o diagrama de arhitectura despre cum comunica servleturile intre ele)
   
   - **Data limită**: Seminar 3 (5 noiembrie)
   (Întârzierile vor fi penalizate cu un punct pe săptămână).

(Notita pentru 2027: sa fie folosite cozi de mesaje pentru comunicarea intre procesele care ruleaza in containere diferite)

(Notita pentru 2027: acopere ce se intampla cand unul din servere nu este pornit (online)?)


3. **Tema Baze de date** 
   - Instalarea / configurarea pe calculatoarele proprii a următoarelor baze de date: PostgreSQL, MicrosoftSQL, OracleDB.
   - Realizarea unei aplicații care să folosească EJB, JPA, Servleturi, eventual JSP.
   - Aplicația va trebui să conțină cel putin cate un tabel in fiecare DB. Tabele din fiecare DB trebuie sa fie diferite si sa aibe legaturi intre ele.
   - Aplicatia trebuie sa implemeteze toate actiunile CRUD (Create, Read, Update, Delete). Una din paginile din aplicatie trebuie sa afiseze date din toate cele 3 baze de date. 
   - Elaborarea unei documentații a aplicației care să respecte niște [cerințe minimale](docs/cerinte-minimale.md)! (Trebuie sa includa o diagrama de arhitectura)
   - este necesara o interfata grafica de interactiune cu utilizatorul (User Interface)
   - **Data limită**: Seminar 4 (19 noiembrie)  
    (Întârzierile vor fi penalizate cu un punct pe săptămână).


4. **Referat**
    - Realizarea unui referat pe temă aleasă de student din [PropuneriReferate](docs/propuneri-referate.md). 
      Se poate propune întocmirea unui referat pe o temă proprie, de comun acord cu cadrul didactic, dacă 
      tema propusă este adiacentă tematicii cursului TPJAD. Alegerea temei de referat se va face până la 10 noiembrie. 
    - Pentru acceptare se cere:
         - minim 9 pagini 
         - [format IEEE](https://www.ieee.org/conferences/publishing/templates.html)  (can be found in Overleaf too)
         - **Data limită pentru alegerea temei**: 10 noiembrie, se face prin completarea formularului: [Formular alegere tema referat](https://docs.google.com/forms/d/e/1FAIpQLSfVadGnQzDXGqD-zi1HzARnlRVM37EjwasDgujeNrbMbneJwA/viewform?usp=sf_link)
         - **Data limită de predare**: Seminar 5 (3 decembrie). Incarcarea se face prin completarea formularului: [Formular incarcare referat](https://docs.google.com/forms/d/e/1FAIpQLSeP_LVBJu53rEbixz53nidb3Sk94vqe6C14kC2eCJ6x4Tkpyw/viewform?usp=sf_link)
         (Prezentarea este necesară; în caz contrar, nota se va reduce cu 50%).
         - **[Referate alese](https://docs.google.com/spreadsheets/d/1Ap_L_4pM87LhTBScaVh7WCuxbdeXJI7nrvyOqnngsYw/edit?usp=sharing)**
         - colegii trebuie sa aibe cel putin 2 intrebari dupa prezentare


5. **Proiect de Aplicație Distribuită**
   - Proiectul va avea implementare majoritară folosind tehnologii Java. Proiectul este elaborat de un colectiv 
   de 2-4 studenți. Tema este stabilită de comun acord cu echipa, aleasă din [PropuneriProiecte](docs/propuneri-proiecte.md). 
   Se poate propune un proiect pe o temă proprie, de comun acord cu cadrul didactic, și dacă tema propusă este adiacentă cu tematica 
   cursului TPJAD. Alegerea temei de proiect se va face până la 10.11.2027. Un draft al conținutului proiectului va fi 
   discutat cu echipa prin mail / întâlnire online în cadrul seminarului.

   - Pentru componentele view se recomandă folosirea unor tehnologii de nivel inalt. Aceeași recomandare este valabilă pentru DataLayer, pentru a se folosi, dacă este posibil, 
   tehnologii mai evoluate decât JDBC, cum ar fi Hibernate sau JPA.
   - Pentru fiecare proiect se cer:
      - Documentația proiectului care să respecte cerințe minimale docs! În plus, trebuie să conțină: arhitectura, 
     precizarea intrărilor și explicarea ieșirilor, capturi semnificative, descrierea implementării până la nivel de 
     funcționalitate a fiecărei metode; structura de directoare, fișierele (în principal sursele comentate) și arhivele folosite în aplicație. (Documentatia trebuie sa fie asemanatoare cu partea din lucrarea de licenta unde ati descris aplicatia implementata).
      - Demonstrarea funcționalității aplicației, incluzând o suita de teste pentru partea principală a funcționării 
     proiectului.
      - Se va menționa cu precizie contribuția fiecărui membru al echipei. 
      - Proiectul trebuie prezentat în prezența întregii echipe, fiecare membru va prezenta o parte din proiect. Prezentarea se poate face până la sfârșitul semestrului sau în ziua examenului, după susținerea probei scrise.
      - [Folositi acest formular pentru alegerea proiectului](https://docs.google.com/forms/d/e/1FAIpQLSeGT9nARnjqCpclp4fF9t4fdyT7cr6E40HLEeiROiQ8NIyAKw/viewform?usp=sf_link)
      - [Consultati acest Spreadsheet pentru proiectele aleste si va rog sa nu alegeti din cele folosite](https://docs.google.com/spreadsheets/d/1JBdyxpMl4rSK6O9EuckZcicDTNwC2UlSj1AbVlA3unA/edit?usp=sharing)
      - **Data limită**: Seminar 6 (17 decembrie - Până la sfârșitul semestrului (Proiectul trebuie prezentat de întreaga echipă)).

---

## Criterii de Notare

- **Tema Servlet**: 20%
- **Tema Baze de date**: 20%
- **Referat**: 20%
- **Proiect**: 20%
- **Examen Scris**: 20%


- Toate cerințele trebuie îndeplinite individual, fiecare cu o notă de trecere. Neîndeplinirea oricărei cerințe va duce la
nepromovarea cursului.
- Studenţii restanţieri sunt obligaţi să susţină, în condiţiile de mai sus, doar cerinţele 1-5 nepromovate în anul precedent.

Nota finală = 20% Servlet + 20% DB + 20% Referat + 20% Proiect + 20% Examen
---

## Date Importante

- **Alegerea temei pentru referat si proiect aplicatie distribuita**: 10 noiembrie 2026
- **Termen limită Tema Servlet**: Seminar 3 (5 noiembrie)
- **Termen limită Tema Baze de date**: Seminar 4 (19 noiembrie) 
- **Termen limită pentru Referat**: Seminar 5 (3 decembrie)
- **Termen limită pentru Proiect**: Seminar 6 (17 decembrie - Până la sfârșitul semestrului)

**[Planificari sustineri referate si aplicatii](https://docs.google.com/spreadsheets/d/1zY4np2BaDj3sSJQ__b7FywgrhnXgUFD9rPGASHOaSI8/edit?gid=0#gid=0)**

### **Pentru planificari trimiteti un mesaj pe Teams / Email catre subsemnatul**
---

## Contact și Suport

- Pentru suport tehnic și întrebări, contactați Lect. Ioan Badarinza prin Teams & email.
- Materialele cursului, inclusiv slide-urile și documentațiile aferente, sunt disponibile pe grupul Teams.

# MvcMovie 3-Kihiline ASP.NET Core MVC rakendus

See projekt on **esialgse MvcMovie projekti edasiarendus**, kus rakendus on ümber tehtud **3-kihiliseks arhitektuuriks** (Data, Business ja Web).  
Algne projekt: [MvcMovie GitHubis](https://github.com/sirlikont/MvcMovie.git)

## Kirjeldus

Movie rakendus on lihtne veebirakendus, mis võimaldab:

- Vaadata filmiandmete loendit
- Lisada uusi filme
- Muuta olemasolevaid filme
- Kustutada filme
- Kuvada detailvaadet iga filmi kohta

### Uuendused 3-kihilises versioonis

- **Data kiht**: sisaldab andmebaasi konteksti, entiteete ja SeedData.  
- **Business kiht**: sisaldab teenuseid (Services), mis tegelevad äriloogikaga.  
- **Web kiht**: ASP.NET Core MVC rakendus, mis suhtleb kasutajaliidese (Views) ja teenustega (Business) läbi Controllerite.  

Rakendus kasutab **ASP.NET Core MVC mustrit**, **Entity Framework Core Code First** andmebaasi loomisel ja migrations haldamiseks.  
Lisatud on ka **DataAnnotations** valideerimine kasutajasisendi kontrollimiseks.

## Tehnoloogiad

- ASP.NET Core MVC 8.0  
- Entity Framework Core  
- SQLite (arendusandmebaas)  
- Visual Studio 2022  
- Razor vaated (Views)  

## Paigaldamine

1. Laadi projekt alla või klooni GitHubist  
2. Ava projekt **Visual Studio 2022**-s  
3. Vajadusel uuenda NuGet paketid  
4. Käivita projekt (`Ctrl+F5`)  

## Märkused

- Migrations on loodud, et hoida mudeli ja andmebaasi sünkroonis.  
- SeedData lisab näidisfilmid, kui andmebaas on tühi.  
- Valideerimine tagab, et kasutaja ei saa sisestada vigaseid või puuduvaid andmeid.  
- Rakendus on nüüd 3-kihiline, et eraldada andmed, äriloogika ja kasutajaliides.

---

### Autori märkus

Projekt on loodud hariduslikul eesmärgil ja põhineb Microsofti juhendil.  
See versioon on edasiarendus, mis demonstreerib 3-kihilist arhitektuuri.

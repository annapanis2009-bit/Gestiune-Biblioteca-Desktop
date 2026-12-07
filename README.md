# Gestiune-Biblioteca-Desktop

Aplicație desktop pentru **„Gestionarea unei biblioteci”**, destinată evidenței fondului de carte, căutării și filtrării titlurilor, înregistrării cărților noi și gestionării împrumuturilor și retururilor[cite: 1].

## Structura repository-ului
- `prototype/` — ecranele prototipului interactiv (`Catalog carti.pdf`, `Adaugare carte.pdf`, `Împrumut return.pdf`)[cite: 1, 5, 8]
- `diagrams/` — diagrama UML de cazuri de utilizare (`Diagrama.pdf`)[cite: 1, 5, 8]
- `docs/` — descrierea arhitecturii modulare (`Descrierea arhitecturii.pdf`)[cite: 1, 5, 8]

## Arhitectura modulară
Aplicația este organizată în trei straturi distincte pentru a separa interfața de regulile de business și persistența datelor[cite: 1]:
1. **Interfața grafică (UI):** ecranele și ferestrele modale pentru consultarea catalogului, filtrare/căutare, adăugarea cărților și operarea împrumuturilor/retururilor[cite: 1].
2. **Logica aplicației:** validarea datelor, gestionarea disponibilității exemplarelor, calculul termenelor de împrumut și coordonarea operațiunilor[cite: 1].
3. **Stratul de date:** stocarea structurată a informațiilor despre cărți, cititori și tranzacțiile de împrumut/retur[cite: 1].

## Diagrama UML (Use Case)
Diagrama cazurilor de utilizare este disponibilă în directorul `diagrams/` (`diagrams/Diagrama.pdf`) și ilustrează interacțiunea actorului principal cu funcționalitățile de căutare/filtrare, administrare a fondului de carte și evidență a împrumuturilor/retururilor[cite: 1, 5, 8].

## Prototipul Figma
- **Prototip interactiv (Figma):** [Deschide prototipul în Figma](LINKUL_TAU_FIGMA)[cite: 1]
- **Export ecrane:** disponibile în folderul `prototype/`


Link Figman https://www.figma.com/design/rCoQEnQYwha0TECD9C7FVJ/Gestionarea-unei-biblioteci?node-id=0-1&t=7cbyuJ6bQbvZMaYG-1


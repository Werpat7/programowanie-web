# Klub gier planszowych – katalog

## 1. Uruchomienie

Aby uruchomić projekt, należy wykonać następujące polecenia w terminalu:

```bash
npm install
npm start
```

Następnie otworzyć przeglądarkę pod adresem:

http://localhost:3000

Pakiet `node_modules` jest instalowany lokalnie i nie znajduje się w repozytorium.

## 2. Struktura projektu

```text
projekt/
│
├── bootstrap/
│   ├── css/
│   │   └── bootstrap.min.css
│   └── js/
│       └── bootstrap.bundle.min.js
│
├── index.html
├── skrypt.js
├── package.json
├── package-lock.json
└── README.md
```

## 3. Interfejs

Strona przedstawia katalog gier planszowych klubu. Interfejs składa się z menu nawigacyjnego, komunikatu informacyjnego, listy kategorii, kart gier, okna modalnego oraz stopki.

### Tabela komponentów

| Element strony | Komponent | Klasy |
|---|---|---|
| Menu u góry | navbar | `navbar navbar-expand-lg` |
| Komunikat informacyjny | alert | `alert alert-info alert-dismissible` |
| Lista kategorii | list-group | `list-group list-group-item` |
| Karta gry | card | `card card-body card-footer` |
| Oznaczenie kategorii | badge | `badge text-bg-secondary` |
| Okno szczegółów gry | modal | `modal fade modal-dialog-centered` |
| Stopka strony | footer | `bg-dark text-white py-4` |

## 4. Zrzuty ekranu

### Widok główny katalogu
![Widok główny katalogu](docs/zrzuty/menu.png)

### Widok kategorii i gier
![Widok kategorii i gier](docs/zrzuty/szeroki.png)

### Okno szczegółów gry
![Okno szczegółów gry](docs/zrzuty/okno.png)

## 5. Autor

Autor: Wiesław Buchholz

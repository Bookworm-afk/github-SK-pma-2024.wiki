# Vánoční Aplikace - Wiki

Tato wiki popisuje klíčové funkce a strukturu Vánoční aplikace, která je jednoduchou hrou typu pexeso s vánoční tematikou.

## **Funkce aplikace**

### **IntroActivity**
- **Účel**: Zobrazuje úvodní obrazovku s uvítací zprávou a tlačítkem pro spuštění hry.
- **Klíčové prvky**:
  - Zpráva: *"Vítá vás Vánoční pexeso!"*
  - Tlačítko: *"Hrát"* přesměruje uživatele na hlavní herní obrazovku (*MainActivity*).

### **MainActivity**
- **Účel**: Obsahuje hlavní logiku hry Vánočního pexesa.
- **Klíčové prvky**:
  - **Časovač**: Zobrazuje uplynulý čas od začátku hry.
  - **GridLayout**: Obsahuje 4x4 mřížku karet.
  - **Herní logika**:
    - Otočení karty a kontrola shody dvojic.
    - Blokování dalších akcí během kontroly shody.
    - Ukončení hry po spárování všech karet.

### **EndGameDialogFragment**
- **Účel**: Zobrazuje dialog po dokončení hry s možnostmi pokračování.
- **Klíčové prvky**:
  - Zpráva: Informuje o čase potřebném k dokončení hry.
  - Tlačítka:
    - *"Nová hra"*: Restartuje hru.
    - *"Zavřít"*: Vrátí uživatele na úvodní obrazovku.

---

## **Detaily rozložení**

### **IntroActivity Layout**
- **TextView**: Zobrazuje uvítací zprávu.
- **Button**: Spouští hru a přesměrovává na *MainActivity*.

### **MainActivity Layout**
- **TextView**: Zobrazuje časovač s aktuálním časem hry.
- **GridLayout**: Obsahuje herní karty v mřížce 4x4.

### **EndGameDialogFragment Layout**
- **TextView**: Placeholder pro obsah dialogu (zpráva o čase a možnosti akce).

---

## **Jak aplikace funguje**

1. Uživatel spustí aplikaci a zobrazí se úvodní obrazovka (*IntroActivity*).
2. Po kliknutí na tlačítko *"Hrát"* se uživatel dostane na hlavní herní obrazovku (*MainActivity*), kde začne hra.
3. Uživatel otáčí karty, hledá shodné dvojice, a hra sleduje čas i průběh párování.
4. Po spárování všech karet se zobrazí dialog (*EndGameDialogFragment*) s výsledkem a možnostmi pokračování.

Tato jednoduchá aplikace kombinuje vánoční tematiku s klasickou hrou pexeso, což vytváří zábavný zážitek pro hráče.

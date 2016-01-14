Třída clanky.php slouží k veškeré práci s databázovou tabulkou články. Nachází se zde výpis, editace a mazání článků

**Umístění:** /php/tridy/clanky.php

### Metody

```php

    public static function vse(){
            $sql = "SELECT id_clanek, nazev, cover, datum, obsah,
                            U.id_uzivatel, jmeno, prijmeni, email
                    FROM clanky C INNER JOIN uzivatele U on C.id_uzivatel = U.id_uzivatel
                    ORDER BY datum DESC";
            return self::vybraniDat($sql);
    }
   
```
- Výpis veškerých článků z databáze
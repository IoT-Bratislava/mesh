## Pre používateĺov

Spojenie medzi Českom a Slovenskom zabezpečujú "forwardery", ktoré preposielajú správy medzi krajinami. Za forwarery dakujeme OM2AMT(Záhorie) a OM3WIM(Beskydy).

### Kanály
Medzi ČR a SR sa preposielajú všetky správy na kanáloch `#cs` a `#hamradio` bez regiónu, ale preferovane s regiónom `cs`.

### Súkromné správy

1. V klientovi nastavíte **Predvolený región** na `cs`.
2. Pošlite **flood advert**. Dorazí až do Česka.
3. Keď to isté urobí váš partner v Česku, môžete si písať súkromné správy, akoby ste boli v jednej sieti.

Neodporúčame región mať nastavený natrvalo, aby ste mohli posielať správy aj do iných krajín.

## Pre Operátorov repeatrov
### Pridanie regiónu `cs`

Na správne fungovanie cezhraničnej komunikácie je potrebné pridanie regiónu `cs` do všetkých českých aj slovenských repeatrov:

<img src="img/App_Scopes_cs.png" alt="Nastavenie regiónov" style="max-width: 100%; height: 250px"/>

Možte tiež použiť príkazový riadok:
```
region put cs
region save
```

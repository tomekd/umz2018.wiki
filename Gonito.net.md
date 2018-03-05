Za zajęciach bedziemy korzystać z portalu dra Filipa Gralińskiego: [Gonito](https://gonito.net). Portal posłuży nam do sprawdzania zadań. 

## Standardowe struktura wyzwania na Gonito
Standardowo każde wyzwanie składa się z plików:
 * `train/train.tsv` (zbiór trenujący)
 * `dev-0/in.tsv` i `dev-0/expected.tsv` (zbiór walidacyjny)
 * `test-A/in.tsv` (zbiór testowy)

Żeby wziąć udział w wyzwaniu należy wysłać dwa pliki:
 * `dev/out.tsv` (odpowiedzi do dev-setu)
 * `test/out.tsv` (odpowiedzi dla test-setu)

## Jak połączyć gonito z PyCharmem?

 * Ustaw w ``File -> Settings -> Version Control -> Git`` SSH Executable na ``Native``.

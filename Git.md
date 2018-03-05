Na zajęciach będziemy korzystać z popularnego narzędzia [Git](git-scm.com), które służy do przechowywania np. plików źródłowych programów. Można trkatować go jak dropbox lub OneDrive dla informatyków. Zaletą gita jest trzymanie całej historii zmian: w każdym momencie możemy cofnąć się do dowolnej wersji pliku.

Na zajęciach będziemy z niego korzystać w dwojaki sposób:
 * dostęp do materiałów na zajęcia, 
 * Platforma [Gonito](https://gonito.net).

W Internecie można znaleźć wiele materiałów (tutoriali), w jaki sposób korzysta się z Gita. Poniżej przedstawiam opis najczęściej wykonywanych komend.

 * ``git clone ADRES_REPOZYTORIUM`` : tworzy lokalną kopię repozytorium, np. ściąga wszystkie pliki i historię.
 * ``git ls`` : pokazuje aktualny stan lokalnego repozytorium, np. które pliki zostały zmodyfikowane.
 * ``git add PLIK`` : dodaje nowy plik albo nową wersję pliku do zmiany.
 * ``git commit -m "Komentarz"`` : zatwierdza wcześniej dodane (za pomcą ``git add``) pliki lub zmiany.
 * ``git push origin master`` : wysyła i aktualizuje kopię repozytorium, która znajduje się na serwerze.
 * ``git pull`` : pobranie zmian z serwera



Oczywiście, dużo narzędzie posiada obsługę gita (Visual Studio, PyCharm).

Materiały:
 * [Kurs z Githuba](https://try.github.io)
 * [Oficjalny podręcznik](https://git-scm.com/book/en/v2)
 * [Kurs na datacamp](https://www.datacamp.com/courses/introduction-to-git-for-data-science)

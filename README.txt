MY BODY PROGRESS – V1
1. Extrage arhiva. Încarcă fișierele în rădăcina repository-ului GitHub (nu date personale).
2. Firebase > Firestore > Rules: înlocuiește regulile cu firestore.rules și Publish.
3. Firestore > Indexes: creează index single-field pentru colecția coaches, câmp coachId, Ascending, scope Collection group. Dacă interfața nu permite, folosește linkul din eroarea Firestore sau Firebase CLI cu firestore.indexes.json.
4. GitHub > Settings > Pages > Deploy from a branch > main > / (root) > Save.
5. Firebase > Authentication > Settings > Authorized domains: adaugă larisacov.github.io dacă este necesar.
6. Deschide URL-ul afișat de GitHub Pages. Intră cu contul deja creat. Introdu datele inițiale cu data 2026-11-23. Nu sunt incluse în cod.
7. Creează un cont de test separat. În Antrenori copiază ID-ul acestuia, apoi acordă acces din contul principal. Verifică citirea greutății și măsurătorilor, refuzul accesului la jurnal și revocarea din ambele conturi. Nu folosi date reale până la verificarea regulilor.
8. Chrome > meniu > Adaugă pe ecranul de pornire / Instalează dacă este disponibil.
Limitări: conexiunea Firebase și regulile nu au fost testate live; sintaxa JavaScript a fost verificată. Aplicația necesită internet. Nu include catalog extern de alimente, favorite, comentarii sau sincronizare fitness. Un singur cântar pe zi, măsurători parțiale pe zi. Colaborarea se acordă prin UID, nu prin invitație email. Revocarea nu poate șterge copii făcute anterior de antrenor. Recompensa este o notă personală, nu un sistem automat. Nu există backup automat. Înainte de comercializare sunt necesare audit de securitate, protecția datelor, teste și proceduri de export/ștergere cont.

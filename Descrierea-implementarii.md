Notăm cu V(i j) mulţimea de neterminale care pot genera acea porţiune din cuvântul de
intrare care începe de pe poziţia i şi are lungimea j.

## IDEE: (notatiile urmatoare sunt orientative, servesc drept exemplu si pentru a usura exprimarea)

Ideea este de a împărţi cuvântul în două părţi în toate modurile posibile. Dacă prima
parte poate fi generată de neterminalul B, a doua parte poate fi generată de neterminalul
C şi avem în gramatică producţia “A→BC”, atunci înseamnă că întreg cuvântul poate fi
generat de neterminalul A.
Observăm că avem împărţiri posibile pentru k=1 (prima literă în prima parte, iar restul în
a doua), k=2 (primele două litere în prima parte, iar restul în a doua), ... până la k=j–1
(doar ultima literă în a doua parte, iar restul în prima).

Valoare pe care o calculăm este Vi j pentru cuvântul care începe la poziţia i şi are
lungimea j.
Prima parte (generată de neterminalul B) conţine primele k litere din cuvânt. Deci va
începe la poziţia i (la fel ca întreg cuvântul) şi va avea lungime k, deci Vi k.
A doua parte (generată de neterminalul C) conţine restul de litere, adică j–k, şi începe cu
k poziţii mai în dreapta faţă de cuvântul total, adică la i+k, deci avem Vi+k, j-k.

## Răspunsul final pe care îl căutăm:
** Răspunsul final pe care îl căutăm **este V1, |w| adică mulţimea de neterminale din care
putem genera cuvântul dat începând de pe prima poziţie şi având lungimea egală cu
întreg cuvântul. Dacă în această mulţime se va găsi şi simbolul de start S, înseamnă că
cuvântul este generat de gramatică. Dacă nu, atunci nu este generat
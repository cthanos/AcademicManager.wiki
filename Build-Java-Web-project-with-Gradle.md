## Εγκατάσταση Gradle Build Tool
Υπάρχουν δύο τρόποι για την εγκατάσταση του gradle:

1.  Θα πρέπει να γίνει χειροκίνητα η εγκατάσταση του gradle τοπικά στο μηχάνημα. Ακολουθούν χρήσιμα links για την εγκατάσταση του gradle σε unix & windows platforms:

- https://gradle.org/install
- http://bryanlor.com/blog/gradle-tutorial-how-install-gradle-windows


2.  Ο δεύτερος (και πιο εύκολος τρόπος) είναι να γίνει αυτόματα η εγκατάσταση του gradle χρησιμοποιώντας ένα μηχανισμό που ονομάζεται gradle wrapper. Στην ουσία πρόκειται για scripts τα οποία όταν τρέχουν αναλαμβάνουν να εγκαταστήσουν το gradle τοπικά στο μηχάνημα μας. Στο repository 'AcademicManager' θα δείτε ότι υπάρχουν τα scripts 'gradlew' & 'gradlew.bat' (για unix & windows platform αντίστοιχα).


## Περιγραφή Gradle's Scripts

Στο repository 'AcademicManager' θα δείτε τα παρακάτω scripts:

- 'gradlew': Αποτελεί ένα gradlew wrapper script το οποίο αναλαμβάνει την εγκατάσταση του gradle σε περιβάλλον unix.
- 'gradlew.bat': Αποτελεί ένα gradlew wrapper script το οποίο αναλαμβάνει την εγκατάσταση του gradle σε περιβάλλον windows.
- 'settings.gradle': Περιέχει επιπλεόν οδηγίες για την διαδικασία του build.
- 'build.gradle': Περιέχει τις βασικές οδηγίες προς το gradle για την διαδικασία του build. Στην ουσία πρόκειται για κώδικα/εντολές σε μια 'γλώσσα'(dsl) που αναγνωρίζεται απο το gradle build tool. Για περισσότερες πληροφορίες  για την συγκεκριμένη γλώσσα δείτε παρακάτω https://docs.gradle.org/3.5/dsl/

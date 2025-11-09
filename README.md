# lab06-61pt2
OOP-lab06 - esercizio 61 punti 6 a 9

6. Si crei un nuovo repository nel proprio github personale
7. Si aggiunga il nuovo repository creato come **remote** e si elenchino i remote
8. Si faccia push del branch `master` sul proprio repository
9. Si setti il branch remoto `master` del nuovo repository come *upstream* per il proprio branch `master` locale

# Esercizio di risoluzione di un merge conflict

**Il tempo massimo in laboratorio per questo esercizio è di _20 minuti_.
Se superato, sospendere l'esercizio e riprenderlo per ultimo!**

Si visiti https://github.com/APICe-at-DISI/OOP-git-merge-conflict-test.
Questo repository contiene due branch: `master` e `feature`

Per ognuna delle seguenti istruzioni, si annoti l'output ottenuto.
Prima di eseguire ogni operazione sul worktree o sul repository,
si verifichi lo stato del repository con `git status`.

1. Si cloni localmente il repository
git clone https://github.com/APICe-at-DISI/OOP-git-merge-conflict-test.git
Clone in 'OOP-git-merge-conflict-test' in corso...
remote: Enumerating objects: 12, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 12 (delta 1), reused 1 (delta 1), pack-reused 8 (from 1)
Ricezione degli oggetti: 100% (12/12), fatto.
Risoluzione dei delta: 100% (2/2), fatto.

2. Ci si assicuri di avere localmente entrambi i branch remoti
git branch -a
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/feature
  remotes/origin/master

portare anche feature in locale
git fetch origin feature:feature
Da https://github.com/APICe-at-DISI/OOP-git-merge-conflict-test
 * [nuovo branch]    feature    -> feature

git branch -a
  feature
* master
  remotes/origin/HEAD -> origin/master
  remotes/origin/feature
  remotes/origin/master

3. Si faccia il merge di `feature` dentro `master`, ossia: si posizioni la `HEAD` su `master`
   e da qui si esegua il merge di `feature`
per la testa:
git checkout master
Si è già su 'master'
Il tuo branch è aggiornato rispetto a 'origin/master'

git merge feature
Merge automatico di HelloWorld.java in corso
CONFLITTO (contenuto): conflitto di merge in HelloWorld.java
Merge automatico fallito; risolvi i conflitti ed esegui il commit
del risultato.

4. Si noti che viene generato un **merge conflict**!
CONFLITTO (contenuto): conflitto di merge in HelloWorld.java
Merge automatico fallito; risolvi i conflitti ed esegui il commit
del risultato.

5. Si risolva il merge conflict come segue:
   - Il programma Java risultante deve stampare sia il numero di processori disponibili
     (funzionalità presente su `master`)
     che il nome dell'autore del file
     (funzionalità presente su `feature`)
modifica al codice come richiesto
git status
git add Helloworld.java
git commit -m "merge conflict resolved for HelloWorld.java"
[master 0065ed6] merge conflict resolved for HelloWorld.java
     
6. Si crei un nuovo repository nel proprio github personale
https://github.com/palmucci4rianna/lab06-61pt2.git

7. Si aggiunga il nuovo repository creato come **remote** e si elenchino i remote
git remote add myrepo https://github.com/palmucci4rianna/lab06-61pt2.git
git remote -v
myrepo	https://github.com/palmucci4rianna/lab06-61pt2.git (fetch)
myrepo	https://github.com/palmucci4rianna/lab06-61pt2.git (push)
origin	https://github.com/APICe-at-DISI/OOP-git-merge-conflict-test.git (fetch)
origin	https://github.com/APICe-at-DISI/OOP-git-merge-conflict-test.git (push)

8. Si faccia push del branch `master` sul proprio repository
git push myrepo master
Enumerazione degli oggetti in corso: 15, fatto.
Conteggio degli oggetti in corso: 100% (15/15), fatto.
Compressione delta in corso, uso fino a 8 thread
Compressione oggetti in corso: 100% (11/11), fatto.
Scrittura degli oggetti in corso: 100% (15/15), 1.62 KiB | 1.62 MiB/s, fatto.
Total 15 (delta 4), reused 10 (delta 2), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (4/4), done.
remote: 
remote: Create a pull request for 'master' on GitHub by visiting:
remote:      https://github.com/palmucci4rianna/lab06-61pt2/pull/new/master
remote: 
To https://github.com/palmucci4rianna/lab06-61pt2.git
 * [new branch]      master -> master

git branch -a
  feature
* master
  remotes/myrepo/master
  remotes/origin/HEAD -> origin/master
  remotes/origin/feature
  remotes/origin/master

9. Si setti il branch remoto `master` del nuovo repository come *upstream* per il proprio branch `master` locale
git branch --set-upstream-to=myrepo/master master
branch 'master' set up to track 'myrepo/master'.

git status
Sul branch master
Il tuo branch è aggiornato rispetto a 'myrepo/master'.
non c'è nulla di cui eseguire il commit, l'albero di lavoro è pulito

operazioni finali:
git push myrepo master
Everything up-to-date
ariannapalmucci@Mac OOP-git-merge-conflict-test % git push --set-upstream myrepo master
branch 'master' set up to track 'myrepo/master'.
Everything up-to-date

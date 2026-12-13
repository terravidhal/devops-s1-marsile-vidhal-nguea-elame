# Retour d experience - Atelier Git collaboratif

La principale difficulte a concerne la verification du travail collaboratif : il ne suffit pas
de voir un push reussir dans le terminal pour etre certain que le depot distant contient bien ce
qui est attendu. La methode retenue a consiste a toujours verifier via trois angles
complementaires : git log --graph --oneline --all --decorate pour l historique, git branch -vv
et git remote -v pour l etat des branches et du suivi distant, puis un clone independant dans un
dossier neuf pour confirmer que les fichiers et l historique sont reellement recuperables par
une autre personne, sans dependre de l etat local du poste de travail.

Une seconde lecon a porte sur la gestion des secrets lors de la publication vers GitHub : le
jeton d authentification na jamais ete place dans une commande ni affiche a l ecran, conformement
au point de vigilance du cours sur la protection des informations sensibles.

La pratique DevOps retenue : ne jamais considerer une synchronisation Git comme acquise sans
preuve verifiable, et traiter la securite des identifiants comme une etape du flux de travail et
non comme un detail ajoute apres coup. Cette rigueur est directement transposable a un pipeline
CI/CD, ou une erreur de synchronisation ou une fuite de jeton aurait des consequences bien plus
graves.

Voici la doc du jeu EXPLODING_PC

But du jeu : vous êtes un utilisateur lambda et votre PC décide de s'auto-saboter, votre but est donc de désamorcer ses pièges à travers 5 missions (le nombre de mission à faire est
modifiable facilement).

Pourquoi coder un jeu dans ce style : 
J'ai voulu coder le plus possible sans aide extérieure, notamment de l'IA. Elle m'a cependant aidé pour les effets visuels, sonores, et pour
débugguer. Mise à part cela, les missions codées ont été assez simples pour pouvoir les coder quasiment tout seul.

6 missions de types différents ont été implémentées, prenons l'une d'elle afin de la décortiquer ligne par ligne : 

mission_grep_cp() {
    clear
    local b=true
    idx=$(( RANDOM % ${#noms[@]} ))
    log_file="${noms[$idx]}.log"
    idx2=$(( RANDOM % ${#noms[@]} ))
    critical_file="${noms[$idx2]}.data"
    idx_id=$(( RANDOM % ${#IDs[@]} ))
    backup_dir="backup_${IDs[$idx_id]}"
    while $b; do
		echo -e "${YELLOW}"
        type_effect "Mission !"
		echo -e "${NC}"
        type_effect "Ton PC a créé un fichier de données critique, mais a caché son nom dans le fichier de log '$log_file'."
        type_effect "La ligne contenant le nom du fichier est marquée par le mot-clé 'CRITICAL_FILE'. Affiche cette ligne pour découvrir le nom."
        read cmd
        if [[ "$cmd" == "grep CRITICAL_FILE $log_file" ]]; then
            type_effect "Ligne trouvée -> CRITICAL_FILE_LOCATION=$critical_file"
            local b2=true
            while $b2; do
                type_effect "Parfait ! Maintenant, copie ce fichier dans le répertoire '$backup_dir' avant sa corruption !"
                read cmd2
                if [[ "$cmd2" == "cp $critical_file $backup_dir" ]]; then
                    type_effect "problème résolu !"
                    return 0
                elif [[ "$cmd2" == "skip" ]]; then
                    type_effect "Tu es tombé bien bas(h)..."
                    return 1
                else
                    echo -e "${RED}\aMauvaise commande ! Le fichier est sur le point d'être corrompu, vite !${NC}"
                fi
            done
        elif [[ "$cmd" == "skip" ]]; then
            type_effect "Tu es tombé bien bas(h)..."
            return 1
        else 
            echo -e "${RED}\aLe PC est toujours en train d'accomplir sa métamorphose en grille pain, Réessaie${NC}"
        fi
    done
}

La mission et le jeu ne fonctionne qu'avec des commandes bash simulées pour une facilité d'implémentation
les première lignes servent à :
- réinitialiser la fenetre (visuel)
- chaque type_effect précédent un écho sert à utiliser la bonne couleur, NC correspond au blanc mais peut-être facilement changer (effets visuels)
- choisir des noms aléatoires parmi les grands tableaux contenant des suites de caractères aléatoire pour améliorer la rejouabilité(j'ai "triché" en utilisant un générateur aléatoire sur Internet...)
- on fait une première boucle avec le while au cas ou l'utilisateur rentre une commande fausse, le droit à l'erreur est infini. On peut choisir de sauter la mission
en tapant 'skip' si cela est trop dur.
si la commande simulée est correcte, le premier if est validé et nous passons au second et ainsi de suite...
Pour chaque if, une boucle while est implémentée pour ne pas retourner au début de la mission à chaque fois
-à la fin de chaque mission, on gagne +1 si on a réussi, 0 si on a skippé. 

Le jeu propose 3 fins différentes : la parfaite(5/5), la moyenne(2-4/5), la mauvaise(<2)
Certaines missions (surtout les premières missions codées) nécessitent de rentrer plusieurs commandes simulées; chaque commande est séparée du caractère ';'
exemple : ls dossier;cat fichier

Les choses que je n'ai pas pu faire/aurait aimé implémenter:
J'ai échoué à coder avec l'aide de cmatrix et hollywood pour les effets visuels: j'ai utilisé une fonction digital rain qui peut être un peu lourde pour le jeu
quoique facilement modifiable pour la rendre courte
J'aurais aimé coder plus de missions et rajouter des paliers de difficulté pouvant être choisis au début du jeu
Le plus important : j'aurais vraiment aimé que l'on puisse rentrer les commandes dans le terminal au lieu de simplement les simuler, cela aurait été plus simple et surtout 
moins frustrant lorsqu'on rate une commande.
Plus facile à surement implémenter, enlever la mission une fois qu'on l'a déjà réalisé (en l'enlevant du tableau peut etre...) Non fait par manque de temps.

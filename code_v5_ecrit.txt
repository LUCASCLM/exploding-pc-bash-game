    
#!/bin/bash
SCRIPT_DIR=$( cd -- "$( dirname -- "${BASH_SOURCE[0]}" )" &> /dev/null && pwd ) #permet au script de connaitre son propre chemin
AUDIO_FILE="$SCRIPT_DIR/ambiance.wav"


GREEN="\033[32m"
RED="\033[31m"
YELLOW="\033[33m"
CYAN="\033[36m"
NC="\033[0m" #NoColour

type_effect() {
    text="$1"
    delay=0.02 
    for (( i=0; i<${#text}; i++ )); do
        echo -n "${text:$i:1}"
        sleep $delay
    done
    echo ""
}

progress_bar() {
    duration=$1
    message="$2"
    echo -n "$message ["
    for i in {1..20}; do
        echo -n "■"
        sleep $(echo "$duration / 20" | bc -l)
    done
    echo "] terminé."
}

wait_for_enter() {
    echo ""
    read -p "Appuyez sur [Entrée] pour continuer..."
}

#fonction pour créer des visuels - implémentée par IA
digital_rain() {
    local width=$(tput cols)
    local height=$(tput lines)
    # On remet plus de caractères pour un effet plus dense
    local chars="abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789@#$%^&*()"
    
    clear
    tput civis # Cache le curseur
    
    local drops=()
    # CORRECTION : On initialise chaque goutte à une hauteur ALÉATOIRE
    for ((i=0; i<width; i++)); do
        drops[$i]=$((RANDOM % height))
    done

    # CORRECTION : On réduit le nombre d'itérations pour un effet plus court (de 150 à 80)
    for ((i=0; i<20; i++)); do
        for j in "${!drops[@]}"; do
            tput cup ${drops[$j]} $j
            local rand_char=${chars:$((RANDOM % ${#chars})):1}
            echo -e "${GREEN}${rand_char}${NC}"
            
            drops[$j]=$((${drops[$j]} + 1))
            if [[ ${drops[$j]} -gt $height ]]; then
                drops[$j]=0 # On la fait repartir du haut
            fi
        done
        sleep 0.05
    done
    
    tput cnorm # Réaffiche le curseur
}

#Démarrage de l'ambiance sonore (stabilisé) 
if command -v paplay &> /dev/null && [ -f "$AUDIO_FILE" ]; then
    (while true; do paplay "$AUDIO_FILE"; sleep 1; done) &
    sound_pid=$!
    trap "kill $sound_pid 2>/dev/null" EXIT
fi


score=0
total_run=5
played_run=0

#Intro visuelle
digital_rain


echo -e "${GREEN}"
type_effect "=== EXPLODING_PC ==="
echo -e "${GREEN}"
type_effect "Tu es un utilisateur bash, mais ton PC a décidé de s'auto-saboter..."
type_effect "Empêche le avant qu'il ne soit trop tard."
type_effect "Certaines missions contiennent plusieurs étapes, sépare chaque instruction avec un ';'. Exemple: cd Répertoire;cat fichier"
wait_for_enter

noms=("MzQel" "yMcn5" "QGsCL" "ViI0P" "1lWQR" "suII3" "3QJI1" "z6vtN" "6E5X6" "3Lsqc" "SIqF1" "bG7TC" "DHDaM" "L7vMS" "lvj0L" "kvFHI" "exf1J" "cN9xn" "hOkB8" "0ccYy" "d4nOt" "BYlUO" "tslS8" "arviO" "SupIN" "zXN0i" "SakUW" "gSWPi" "pUkJa" "CKDTR" "gE3u8" "5nKt4" "U0GrB" "Nbb7D" "zZXL0" "xP6tN" "qcUU0" "X3eSQ" "kWSZj" "fXvjw" "TWNji" "SMcwa" "l1HDW" "6rwNS" "rAKpc" "weuM4" "EGdyy" "pMwIi" "yDUbU" "eq0RJ" "8Qh6D" "gQMhm" "aEObt" "XbFFX" "QuPIv" "VQGS3" "CtO7w" "8PySO" "ur1rZ" "EwvRO" "gW2Tn" "nUmSN" "IAbXy" "IHoaw" "GQT5D" "uhPJa" "4SdYX" "I93te" "goHSO" "WWkuZ" "nKaWW" "DQ17T" "qDGdJ" "2ZKyN" "TTeOP" "hVGKW" "nZ82L" "dtCJE" "U8j1K" "Imiht" "PhqJ7" "eHqC3" "pbcPI" "1kJdZ" "1IPii" "2zExC" "D2dTN" "0llfe" "j8YHl" "RO2ZS" "OZ0f7" "GXaZ0" "LWx6k" "7d66b" "Fsb8E" "EybTV" "7F9GW" "pPX4a" "aO2vP" "qwV1v" "tZpy8" "5m4i7" "f5EY5" "UTamc" "61n3w" "Mbpa6" "WlwfP" "IXRQR" "N62ps" "8Ooqu" "a10oa" "75sct" "yZxqN" "ACuCN" "lU1rK" "QZ8J5" "QPoxp" "foozk" "n9rMp" "5LNss" "UBlO9" "XzMoc" "WsSUa" "AsS9j" "pViAM" "W5VjY" "k6Mwh" "RcoQh" "puS83" "U0H7T" "YvzNu" "9DJsn" "ZdHOE" "3eVs9" "STCIE" "2gylX" "CwQZf" "WB3Cg" "eZNiH" "NXv8p" "SAFsw" "RRGqu" "4otN1" "0Bale" "NSH6A" "uKRfN" "h8WbD" "4wcyX" "wDz1J" "OiBzp" "VYAvP" "zrQAq" "iCkxg" "YU1dM" "zQDQr" "PEFZm" "zfRNR" "zwWcd" "WfMfv" "ozeVy" "9gu8w" "EVrok" "CrZn7" "Po1gk" "a53ts" "eapxm" "W84SM" "rz6yH" "08Uls" "diNou" "ydGfx" "H8Wy6" "QaaEx" "LXh4S" "D3kvN" "Js2Ik" "LDFOP" "IumuU" "hFFX7" "Cgfpj" "SxFMe" "gyI7c" "xFJin" "3tGCw" "x9a27" "r0ZCQ" "oEmkZ" "uKGVC" "IPsiB" "ng9h4" "cUU6g" "Zor8U" "mlTNU" "0LIxw" "GEGtV" "akHaB" "PM7gK" "yVyu7" "CVb1d" "7HSlb" "lfTHX" "oA1DX" "92TAq" "9tFKS" "gaLwO" "3c9cL" "NGOdO" "EGOAb" "jxl9l" "XtvlC" "VBlqM" "p0dbp" "bq5yx" "VyGm5" "Mrvc2" "PfAd1" "ex7Vt" "0a6dQ" "Q3WOI" "zQLZ9" "mqvVX" "4b6tv" "8T9vd" "HimYN" "YUNTA" "dJqfc" "pl657" "eAaAm" "Q9h8k" "jyEzH" "gBvtp" "Nijo2" "oVJpU" "iJ6qK" "GW4No" "eu2lX" "JeoCi" "JpDL0" "RQFif" "0uRNr" "t4F9z" "0PLmP" "oP0kD" "ZznK0" "zd2cZ" "rIABE" "sT21c" "8kYCf" "bRDJj" "3E7O0" "rq54F" "B8NYs" "Yr3LG" "aRUnP" "Zkwf3" "M6UMz" "acCKT" "V10ty" "BOmrw" "2GqBr" "MzUHh" "q8Ony" "NEW7N" "svCVY" "Db8oS" "niwFK" "tKovj" "n9AhO" "jvGbF" "ZtaK8" "gXKP3" "ba2XA" "7Y5Gl" "mGbbc" "38QCu" "2tC4Z" "9v8nU" "cEVLj" "YbuFz" "FCsXG" "r5kyg" "91Y3v" "RMDXK" "7pOlB" "J24jL" "zptxT" "Cndbh" "WlPQA" "azDWf" "zqr1U" "V14Ys" "dsW0b" "Iw8fX" "0U9Qg" "t2wI5" "TAc1e" "3t4XF" "QJFRE" "f8CIM" "O2P17" "jcadU" "xVUWx" "eZYei" "9OpaF" "LKZEL" "qZhPM" "YBCBN" "r0ntJ" "YCTRz" "vEZDT" "A0udZ" "XAZkc" "mCVc9" "BKCOb" "EdTLA" "fnkBT" "Or4Yi" "ToOD8" "dPXnP" "wSG9D" "vKwvz" "khsbo" "rbZA9" "oc7MY" "FiI21" "rd7bl" "CQv6V" "vz12P" "LRb9Q" "LT765" "ndDaP" "PuEDC" "CRpHK" "krfPI" "VZ759" "oQalQ" "dCurk" "14b6Z" "vuPn4" "vBrSU" "8zEWF" "5ZIzr" "TR8X4" "Vs1XK" "2MUzd" "TdgdT" "lieK3" "UHefJ" "U8o10" "Tj6C7" "y4PIT" "Gl7hr" "8bntR" "rA8Bo" "Y6JZG" "IfI5q" "0ACMD" "Ja5fy" "CgQNy" "pgjaM" "Y5wov" "S9GNw" "g2dkP" "TqXcO" "vy6mq" "Yyzy1" "xrYRW" "6dULt" "JqFOg" "rGqXN" "sXg1z" "QRBLT" "yJt3k" "ZGrB8" "DV72x" "U4C2s" "xvs8W" "yfUMp" "bFCDs" "cHtvD" "1SUe6" "SB299" "56RL3" "tBfKW" "4XzSP" "cpAZq" "7LMDJ" "M3W0D" "MmYhU" "Jv2Pm" "Z8WKP" "uBHrl" "8gAwr" "DtkaS" "K6DJ5" "H7kwE" "8x2kY" "IsQvO" "SKlUS" "SbR7c" "HewN6" "CGrda" "ue2tG" "ubpHj" "nAeBG" "gco9u" "AyGn3" "NWRfY" "g0jyQ" "zPMz9" "13mX8" "kDjQ4" "J7DOe" "wRqMw" "hjWgp" "AUGtQ" "dYK16" "6nErp" "d4LFX" "6MOxR" "gsQoj" "1o9Pk" "sABSv" "FGjHb" "GUCjM" "8zcrF" "c2QOU" "oxmNH" "E0bVO" "hGjnl" "5InXu" "CQeoI" "kHryW" "jGrol" "3sFps" "MyHRo" "dRjiS" "NnFuy" "i3R42" "Unj9N" "1YXJz" "rCjVJ" "yTcLp" "PaBrF" "En3fj" "tYhoh" "F46MQ" "vONeI" "L9mBH" "J9dC0" "pI9Ks" "V9qZ6" "q82zM" "VmOEr" "HO1s5" "9LsiA" "GvRyQ" "mrklD" "X0rj6" "HZyVq" "Hyl6v" "W5z9A" "ShXJ7" "NuLz6" "Fx9SU" "butMt" "tpDF9" "9GLLJ" "8JLfi" "ouHUA" "xVImi" "D4UGk" "iFrvP" "kxE6t" "HEL6f" "1mgDS" "i6ruZ" "VwX0r" "EGSv5" "4loeB" "cUZ7c" "S8qQ6" "u5xs1" "Z40GG" "cfFkS" "ZI92W" "5HJWW" "8Mq7d" "ImSRy" "mcGR5" "lft30" "uVqcI" "kTLt8" "Afc86" "ZRIBn" "aoP9v" "FQzmj" "DO26F" "tbL2c" "FPDzI")
IDs=("09741" "41141" "91454" "73102" "82449" "66292" "50476" "12061" "21101" "42294" "83898" "47376" "91473" "98439" "95087" "46434" "58461" "01100" "47790" "08570" "95053" "19575" "85326" "56625" "30491" "93022" "44843" "03773" "30832" "42196" "44164" "77000" "63235" "51431" "16429" "69897" "66690" "34617" "33971" "31769" "72884" "33750" "11073" "99199" "16524" "54272" "99892" "16164" "90095" "08592" "88797" "43789" "18713" "89118" "93633" "20149" "65108" "98904" "52489" "22821" "18767" "31282" "55150" "15162" "56044" "78337" "82305" "46160" "45255" "97528" "30087" "03462" "32354" "52943" "59412" "46222" "40349" "04402" "24575" "87801" "69563" "12188" "28237" "50504" "79490" "41027" "66094" "64938" "10795" "99488" "77789" "05929" "89356" "49127" "36145" "57654" "27679" "50784" "85972" "91822" "99384" "38230" "73333" "64499" "67118" "74640" "94233" "96138" "83905" "68559" "06996" "23204" "99493" "05923" "41198" "78059" "99896" "59782" "43322" "23632" "13244" "17985" "15048" "47333" "88250" "38140" "43576" "52137" "43364" "31703" "21044" "75047" "43519" "62189" "21063" "84514" "49779" "92202" "46177" "43598" "91573" "57176" "81769" "90886" "93058" "44879" "12900" "53187" "11786" "56064" "25653" "82090" "68802" "10180" "06781" "90289" "93341" "66985" "93281" "48845" "03392" "07282" "56666" "91362" "44548" "48968" "88153" "63203" "10009" "85118" "80672" "59274" "20193" "14762" "28637" "47682" "13044" "91522" "06060" "50019" "88732" "66732" "50107" "81458" "63444" "77258" "85066" "27929" "05661" "24944" "60908" "12304" "75878" "77097" "07181" "62135" "34424" "76992" "12571" "36134" "54249" "69343" "39123" "95060" "64755" "44268" "42075" "38612" "93866" "01142" "92683" "66077" "99784" "49760" "25249" "39665" "40545" "54224" "58539" "25219" "71353" "74725" "56833" "37484" "07157" "92826" "63027" "54939" "28118" "20440" "59558" "57450" "03809" "58437" "56873" "37488" "41628" "75348" "82493" "41755" "17706" "03627" "06118" "08676" "84018" "92672" "47086" "51483" "21283" "25651" "52569" "13292" "38405" "99905" "91100" "30982" "10497" "73244" "86523" "65350" "21282" "32955" "81356" "37252" "43970" "92133" "58716" "55849" "60010" "24601" "21566" "01963" "71778" "30247" "58774" "64915" "50099" "43742" "19582" "50536" "43894" "56782" "91924" "26864" "06352" "73979" "54903" "79276" "79757" "62025" "25135" "99052" "30526" "14203" "04139" "25127" "49192" "25262" "29826" "85819" "72956" "58709" "88494" "14964" "79419" "49784" "91656" "26175" "30804" "30793" "52906" "03877" "90388" "90092" "72069" "97398" "70843" "45933" "34419" "47448" "94837" "36555" "79674" "42473" "29406" "94428" "09440" "18628" "06699" "55976" "83783" "75664" "40296" "70602" "94956" "33479" "52233" "35509" "68889" "18639" "64821" "87904" "99459" "71612" "03556" "12854" "20602" "78090" "89610" "17941" "41216" "16748" "67409" "87818" "85533" "08402" "73505" "08694" "60466" "76249" "95630" "43600" "55915" "58701" "28642" "76563" "82684" "05278" "27221" "30567" "09854" "68638" "48405" "49457" "03796" "21887" "06902" "84963" "56322" "76506" "90215" "22715" "70146" "76325" "43818" "75752" "64254" "15929" "16219" "14310" "31786" "13298" "72843" "64022" "48827" "67407" "97688" "08089" "71693" "17615" "24934" "92396" "39136" "01209" "88127" "67916" "60126" "20740" "67874" "04129" "61239" "33154" "48604" "80360" "81530" "82033" "40581" "30959" "39062" "31742" "92074" "41369" "30243" "20909" "16284" "50009" "77465" "56781" "93800" "36852" "22882" "21460" "23206" "18535" "36558" "50778" "87658" "63551" "33649" "59941" "31876" "24245" "72463" "79844" "82393" "18264" "24712" "08069" "70828" "51509" "27956" "22362" "60856" "23986" "53401" "14977" "07393" "13522" "82337" "70971" "98088" "39084" "74349" "17124" "23641" "04465" "56672" "29720" "42141" "89034" "21171" "86047" "99652" "12417" "29421" "22660" "11177" "47074" "63623" "09740" "46212" "33462" "52247" "01052" "40026" "04402" "69215" "65305" "40831" "48003" "26912" "87534" "00509" "02630" "35138" "87076" "74512" "96112" "81234" "58287")

mission_pid_kill() {
	clear
	local b=true
	idx=$(( RANDOM % ${#noms[@]} ))
 	fichier_name="${noms[$idx]}"
	idx=$(( RANDOM % ${#IDs[@]} ))
 	ID_name="${IDs[$idx]}"
	while $b; do
		echo -e "${YELLOW}"
		type_effect "Mission !"
		echo -e "${NC}"
		type_effect "Ton PC a codé un processus malveillant dont l'id est dans un fichier nommé '$fichier_name.txt'."
		type_effect "Affiche l'id puis supprime le (Par défaut, le numéro ID sera '$ID_name')."
		read cmd
		if [[ "$cmd" == "cat $fichier_name.txt;kill $ID_name" ]]; then
			type_effect "problème résolu !"
			return 0
		elif [[ "$cmd" == "skip" ]]; then
			type_effect "Tu es tombé bien bas(h)..."
			return 1
		else 
			echo -e "${RED}\aLe PC est toujours en train d'accomplir sa métamorphose en grille pain, Réessaie${NC}"
		fi
	done
}

mission_cmod_user() {
    clear
    local b=true
    while $b; do
		echo -e "${YELLOW}"
		type_effect "Mission !"
		echo -e "${NC}"
		type_effect "Ton PC s'est donné lui même les droits sur le fichier gros_bouton_rouge.exe."
		type_effect "Mets-toi en propiétaire du fichier en tant que 'bashelord' puis copie le dans le répertoire 'confidentiel'."
		read cmd
		if [[ "$cmd" == "chown bashelord gros_bouton_rouge.exe;cp gros_bouton_rouge.exe confidentiel" ]]; then
			type_effect "problème résolu !"
			return 0
		elif [[ "$cmd" == "skip" ]]; then
			type_effect "Tu es tombé bien bas(h)..."
			return 1
		else 
			echo -e "${RED}\aLe PC est toujours en train d'accomplir sa métamorphose en grille pain, Réessaie${NC}"
		fi
    done
}

mission_tar() {
    clear
    local b=true
    idx=$(( RANDOM % ${#noms[@]} ))
    fichier_name="${noms[$idx]}"
	idx2=$(( RANDOM % ${#noms[@]} ))
    fichier_name2="${noms[$idx2]}"
    while $b; do
		echo -e "${YELLOW}"
		type_effect "Mission !"
		echo -e "${NC}"
		type_effect "Ton PC a décidé d'archiver ton mot de passe dans un fichier intitulé '$fichier_name.tar'."
		type_effect "Désarchive ce fichier, va dans le répertoire créé et affiche ton mot de passe (contenu dans le fichier '$fichier_name2')."
		read cmd
		if [[ "$cmd" == "tar -xvf $fichier_name.tar;cd $fichier_name;cat $fichier_name2" ]]; then
			type_effect "problème résolu !"
			return 0
		elif [[ "$cmd" == "skip" ]]; then
			type_effect "Tu es tombé bien bas(h)..."
			return 1
		else 
			echo -e "${RED}\aLe PC est toujours en train d'accomplir sa métamorphose en grille pain, Réessaie${NC}"
		fi
    done
}

mission_rm() {
    clear
    local b=true
    idx=$(( RANDOM % ${#noms[@]} ))
    fichier_name="${noms[$idx]}"
    idx=$(( RANDOM % ${#IDs[@]} ))
    ID_name="${IDs[$idx]}"
    while $b; do
        echo -e "${YELLOW}"
		type_effect "Mission !"
		echo -e "${NC}"
        type_effect "Ton PC a généré un fichier suspicieux sobrement intitulé '$fichier_name.exe'."
		type_effect "Crée un répertoire '$ID_name' et déplace ce fichier dedans."
        read cmd
        if [[ "$cmd" == "mkdir $ID_name;mv $fichier_name.exe $ID_name" ]]; then
            local b2=true
            while $b2; do
                type_effect "Bien. Maintenant, lis le fichier."
                read cmd2
                if [[ "$cmd2" == "cat $fichier_name.exe" ]]; then
                    local b3=true
                    while $b3; do
                        type_effect "C'est un virus ! supprime le vite !"
                        read cmd3
                        if [[ "$cmd3" == "rm $fichier_name.exe" ]]; then
                            type_effect "problème résolu !"
							return 0
                        elif [[ "$cmd3" == "skip" ]]; then
                            type_effect "Tu es tombé bien bas(h)..."
							return 1
                        else
                            echo -e "${RED}\aLe PC est toujours en train d'accomplir sa métamorphose en grille pain, Réessaie${NC}"
                        fi
                    done
                elif [[ "$cmd2" == "skip" ]]; then
                    type_effect "Tu es tombé bien bas(h)..."
					return 1
                else 
                    echo -e "${RED}\aLe PC est toujours en train d'accomplir sa métamorphose en grille pain, Réessaie${NC}"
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

mission_ps_chmod() {
    clear
    local b=true
    idx=$(( RANDOM % ${#noms[@]} ))
    script_name="${noms[$idx]}.sh"
    while $b; do
		echo -e "${YELLOW}"
        type_effect "Mission !"
		echo -e "${NC}"
        type_effect "Un script auto-exécutable nommé '${script_name}' est en train de corrompre des fichiers."
        type_effect "D'abord, affiche la ligne du processus pour confirmer qu'il est bien actif."
        read cmd
        if [[ "$cmd" == "ps aux | grep $script_name" ]]; then
            type_effect "Processus confirmé ! Il est actif !"
            local b2=true
            while $b2; do
                type_effect "Maintenant, neutralise le script en lui retirant TOUTES ses permissions d'exécution."
                read cmd2
                if [[ "$cmd2" == "chmod a-x $script_name" ]]; then
                    type_effect "problème résolu !"
                    return 0
                elif [[ "$cmd2" == "skip" ]]; then
                    type_effect "Tu es tombé bien bas(h)..."
                    return 1
                else
                    echo -e "${RED}\aMauvaise commande ! Le script continue de faire des dégâts !${NC}"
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



missions=(mission_pid_kill mission_cmod_user mission_tar mission_rm mission_grep_cp mission_ps_chmod)


while ((played_run < total_run)); do
	((played_run++))
	
	clear
	progress_bar 1 "Analyse du sytème..."
	echo -e "${RED}"
	progress_bar 2 "VULNERABILITE DETECTEE... REPARATION REQUISE"
	echo -e "${NC}"
	
    # --- Effet visuel remplacé par notre fonction fiable ---
    type_effect "Lancement de l'interface de contre-mesure..."
    sleep 1
    digital_rain # Plus de dépendance à hollywood !

	idx=$(( RANDOM % ${#missions[@]} ))
  	func="${missions[$idx]}"
  	$func
  	res=$?
  	if (( res == 0 )); then
		echo -e "${GREEN}"
    	type_effect "Bravo, mission réussie ! +1 point."
		echo -e "${NC}"
    	((score++))
  	else
		echo -e "${RED}"
   	 	type_effect "Échec de la mission. 0 point"
		echo -e "${NC}"
  	fi
  	
    wait_for_enter
done

clear
echo ""
echo -e "${CYAN}===== FIN DE PARTIE =====${NC}"
echo "Score final : $score / $total_run"
if (( score == total_run )); then
  echo -e "${GREEN}"
  type_effect "C'est bien, tu vas pouvoir jouer à Fortnite sans bugs !"
  echo -e "${NC}"
  if command -v catimg &> /dev/null; then catimg fortnite2.png; fi
elif (( score >= (total_run/2) )); then
  echo -e "${YELLOW}"
  type_effect "Ton PC s'est partiellement détruit, il est presque à boot... REINITIALISE LE"
  echo -e "${NC}"
  if command -v img2txt &> /dev/null; then img2txt WIN.png; fi
else
  echo -e "${RED}"
  type_effect "Ton PC a explosé et crée une supernova destructrice qui a éradiquée toute l'humanité... "
  echo -e "${NC}"
  if command -v img2txt &> /dev/null; then img2txt FAIL2.png; fi
fi

if [ ! -z "$sound_pid" ]; then
    kill $sound_pid 2>/dev/null
fi

  

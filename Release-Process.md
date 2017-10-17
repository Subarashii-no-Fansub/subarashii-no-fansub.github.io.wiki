Voici le processus de nos _releases_ :

1. Récupération de l'_ass_ et de la vidéo d'une _release_ d'un groupe anglophone et renommé (FFF, Commie, Vivid)
1. Traduction, édition, vérification, etc (cf the [Fansub Process](https://github.com/Subarashii-no-Fansub/subarashii-no-fansub.github.io/wiki/Fansub-Process))
1. Muxage de notre fichier .ass avec la vidéo (avec [ce script](https://github.com/Subarashii-no-Fansub/Encodage/blob/master/mkv2mkv.sh)) ; [ajout des polices](https://github.com/Subarashii-no-Fansub/Font_adding/blob/master/font_adding.sh) si besoin (et du coup re-calcul du CRC32)
1. [Création torrent](https://github.com/Subarashii-no-Fansub/Torrent) et publication (Nyaa.si & Tokyo Toshokan)
1. Mise à jour du fichier magnet à l'aide de (https://nutbread.github.io/t2m/)[https://nutbread.github.io/t2m/]
1. Mise à jour du sync
1. Mise à jour de l'avancement
1. Mise à jour du site
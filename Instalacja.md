Kroki wymagane do uruchomienia projektu PUTAR:

1. Ściągnięcie projektu PUTSLAM z strony: https://github.com/LRMPUT/PUTSLAM

2. Dokonać instalacji projektu PUTSLAM poprzez polecenie:
sudo make install

3. Następnie należy skopiować wszystkie biblioteki libs korzystając z uprawnień administratora z katalogu:
PUTSLAM/3rdParty/OpenNI2/Lib

do folderu:
/usr/local/lib

4. Następnym krokiem jest skopiowanie wszystkich plików korzystając z uprawnień administratora z katalogu:
PUTSLAM/3rdParty/OpenNI2/Include

do folderu:
/usr/local/include

5. Gdy mamy ukończone poprzednie kroki, to możemy skompliować projekt PUTAR.
### Pobieranie Repozytorium
- `git init .`
- `git clone --recursive https://github.com/Dyzio18/office-management-system.git`

### Uruchomienie projektu w IntelliJ
- W oknie startowym naciskmy "import project" i klikamy "next"
- Ustawiamy SDK 1.8
- Konfigurujemy debuger: Run->Edit Configurations...->Alt+Insert->Application
- Ustawiamy w zakładce Configuration->Main class: Application.Main
- Oraz JRE na 1.8 i klikamy Apply i OK

### Tworzenie i ustawienie nowego brancha
- `cd office-management-system/`
- `git branch`
- `git branch -a`
- `git checkout -b <branch_name>`
- `git checkout <branch_name>`
- `git pull origin dev`

### Wrzucanie commita
- `cd office-management-system/`
- `git status`
- `git add plik1 plik2 plik3`
- `git commit -m 'Nazwa Commita'`
- `git push`
- `git push --set-upstream origin <branch_name>`
-------------------------------------------------
- `git checkout -- <filename>`  - wycofanie lokalnych zmian
# Com pujar un projecte a GitHub (guia bàsica)

Guia mínima per pujar una carpeta de projecte a GitHub. Sense branques ni control de versions: només pujar el projecte.

---

## 0. Abans de començar (només la primera vegada)

Tenir Git instal·lat. Comprova-ho:

```bash
git --version
```

Digues a Git qui ets (només cal fer-ho una vegada a l'ordinador):

```bash
git config --global user.name "El Teu Nom"
git config --global user.email "el-teu-correu@exemple.com"
```

> Utilitza el mateix correu que tens a GitHub.

---

## 1. Crear el repositori a GitHub

1. Entra a [github.com](https://github.com) i inicia sessió.
2. Prem **New** (o **+ → New repository**).
3. Posa-li un nom, per exemple `ra2_1_activitat3`.
4. **No** marquis cap opció d'afegir README, .gitignore o llicència (el vols buit).
5. Prem **Create repository**.

---

## 2. Generar la clau SSH (només una vegada per ordinador)

La clau SSH és el que fa que GitHub confiï en el teu ordinador **sense haver de posar usuari i contrasenya cada vegada**.

### 2.1 Generar la clau

```bash
ssh-keygen -t ed25519 -C "el-teu-correu@exemple.com"
```

Et farà tres preguntes. A les tres pots prémer **Enter**:

- *Where to save the key?* → Enter (ubicació per defecte)
- *Passphrase?* → Enter (sense contrasenya) o posa-n'hi una si vols més seguretat
- *Same passphrase again?* → Enter

Es creen dos fitxers a la carpeta `.ssh`:

| Fitxer | Què és | Es comparteix? |
|---|---|---|
| `id_ed25519` | Clau **privada** | **MAI** |
| `id_ed25519.pub` | Clau **pública** | Sí, aquesta és la que puges a GitHub |

### 2.2 Copiar la clau pública

Mostra-la per pantalla i copia-la sencera (comença per `ssh-ed25519` i acaba amb el teu correu):

- **Linux / macOS / Git Bash:**
  ```bash
  cat ~/.ssh/id_ed25519.pub
  ```
- **Windows (PowerShell):**
  ```powershell
  type $env:USERPROFILE\.ssh\id_ed25519.pub
  ```

### 2.3 Afegir-la a GitHub

1. A GitHub, clica la teva foto (a dalt a la dreta) → **Settings**.
2. Al menú de l'esquerra: **SSH and GPG keys**.
3. Prem **New SSH key**.
4. **Title:** un nom per reconèixer l'ordinador (ex. `Portàtil classe`).
5. **Key type:** *Authentication Key*.
6. **Key:** enganxa-hi la clau que has copiat.
7. Prem **Add SSH key**.

### 2.4 Comprovar que funciona

```bash
ssh -T git@github.com
```

- La primera vegada preguntarà si vols continuar connectant. Escriu `yes` i Enter.
- Si tot va bé, veuràs un missatge com: `Hi el-teu-usuari! You've successfully authenticated...`

Un cop fet això, **no cal repetir-ho** a aquest ordinador: GitHub ja confiarà en ell cada vegada.

---

## 3. Pujar el projecte

### 3.1 Obre la terminal a la carpeta principal del projecte

Per exemple, a la carpeta `mi-proyecto/`. Obre-hi la terminal (o fes `cd` fins a ella).

### 3.2 Inicialitza Git

```bash
git init
```

### 3.3 Afegeix tots els fitxers

```bash
git add .
```

El `.` vol dir "tots els fitxers i subcarpetes d'aquesta carpeta".

Pots comprovar què es pujarà amb:

```bash
git status
```

### 3.4 Fes el primer commit

```bash
git commit -m "Primer commit"
```

### 3.5 Connecta la carpeta amb el repositori de GitHub

Utilitza la URL **SSH** del teu repositori (format `git@github.com:USUARI/REPOSITORI.git`):

```bash
git remote add origin git@github.com:dam-0489-ui/ra2_1_activitat3
```

> **Si ja havies afegit el remot amb la URL `https://...`**, canvia'l a SSH amb:
> ```bash
> git remote set-url origin git@github.com:dam-0489-ui/ra2_1_activitat3
> ```

Pots comprovar que s'ha guardat bé:

```bash
git remote -v
```

### 3.6 Puja el projecte

```bash
git branch -M main
git push -u origin main
```

Si tot ha anat bé, refresca la pàgina del repositori a GitHub i hi veuràs els teus fitxers.

---

## Resum ràpid

```bash
# Només la primera vegada a l'ordinador
ssh-keygen -t ed25519 -C "el-teu-correu@exemple.com"
cat ~/.ssh/id_ed25519.pub        # copiar i afegir a GitHub → Settings → SSH and GPG keys
ssh -T git@github.com            # comprovar

# Per cada projecte
git init
git add .
git commit -m "Primer commit"
git remote add origin git@github.com:USUARI/REPOSITORI
git branch -M main
git push -u origin main
```

---

## Errors habituals

| Missatge | Solució |
|---|---|
| `Permission denied (publickey)` | La clau no està afegida a GitHub o has copiat la privada en lloc de la `.pub`. Repeteix el pas 2. |
| `remote origin already exists` | Ja havies afegit un remot. Utilitza `git remote set-url origin ...` |
| `nothing to commit` | Has oblidat fer `git add .` o la carpeta és buida. |
| `Author identity unknown` | Falta fer el `git config --global user.name/email` del pas 0. |

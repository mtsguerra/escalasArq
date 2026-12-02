# Escalas Arq

App Android com a calculadora do programa (Ficha do 2.º Exercício, Projeto 3, FAUP 2026-27) e um conversor de escalas.

Não precisas de editor, IntelliJ, Android Studio nem de saber programar. Só de um computador, de um telemóvel Android e de internet.

## Instalar (a partir do computador)

Funciona em Windows, Mac e Linux. O computador descarrega o ficheiro e o telemóvel instala-o.

### 1. Descarregar o APK no computador

1. Abre https://github.com/mtsguerra/escalasArq/releases
2. Na versão mais recente (a primeira da lista), abre **Assets**.
3. Clica em **`escalas-arq.apk`**. O ficheiro vai para a pasta **Transferências** (Downloads).

### 2. Passar o ficheiro para o telemóvel

Escolhe **uma** destas formas:

- **Cabo USB**
  1. Liga o telemóvel ao computador e, no telemóvel, escolhe **Transferência de ficheiros**.
  2. Copia o `escalas-arq.apk` para a pasta **Download** do telemóvel.
  3. No Mac, precisas primeiro da app gratuita *Android File Transfer*.
- **Sem cabo**: envia o ficheiro para ti próprio por email, WhatsApp/Telegram ou Google Drive e abre-o no telemóvel.

### 3. Instalar no telemóvel

1. No telemóvel, abre a app **Ficheiros → Download** e toca em `escalas-arq.apk`.
2. Se o Android disser que a instalação está bloqueada:
   - Toca em **Definições**.
   - Ativa **Permitir desta fonte**.
   - Volta atrás e toca em **Instalar**.
3. Se aparecer o aviso do **Google Play Protect** ("app não verificada"), toca em **Instalar mesmo assim**.
4. Toca em **Abrir**. A app "Escalas Arq" fica no ecrã de aplicações.

### Alternativa: instalar por cabo com `adb`

Para quem prefere linha de comandos.

1. No telemóvel: **Definições → Sobre o telefone**, toca 7 vezes em **Número da compilação**.
2. Em **Definições → Opções de programador**, ativa **Depuração USB**.
3. Instala o `adb`:
   - Windows: descarrega as [platform-tools](https://developer.android.com/tools/releases/platform-tools) e descompacta.
   - Mac: `brew install android-platform-tools`
   - Linux: `sudo apt install adb`
4. Liga o telemóvel por USB e aceita "Permitir depuração USB".
5. Na pasta do APK, corre `adb devices` (o telemóvel deve aparecer) e depois:

```
adb install escalas-arq.apk
```

## Instalar só com o telemóvel

Sem computador: no telemóvel, abre https://github.com/mtsguerra/escalasArq/releases, toca em `escalas-arq.apk` (em **Assets**) e segue o passo 3 acima. Se o browser avisar que o ficheiro "pode ser perigoso", toca em **Descarregar na mesma**.

## Atualizar

Descarrega o `escalas-arq.apk` da versão nova e instala por cima (ou `adb install -r escalas-arq.apk`). Os dados mantêm-se.

## Problemas comuns

| Problema | Solução |
|---|---|
| Não encontro o ficheiro no telemóvel | App **Ficheiros → Download** |
| "App não instalada" | Desinstala a versão antiga e instala de novo |
| Não aparece a opção de fontes desconhecidas | Definições → Apps → Acesso especial → Instalar apps desconhecidas |
| O telemóvel não aparece no computador por USB | Muda o modo USB para **Transferência de ficheiros** e experimenta outro cabo |
| Estou num iPhone | Não funciona: o APK é só para Android |

## Para quem mantém o código

O código da app está em `www/index.html`. O APK é gerado pelo GitHub Actions (`.github/workflows/apk.yml`).

**Publicar uma versão nova** (aparece em Releases):

```
git tag v1.0.1 && git push origin v1.0.1
```

**Só gerar o APK, sem publicar**: no GitHub, **Actions → APK → Run workflow**. O APK fica nos artefactos da execução.

**Compilar localmente** (opcional): requer [Node 20](https://nodejs.org), [JDK 17](https://adoptium.net) e o [Android SDK](https://developer.android.com/studio) com `ANDROID_HOME` definido.

```
git clone https://github.com/mtsguerra/escalasArq.git
cd escalasArq
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug        # no Windows: gradlew.bat assembleDebug
```

O APK fica em `android/app/build/outputs/apk/debug/app-debug.apk`.

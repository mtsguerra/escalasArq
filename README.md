# Escalas Arq

App Android com a calculadora do programa (Ficha do 2.º Exercício, Projeto 3, FAUP 2026-27) e um conversor de escalas.

## Instalar no telemóvel (Android)

Não precisas de computador, IntelliJ nem Android Studio. Só do telemóvel e de internet.

### Passo a passo

1. **Abre a página de downloads**: https://github.com/mtsguerra/escalasArq/releases
2. Na versão mais recente (a primeira da lista), abre a secção **Assets**.
3. Toca em **`escalas-arq.apk`** para descarregar.
   - Se o browser avisar que "este tipo de ficheiro pode ser perigoso", toca em **Descarregar na mesma**. É normal para apps fora da Play Store.
4. Quando terminar, toca em **Abrir** na notificação (ou procura o ficheiro na app **Ficheiros → Transferências**).
5. Se o Android disser que a instalação está bloqueada:
   - Toca em **Definições**.
   - Ativa **Permitir desta fonte** (para o browser ou gestor de ficheiros que estás a usar).
   - Volta atrás e toca em **Instalar**.
6. Se aparecer o aviso do **Google Play Protect** ("app não verificada"), toca em **Instalar mesmo assim**.
7. Toca em **Abrir**. A app "Escalas Arq" fica no ecrã de aplicações.

## Instalar a partir do computador (Windows, Mac ou Linux)

O APK instala-se sempre no telemóvel Android; o computador serve para descarregar e enviar o ficheiro.

### Opção A: enviar o ficheiro (a mais simples)

1. No computador, abre https://github.com/mtsguerra/escalasArq/releases e descarrega `escalas-arq.apk` da versão mais recente.
2. Passa o ficheiro para o telemóvel de uma destas formas:
   - **Cabo USB**: liga o telemóvel, escolhe "Transferência de ficheiros" e copia o APK para a pasta **Download**. No Mac, precisas primeiro da app gratuita *Android File Transfer*.
   - **Sem cabo**: envia-o para ti próprio por email, WhatsApp/Telegram ou Google Drive e descarrega-o no telemóvel.
3. No telemóvel, abre o ficheiro (app **Ficheiros → Download**) e segue os passos 5 a 7 da secção anterior.

### Opção B: instalar por cabo com `adb`

1. No telemóvel: **Definições → Sobre o telefone**, toca 7 vezes em **Número da compilação** para ativar o modo de programador.
2. Em **Definições → Opções de programador**, ativa **Depuração USB**.
3. Instala o `adb` (parte das *platform-tools* do Android):
   - Windows: descarrega https://developer.android.com/tools/releases/platform-tools e descompacta.
   - Mac: `brew install android-platform-tools`
   - Linux: `sudo apt install adb`
4. Liga o telemóvel por USB e aceita o pedido "Permitir depuração USB".
5. Confirma que o telemóvel aparece com `adb devices` e instala:

```
adb install escalas-arq.apk
```

Para atualizar por cima de uma versão já instalada: `adb install -r escalas-arq.apk`.

### Opção C: compilar o APK no computador

Só é preciso se quiseres alterar a app. Requisitos: [Node 20](https://nodejs.org), [JDK 17](https://adoptium.net) e o [Android SDK](https://developer.android.com/studio) (vem com o Android Studio; define `ANDROID_HOME`).

```
git clone https://github.com/mtsguerra/escalasArq.git
cd escalasArq
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug        # no Windows: gradlew.bat assembleDebug
```

O APK fica em `android/app/build/outputs/apk/debug/app-debug.apk`. Instala-o com a Opção A ou B.

## Atualizar

Descarrega o `escalas-arq.apk` da versão nova e instala por cima. Os dados mantêm-se.

## Problemas comuns

| Problema | Solução |
|---|---|
| Não encontro o ficheiro descarregado | App **Ficheiros → Transferências** |
| "App não instalada" | Desinstala a versão antiga e instala de novo |
| Não aparece a opção de fontes desconhecidas | Definições → Apps → Acesso especial → Instalar apps desconhecidas |
| Estou num iPhone | Não funciona: o APK é só para Android |

## Para quem mantém o código

O APK é gerado pelo GitHub Actions (`.github/workflows/apk.yml`). O código da app está em `www/index.html`.

**Publicar uma versão nova** (aparece em Releases):

```
git tag v1.0.1 && git push origin v1.0.1
```

**Só gerar o APK, sem publicar**: no GitHub, separador **Actions → APK → Run workflow**. O APK fica nos artefactos da execução.

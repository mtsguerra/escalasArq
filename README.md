# Escalas Arq

App Android com a calculadora do programa (Ficha do 2.º Exercício, Projeto 3, FAUP 2026-27) e um conversor de escalas.

Não precisas de editor, IntelliJ, Android Studio nem de saber programar. Só de um computador, de um telemóvel Android e de internet.

## Instalar no computador (para usar no computador)

Funciona em Windows, Mac e Linux. Há duas formas: a mais simples abre a app no browser; a outra instala o APK num emulador Android.

### Opção 1: abrir no browser (a mais simples, sem instalar nada)

1. Abre https://github.com/mtsguerra/escalasArq
2. Clica no botão verde **Code → Download ZIP**.
3. Abre o ZIP descarregado e extrai-o (Windows: botão direito → **Extrair tudo**; Mac: duplo clique).
4. Dentro da pasta extraída, abre a pasta **www** e faz duplo clique em **`index.html`**. A app abre no teu browser (Chrome, Edge, Firefox ou Safari).
5. Opcional: nesse browser, adiciona a página aos favoritos para a abrires depressa.

Funciona sem internet, depois de extraíres o ZIP.

### Opção 2: instalar o APK num emulador Android

Usa o mesmo APK do telemóvel, dentro de um emulador. Exemplo com o BlueStacks (grátis, Windows e Mac):

1. Descarrega e instala o BlueStacks em https://www.bluestacks.com
2. Descarrega o APK: abre https://github.com/mtsguerra/escalasArq/releases, vai a **Assets** da versão mais recente e clica em **`escalas-arq.apk`**.
3. Abre o BlueStacks e espera que o ambiente Android arranque.
4. Arrasta o `escalas-arq.apk` para a janela do BlueStacks (ou usa o ícone **Instalar APK** na barra lateral).
5. A app "Escalas Arq" aparece no ecrã inicial do BlueStacks. Clica para abrir.

Em Linux, usa o [Waydroid](https://waydro.id) e `waydroid app install escalas-arq.apk`.

## Instalar no telemóvel (Android)

### Só com o telemóvel

1. No telemóvel, abre https://github.com/mtsguerra/escalasArq/releases e toca em `escalas-arq.apk` (em **Assets**).
2. Se o browser avisar que o ficheiro "pode ser perigoso", toca em **Descarregar na mesma**.
3. Abre o ficheiro descarregado (notificação, ou app **Ficheiros → Download**) e toca em **Instalar**.
4. Se o Android disser que a instalação está bloqueada: toca em **Definições**, ativa **Permitir desta fonte**, volta atrás e toca em **Instalar**.
5. Se aparecer o aviso do **Google Play Protect**, toca em **Instalar mesmo assim**.
6. Toca em **Abrir**.

### Passando o ficheiro pelo computador

1. Descarrega o `escalas-arq.apk` no computador (ver Opção 2, passo 2).
2. Copia-o para a pasta **Download** do telemóvel por cabo USB (modo **Transferência de ficheiros**; no Mac precisas da app gratuita *Android File Transfer*) ou envia-o para ti próprio por email, WhatsApp ou Google Drive.
3. No telemóvel, abre-o em **Ficheiros → Download** e segue os passos 3 a 6 acima.

Com depuração USB ativa, também podes instalar com `adb install escalas-arq.apk`.

## Atualizar

- **Browser**: descarrega o ZIP outra vez e substitui a pasta.
- **Telemóvel ou emulador**: descarrega o `escalas-arq.apk` da versão nova e instala por cima (ou `adb install -r escalas-arq.apk`). Os dados mantêm-se.

## Problemas comuns

| Problema | Solução |
|---|---|
| Não encontro o ficheiro no telemóvel | App **Ficheiros → Download** |
| O `index.html` abre como texto | Abre com o browser: botão direito → **Abrir com** → Chrome/Edge/Firefox |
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

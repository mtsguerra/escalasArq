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

### Atualizar

Descarrega o `escalas-arq.apk` da versão nova e instala por cima. Os dados mantêm-se.

### Problemas comuns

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

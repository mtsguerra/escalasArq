# Escalas Arq

App Android com a calculadora do programa (Ficha do 2.º Exercício, Projeto 3, FAUP 2026-27) e um conversor de escalas.

## Instalar (grátis, sem IntelliJ nem compilador)

1. No telemóvel Android, abre a página **Releases** deste repositório no GitHub.
2. Descarrega o ficheiro `escalas-arq.apk` da versão mais recente.
3. Abre o ficheiro. Se o Android pedir, permite "Instalar apps de fontes desconhecidas" para o browser ou gestor de ficheiros.
4. Toca em Instalar.

## Para quem mantém o código

O APK é gerado pelo GitHub Actions. Para publicar uma versão nova:

```
git tag v1.0.0 && git push origin v1.0.0
```

Em alternativa, corre o workflow "APK" no separador Actions. O APK fica nos artefactos da execução.
O código da app está em `www/index.html`.

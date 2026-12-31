# RADIO-FM108 AO VIVO

## Estrutura
    settings.gradle.kts, build.gradle.kts, gradle.properties
    gradle/wrapper/gradle-wrapper.properties
    .github/workflows/apk.yml        (gera o APK na nuvem)
    app/build.gradle.kts
    app/src/main/AndroidManifest.xml
    app/src/main/java/br/com/radiofm108/
        Config.kt          endereço e programação
        MainActivity.kt    liga a tela ao player
        PlayerService.kt   reprodução em segundo plano e reconexão
        TelaRadio.kt       interface
    app/src/main/res/      nome, ícone e imagem

## Gerar o APK no Android Studio
1. Extraia o ZIP e use File > Open na pasta RADIO-FM108.
2. Aguarde o Gradle Sync (precisa de internet). Use JDK 17 e Android SDK 35.
3. Menu Build > Build App Bundle(s) / APK(s) > Build APK(s).
4. O arquivo fica em app/build/outputs/apk/debug/app-debug.apk.

## Sem Android Studio (GitHub)
Crie um repositório, envie o conteúdo da pasta (inclusive .github), abra a aba
Actions > Gerar APK e baixe o artefato RADIO-FM108-apk.

## Instalar
Copie o APK para o celular (Android 8 ou superior), toque nele e permita
"instalar apps desconhecidos". É um APK de teste; para a Play Store é preciso
gerar uma versão assinada.

## Transmissão
Toque em "Endereço da transmissão" e cole o link direto do áudio (MP3, AAC ou
.m3u8), fornecido pelo seu servidor. O link da página do site não serve.
O nome da música aparece somente se o servidor enviar essa informação.

## Personalizar
Programação: Config.kt. Imagem: res/drawable/radio_image.xml.

## Testes antes de divulgar
Tocar, bloquear a tela, abrir outro app, desligar e religar a internet.

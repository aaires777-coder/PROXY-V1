# PROXY V1 – Red Edition

Projeto Android Studio (Kotlin) para Android 6.0+; preparado com target Android 10 (API 29).

## O que esta versão faz
- Mostra uma interface vermelha e preta chamada PROXY.
- Abre o aplicativo Proton VPN instalado no aparelho.
- Abre o Free Fire normal (pacote Brasil configurado como `com.dts.freefireth`).
- Verifica se o Android informa que a rede ativa usa transporte VPN.

## Limites importantes
- Este app **não cria um servidor VPN**, não fornece IP/porta e não incorpora servidores da Proton.
- A conexão é feita no aplicativo oficial Proton VPN, manualmente.
- O indicador apenas detecta transporte VPN no Android; não prova qual provedor/servidor está conectado.
- O pacote do Free Fire pode variar por região/versão. Se o botão não abrir o jogo, confirme o pacote instalado e ajuste `freeFirePackage` em `MainActivity.kt`.
- O projeto não altera mira, recoil, arquivos do jogo ou mecanismos antitrapaça.

## Como gerar o APK
1. Instale o Android Studio em um computador.
2. Abra a pasta `PROXY_V1_Android_Project`.
3. Aguarde a sincronização do Gradle.
4. Selecione **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. O APK de teste será gerado em `app/build/outputs/apk/debug/app-debug.apk`.

Para distribuir publicamente, configure assinatura de release e revise os requisitos atuais da Play Store.


## Compilar pelo celular usando GitHub Actions (sem Android Studio)
1. No Chrome, entre em https://github.com e crie uma conta ou entre na sua.
2. Crie um repositório novo chamado `PROXY-V1` (pode ser privado).
3. Envie todos os arquivos e pastas deste ZIP para o repositório, mantendo a estrutura, inclusive `.github/workflows/build-apk.yml`.
4. Abra a aba **Actions** do repositório. Se aparecer um aviso para permitir workflows, confirme.
5. Selecione **Build PROXY APK** e toque em **Run workflow** (ou aguarde a compilação iniciada pelo envio dos arquivos).
6. Quando terminar com sucesso, abra a execução concluída, procure **Artifacts** e baixe `PROXY-V1-debug-APK`.
7. Extraia o ZIP baixado e toque em `app-debug.apk` para instalar. O Android poderá pedir autorização para instalar apps dessa origem.

A compilação é feita nos servidores do GitHub; não é necessário instalar Android Studio no celular. Nunca publique chaves, senhas ou arquivos de configuração privados no repositório.

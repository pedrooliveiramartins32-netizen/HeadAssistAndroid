# Head Assist — Android

Projeto experimental Android nativo (Kotlin), minSdk 29 / Android 10, targetSdk 35.
O código é independente de CPU por ser Kotlin/Java; a instalação usa automaticamente
a ABI suportada pelo dispositivo (ARM64/ARMv7).

## O que está implementado
- Interface com perfis SMG, AR e escopeta.
- Controles de FOV, intensidade e velocidade.
- Captura de tela via MediaProjection.
- Detecção de objetos/pessoas em fluxo com ML Kit.
- Estimativa geométrica da região superior da caixa da pessoa.
- Tentativa de enviar um gesto de arraste por AccessibilityService.

## Limite importante
O ML Kit Object Detection não é um detector anatômico de cabeça. O projeto estima um
ponto próximo ao topo da caixa de uma pessoa; isso pode mirar acima/abaixo da cabeça,
ou detectar incorretamente elementos do jogo. A chamada de gesto é uma tentativa
de entrada Android e não garante que o Free Fire aceite ou interprete o movimento
como controle de mira. Não há garantia de headshot, compatibilidade com todas as
versões do jogo ou funcionamento em partidas.

## Compilar
1. Instale Android Studio (versão compatível com Android Gradle Plugin 8.7.3) e JDK 17.
2. Abra a pasta `HeadAssistAndroid`.
3. Aguarde o Gradle sincronizar dependências.
4. Conecte um aparelho Android 10+ e execute `app`, ou use Build > Build APK(s).
5. APK de debug: `app/build/outputs/apk/debug/app-debug.apk`.

## Primeiro uso
1. Conceda captura de tela.
2. Permita sobreposição, se o Android solicitar.
3. Ative o serviço de acessibilidade "Head Assist".
4. Na tela principal, escolha o perfil e ajuste FOV/intensidade/velocidade.
5. Toque em iniciar e aceite a permissão de captura.

## Verificação
Este ambiente não executou Gradle nem compilou um APK. A compilação e o comportamento
em dispositivo real ainda precisam ser verificados. O serviço de acessibilidade pode
ser bloqueado por configurações do fabricante ou pelo próprio jogo.


## Compilar usando somente o celular (GitHub Actions)
1. No navegador do celular, entre em https://github.com e crie uma conta ou entre.
2. Crie um repositório novo, por exemplo `HeadAssistAndroid`.
3. Extraia o ZIP no celular usando o gerenciador de arquivos.
4. Envie o conteúdo da pasta para o repositório mantendo a estrutura de pastas.
   Se o site móvel não permitir enviar a pasta inteira, use o GitHub no navegador em
   modo para computador ou envie os arquivos em lotes.
5. Abra a aba **Actions** do repositório.
6. Se solicitado, habilite GitHub Actions.
7. Selecione **Build Android APK** e toque em **Run workflow**.
8. Quando terminar com sucesso, abra a execução e baixe o artefato
   **HeadAssist-debug-apk**. Extraia o ZIP do artefato para encontrar `app-debug.apk`.
9. Abra o APK no celular e permita instalação de apps dessa origem, se o Android pedir.

O workflow compila na nuvem; não exige Android Studio no telefone. É necessário internet
e uma conta GitHub. A compilação só será considerada validada se o workflow terminar
com sucesso. O APK de debug não é uma versão publicada/assinada para distribuição.

# Jornada do Saber — APK Android

Este repositório prepara a compilação automática do aplicativo Android usando GitHub Actions.

## Como iniciar a compilação

1. Envie o arquivo `jornada-do-saber.zip` para a raiz deste repositório.
2. Aguarde a execução do workflow **Build Jornada do Saber APK** na aba **Actions**.
3. Quando a execução terminar com sucesso, abra a execução e baixe o artefato **jornada-do-saber-debug-apk**.

O workflow extrai o ZIP e compila o projeto Android com Gradle 9.3.1 e Java 17.

## Importante

- O APK gerado nesta primeira etapa é uma versão **debug**, adequada para instalação e testes.
- Para distribuição pública e atualizações consistentes, será necessário configurar uma chave de assinatura **release** como segredo do GitHub Actions. Nunca envie arquivos `.jks`, senhas ou o arquivo `.env` ao repositório.
- Não publique credenciais de serviços ou chaves privadas no código. O arquivo `google-services.json` contém configuração de cliente Firebase; proteja os serviços com regras e restrições apropriadas.

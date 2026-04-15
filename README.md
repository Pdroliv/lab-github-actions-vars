# lab-github-actions-vars
Atividade GitHub CTT10
## Respostas das Perguntas de Reflexão

**1. Por que a Secret aparece no log como `***` e a variável aparece normalmente?**
porque o GitHub actions possui um mecanismo de segurança nativo que mascara automaticamente qualquer valor cadastrado como 'Secret" para evitar o vazamento de dados sensíveis nos logs. As "variables" são tratadas como textos em claro para configurações não sensíveis

**2. O Job `deploy_app` consegue ler a variável `BUILD_VERSION` criada no Job `build_app`? Por quê?**
Não, jobs diferentes são executados em "runners" separados e independentes. as variáveis definidas no bloco `env` de um Job existem apenas durante o ciclo de vida daquela máquina virtual específica

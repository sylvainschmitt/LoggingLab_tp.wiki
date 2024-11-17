Esta é uma página wiki sobre a instalação para o seminário `LoggingLab`. Para aproveitar ao máximo esse workshop prático, você precisará de:

* R: uma linguagem de programação para computação estatística e gráficos
* Rstudio: um ambiente de desenvolvimento integrado para R
* Git: um sistema de controle de versão distribuído que rastreia alterações em qualquer conjunto de arquivos de computador
* Clone do projeto: uma cópia do conteúdo deste seminário
* Inicialização do ambiente R, ou seja, todos os pacotes necessários para que o seminário use esse projeto com o R no Rstudio
* Teste: para confirmar que a instalação foi realizada corretamente

# R

Se ainda não a tiver, você precisará instalar a linguagem de programação R. Você pode encontrá-la aqui: https://www.r-project.org/. Recomendo que você use uma versão acima de 4.0.0.

# Rstudio

Da mesma forma, caso ainda não o tenha, recomendo que você use o R no ambiente de desenvolvimento integrado RStudio. Você pode encontrar o RStudio aqui: https://posit.co/products/open-source/rstudio/.

# Git 

Você precisará de uma instalação local do Git em seu computador. Você pode baixar e instalar o Git em https://git-scm.com/downloads/win.

# Clone do projeto

Comece abrindo o Rstudio:

![image](https://github.com/user-attachments/assets/36be17cc-9d7f-4b25-834e-a7ea35f1d682)

Em seguida, vá para “File” e "New Project...":

![image](https://github.com/user-attachments/assets/76d5560d-6cd2-448f-a2f8-7cdfceab8240)

Selecione “Version Control”:

![image](https://github.com/user-attachments/assets/38ee4807-de0d-445b-a4da-16a75c93be8e)

Selecione “Git”:

![image](https://github.com/user-attachments/assets/699165fe-163b-4504-936f-afb0a188f5a0)

Digite o seguinte endereço de projeto “https://github.com/sylvainschmitt/Seminario_LoggingLab” e escolha a pasta de destino:

![image](https://github.com/user-attachments/assets/afa06911-cf0a-4ec9-9b99-9e03a0911e15)

Em seguida, crie o projeto. Parabéns :clap:, você está quase pronto!

# Inicialização do ambiente

Você precisa prepare o ambiente de trabalho no R :

```
install.packages(c("devtools", "tidyverse", "sf", "terra", "tidyterra"))
```

Em seguida, você pode instalar o pacote LoggingLab:

```
devtools::install_github("VincyaneBadouard/LoggingLab")
```

:warning: Essa etapa pode demorar um pouco, pois instala os pacotes R necessários para o seminário.

# Teste

Para verificar se tudo está pronto, você pode compilar a apresentação. Para fazer isso, abra o arquivo `index.qmd` no Rstudio:

![image](https://github.com/user-attachments/assets/5dc93dd3-c9da-4c03-99f3-7565c4c530dd)

Em seguida, clique no botão “render” ou use o atalho de teclado CTRL + SHIFT + K:

![image](https://github.com/user-attachments/assets/25e39164-6717-40bd-b5bb-4bb82ed17226)

:warning: Essa etapa pode demorar um pouco.

Se tudo correu bem, parabéns :clap:! 

:broken_heart: Caso contrário, não hesite em entrar em contato conosco usando nossos e-mails. 

:nerd_face: Para os mais nerds, você pode usar o [GitHub Issues](https://github.com/sylvainschmitt/Seminario_LoggingLab/issues) para obter ajuda.

Esperamos vê-lo no seminário :heart: 


Esta é uma página wiki sobre a instalação do <!--para o --> seminário `LoggingLab`. Para executar esse cenário <!--Para aproveitar ao máximo esse workshop prático-->, você precisará de:

* R: uma linguagem de programação usada para desenvolver o pacote `LoggingLab`
* Rstudio: um ambiente de desenvolvimento integrado para R, uma linguagem de programação para computação estatística e gráficos 
<!-- Why do you not define R as you do here ?, it would make more sense-->
* Git: um sistema de controle de versão distribuído que rastreia alterações em qualquer conjunto de arquivos de computador
* Clone do projeto: uma cópia <!--do conteúdo--> deste seminário
* Inicialização do ambiente R <!--ou seja, todos os pacotes necessários para o seminário-->: para usar este projeto com o R no Rstudio
* Teste: para confirmar que a instalação foi realizada corretamente

# R

Se ainda não a tiver, você precisará instalar a linguagem de programação R. Você pode encontrá-la aqui: https://www.r-project.org/. Recomendo que você use uma versão acima de 4.0.0.

# Rstudio

Da mesma forma, caso ainda não o tenha, recomendo que você use o R no ambiente de desenvolvimento integrado RStudio. Você pode encontrar o RStudio aqui: https://posit.co/products/open-source/rstudio/.

# Git 

Você precisará de uma instalação local do Git em seu computador. Você pode baixar e instalar o Git em https://git-scm.com/downloads/win.

<!-- Here they don't need to configure git and then configure RStudio to use git ? -->

# Clone do projeto

<!-- Don't they need a githib account to be able to clone?-->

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

Se você não tiver instalado o `renv` com o seguinte comando no R:
<!-- I'd be suppised they have it, I suggest saying "Você precisa instalar o.."-->

```
install.packages("renv")
```

Em seguida, prepare o ambiente de trabalho:

```
renv::restore(prompt = FALSE)
```

:warning: Essa etapa pode demorar um pouco, pois instala os pacotes R necessários para o seminário.

# Teste

Para verificar se tudo está pronto, você pode compilar a apresentação. Para fazer isso, abra o arquivo `index.qmd` no Rstudio:

![image](https://github.com/user-attachments/assets/5dc93dd3-c9da-4c03-99f3-7565c4c530dd)

Em seguida, clique no botão “render” ou use o atalho de teclado CTRL + SHIFT + K:

![image](https://github.com/user-attachments/assets/25e39164-6717-40bd-b5bb-4bb82ed17226)

:warning: Essa etapa pode demorar um pouco.

Se tudo correu bem, parabéns :clap:! Caso contrário, não hesite em entrar em contato conosco usando o [GitHub Issues](https://github.com/sylvainschmitt/Seminario_LoggingLab/issues) para obter assistência.

<!-- Here some might want to throw there computer through the window if they have problem, si I'm not sure that they would want to create an issue... Should we give our emails?-->

Esperamos vê-lo no seminário :heart: 


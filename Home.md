# Instalação

## Ruby para Windows
1. Instalar a versão recomendada(COM DEVKIT) do Ruby através do [LINK](https://rubyinstaller.org/downloads/)
2. Após a finalização do executável será aberto um terminal para selecionar o tipo de instalação. Selecionar a opção 3 MSYS2 E MINGW DEVELOPMENT TOOLCHAIN. 
"imagem"
Ao final desta instalação pressionar "Enter".
3. Abrir uma nova janela do terminal e digitar "ruby -v" e verificar se foi exibida a versão, confirmando que o Ruby foi instalado com sucesso.

## Git
1. Acessar o [LINK](https://git-scm.com/download/win)e realizar a instalação. 
2. Clonar o repositório utilizando o comando git clone nomeDoRepositório

## ChromeDriver
O driver é o responsável pela comunicação e controle do navegador, e cada navegador possui o seu driver específico. 
É necessário baixar e configurar o driver na sua máquina.


**Passo a passo WINDOWNS:**
1. No C:, crie a pasta "WebDriver" e dentro dela outra pasta "bin"
2. Acesse o site referente ao seu navegador e baixe a versão do driver. 
> * [Chrome](https://chromedriver.chromium.org/downloads) Selecione o driver que tenha a versão igual ou superior a versão do seu navegador. 
> * [firefox](https://github.com/mozilla/geckodriver/releases) 
3. Extraia o arquivo chromedriver.exe e coloque na pasta bin, criada no passo 1.
2. abra o cmd e digite o comando: `setx /m path "%path%;C:\WebDriver\bin\"`


## Instalações opcionais: 
1. Visual Studio Code: Editor de texto disponível no [LINK](https://code.visualstudio.com/). 
2.  

Se deu tudo certo até aqui, leia o próximo item: Executando o projeto. 
Ler o próximo 


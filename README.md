# Manual de Instalação do Linux 

## Introdução

Neste manual será apresentado o passo a passo para realizar a instalação do sistema operacional Linux Ubuntu em um computador. O Ubuntu é uma distribuição Linux bastante utilizada por estudantes, desenvolvedores e empresas por ser gratuita, segura e de fácil utilização.

## Objetivo

Realizar a instalação do sistema operacional Linux Ubuntu e verificar seu funcionamento após a conclusão do processo.

## Materiais Necessários

* Computador ou notebook
* Pendrive com pelo menos 8 GB
* Conexão com a internet
* Arquivo ISO do Ubuntu

## Passo 1 – Download do Ubuntu

1. Acesse o site oficial do Ubuntu.
2. Faça o download da versão mais recente disponível.
3. Aguarde o término do download do arquivo ISO.

## Passo 2 – Criar um Pendrive Bootável

Para criar o pendrive de instalação, utilize um programa como o Rufus (Windows).

1. Conecte o pendrive ao computador.
2. Abra o Rufus.
3. Selecione o arquivo ISO do Ubuntu.
4. Clique em **Iniciar**.
5. Aguarde a finalização do processo.

## Passo 3 – Configurar a Inicialização

1. Reinicie o computador.

2. Entre na BIOS/UEFI pressionando uma das teclas:

   * F2
   * F10
   * F12
   * DEL

3. Defina o pendrive como primeira opção de boot.

4. Salve as alterações e reinicie o computador.

## Passo 4 – Instalar o Ubuntu

1. Ao iniciar pelo pendrive, selecione a opção **Install Ubuntu**.
2. Escolha o idioma desejado.
3. Configure o teclado.
4. Escolha o tipo de instalação.
5. Selecione a opção **Apagar disco e instalar Ubuntu** (caso queira utilizar apenas o Linux).
6. Crie um nome de usuário e uma senha.
7. Clique em **Instalar**.
8. Aguarde a conclusão da instalação.

## Passo 5 – Reiniciar o Computador

Após a instalação:

1. Clique em **Reiniciar Agora**.
2. Remova o pendrive quando solicitado.
3. Aguarde o sistema iniciar normalmente.

## Verificando a Instalação

Abra o Terminal e execute o seguinte comando:

```bash
uname -a
```

Para verificar a versão instalada:

```bash
lsb_release -a
```

## Atualizando o Sistema

Após a instalação, é recomendado atualizar o sistema utilizando os comandos:

```bash
sudo apt update
sudo apt upgrade -y
```

## Conclusão

A instalação do Linux Ubuntu foi realizada com sucesso seguindo os passos descritos neste manual. Durante a atividade foi possível aprender como criar um pendrive bootável, configurar o boot do computador e instalar um sistema operacional baseado em Linux. O Ubuntu oferece uma interface amigável e diversas ferramentas que podem ser utilizadas para estudo, programação e uso diário.


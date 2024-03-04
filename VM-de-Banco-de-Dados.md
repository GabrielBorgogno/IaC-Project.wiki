# Configuração da VM de Banco de Dados

Este repositório contém a configuração para provisionar uma máquina virtual (VM) com foco em servidores de banco de dados. A máquina virtual é configurada utilizando o Vagrant e contém as seguintes características:

## PostgreSQL
* Sistema Operacional Base: Ubuntu 20.04
* Memória: 2048MB
* Software de Virtualização: VirtualBox

## MongoDB
* Sistema Operacional Base: Ubuntu 20.04
* Memória: 2048MB
* Software de Virtualização: VirtualBox

## Instalação
1. Clone este repositório em sua máquina local.
1. Navegue até o diretório do repositório clonado.

## Inicialização da VM
Para inicializar a VM, execute o seguinte comando no terminal:

`vagrant up`

## Conteúdo Provisionado
Durante a inicialização da VM, o seguinte software será instalado e configurado para cada banco de dados:

* PostgreSQL: https://localhost:5432
* MongoDB: https://localhost:27017

1. PostgreSQL:
* Instalação do Docker e Docker Compose utilizando um script de provisionamento.
2. MongoDB:
* Instalação do Docker e Docker Compose utilizando um script de provisionamento.
Após a inicialização da VM, você poderá acessar e utilizar o PostgreSQL e o MongoDB para suas necessidades de armazenamento de dados.

***

Nota: Este é um exemplo de configuração. Certifique-se de ajustar e personalizar de acordo com suas necessidades específicas.
# Configuração da VM de CI/CD
Este repositório contém a configuração para provisionar uma máquina virtual (VM) com foco em Continuous Integration and Continuous Deployment (CI/CD). A máquina virtual é configurada utilizando o Vagrant e contém as seguintes características:

- Sistema Operacional Base: CentOS 7
- Software de Virtualização: VMware Workstation/Fusion
  - Memória: 1024MB
  - CPUs: 2

## Pré-requisitos
Antes de começar, certifique-se de ter o Vagrant e o VMware Workstation/Fusion instalados em seu ambiente de desenvolvimento.

## Instalação
1. Clone este repositório em sua máquina local.
1. Navegue até o diretório do repositório clonado.

## Inicialização da VM
Para inicializar a VM, execute o seguinte comando no terminal:

`vagrant up`

## Conteúdo Provisionado
Durante a inicialização da VM, o seguinte software será instalado e configurado:

* Prometheus: http://localhost:9090/
* Grafana: http://localhost:3000/
* Node Exporter: http://localhost:9100/
* Alertmanager: http://localhost:9093/

1. Docker:
- Instalação do Docker utilizando um script de provisionamento.
2. Git:
- Instalação do Git via gerenciador de pacotes yum.
3. Jenkins:
- Instalação do Jenkins em um container utilizando um script de provisionamento.
4. Gitlab:
- Instalação do Gitlab em um container utilizando um script de provisionamento.

Após a inicialização da VM, você poderá acessar e utilizar o Jenkins e o Gitlab para configurar seus pipelines de CI/CD.


***


Nota: Este é um exemplo de configuração. Certifique-se de ajustar e personalizar de acordo com suas necessidades específicas.
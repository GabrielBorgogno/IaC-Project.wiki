# Projeto IaC para Infraestrutura de Monitoramento
Este projeto de Infraestrutura como Código (IaC) foi desenvolvido para provisionar e configurar uma infraestrutura de monitoramento usando o Vagrant. A infraestrutura inclui o Prometheus, Grafana, Node Exporter, Alertmanager e Nginx para balanceamento de carga.

![image](https://github.com/GabrielBorgogno/IaC_project/assets/92234529/05bd1ec4-b651-4511-ae49-325f2fb08ea1)

## Iniciando
Para começar com este projeto, siga estes passos:

1. Instale o Vagrant em sua máquina local.
1. Clone este repositório em sua máquina local.
1. Navegue até o diretório do projeto.

## Pré-requisitos
* Vagrant
* Software de virtualização (por exemplo, VirtualBox, VMware Fusion/Workstation)

## Uso
1. Atualize o arquivo Vagrantfile de acordo com os requisitos do seu sistema, por exemplo, as configurações de memória e CPU.
1. Execute o seguinte comando para provisionar a máquina virtual e configurar a infraestrutura de monitoramento:

`vagrant up`

3. Uma vez que a máquina virtual estiver provisionada, você pode acessar as ferramentas de monitoramento usando os seguintes URLs:
* Prometheus: http://localhost:9090
* Grafana: http://localhost:3000
* Node Exporter: http://localhost:9100
* Alertmanager: http://localhost:9093

4. Acesse o Nginx para balanceamento de carga usando as portas configuradas.

## Scripts
* install_docker.sh: Instala o Docker e suas dependências.
* cron.sh: Configura um job cron para tarefas de monitoramento.
* install_nginx.sh: Instala e configura o Nginx para balanceamento de carga.
* network_config.sh: Configura as definições de rede para a infraestrutura de monitoramento.

## Contribuições

Se deseja contribuir para este projeto, faça um fork do repositório e envie um pull request com suas alterações.

## Licença
Este projeto está licenciado sob a [Licença MIT](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/gabri/.vscode/extensions/codeium.codeium-1.6.26/dist/link-para-licenca).

Sinta-se à vontade para modificar e personalizar este modelo para se adequar aos detalhes específicos do seu projeto.

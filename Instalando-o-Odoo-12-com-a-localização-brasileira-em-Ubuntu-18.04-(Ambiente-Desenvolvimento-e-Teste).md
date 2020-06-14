
## Introdução

Nesta página descreveremos uma das maneiras para instalar o Odoo na versão 12.0 e a localização brasileira. Ela é comumente utilizada para desenvolvimento de módulos e utiliza o GIT em um sistema operacional Ubuntu.

A instalação desta forma permite um maior controle sobre a configuração do sistema, tornando mais flexíveis processos como inicio e parada do Odoo, permitindo substituir as configurações e rodar processos a partir de linha de comando, sem precisar editar arquivos de configuração.

Lembramos que para fazer a instalação é necessário que você tenha conhecimentos básicos de programação e comandos git.

## Preparando o ambiente

Primeiramente iremos preparar o ambiente fazendo o configurando o idioma e instalando as bibliotecas python necessárias

Siga a seguinte ordem:

Deve-se definir as configurações locais (Locale) do servidor. No terminal, execute os 4 comandos a seguir:

	> export LANGUAGE=pt_BR.UTF-8

	> export LANG=pt_BR.UTF-8

	> sudo locale-gen pt_BR pt_BR.UTF-8

	> sudo dpkg-reconfigure locales

### Atualizando o Ubuntu

	> sudo apt-get update

### Python

Instale as bibliotecas Python necessárias para o Odoo:

	> sudo apt-get install -y wget git gnupg gnupg1 gnupg2pkg-configpython3 python3-devpython3-pippython3-lxmlpython3-suds build-essentialldap-utils libssl-dev libxslt1-dev libsasl2-devlibxmlsec1-devlibxml2-devlibldap2-devlibsnmp-devlibffi-devlibevent-devlibpq-devlibpng-devlibjpeg-devlibfreetype6-devzlib1g-devfonts-symbolatexlive-fonts-extra xfonts-75dpixfonts-base default-jreurelibreoffice-java-commonlibreoffice-writernode-clean-cssnode-lessnpmlibcups2-dev

## Instalação e Configuração PostgreSQL

### Instalação do PostgreSQL

	> sudo apt-get install postgresql

### Criação do Usuário

	> sudo -u postgres psql -e --command "CREATE USER odoo WITH SUPERUSER PASSWORD 'odoo'"
### Reiniciando o Serviço

	> sudo systemctl restart postgresql

## Instalando o Odoo + OCA/l10n-brazil e demais dependências OCA

Este tipo de instalação utiliza o git e, portanto, é necessário que você já tenha o mesmo instalado na sua máquina. 

Escolha um diretório onde será feito a instalação do ambiente e crie o seguinte diretório:

	> mkdir projeto
	> cd projeto

Iniciamos baixando o repositório OCA do Odoo na versão 12.0:

	> git clone -b 12.0 https://github.com/oca/ocb.git odoo

Agora vamos baixar o repositório da Localização Brasileira da OCA:

	> git clone -b 12.0 https://github.com/oca/l10n-brazil

### Dependências
...


## Rodando o Odoo

...

## Instalando módulos da localização

...